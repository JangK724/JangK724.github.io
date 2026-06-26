# Deploying to GitHub Pages (free hosting)

This makes the site live at **https://JangK724.github.io**. Do this once; after that,
every `git push` rebuilds the site automatically.

> The site config (`_config.yml`, social links) is **already filled in** with the
> `JangK724` username, and the project already has an initial git commit. So you only
> need to create the repo and push.

## Step 1 — Create the repository on GitHub

1. Sign in to GitHub as **JangK724**.
2. Go to https://github.com/new
3. Repository name — type **exactly**: `JangK724.github.io`
4. Set it to **Public**.
5. Do **not** check "Add a README", ".gitignore", or "license" (this folder already has them).
6. Click **Create repository**.

## Step 2 — Push this folder to GitHub

Open the **Terminal** app and run:

```bash
cd /Users/andrew/Desktop/website
git remote add origin https://github.com/JangK724/JangK724.github.io.git
git branch -M main
git push -u origin main
```

The first push will ask you to sign in to GitHub. If a browser window pops up, just log in
there. If the terminal asks for a username/password, the "password" must be a
**Personal Access Token** (GitHub no longer accepts your normal password here) — GitHub's
sign-in page links to where you create one, or use the browser pop-up instead.

## Step 3 — Turn on the auto-build permissions

The included GitHub Action builds the site for you, but it needs permission to publish:

1. In the repo on GitHub, go to **Settings → Actions → General**.
2. Scroll to **Workflow permissions**, choose **Read and write permissions**, and **Save**.

## Step 4 — Point GitHub Pages at the built site

1. Your push triggers the **"Deploy site"** Action — watch it under the **Actions** tab.
   The first run takes a few minutes and creates a branch called `gh-pages`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set **Branch** to `gh-pages`, folder `/ (root)`, and **Save**.

Wait a couple of minutes, then visit **https://JangK724.github.io**. 🎉

## Updating the site later

Edit a file, then:

```bash
cd /Users/andrew/Desktop/website
git add -A
git commit -m "Update bio"   # describe what you changed
git push
```

The Action rebuilds and the live site updates in a few minutes.

## Optional: a custom domain

If you later buy a domain (e.g. `andrewjang.com`), point it here via
**Settings → Pages → Custom domain**. Ask for help when you get there.
