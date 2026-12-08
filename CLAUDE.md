# EXIT Connect website

Deploy: on judgement (set by Anthony 2026-12-08).

Static site on Cloudflare Pages: a push to `master` deploys it to
https://exitconnect.me. See README.md for the layout and DECISIONS.md before
changing a choice it records.

- Images in `img/` are sized to about twice the largest size each is drawn at
  (measured at 1440 px wide). Resize a new image the same way before committing.
  Every `<img>` but the first on a page has `loading="lazy"`.
- Before committing any new or replaced image, check its file size and the
  page's total image weight, and say both in the commit message. Flag any
  image over 300 KB to Anthony instead of committing it as is.
- The MLS logo follows NAR's MLS logo guide (2020): only the blue, black or white
  version as supplied, never under 15 px tall, clear space of half the block-R's
  width. Source files are kept by the owner, not in this repo.
