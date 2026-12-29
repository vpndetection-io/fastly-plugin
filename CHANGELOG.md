# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.3 - 2026-12-29

### Fixes

- Take vpndetection 6.5.1, which refuses a base URL that has an `@` past its host ([`42d12d5`](https://github.com/vpndetection-io/fastly-plugin/commit/42d12d599cf5b09f7ede6632b26057959f04a256))

## 1.0.2 - 2026-12-28

### Fixes

- Check a path under an `ALLOW_PATHS` prefix that spells a dot or a slash with a look-alike, such as `/webhooks/%e2%80%a5/admin` or one with full-width dots: it was let through with no lookup, though some servers read `/admin` in it ([`70f86c5`](https://github.com/vpndetection-io/fastly-plugin/commit/70f86c53ae7950d65f6462a39971cb5aa8d008eb)), ([`8c8b0ce`](https://github.com/vpndetection-io/fastly-plugin/commit/8c8b0ce40bf0755e16a7a5f23051bc52ac9287c6))

## 1.0.1 - 2026-12-28

### Fixes

- Check a path under an `ALLOW_PATHS` prefix that spells a dot or a slash in a way some older servers still read, such as `/webhooks/%c0%ae%c0%ae/admin` or `/webhooks/%u002e%u002e/admin`: it was let through with no lookup ([`3e77f07`](https://github.com/vpndetection-io/fastly-plugin/commit/3e77f074541e955f0337973268389e0fa8151e52)) ([`75da1a3`](https://github.com/vpndetection-io/fastly-plugin/commit/75da1a3d0f4edf921ec9576d2af3359b84894876))
- Say in the log when a lookup is answered as a bad request, as with a wrong `VPNDETECTION_BASE_URL`. Nobody was checked and nothing said so ([`3e77f07`](https://github.com/vpndetection-io/fastly-plugin/commit/3e77f074541e955f0337973268389e0fa8151e52)) ([`c69ac83`](https://github.com/vpndetection-io/fastly-plugin/commit/c69ac83c3b591e24eae8b071e8397481a0af0571))
- Take SDK 6.5.0 ([`b54d9ce`](https://github.com/vpndetection-io/fastly-plugin/commit/b54d9cea4f92b0e580587bc7484362ef61b65e87))

## 1.0.0 - 2026-12-28

### Features

- Refuse visitors on a VPN or Tor at Fastly's edge, or let them in and tell your server what they're behind ([`b5d4997`](https://github.com/vpndetection-io/fastly-plugin/commit/b5d4997125438213c1ab96da059c6dc59e884207))
