# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.11 - 2027-01-02

### Fixes

- Check visitors who ask for `/assets../admin` when `ALLOW_PATHS` names `/assets`. A server that maps the path to a folder can open the one above it. A folder name further down that ends in two dots counts too, and so do more ways to end a path early, such as `/files/.%00x`. ([`510bf20`](https://github.com/vpndetection-io/fastly-plugin/commit/510bf2081e97896fab30e63d3bc616db9e6f5372)) ([`ee7331d`](https://github.com/vpndetection-io/fastly-plugin/commit/ee7331dc47757cf671e2f03f86a2a61485fafc11))

## 1.0.10 - 2027-01-01

### Fixes

- Check visitors on a path in `ALLOW_PATHS` when the request carries `X-Script-Name`, `SCRIPT_NAME` or `PATH_INFO`, which can send your server to another page. More ways to write a path that leaves an allowed folder are checked too. ([`9141c01`](https://github.com/vpndetection-io/fastly-plugin/commit/9141c012cb5055868fa99d2cca011150084fb445))
- Fastly no longer caches what your server answers to a request with one of those headers, or with `X-Original-URL` or `X-Rewrite-URL`, so a page made for one visitor isn't served to the next. ([`9141c01`](https://github.com/vpndetection-io/fastly-plugin/commit/9141c012cb5055868fa99d2cca011150084fb445))

## 1.0.9 - 2026-12-31

### Fixes

- Check visitors even on a path in `ALLOW_PATHS` when `X-Original-URL` or `X-Rewrite-URL` can send them to another page. The check also covers more ways to write a path that can leave the allowed folder. ([`c5989bf`](https://github.com/vpndetection-io/fastly-plugin/commit/c5989bfb5dbdad10541ded40fb6edac8450d5956))

## 1.0.8 - 2026-12-31

### Fixes

- Look up one more spelling of a path that can step out of `ALLOW_PATHS`, such as `/webhooks/%E9.%E9.%FFadmin`. It was let through with no lookup, though some servers read the parent folder in it. A file name whose initials are written in KOI8-R can be looked up now too ([`f48d6ca`](https://github.com/vpndetection-io/fastly-plugin/commit/f48d6ca60a7e67803203bf0695a6bcd10a3e5c23))

## 1.0.7 - 2026-12-30

### Fixes

- Look up three more spellings of a path that can step out of `ALLOW_PATHS`, such as `/webhooks/.%80.%E9admin`. They were let through with no lookup, though some servers read the parent folder in them ([`056397b`](https://github.com/vpndetection-io/fastly-plugin/commit/056397bd11fb5fa3620eb3e48349c4da58afcac1), [`bc13d5d`](https://github.com/vpndetection-io/fastly-plugin/commit/bc13d5d07c6df3401e2ce390ab8ee6a172994dee))
- Leave names of emoji written as `%ud83d%ude00` alone under `ALLOW_PATHS`. One such as `😀.😀.😀x.pdf` was looked up, and its visitor could be refused ([`056397b`](https://github.com/vpndetection-io/fastly-plugin/commit/056397bd11fb5fa3620eb3e48349c4da58afcac1), [`bc13d5d`](https://github.com/vpndetection-io/fastly-plugin/commit/bc13d5d07c6df3401e2ce390ab8ee6a172994dee))
- Take a `VPNDETECTION_BASE_URL` with an empty login, such as `https://@api.example.com`. It was refused as one with an `@` in its path ([`056397b`](https://github.com/vpndetection-io/fastly-plugin/commit/056397bd11fb5fa3620eb3e48349c4da58afcac1), [`bc13d5d`](https://github.com/vpndetection-io/fastly-plugin/commit/bc13d5d07c6df3401e2ce390ab8ee6a172994dee))

## 1.0.6 - 2026-12-30

### Fixes

- Take weval 0.5.2, a tool of the build that no longer brings the `tar` package in, and eleven advisories with it ([`3c35e0c`](https://github.com/vpndetection-io/fastly-plugin/commit/3c35e0cbd0ceb0bd1098ab0a0fc47ac3d3ae343d))

## 1.0.5 - 2026-12-30

### Fixes

- Look up more paths that can step out of `ALLOW_PATHS`, such as `/webhooks/..%E9admin`. They were let through with no lookup, though some servers read `/admin` or its parent folder in them ([`002c25c`](https://github.com/vpndetection-io/fastly-plugin/commit/002c25c3cfdf5d769edcd4d50872a92e194c2f2f), [`95c478d`](https://github.com/vpndetection-io/fastly-plugin/commit/95c478dda9725ead5a32deee1f73351ee53d32de), [`80c9d64`](https://github.com/vpndetection-io/fastly-plugin/commit/80c9d64881b70b5e254d0b3ec3c51099bcb3a5df))
- Leave more ordinary names alone under `ALLOW_PATHS`. One such as `. notes.txt` or `5¥. Sale.pdf` was looked up, and its visitor could be refused ([`002c25c`](https://github.com/vpndetection-io/fastly-plugin/commit/002c25c3cfdf5d769edcd4d50872a92e194c2f2f), [`95c478d`](https://github.com/vpndetection-io/fastly-plugin/commit/95c478dda9725ead5a32deee1f73351ee53d32de), [`80c9d64`](https://github.com/vpndetection-io/fastly-plugin/commit/80c9d64881b70b5e254d0b3ec3c51099bcb3a5df))

## 1.0.4 - 2026-12-29

### Fixes

- Check more paths that can step out of `ALLOW_PATHS`, such as `/webhooks/..%ff/admin` or one with an invisible character between its dots. They were let through with no lookup, though some servers read `/admin` in them ([`129fada`](https://github.com/vpndetection-io/fastly-plugin/commit/129fadad49a4ac33fe3a7399fa0b1992789ad07a)) ([`7a9ba19`](https://github.com/vpndetection-io/fastly-plugin/commit/7a9ba19aae3b2c17b0e8e33abc865b043c3830d3)) ([`68377fa`](https://github.com/vpndetection-io/fastly-plugin/commit/68377fa45487ef1586626ad1fcf143fccf86662e)) ([`65fb8f3`](https://github.com/vpndetection-io/fastly-plugin/commit/65fb8f332ce196f4358f50642336e5447c642c02))
- Name a `VPNDETECTION_BASE_URL` with an `@` in its path as a wrong setting. The vpndetection library refuses one since 6.5.1, which the last release took, and no visitor was checked ([`129fada`](https://github.com/vpndetection-io/fastly-plugin/commit/129fadad49a4ac33fe3a7399fa0b1992789ad07a))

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
