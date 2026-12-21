+++
title = "Launch your Scout Group website, Part 6: Going live for free"
date = 2026-06-20T09:00:00+04:00
draft = true

categories = ["posts"]
tags = ["hugo", "scouts", "tutorial", "websites", "github", "hosting"]
keywords = ["GitHub Pages Hugo", "deploy Hugo free", "GitHub Actions Hugo", "Netlify Cloudflare Pages", "Scout website hosting"]

# Optional cover image (supported by your single.html)
# cover = "cover.webp"
# coverCaption = "From your laptop to the whole internet, for nothing"

# Set true to render a table of contents
toc = true

# Series metadata
series       = ["Launch a Scout Group website"]
series_order = 6
+++

So far your site has lived on your own computer. Now you will put it on the internet, where parents, prospective families and the wider world can actually see it. It costs nothing, and once it's set up it does something rather magical: every time you make a change, the live site rebuilds itself automatically. That auto-rebuild is the foundation for letting other volunteers help in Part 8, so it's worth getting in place properly.

We'll use **GitHub Pages**, because your code already lives on GitHub and it keeps everything in one place. At the end I'll point you at two equally-free alternatives in case they suit you better.

There's more copy-and-paste here than usual, and a config file that looks intimidating. You won't need to understand it; you'll need to paste it. I'll tell you the handful of lines that actually matter.

## What you'll need for this part

- Your site from Parts 4 and 5, working locally.
- Your Group's GitHub account from Part 3.
- Your terminal, in the site folder.
- About an hour, including a bit of waiting while things build.

## Step 1: Put your code on GitHub

### Create the repository

Log in to GitHub as your Group, and create a new, **empty** repository (a "repo" is the home for your project's files). Two tips:

- Name it `yourusername.github.io`, using your Group's GitHub username (so `1st-anytown` creates `1st-anytown.github.io`). That gives you a clean web address at the root, like `https://1st-anytown.github.io`. Any other name also works; it just puts the site at a sub-address.
- Don't tick "Add a README" or any of the starter files. It needs to be empty, because your site already exists on your computer.

### Tell Git what to ignore

Hugo creates some folders you don't want to upload (the built site and its cache). In your site folder, create a file called `.gitignore` with this in it:

```gitignore
/public/
/resources/
.hugo_build.lock
```

### Commit and push

Now bundle up your work and send it to GitHub. In your terminal, from the site folder:

```sh
# 1. Copy all the files outside the ignore list into the git staging area on your computer
git add -A 
# 2. Commit the files into the repository. Now there is an audit trail against the changes.
git commit -m "Initial Scout Group website" 
# 3. Link your local repo to the one on github.com
git remote add origin https://github.com/yourusername/yourusername.github.io.git
#4. Switch to the main "branch" of your repository
git branch -M main
#5. Synchronise local changes with the online github repository.
git push -u origin main
```

Swap `yourusername` for your Group's GitHub username in that third line. What these do: `git add -A` and `git commit` save a snapshot of everything (this is a **commit**, a labelled point in your project's history); `git remote add origin` links your folder to the empty GitHub repo; and `git push` uploads it.

