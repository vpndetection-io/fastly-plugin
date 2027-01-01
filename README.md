# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=fastly-plugin) VPNDetection Fastly Compute Starter

[![release](https://img.shields.io/github/v/release/vpndetection-io/fastly-plugin)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/vpndetection-io/fastly-plugin)](LICENSE)

Put this Fastly Compute service in front of your site, and VPN and Tor visitors get a `403` at the edge. Everybody else reaches your server with a header that says what they're behind. The answers come from the [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=fastly-plugin) API and stay in Fastly's cache for an hour.

Fastly can already tell a service a visitor's country, and it has a `proxyType` of its own for some addresses. What it doesn't have is which VPN service it is, when it was last seen there, homes and phones rented out as proxies, or a way to tell an iPhone's private relay from somebody hiding.

## Getting Started

Before the first command you need three things: [a key](https://app.vpndetection.io/auth/signup?utm_source=readme&utm_medium=referral&utm_campaign=fastly-plugin), which is free, without a card, and recognizes VPNs, Tor and privacy relays; the [Fastly CLI](https://www.fastly.com/documentation/reference/tools/cli/), signed in; and Compute turned on in your account, under **Products** > **Compute** > **Purchase now**. Fastly wants a card for that last one, and its [pricing](https://www.fastly.com/pricing) says how much of a month is free.

In an empty folder, with Node.js 22 or newer:

```bash
fastly compute init --from https://github.com/vpndetection-io/fastly-plugin
fastly compute publish
```

The first `publish` asks what only you know:

| It asks for | Give it |
| --- | --- |
| the `origin` backend | your server's hostname, and its port |
| the `vpndetection` backend | what it suggests |
| `VPNDETECTION_API_KEY` | your key |
| `BLOCK` and `ACTION` | what it suggests, for now |

It ends with a domain. Your site is behind it, so open it once as you are and once over a VPN. When both look right, point your own domain at the service.

Then close the way around it. Whoever reaches your server directly skips the check and can write the header below themselves. Fastly's published addresses aren't enough to tell, since every Fastly customer shares them, so have the `origin` backend show your server a client certificate and refuse anybody without it.

If `publish` stops at `Your current plan doesn't include Compute`, the third thing on the list above is missing.

## Count free articles, even over a VPN

A magazine gives everybody three free articles a month and counts them by address. Readers have worked out that a VPN hands them a new address, and three more articles, whenever they like. Refusing VPNs would lose the subscribers who travel with one. So the magazine sets `ACTION` to `log` and lets its own server count differently:

```php
function free_articles(): int
{
    $record = json_decode($_SERVER['HTTP_X_VPNDETECTION'] ?? 'null', true);
    if ($record === null) {
        return 1; // no header: nobody told us about this one
    }
    $visitor = $record['result'] ?? null;
    if ($visitor === null || ($visitor['is_relay'] ?? false)) {
        return 3;
    }
    if (($visitor['is_tor'] ?? false) || ($visitor['is_vpn'] ?? false)) {
        return 1; // limit: one article, then the page asks them to sign in
    }
    return 3;
}
```

Your server gets the header `X-VPNDetection` with JSON in it. Beside `result`, the [API's answer](https://docs.vpndetection.io/api?utm_source=readme&utm_medium=referral&utm_campaign=fastly-plugin), there are `ip`, `matched` and `signals` for whether the visitor fits `BLOCK`, and `error` when no answer came. Whatever a visitor sends under that name, or one that PHP takes for the same, is deleted first. The visitor's own address is in `Fastly-Client-IP`, and last in `X-Forwarded-For`.

**A page that carries the header isn't cached by Fastly**, because the next reader would get a page made for this one. Paths that end like an image, a script, a stylesheet or a font go without the header and are cached as your server says. If your server would answer `/index.php/x.css` with a page, that path has no header either, which is why the function above gives such a reader one article and not three. If you only refuse visitors and never read the header, set `FORWARD` to `false`, and pages are cached again too. A request with one of the headers that can send your server to another page, listed under Settings below, is the exception: Fastly doesn't cache what your site answers to it, and unless `FORWARD` is `false` it carries the visitor's header whatever file its address names.

## Whom it refuses

| Signal | Who comes from there | Your key |
| --- | --- | --- |
| `vpn` | people on a VPN service, and on VPN servers somebody runs for themselves | any |
| `tor` | people on Tor | any |
| `relay` | iPhone users with iCloud Private Relay, offices behind a company gateway | any |
| `hosting` | servers: scripts and bots, but also webhooks and uptime monitors | a paid plan |
| `pubproxy` | whoever uses an open proxy | a paid plan that includes it |
| `resproxy` | whoever rents a home connection as a proxy, and the home's own people | a paid plan that includes it |
| `mobproxy` | the same with a phone's connection, whose address many phones share | a paid plan that includes it |
| `dcproxy` | proxies that run in a datacenter | a paid plan that includes it |
| `ispproxy` | proxies that run in a datacenter on an internet provider's addresses, so they look like homes | a paid plan that includes it |
| `smtp` | addresses with a mail server on them, which homes and phones hardly ever have | a paid plan that includes it |

`BLOCK` takes them separated by commas. [Pricing](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=fastly-plugin) says which paid plan answers what. If your key doesn't answer one, it never matches.

Two of these surprise people. `hosting` also means the services that call your site, such as a payment provider's webhooks, so allow their paths first. And `resproxy` and `mobproxy` can mean a family or a whole phone network with one proxy app somewhere in it. Before you refuse anybody for them, set `ACTION` to `log` for a few days and have your server write down the `signals` it gets. Readers on [iCloud Private Relay](https://docs.vpndetection.io/guides/relays?utm_source=readme&utm_medium=referral&utm_campaign=fastly-plugin) are only ever judged by `relay`, whatever else their address shows, and a search engine's crawler gets in when your key's answers have a `bot` object that vouches for it.

## Settings

All but the key are items in the config store `vpndetection`. A change is live in about half a minute, without a deploy:

```bash
fastly config-store list
fastly config-store-entry update --upsert --store-id=<the store's ID> --key=BLOCK --value=vpn,tor,hosting
```

The key is `VPNDETECTION_API_KEY` in the secret store `vpndetection_secrets`.

| Item | Default | What it does |
| --- | --- | --- |
| `BLOCK` | `vpn,tor` | the signals to act on. Set to nothing, it acts on nobody |
| `ACTION` | `block` | `block` refuses with a `403`, `log` lets the visitor in, marked |
| `ALLOW_PATHS` | | path prefixes to skip, such as `/webhooks/, /robots.txt` |
| `ALLOW_IPS` | | addresses and ranges that are never checked, such as `203.0.113.7, 2001:db8::/32` |
| `BLOCK_MESSAGE` | | your own sentence for a refused visitor |
| `FORWARD` | `true` | whether your server gets the answer |
| `FAIL_CLOSED` | `false` | `true` refuses whoever couldn't be looked up |
| `TIMEOUT_MS` | `2500` | the longest a lookup may hold up a request |
| `CACHE_TTL` | `3600` | how many seconds an answer is kept |

A path has to stay inside the prefix that `ALLOW_PATHS` names. `/webhooks/..%2Fadmin` is checked although it starts with an allowed prefix, and `/webhooks/group%2Fproject` isn't.

If a request carries `X-Original-URL`, `X-Rewrite-URL`, `X-Script-Name`, `SCRIPT_NAME` or `PATH_INFO`, your server may serve a different page. In that case `ALLOW_PATHS` doesn't skip the check. An address in `ALLOW_IPS` still goes through.

## Costs and failures

An address costs you one lookup an hour in each Fastly location that serves it, however much it loads. Fastly bills the service's requests and compute time on top.

If no answer comes within `TIMEOUT_MS`, or your quota is used up, the reader gets in, `error` says `network` or `quota_exceeded`, and that address isn't looked up again for ten seconds. A setting whose value makes no sense switches the check off until it's right, and so does a store that can't be read, `FAIL_CLOSED` or not. You notice both on your server, where pages come without the header.

## What it sends

To `https://api.vpndetection.io`: the visitor's address, and your key. To your server: the request as it came, and the header.

## Development

`fastly compute serve` runs the service on your machine, with your site under `[local_server]` in `fastly.toml` and the key in the environment variable `VPNDETECTION_API_KEY`. Your address there is a private one, so you always get in. `npm test` covers the rules, and `npm run build:e2e && npm run e2e` runs the whole service in [Viceroy](https://github.com/fastly/Viceroy), Fastly's local runtime, against stand-ins for the API and your server.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=fastly-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
