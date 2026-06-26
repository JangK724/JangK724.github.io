# Deploying to GitHub Pages (free hosting)

This makes your site live at `https://YOUR_USERNAME.github.io`. Do this once; after that,
every time you push a change the site rebuilds automatically.

## Step 1 — Pick your repo name

For a site at the root address `https://YOUR_USERNAME.github.io`, the repository **must** be
named exactly:

```
YOUR_USERNAME.github.io
```

(Replace `YOUR_USERNAME` with your real GitHub username, e.g. if your username is `akjang`,
the repo is `akjang.github.io`.)

## Step 2 — Fill in your username in the site config

In `_config.yml`, change:

```yaml
url: https://USERNAME.github.io
baseurl: ""
```

to use your real username. Keep `baseurl` empty for a `USERNAME.github.io` repo.

Also in `_data/socials.yml`, uncomment and set `github_username:`.

## Step 3 — Create the repository on GitHub

1. Go to https://github.com/new
2. Repository name: `YOUR_USERNAME.github.io`
3. Set it to **Public**. Do **not** add a README, .gitignore, or license (this folder already has them).
4. Click **Create repository**.

## Step 4 — Push this folder to GitHub

From a terminal:

```bash
cd /Users/andrew/Desktop/website
git add -A
git commit -m "Initial website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
git push -u origin main
```

(GitHub will ask you to sign in the first time. If it asks for a password, use a
**Personal Access Token** instead of your account password — GitHub will link you to where
to create one, or sign in through the browser pop-up.)

## Step 5 — Turn on the auto-build permissions

The included GitHub Action builds the site for you, but it needs permission to publish:

1. In your repo on GitHub, go to **Settings → Actions → General**.
2. Scroll to **Workflow permissions**, choose **Read and write permissions**, and save.

## Step 6 — Point GitHub Pages at the built site

1. Push (Step 4) triggers the "Deploy site" Action. Watch it under the **Actions** tab —
   the first run takes a few minutes and creates a branch called `gh-pages`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set **Branch** to `gh-pages` and folder `/ (root)`. Save.

Wait a couple of minutes, then visit **https://YOUR_USERNAME.github.io**. 🎉

## Updating the site later

Edit a file, then:

```bash
git add -A
git commit -m "Update bio"   # describe what you changed
git push
```

The Action rebuilds and the live site updates in a few minutes.

## Optional: a custom domain

If you later buy a domain (e.g. `andrewjang.com`), you can point it here via
**Settings → Pages → Custom domain**. Ask for help when you get there.
