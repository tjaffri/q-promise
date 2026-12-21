# quran-promise (deprecated)

> **⚠️ This package is deprecated and no longer maintained.**
>
> It was written in 2016 to give the Quran corpus a promise / async-await API at a
> time when that was new to Node.js. It depends on an old native `sqlite3` build that
> no longer installs on supported versions of Node.js, and there are now well-maintained
> packages that do the same job better.

## Alternatives

| If you used... | Use instead | Notes |
|---|---|---|
| `quran.get()`, `quran.select()`, translations | [`quran-json`](https://www.npmjs.com/package/quran-json) | Uthmani text, transliteration and many translations as plain JSON (including Urdu and English). No database or native build. |
| `quran.chapters()`, `quran.juz()` | [`quran-meta`](https://www.npmjs.com/package/quran-meta) | Surah, juz, hizb, page, ruku and sajda metadata. Typed, zero dependencies. |
| `quran.search()`, or you need more translations, tafsir or audio | [`@quranjs/api`](https://www.npmjs.com/package/@quranjs/api) | Official client for the quran.com API (requires network access). |

The source remains here for reference under the MIT license. The repository is archived
and will not receive further updates.

## Credits

With thanks, this module acknowledged and depended on:

1. Tanzil project: http://tanzil.net/ (Quran text and translations, CC BY 3.0)
2. EveryAyah: http://everyayah.com/data/status.php
3. The [`quran`](https://www.npmjs.com/package/quran) npm module, which inspired it
4. The Babel Starter Kit: https://github.com/kriasoft/babel-starter-kit/

### License

MIT © 2016 Axis, the Information Professionals.
