# yu-yake2002.github.io

Jiru Sun's [personal site](https://yu-yake2002.github.io/).

## Local development

Use Node.js 22.23.4 or newer.

```sh
npm ci
npm run dev
```

Run `npm run build` to generate the static site in `dist/`, and `npm run preview` to serve that build locally.

The Astro homepage lives in `src/pages/index.astro`. The previous Jekyll site is available on the `archive/main-2026-12-11` branch.

## Editing the homepage résumé

Add an entry to `experience` or `education` in [src/data/profile.json](src/data/profile.json). Entries appear in file order. Use `name`, `description`, and a `start` date in `YYYY-MM` format. Add `role` and `end` when applicable. An entry with only a start date displays “Started” unless you set a `startLabel`.

Add awards to `honors` with a `name` and `year`.

## Editing talks

Add or update entries in [src/data/talks.json](src/data/talks.json). Use `YYYY-MM-DD` for dates. Talks appear in file order, and `links` can be an empty array if no materials are available.

## Image credits

The [XSAI architecture diagram](https://github.com/OpenXiangShan/XSAI/blob/master/images/xsai-architecture.svg) by OpenXiangShan is used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The SVG was converted to WebP for this site.

The NVBoard control panel is cropped from the [official NVBoard screenshot](https://github.com/NJU-ProjectN/nvboard/blob/master/NVBoard.jpg). The [Mulan PSL v2 license](public/licenses/nvboard.txt) accompanies the image.
