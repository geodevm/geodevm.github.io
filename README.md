# theresearchmiller.com

Source for Geoffrey D. Miller's academic website, built with [Jekyll](https://jekyllrb.com/) on the
[Academic Pages](https://github.com/academicpages/academicpages.github.io) template and hosted on GitHub Pages.

**How publishing works:** every push to the `master` branch makes GitHub rebuild the site and publish it to
<https://theresearchmiller.com> within a few minutes. You never upload a built copy yourself. The local
preview described below exists so you can check changes *before* they go live.

- [Previewing and building on your computer](#previewing-and-building-on-your-computer)
- [Where things live](#where-things-live)
- [Common edits](#common-edits)
- [Rules that prevent most breakages](#rules-that-prevent-most-breakages)
- [Troubleshooting](#troubleshooting)

---

## Previewing and building on your computer

### One-time setup (Windows)

1. Install **Ruby+Devkit 3.3.x (x64)** from <https://rubyinstaller.org/downloads/>. Use 3.3, not newer:
   the versions of Jekyll that GitHub Pages uses don't run on Ruby 3.4 or 4.x. Accept the defaults, and
   press Enter at the black window that appears at the end.
2. Restart VS Code, then in its terminal check the version: `ruby -v` should print `3.3.something`.
3. From the repository folder, install the site's dependencies:

   ```powershell
   gem install bundler
   bundle install
   ```

   This takes a few minutes the first time. It creates `Gemfile.lock`, which is intentionally not committed.

### Everyday preview

```powershell
bundle exec jekyll serve
```

Open <http://localhost:4000>. Saving a file rebuilds the site; refresh the browser to see the change.
Stop the server with **Ctrl+C**.

- Changes to **`_config.yml`** are only picked up when the server starts: stop it and run the command again.
- To include unfinished posts from `_drafts/`, use `bundle exec jekyll serve --drafts`.

### Final check before pushing ("production" build)

GitHub builds the site in *production mode*, which compresses every page onto a single line. The everyday
preview skips that step, so a few problems (mainly JavaScript comments, see the rules below) only show up live.
Before pushing anything that touches HTML or scripts, run the same build GitHub does:

```powershell
$env:JEKYLL_ENV="production"
bundle exec jekyll build
```

If it finishes with `done in … seconds` and no `Error`, it will build on GitHub too. The result is written to
`_site/` (ignored by Git; you can open it or delete it). To *preview* in production mode, run
`bundle exec jekyll serve` in that same terminal; open a new terminal to return to normal mode.

### Publishing

```powershell
git add -A
git commit -m "Describe the change"
git push
```

Watch the build under the repository's **Actions** tab on GitHub. A green check means the site is live;
a red X means the build failed, and clicking it shows the error. The live site keeps the last good version
until a build succeeds.

---

## Where things live

| What you see on the site | File or folder to edit |
|---|---|
| Name, photo, bio and links in the sidebar | `author:` section of `_config.yml` (photo: `images/profile_2.jpg`) |
| Extra sidebar link (TCCFP logo) | `_includes/author-profile.html` |
| Menu bar: which pages, in what order | `_data/navigation.yml` |
| Homepage | `_pages/about.md` |
| Publications | one file per paper in `_publications/` |
| Talks (map on the Talks page) | one file per talk in `_talks/` |
| Teaching | one file per entry in `_teaching/` |
| CV | `_data/cv.yml`, photos in `images/cv/` (papers, talks and teaching are pulled in automatically) |
| In the Media | one file per appearance in `_media/` |
| Photography | `_data/gallery.yml`, photos in `images/gallery/` |
| Resources | `_data/resources.yml` |
| Blog posts | `_posts/` (published) and `_drafts/` (unpublished) |
| Background photo, panel, colors, sidebar behaviour | `_includes/head/custom.html` (photo: `images/background.jpg`) |
| Footer links | `_includes/footer/custom.html` |
| Site title, description, domain | top of `_config.yml` (domain also in `CNAME`; don't delete that file) |

Template code you normally don't need to touch: `_layouts/`, `_includes/` (apart from the files above),
`_sass/`, and `assets/`.

---

## Common edits

Most content files start with a **front matter** block between two `---` lines. It holds settings as
`name: value` lines; everything after the second `---` is the page text, written in Markdown. The easiest
way to add anything is to **copy an existing file in the same folder and edit it**.

### Homepage

Edit the text below the second `---` in `_pages/about.md`. `title:` is the heading at the top of the page.

### Menu order

In `_data/navigation.yml`, each entry is a `- title:` line plus a `url:` line. Move both lines together to
reorder; delete both to hide a page from the menu (the page itself still exists).

### Publications

Add a file to `_publications/` named `YYYY-MM-DD-short-name.md`:

```yaml
---
title: "Paper title"
collection: publications
category: manuscripts          # manuscripts, reports, books or conferences
permalink: /publication/2026-short-name
excerpt: 'One-sentence summary.'
date: 2026-01-15
venue: 'Journal name'
paperurl: 'https://doi.org/...'
citation: 'Miller, G. D., ... (2026). &quot;Title.&quot; <i>Journal</i>, 1(1), 1-10.'
---
Optional longer description.
```

The Publications page groups papers by `category`. The headings come from `publication_category:` in
`_config.yml`, so a new category needs an entry there too. On the CV, `Miller, G. D.` is bolded automatically.

### Talks

Add a file to `_talks/` with `title`, `type` (for example "Oral presentation"), `venue`, `date`,
`location` and `authors`. For the map, either give coordinates:

```yaml
latitude: 44.9778      # decimal degrees; west and south are negative
longitude: -93.2650
```

or mark it `virtual: true` (virtual talks are pinned at the Titanic wreck site). Talks with neither are
listed under the map instead. Hovering a pin shows the venue and year; clicking opens the talk's page.

### Teaching

Copy a file in `_teaching/`. The guest-lectures file keeps a list under `lectures:`; add a lecture by copying
one block (`course`, `institution`, `terms`).

### CV

Everything except papers, talks and teaching is in `_data/cv.yml`. To show a photo beside a job under
`experience:`, add:

```yaml
    photo: /images/cv/your-photo.jpg
    photo_alt: "What the photo shows"
    photo_caption: "Optional caption"
```

Keep CV photos around 1000 pixels wide; they display small. To offer a downloadable PDF, put it in `files/`
and set `pdf: /files/Your_CV.pdf` at the top of `cv.yml`.

### In the Media

Copy a file in `_media/`. Fields: `title`, `outlet`, `date`, `format` (`print`, `audio` or `video`),
`link`, and optionally `featured: true` (the highlighted box at the top; use on one item), `award`,
`description`, `quote`, `embed` (a player address for the "Play here" button, such as
`https://www.youtube-nocookie.com/embed/VIDEO_ID` or `https://open.spotify.com/embed/episode/ID`),
`starts_at` and `archive_url`. Use `link:`, not `url:`; `url` is reserved by Jekyll.

### Photography

1. Resize the photos. This also strips camera data, including GPS location, and only touches .jpg/.jpeg/.png
   files (CR3 and DNG raw files are ignored):

   ```powershell
   py -m pip install pillow        # first time only
   py scripts/resize_photos.py "C:\path\to\photos"
   ```

   Options: `--watermark "(c) Geoffrey D. Miller"` stamps the full-size copies, `--tile` repeats the
   notice faintly across the photo, and `--overwrite` redoes photos that were already resized.
2. Paste the entries the script prints into `_data/gallery.yml` and fill in `caption` and `alt`.
   Photos appear in the order listed. If the square crop cuts off the subject, add `focus: top` (or
   `bottom`, `left`, `right`, or `"50% 30%"`).

### Resources (maps and other embeds)

Add an entry to `_data/resources.yml`. `embed:` shows an HTML page in a window on the Resources page;
it can be a file in a `maps/` folder of this repository or the full address of a page published from
another repository (`https://geodevm.github.io/REPO/...`). Save R leaflet maps with
`htmlwidgets::saveWidget(m, "map.html", selfcontained = TRUE)`.

### Blog posts

Create `_posts/YYYY-MM-DD-short-name.md`:

```yaml
---
title: "Post title"
date: 2026-12-01
permalink: /posts/2026/12/short-name/
tags:
  - coyotes
---

First paragraph: this is also the summary shown on the Blog Posts page.

## A section heading

More text. Photos go in images/blog/:

<figure>
  <img src="/images/blog/photo.jpg" alt="What the photo shows">
  <figcaption>Caption. Photo: credit.</figcaption>
</figure>
```

The first paragraph becomes the post's summary on the Blog Posts page, so keep notes-to-self
(`{% comment %} ... {% endcomment %}` blocks) at the **end** of a post, never the top.
Unfinished posts go in `_drafts/` (no date in the file name); move them to `_posts/` and add the date
when they're ready. Because `future: true` is set in `_config.yml`, posts dated in the future still appear immediately.

### Background photo and colors

In `_includes/head/custom.html`:

- **Background photo:** replace `images/background.jpg` (about 1300-2000 pixels wide, under ~500 KB).
- **Panel see-through:** the `82%` in `#main`'s `background-color`. Higher is more solid and easier to read.
- **Link and secondary-text colors** are set in the "Accessibility" block. They were chosen to stay readable
  over the darkest parts of the photo; if you change the photo or lower the panel percentage, recheck them
  with a contrast checker (aim for at least 4.5 : 1).

---

## Rules that prevent most breakages

1. **Use only `/* ... */` comments inside `<script>` blocks, never `//`.** The live site squeezes each page onto
   one line, and a `//` comment then swallows all the code after it. The production build above catches this.
2. **Indentation in `.yml` files and front matter matters.** Use spaces (never tabs) and keep entries lined up
   with their neighbours.
3. **Quote values that contain a colon** (`title: "Coyotes: a review"`).
4. **Keep file names lowercase with hyphens**, no spaces; they become web addresses.
5. **Don't delete `CNAME`**, or the custom domain stops working.
6. **Keep photos small** (gallery copies via the resize script; other images under ~500 KB). Every file you
   commit stays in the repository's history forever, even after you delete it. Videos larger than a short clip
   belong on YouTube (unlisted is fine), not in the repository.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `cannot load such file -- csv` or `undefined method 'tainted?'` | Wrong Ruby version. Install Ruby 3.3, delete `Gemfile.lock`, run `bundle install` again. |
| Error mentioning `TZInfo` or timezones | Run `bundle install` (the Gemfile includes `tzinfo-data` for Windows). |
| A change to `_config.yml` doesn't show | Stop the server (Ctrl+C) and start it again. |
| Works locally but a button/script does nothing on the live site | A `//` comment in a script; see rule 1. Reproduce with the production build. |
| `bundle install` says it can't find compatible versions | Delete `Gemfile.lock` and run it again. |
| A new page or file doesn't appear at all | Check its front matter starts and ends with `---`, and that its folder isn't one Jekyll skips (folders starting with `_` are only used if they are collections listed in `_config.yml`). |
| Live site didn't update after a push | Look at the **Actions** tab on GitHub for a failed build and its error message. |

The template's original documentation is at <https://academicpages.github.io/>.
