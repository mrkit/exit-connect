# Decisions

Each entry records a choice made among real alternatives: date, what was chosen,
why, and what was rejected. Add an entry in the same commit as the change.
Routine choices with no real alternative do not get entries.

## 2026-10-02: Privacy page embeds the brokerage's policy

**Chosen:** `/privacy` shows EXIT Realty Connections' Privacy Policy by embedding
the same Thryv-hosted page the brokerage site embeds, with a direct link as a
fallback. Questions go to Maria's own email.

**Why:** Maria must follow the brokerage's rules, so the site uses the brokerage's
policy, and embedding keeps it identical whenever the brokerage's vendor updates it.

**Rejected:** publishing Maria's own draft policy from the Cowork chat (not the
brokerage's policy), and copying the Thryv text into the page (it is Thryv's
text and would drift out of date).

## 2026-09-30: Redirect the repo notes instead of moving the site

**Chosen:** a `_redirects` file sends `/README.md` and `/DECISIONS.md` to the
home page, so the notes stay in the repo but are not readable on the site.

**Why:** Pages publishes the whole repo root, and both files were publicly
served. A redirect hides them without needing Cloudflare dashboard access.

**Rejected:** moving the site back into a subfolder and changing the Pages build
output directory (still needs dashboard access, see the first entry), and
deleting the notes from the repo (they are the record for future sessions).

## 2026-09-30: Site files at the repo root; handoff PDF not committed

**Chosen:** the website files sit at the repo root. The handoff PDF stays in a
gitignored `docs/` folder.

**Why:** the host turned out to be decided already. Cloudflare Pages project
`exit-connect` deploys this repo's root to exitconnect.me on every push. Commit
`7971bc9` put the site in `site/`, and the live root returned 404 until this
change. Because Pages publishes every committed file, the handoff PDF (internal
notes and private links) is kept out of git.

**Rejected:** keeping `site/` and changing the Pages build output directory to
`site` in the Cloudflare dashboard. It keeps internal files unpublished, but needs
dashboard access this session did not have, and the site was down in the
meantime. Worth revisiting if more internal files need to live in the repo.

## 2026-09-30: Keep the first site version in `_Archive/` in the repo

**Chosen:** commit the old `index.html`, `favicon.svg` and `images/` as moves into
`_Archive/`, with a `noindex` header from `_headers`.

**Why:** git stores the moved files as renames of the same content, so the repo does
not grow, and the old version stays browsable without checking out history. It was
already public, so serving it at `/_Archive/` exposes nothing new.

**Rejected:** deleting them and relying on git history (commit `d9804b6`) alone.

## 2026-12-08: Images resized to their drawn size; MLS logo beside Equal Housing

**Chosen:** every image in `img/` is resized from its original to about twice
the largest size it is drawn at (measured with headless Chrome at 1440 px
wide) and recompressed (JPEG quality 62 to 72, WebP 72 to 75, palette PNG).
Total image weight went from 4.1 MB to 1.4 MB, the home page's from about
3.3 MB to 1.2 MB. Every image but the first on a page loads lazily, except the
one in the hidden tab panel. `_headers` gives `/img/*` a week's cache in
place of Pages' four hours with revalidation.

The owner sent NAR's 2025 MLS logos and the 2020 MLS logo guide. The
REALTOR-plus-Equal-Housing image is replaced by two images: Equal Housing,
and the black REALTOR MLS cobrand (an approved version, unaltered, 40 px
tall, 24 px apart, above the guide's 15 px minimum and its clear space of half
the block-R's width). The cobrand carries the block-R and "REALTOR", so the
separate REALTOR mark went. Both show in full black: the old grey filter on
the combined image would have recoloured the MLS logo into a version the
guide does not list.

**Why:** some photo requests took 12 to 59 seconds to finish on 2026-12-08
while a Cloudflare speed-test file of the same size took 0.14 s; smaller and
fewer requests make those stalls rarer. The owner asked for the MLS logo.

**Rejected:** converting every photo to WebP with new file names (more
changes to every page for a further saving not measured); the blue MLS
version (the page's marks are monochrome); keeping the grey filter on the
MLS logo (not an approved version).
