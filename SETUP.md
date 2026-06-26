# Andrew's academic website — setup & editing guide

This is your personal academic website, built on the [al-folio](https://github.com/alshedivat/al-folio)
Jekyll theme. This guide is written for someone new to all of this. Take it one step at a time.

---

## 1. What's already done

- The site is configured with your name, USC affiliation, email, Google Scholar, and LinkedIn.
- Your two papers (MyPCBench, iOSWorld) are on the **Publications** page.
- The navigation is trimmed to **About · Publications · CV**.
- A starter **CV** page is filled in from `_data/cv.yml`.

## 2. Things YOU still need to do (look for `TODO` in the files)

| What | Where | Notes |
|------|-------|-------|
| Add your GitHub username | `_config.yml` (line with `url:`), `_data/socials.yml` (`github_username`) | Needed before deploying |
| Add your profile photo | replace `assets/img/prof_pic.jpg` | Use a square-ish photo; keep the same filename |
| Replace the CV PDF | replace `assets/pdf/cv.pdf` | Currently a placeholder |
| Fill in your degree/dates | `_data/cv.yml` (Education section) | Search for `TODO` |
| Double-check author names on papers | `_bibliography/papers.bib` | Co-author initials are best-guesses — fix if needed |

## 3. How to edit the common things

- **Your bio / intro text** → `_pages/about.md` (the text below the `---` block).
- **Your photo & the info box next to it** → top of `_pages/about.md` (the `profile:` section).
- **Your name, email, site title, social links** → `_config.yml` and `_data/socials.yml`.
- **Publications** → `_bibliography/papers.bib`. Each paper is one `@article{...}` block.
  Add a new paper by copying an existing block and changing the fields.
- **CV content** → `_data/cv.yml`.

Files use a format called YAML/Markdown. The main rule: **keep the spacing/indentation
the same as the surrounding lines**, and put text values after the colon.

## 4. Preview the site on your own computer

Good news: Ruby, ImageMagick, **and all the theme's gems are already installed** on this
machine (in the `vendor/bundle` folder), and the build is confirmed working. You do **not**
need to run `bundle install`. To preview, open the **Terminal** app and run:

```bash
export PATH="/usr/local/opt/ruby/bin:$PATH"   # use the new Ruby, not the old macOS one
cd /Users/andrew/Desktop/website
bundle exec jekyll serve
```

Then open **http://localhost:4000** in your browser. Leave the command running; when you
edit a file and save, wait a second and refresh the browser to see the change.
Press `Ctrl+C` to stop the server.

> **Why no `bundle install`?** Downloading from `rubygems.org` was failing on this network
> with `Connection reset by peer` errors. As a workaround, the gems were fetched a different
> way and are already in `vendor/bundle`, so you can skip that step entirely. If you ever
> move this folder to a new computer and `bundle install` fails the same way, the fix is the
> same: just retry it on a different/wired network — or copy the `vendor/bundle` folder over.
> Either way, **this only affects local preview** — your live site is built by GitHub
> (see DEPLOY.md) and is unaffected.

## 5. Put it online (GitHub Pages — free)

See **DEPLOY.md** for step-by-step deployment instructions.

---

### If `bundle` / `ruby` says "command not found"

Homebrew installs Ruby but doesn't put it ahead of the old macOS Ruby automatically.
Add this line to your `~/.zshrc`, then open a new terminal:

```bash
export PATH="/usr/local/opt/ruby/bin:$PATH"
```

Check it worked with `ruby --version` — it should say 3.x, not 2.6.
