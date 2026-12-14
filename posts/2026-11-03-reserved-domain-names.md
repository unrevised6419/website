---
title: 🧪 .test, .localhost, .invalid or example.com? Pick the right reserved domain
og_title: "🧪 .test, .localhost, .invalid or example.com?"
description: >-
    RFC 2606 and RFC 6761 reserve .test, .localhost, .invalid, .example and
    example.com. Here is which one to use for local dev, tests, docs and
    private networks.
og_description: "RFC 2606 and RFC 6761 reserve a few domain names forever. Here is which one to use for local dev, tests and docs."
tags: dns, webdev, testing, networking
created_at: "2026-11-03T09:00:00.000Z"
published_at: "2026-12-14T23:28:00.000Z"
edited_at: "2026-12-14T23:28:00.000Z"
---

For years, `http://myapp.dev` was how half of us opened our local sites. Then Google, which owns the `.dev` TLD, put it on Chrome's HSTS preload list, and in late 2017 every one of those local sites started forcing HTTPS overnight. The thing is, the IETF had set aside domain names for exactly this job back in 1999. Most of us still pick hostnames for tests, docs and dev setups by gut feeling, and `test.com`, `printer.local` and `myapp.dev` each break in their own way.

> **tl;dr** Pick the reserved name by the job: the browser on your machine gets `.localhost`, a local DNS setup gets `.test`, a name that must fail gets `.invalid`, and docs and sample data get `example.com` or `.example`.

| You need                                                  | Use                                                      |
| --------------------------------------------------------- | -------------------------------------------------------- |
| Local dev, only in a browser on your machine              | `myapp.localhost`                                        |
| Local dev that other tools, containers or devices resolve | `myapp.test` + your own DNS or `/etc/hosts`              |
| A hostname that must never resolve                        | `anything.invalid`                                       |
| Docs, READMEs, sample data, fixture emails                | `example.com`, `example.org`, `example.net`, `*.example` |
| A home network                                            | `home.arpa`                                              |
| A company network                                         | a subdomain of a domain you own, or `.internal`          |

## The two RFCs