> **Tip: the first push asks you to log in.** GitHub will want to confirm it's really you. The smoothest routes are the **Git Credential Manager** (installed with Git on Windows; it opens a browser to log in), or the **GitHub CLI** with `gh auth login`. If you'd rather avoid the terminal for this part entirely, [GitHub Desktop](https://desktop.github.com) is a friendly app that does the commit-and-push with buttons. GitHub's own sign-in guidance is the place to check, as the details change.

> **About the theme.** Remember the theme is a submodule (Part 4). Git uploads it as a *link* to the theme's repository, not a copy of its files. That's fine and expected; the build in the next step knows how to fetch it.

## Step 2: Add the build-and-deploy workflow

GitHub can build your site for you, on its own computers, every time you push a change. You set this up with a single file. Create `.github/workflows/hugo.yaml` in your site folder (yes, that folder name starts with a dot) and paste in Hugo's official workflow.

This comes from **[Hugo's "Host on GitHub Pages" guide](https://gohugo.io/host-and-deploy/host-on-github-pages/)**, which is the version to trust, so copy the current one from there. The block below is that workflow, lightly shortened (I've dropped an optional build-caching step for readability) so you can see what it does. The pinned version numbers in it also move on over time:

```yaml
name: Build and deploy
on:
  push:
    branches:
      - main
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
defaults:
  run:
    shell: bash
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      DART_SASS_VERSION: 1.101.0
      GO_VERSION: 1.26.4
      HUGO_VERSION: 0.163.3
      NODE_VERSION: 24.16.0
      TZ: Europe/Oslo
    steps:
      - name: Checkout
        uses: actions/checkout@v6
        with:
          submodules: recursive
          fetch-depth: 0
      - name: Setup Go
        uses: actions/setup-go@v6
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: false
      - name: Setup Node.js
        uses: actions/setup-node@v6
        with:
          node-version: ${{ env.NODE_VERSION }}
      - name: Setup Pages
        id: pages
        uses: actions/configure-pages@v6
      - name: Create directory for user-specific executable files
        run: |
          mkdir -p "${HOME}/.local"
      - name: Install Dart Sass
        run: |
          curl -sLO "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          tar -C "${HOME}/.local" -xf "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          rm "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          echo "${HOME}/.local/dart-sass" >> "${GITHUB_PATH}"
      - name: Install Hugo
        run: |
          curl -sLO "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.tar.gz"
          mkdir "${HOME}/.local/hugo"
          tar -C "${HOME}/.local/hugo" -xf "hugo_extended_${HUGO_VERSION}_linux-amd64.tar.gz"
          rm "hugo_extended_${HUGO_VERSION}_linux-amd64.tar.gz"
          echo "${HOME}/.local/hugo" >> "${GITHUB_PATH}"
      - name: Verify installations
        run: |
          echo "Dart Sass: $(sass --version)"
          echo "Go: $(go version)"
          echo "Hugo: $(hugo version)"
          echo "Node.js: $(node --version)"
      - name: Install Node.js dependencies
        run: |
          if [ -f package-lock.json ]; then
            npm ci
          fi
      - name: Build the site
        run: |
          hugo build \
            --gc \
            --minify \
            --baseURL "${{ steps.pages.outputs.base_url }}/"
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: ./public
  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        uses: actions/deploy-pages@v5
```

You do not need to understand all of that. Three lines are the ones that matter for our theme:

- `submodules: recursive`. This is what pulls the Scout theme in during the build. Without it the build can't find the theme, so don't remove it.
- `hugo_extended_...` installs the **extended** Hugo, the version the theme needs.
- `--baseURL "${{ steps.pages.outputs.base_url }}/"` sets your web address automatically at build time, so your links come out right.

> **Tip.** This is Hugo's general-purpose workflow, so it also installs Go, Node and Dart Sass. The Scout theme doesn't actually need those (it has no JavaScript and no Sass), but the extra steps are harmless. The simplest thing is to use the file exactly as Hugo provides it rather than trimming it.

Save the file, then commit and push it:

```sh
git add -A
git commit -m "Add deploy workflow"
git push
```

## Step 3: Turn GitHub Pages on

One setting and you're live:

1. On GitHub, open your repository and go to **Settings**, then **Pages** (in the left-hand menu).
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.

That's it. Now open the **Actions** tab of your repository. You'll see your workflow running (a yellow dot), and after a minute or two it turns into a green tick. When it does, your site is live at your address, `https://yourusername.github.io`.

> **If the first run went red.** It often just needs the Pages setting from above to exist first. Go to the Actions tab, open the failed run, and click **Re-run jobs**. Once Pages is set to "GitHub Actions", it should go green.

## The magic bit

From now on, you never touch any of this again. Every time you push a change (or, as we'll see in Part 8, every time a volunteer edits a page through GitHub's website), this workflow runs on its own and your live site updates within a minute or two. You write content; the robot builds and publishes it. That is the entire day-to-day of running the site.

## Two equally-free alternatives

GitHub Pages is the path of least resistance because your code is already on GitHub. But two other free services do the same job by connecting to your GitHub repo and rebuilding on every push. All three are genuinely free for a site this size.

| Host | Why you might pick it | Trade-off |
| --- | --- | --- |
| **GitHub Pages** | Code and hosting in one place; no third party | You keep the workflow file yourself |
| **Netlify** | Very easy setup; connect the repo and go | Free build-minutes are capped (fine for a Group, but check current limits) |
| **Cloudflare Pages** | Fast, very generous free tier; tidy if your domain's DNS is on Cloudflare | Another account to hold, and another dashboard |

For Netlify or Cloudflare Pages, the pattern is the same: sign up, connect your GitHub repository, and tell it the build command (`hugo --gc --minify`), the output folder (`public`), and which Hugo version to use (an environment variable, set it to **extended** and 0.156 or newer). Make sure submodules are fetched (both support this). Follow the host's own Hugo guide for the exact, current steps; these dashboards change their wording often.

> **A note for the privacy-minded.** All three hosts serve a plain static site, so none of them needs cookies or tracking to run. Cloudflare Pages pairs neatly with Cloudflare's DNS if that's where you end up in Part 7. There's no wrong choice here; pick one and move on.

---

Your Scout Group website is now on the internet, for free, rebuilding itself whenever you change it and push the chnges to Github. The only thing left between you and a proper address is pointing your domain at it, which is Part 7.

> **By the end of this part you'll have:** your site's code pushed to GitHub, a build-and-deploy workflow that rebuilds the live site automatically on every change, GitHub Pages switched on, and your site live at `https://yourusername.github.io`, at no cost, with the two main free alternatives understood in case you'd rather use them.
