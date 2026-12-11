---
title: 📦 Ship an ESM-only Strapi plugin that works in any Strapi app
og_title: 📦 Ship an ESM-only Strapi plugin for any Strapi app
description: >-
    An ESM-only Strapi plugin or provider that imports @strapi packages loads
    their broken ESM builds. Load them with createRequire to get CommonJS.
og_description: >-
    An ESM-only Strapi plugin that imports @strapi packages loads their broken
    ESM builds. createRequire loads CommonJS.
tags: strapi, node, esm, javascript
created_at: "2026-12-06T09:00:00.000Z"
published_at: "2026-12-10T15:39:00.000Z"
edited_at: "2026-12-10T15:39:00.000Z"
---

You publish your Strapi plugin, or an upload or email provider, as a modern ESM-only package. Node 24 can `require()` ES modules, so a plain CommonJS Strapi app should load it just fine. Instead, the app crashes at boot with an error about `lodash`, a library your plugin never imports. And the people installing your plugin can't easily fix it on their side.

> **tl;dr** Never `import` a runtime value from `@strapi/*` in your plugin. An ES module resolves the `import` condition, and that points at Strapi's ESM builds, which don't load in Node and would give you a second Strapi instance anyway. Load `@strapi/*` with [`createRequire`](https://nodejs.org/api/module.html#modulecreaterequirefilename) instead, so you get the same CommonJS build the app runs. Type-only imports are fine.

```ts
// src/strapi.ts
import { createRequire } from "node:module";

let require = createRequire(import.meta.url);

export let { factories } =
	require("@strapi/strapi") as typeof import("@strapi/strapi");
```

```ts
// src/server.ts
import type { Core } from "@strapi/strapi";
import { factories } from "./strapi.ts";
```

> 💡 Importing `./strapi.ts` with its real extension needs [`rewriteRelativeImportExtensions`](https://www.typescriptlang.org/tsconfig/#rewriteRelativeImportExtensions) (TypeScript 5.7+) in your `tsconfig.json`, so `tsc` emits `./strapi.js` in the build output.

This is the plugin-author side of [🪝 Make Strapi load as CommonJS from ESM code with a Node resolve hook](https://all1n.dev/posts/2026-10-27-load-strapi-as-commonjs-from-esm). That post fixes your own app. This one is for code that runs inside **other people's** apps, where you can't add a resolve hook for them.

> 📝 Everything here was tested on Strapi 5.65.0 and Node 24.23.

## How Strapi loads your package

Strapi loads a plugin's `strapi-server` entry, and a provider's main entry, with a synchronous `require()`. On Node 24, [`require(esm)`](https://nodejs.org/api/modules.html#loading-ecmascript-modules-using-require) works, so an ESM-only package can load, as long as nothing in its module graph uses **top-level `await`**, which `require(esm)` rejects with `ERR_REQUIRE_ASYNC_MODULE`.

Both kinds resolve your `exports` with the `require` condition, so give each entry a `default` (or `require`) condition, not only `import`. Beyond that, plugins and providers each have a catch.

### Plugins: use a .js server entry

Strapi resolves the `strapi-server` export, then loads it only if the file ends in `.js` (or `.json`). An `.mjs` (or `.cjs`) entry resolves fine and then quietly loads as an **empty plugin**: no `register`, no content types, no routes, and no error. So keep `"type": "module"` and name the file `.js`:

```json
{
	"type": "module",
	"exports": {
		"./strapi-server": "./dist/server.js"
	}
}
```

`require()` of an ES module returns its namespace with `__esModule: true`, so Strapi picks up your `default` export.

> 📝 I opened [strapi/strapi#28280](https://github.com/strapi/strapi/pull/28280) so `.mjs` and `.cjs` server entries load too. Until it's merged and released, stick to `.js`.

### Providers: export init by name

The upload and email plugins `require()` your provider and call `provider.init(...)` on whatever comes back. For an ES module that's the namespace, so a `default` export fails with `provider.init is not a function`. Export `init` by name instead:

```ts
// ✅ provider.init is your function
export function init(providerOptions: unknown) {
	return {
		upload(file: unknown) {},
		delete(file: unknown) {},
	};
}
```

## The crash

Now your plugin does something ordinary:

```ts
import { factories } from "@strapi/strapi";
```

The app is CommonJS, but **your** file is an ES module, so Node resolves `@strapi/strapi` with the `import` condition and loads `dist/index.mjs`. Here's a plain CommonJS host requiring that plugin:

```text
SyntaxError: The requested module 'lodash' does not provide an export named 'get'
```

Strapi's ESM builds use named imports from CommonJS `lodash`, which bundlers accept and Node doesn't.

And even if they loaded, you wouldn't want them: the app runs Strapi's **CommonJS** build, so your plugin would get a second copy of Strapi next to it, with its own error classes. `instanceof` checks between the two copies fail, and a `ForbiddenError` thrown by your plugin turns into a 500 😬. The [previous post](/posts/2026-10-27-load-strapi-as-commonjs-from-esm#the-bug-hiding-behind-the-crash) has the details.

This is the [dual package hazard](https://nodejs.org/api/packages.html#dual-commonjses-module-packages): a package that ships both a CommonJS and an ESM build can be loaded twice in one process, once per module format, and the two copies don't share state. It doesn't need two installed copies, so deduping `node_modules` or a peer dependency won't help. Which build you get depends only on whether the importing file is CommonJS or ESM.

> ⚠️ Your unit tests won't catch this. Vitest bundles your code and copes with the `lodash` imports. It only fails when a real Strapi app loads your plugin in plain Node.

## Why the resolve hook isn't an option here

In your own app, a preloaded resolve hook fixes every `@strapi/*` import at once. As a plugin author, you'd have to tell every user to add `NODE_OPTIONS="--require ..."` to their scripts, their Dockerfile and their CI, just to install your plugin. That's a lot to ask 🙅.

Registering the hook from inside your plugin doesn't work either. Node resolves and links your module's static imports **before** any of its code runs, so by the time your plugin could register a hook, `@strapi/strapi` has already been resolved to the ESM build.

## The fix: require Strapi, don't import it

[`createRequire`](https://nodejs.org/api/module.html#modulecreaterequirefilename) gives an ES module a real `require` function. A `require()` call resolves with the `require` condition, so it loads the CommonJS build, the very same instance the app is running.

Keep it in one small module, like the `src/strapi.ts` from the tl;dr, and import from that everywhere else:

```ts
// src/strapi.ts
import { createRequire } from "node:module";

let require = createRequire(import.meta.url);

export let { factories } =
	require("@strapi/strapi") as typeof import("@strapi/strapi");
```

`typeof import("@strapi/strapi")` is type-only, so it's erased, and you keep full types for whatever you pull out. Add more exports to the facade as you need them, and keep `require` calls out of the rest of your code.

Loading the same plugin from the same CommonJS host now works, and both sides see the same Strapi:

```js
// host.cjs
let strapi = require("@strapi/strapi");
let plugin = require("my-plugin/strapi-server");

console.log(plugin.__esModule, plugin.default.factories === strapi.factories);
```

```text
true true
```

> 💡 Often you don't need to load Strapi at all. `register`, `bootstrap`, services and controllers all get the `strapi` instance, so `strapi.service(...)`, `strapi.log` and `strapi.db` need no import.

## Type imports are fine, but watch the syntax

Types are erased before anything runs, so `import type` from `@strapi/*` is safe:

```ts
import type { Core } from "@strapi/strapi";
```

But with [`verbatimModuleSyntax`](https://www.typescriptlang.org/tsconfig/#verbatimModuleSyntax), an inline type modifier is **not** the same thing:

```ts
// ⚠️ Compiles to `import {} from "@strapi/strapi"`, which still loads the ESM build and crashes
import { type Core } from "@strapi/strapi";
```

I wrote about that surprise in [🙃 verbatimModuleSyntax doesn't remove your imports, it keeps them](/posts/2026-10-16-verbatim-module-syntax-keeps-imports).

## Which packages are affected

These `@strapi/*` packages have an `import` condition that points at an ESM build:

- `@strapi/strapi` and `@strapi/core` (`.`);
- `@strapi/openapi` (`.`);
- the `strapi-server` entries of `@strapi/upload`, `@strapi/email`, `@strapi/i18n`, `@strapi/content-releases`, `@strapi/content-type-builder`, `@strapi/review-workflows` and `@strapi/admin`.

Some aren't affected today. `@strapi/utils`, for example, has no `exports` map, so Node always loads its CommonJS `main`. Still, route **every** runtime `@strapi/*` access through `require`. Then you don't have to check each package, and a future Strapi release that adds an `exports` map can't break your plugin.

## Keep it from coming back

One stray `import` brings the crash back, so let the linter catch it. [`@typescript-eslint/no-restricted-imports`](https://typescript-eslint.io/rules/no-restricted-imports/) can ban `@strapi/*` imports while still allowing `import type`:

```js
// eslint.config.js
export default [
	{
		rules: {
			"@typescript-eslint/no-restricted-imports": [
				"error",
				{
					patterns: [
						{
							group: ["@strapi/*"],
							allowTypeImports: true,
							message:
								"Load @strapi/* with require() from src/strapi.ts, so it resolves to CommonJS.",
						},
					],
				},
			],
		},
	},
];
```

And since Vitest won't see the crash, add one test that loads your **built** plugin the way Strapi does, from a CommonJS file in plain Node, like the `host.cjs` above.

Thanks for reading my blog posts! 🎉
