# tachiyomi-extensions-ntk

Custom Mihon / Tachiyomi extension repository for the Korean **NTK** (newtoki) source.

- Current version: **v1.6.48** · [Download APK](https://celestinemoffi-jpg.github.io/tachiyomi-extensions-ntk/apk/tachiyomi-ko.ntk-v1.6.48.apk)

## Add to Mihon / Tachiyomi

In the app, go to **More → Settings → Browse → Extension repos → Add**, paste:

```
https://celestinemoffi-jpg.github.io/tachiyomi-extensions-ntk/index.min.json
```

Then open **Browse → Extensions** and install **NTK**.

## Sources

| Source | Language | Path | Notes |
|---|---|---|---|
| NTK 만화 | ko | `/manhwa` | NSFW |
| NTK 웹툰 | ko | `/webtoon` | |

The default site is `https://toki45.com`. In **Extension settings → 사이트 선택**, switch between
`Toki` (`https://tokiXX.com`) and the fixed `Newtoki` (`https://newtoki1.org`). If Toki's domain
number changes, update it in **Toki 도메인 번호** (enter a number like `46` or a `tokiXX.com` URL;
leave blank to reset to the default). Set preferences separately for each source. Switching sites
keeps the same source ID. Library entries and reading history depend on matching work and chapter
paths.

## Features

- **Two sources, one extension** — 만화 (manhwa) and 웹툰 (webtoon) listings, latest updates, and search.
- **Filters** — multi-select include/exclude filters for genres, platforms, webtoon categories, and
  days, plus adult genre exclusion (both sites), manga ranking, and initial consonant (초성) on
  `newtoki1.org`.
- **Faster loading & CDN fallback** — HTTP fast-path with automatic WebView fallback, parallel
  `epage` chapter loading, direct Toki image API with WebView fallback, CDN mirror/extension
  normalization, and instant paid-chapter detection.
- **Full chapter list** — follows the site's `epage` chapter pagination so long serials are not cut off.
- **Chapter recognition** — numbered episodes (`73화`, `73-1화`, `5화. 부제`) are recognised as
  chapters; volumes (`77권`) stay separate and are grouped after specials.
- **Reader via WebView** — the site gates reader images behind a script challenge, hidden WebView
  captures the image list. First load of a chapter can take a few seconds; failures surface as a
  normal "couldn't load" instead of a crash.
- **Deeplinks** — `https://<domain>/manhwa/...` and `https://<domain>/webtoon/...` links open the
  app entry.

## Troubleshooting

- **Site verification** — open the source in Mihon’s WebView, complete verification, then retry.

- **Images won't load / reader times out** — the reader needs the WebView (and, on some devices,
  Chrome/WebView component up to date). Retry the chapter; if the domain changed, update the base
  URL first.
- **Extension won't install / update** — make sure you added the repo URL exactly as above. The APK
  is signed with the repo's key; installing over a previous repo copy requires the same key.

## Contents

- `index.min.json` — repository index consumed by Mihon/Tachiyomi
- `index.json` / `index.pb` — same index in full JSON / protobuf form
- `apk/` — built extension APKs
- `icon/` — extension icons (PNG)
- `repo.json` — repo metadata incl. the APK signing key fingerprint

## Credits

Based on the [Keiyoushi](https://github.com/keiyoushi) extension toolchain. The underlying source
parser carries the usual upstream attribution for the original newtoki extension.