[RFC 2606](https://www.rfc-editor.org/rfc/rfc2606) (1999) is short: it reserves four top-level domains, `.test`, `.example`, `.invalid` and `.localhost`, plus the second-level `example.com`, `example.net` and `example.org`, so nobody can ever register them.

[RFC 6761](https://www.rfc-editor.org/rfc/rfc6761) (2013) updates it and does two more things:

- It creates the [IANA Special-Use Domain Names registry](https://www.iana.org/assignments/special-use-domain-names/special-use-domain-names.xhtml), the official list of names like these, and the process for adding new ones.
- [Section 6](https://www.rfc-editor.org/rfc/rfc6761#section-6) spells out, for each reserved name, how users, apps, resolver libraries, DNS servers and registrars should treat it.

That second part is the useful one. The four TLDs are not interchangeable: RFC 6761 gives each of them different DNS behavior, and that behavior is what makes one right for a job and another wrong.

## 🏠 `.localhost`: local dev in the browser

RFC 6761 says resolver libraries **SHOULD** answer every `*.localhost` name with the loopback address, without asking a DNS server. So `myapp.localhost` points at your machine with no `/etc/hosts` entry at all. On macOS, for example:

```bash
node -e 'require("node:dns").lookup("myapp.localhost", (err, address) => console.log(address))'
```

```text
::1
```

Chrome and Firefox don't even wait for the OS: they map any `*.localhost` to loopback themselves. And because the [Secure Contexts spec](https://w3c.github.io/webappsec-secure-contexts/#is-origin-trustworthy) treats `localhost` and `*.localhost` as potentially trustworthy, `http://myapp.localhost:5173` gets service workers, `crypto.subtle` and the other HTTPS-only APIs without a certificate.

It's also the cheapest fix for a classic dev annoyance: cookies don't care about ports, so `localhost:3000` and `localhost:5173` share them. Give each app its own name, like `app.myapp.localhost` and `api.myapp.localhost`, and they stop overwriting each other's session cookie.

> ⚠️ `localhost` may resolve to `::1` (IPv6) before `127.0.0.1`, as above. If your server only listens on `127.0.0.1`, you get `ECONNREFUSED` even though it's running. Bind it to `localhost` or `::` instead.

Where it stops working: loopback means _this machine only_. Your phone on the same Wi-Fi can't open `myapp.localhost`, and one Docker container can't reach another one under it. And it's a **SHOULD**, so a resolver here and there doesn't do it. That's when you want `.test`.

## 🧪 `.test`: when you run your own DNS

`.test` is the opposite: RFC 6761 says apps and resolver libraries should treat it like **any other name**, while public DNS servers should answer NXDOMAIN. Out of the box, it resolves to nothing:

```bash
dig myapp.test +noall +comments | grep status
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 16082
```

Which is exactly what you want: it's a name nobody can register, that no public DNS will ever answer, and that you are free to map yourself. One line in `/etc/hosts` per site:

```text
127.0.0.1 myapp.test api.myapp.test
```

Or a wildcard for all of them, with [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html):

```properties
address=/.test/127.0.0.1
```

On macOS, point the `.test` TLD at it by creating `/etc/resolver/test`:

```text
nameserver 127.0.0.1
```

Use `.test` when the name has to work beyond your browser: CLI tools, containers, other devices pointed at your DNS, or a [mkcert](https://github.com/FiloSottile/mkcert) certificate for `*.myapp.test`. That's also why, after the `.dev` mess, [Laravel Valet](https://laravel.com/docs/valet) moved its default TLD to `.test`.

> 💡 The same goes for CI and staging-like test networks: `db.test`, `queue.test` and `mail.test` read well and will never collide with a real domain.

## 🚫 `.invalid`: a name that must fail

`*.invalid` is guaranteed to **never** resolve. RFC 6761 even lets you assume every lookup comes back NXDOMAIN. That makes it the right pick whenever a hostname must not reach anything:

- **Tests for error paths.** Need a request that fails at DNS? Point it at `.invalid`:

    ```bash
    node -e 'fetch("https://api.invalid").catch((err) => console.log(err.cause.code))'
    ```

    ```text
    ENOTFOUND
    ```

- **Config placeholders.** A default of `https://change-me.invalid` fails loudly on the first request if someone forgets to set the real URL. A default of `https://api.mycompany.com` may quietly hit production.
- **Scrubbed data.** When you anonymize a database dump or a deleted account, `user-42@deleted.invalid` can't deliver mail anywhere, and anyone reading the row sees right away that it's fake.

## 📖 `example.com` and `.example`: docs and sample data

`example.com`, `example.net` and `example.org` are registered to IANA in perpetuity, and `.example` is a reserved TLD. They're meant for **documentation**: READMEs, blog posts, API docs, sample config, and the fake users in your seed data.

Unlike the others, `example.com` really **resolves**. IANA serves a page at it, and RFC 6761 tells resolvers to treat it like any other name. But look at its mail records:

```bash
dig +short example.com MX
dig +short example.com TXT
```

```text
0 .
"_k2n1y4vw3qtb4skdx9e7dxt97qrmmq9"
"v=spf1 -all"
```

That `0 .` is a [null MX](https://www.rfc-editor.org/rfc/rfc7505), "this domain accepts no mail", and `v=spf1 -all` says nobody may send as it. So when your staging app accidentally emails `alice@example.com` from the seed data, it bounces right away instead of landing in a stranger's inbox.

Compare that with what people often type instead: `test.com`, `foo.com`, `email.com` and friends are all registered domains with real owners. Every request or email sent to them reaches someone else's server.

> ⚠️ Because `example.com` resolves, a test that calls it makes a real network request to IANA. It's slow, flaky in CI, and not what the name is for. In tests, mock the request or use `.invalid` for the failure case.

Prefer `.example` when you want an address that is obviously fake and doesn't resolve at all, like `https://api.example/v1/users`.

## 🗂️ The rest of the registry

RFC 2606 isn't the whole story anymore: the registry RFC 6761 created has grown since. The ones you're most likely to run into:

- **`.local`** ([RFC 6762](https://www.rfc-editor.org/rfc/rfc6762)) is for multicast DNS, what Bonjour and Avahi use for `printer.local`. Don't use it for your own DNS zones, like the old `corp.local` Active Directory setups: macOS, Linux and phones send those lookups to mDNS instead, and you get timeouts and slow lookups.
- **`home.arpa`** ([RFC 8375](https://www.rfc-editor.org/rfc/rfc8375)) is for home networks, like `nas.home.arpa`.
- **`.onion`** ([RFC 7686](https://www.rfc-editor.org/rfc/rfc7686)) is for Tor hidden services.
- **`.alt`** ([RFC 9476](https://www.rfc-editor.org/rfc/rfc9476)) is for names that aren't DNS at all, for alternative naming systems.

And one that is **not** in the registry, because it comes from ICANN instead of the IETF: in 2024, [ICANN reserved `.internal`](https://www.icann.org/en/board-activities-and-meetings/materials/approved-resolutions-special-meeting-of-the-icann-board-29-07-2024-en#section2.a) for private networks, so `.internal` will never be delegated in public DNS either.

> 📝 For a company network, a subdomain of a domain you own (say `corp.mycompany.com`) is often still the better choice: it can never collide with anyone, and you can get publicly trusted TLS certificates for it, which you can't for `.internal` or `.test`.

## 🔢 Bonus: reserved IP addresses

The same idea exists for IP addresses. For docs and examples, don't write `1.2.3.4` (it belongs to someone), use the documentation ranges from [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) and [RFC 3849](https://www.rfc-editor.org/rfc/rfc3849):

```text
192.0.2.0/24
198.51.100.0/24
203.0.113.0/24
2001:db8::/32
```

So the example in your README becomes `curl http://203.0.113.10:8080`, or better, `curl https://api.example.com`.

Thanks for reading my blog posts! 🎉
