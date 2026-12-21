+++
title = "Launch your Scout Group website, Part 4: Creating the site"
date = 2026-06-18T09:00:00+04:00
draft = true

categories = ["posts"]
tags = ["hugo", "scouts", "tutorial", "websites", "git"]
keywords = ["hugo new site", "git submodule theme", "hugo.toml config", "Scout Group website setup", "hugo theme install"]

# Optional cover image (supported by your single.html)
# cover = "cover.webp"
# coverCaption = "From empty folder to a real site skeleton"

# Set true to render a table of contents
toc = true

# Series metadata
series       = ["Launch a Scout Group website"]
series_order = 4
+++

This is the part that turns three installed tools into an actual website. By the end you'll have a site folder on your computer, the Scout theme slotted into it, and your Group's name, colours and sections filled in. You won't have looked at it yet (that's the very next part), but the skeleton will be complete.

Everything below is copy-and-paste. The commands come straight from the theme's own instructions, so there's nothing special that this guide is giving you that you can't reference from the theme later if needed. Where you need to make a choice (your Group's name, your colours, which sections you run), I'll flag it.

## What you'll need for this part

- The tools from Part 3: Hugo extended, Git, and a GitHub account.
- Your terminal open.
- A few of your Group's details to hand: its name, its place, which sections it runs (Squirrels, Beavers, Cubs, Scouts, Explorers, Network), and a rough idea of the colour you want.
- Your domain from Part 2, if you have one. If not, no problem, we'll use a placeholder.
- About forty-five minutes.

## Step 1: Create the site and start tracking it

**First, move somewhere sensible.** A terminal often opens in an awkward spot (a system folder, or the root of the `C:` drive on Windows), and you don't want your site buried there. Move into a folder you'll be able to find again, such as your Documents folder.

On Windows (in PowerShell):

```powershell
cd ~\Documents
```

On macOS or Linux:

```sh
cd ~/Documents
```

If that errors (some Windows machines keep Documents inside OneDrive, and some Linux setups don't have a Documents folder), just use your home folder instead:

```sh
cd ~
```

Confirm where you are with:

```sh
pwd
```

That prints the folder you're currently in. You want to see your own user folder, something like `C:\Users\you\Documents` or `/home/you`, not a system location like `C:\Windows\System32`. Once you're happy with where you are, create the site:

```sh
hugo new site mygroup
cd mygroup
git init
```

What just happened:

- `hugo new site mygroup` created a folder called `mygroup`, inside the folder you just moved to (for example `Documents\mygroup`), with the standard, empty Hugo structure in it. You can call it whatever you like (`1stanytown` reads better than `mygroup`), just use your chosen name in this command and the next.
- `cd mygroup` moved you into that folder. Every command from here runs from inside it.
- `git init` turned the folder into a **repository** (or "repo"): a project folder whose entire history Git now tracks. Nothing is online yet; this is all on your own machine.

## Step 2: Add the Scout theme

The theme is a separate project, and we bring it in as a **submodule**. A submodule is a way of including one Git project inside another while keeping it linked to its source, so Git remembers exactly which version of the theme you're using and can update it cleanly later (covered in Part 9). You don't copy the theme's files around by hand; this one command does it:

```sh
git submodule add https://github.com/petemahon/hugo-british-scout-group.git themes/british-scout-group
```

That places the theme in `themes/british-scout-group`. Hold on to that folder name, `british-scout-group`, because your config has to refer to the theme by exactly that name in the next step.

## Step 3: Configure your site

Hugo reads its settings from a file called `hugo.toml` at the top of your site folder. Open it in your text editor (Hugo made an empty one; create it if it's missing).

The theme is the source of truth for this config, and it may add options over time, so don't copy the block below word for word. Take the current minimal starter from the theme itself: the **Quick start** section of the [theme's README](https://github.com/petemahon/hugo-british-scout-group#quick-start), or the `exampleSite/` folder in the theme repo. The version here is annotated to explain what the main settings do, and may differ slightly from the theme's latest, that's expected:

```toml
baseURL    = "https://1stanytown.example.org/"
title      = "1st Anytown Scouts"
theme      = "british-scout-group"
languageCode = "en-GB"

[params]
  palette         = "classic-purple"      # one of five palette presets
  groupPrefix     = "1st Anytown"          # for the split-h1 hero
  groupSuffix     = "Scouts"
  place           = "Anytown"
  copyrightOwner  = "1st Anytown Scouts"
  copyrightRights = "All Rights Reserved"

[params.scoutSections]
  squirrels = { enable = false }
  beavers   = { enable = true }
  cubs      = { enable = true }
  scouts    = { enable = true }
  explorers = { enable = true }
  network   = { enable = false }           # opt-in; default off

[params.features]
  # Every feature defaults OFF. Enable here only when you have the
  # editorial commitment to maintain the feature. Stale content
  # damages credibility more than no content.
  news            = false
  events          = false
  network_feature = false
```

Now make it yours. Going block by block:

**The top four lines.**

- `baseURL` is your site's web address. If you have a domain from Part 2, put it here (keep the `https://` and the trailing `/`). If you don't yet, leave the example or use your future free address like `https://1st-anytown.github.io/`. We finalise this in Part 7, so it doesn't have to be perfect now.
- `title` is your Group's full name.
- `theme` must read exactly `"british-scout-group"`, matching the folder from Step 2. Don't change this.
- `languageCode` stays `"en-GB"`.

**`[params]`: your Group's identity.** The hero (the big banner at the top) splits your name into two parts: `groupPrefix` (the bit that animates) and `groupSuffix` (the bit that stays). The convention is that `title` equals `groupPrefix` plus a space plus `groupSuffix`, so "1st Anytown" + "Scouts" = "1st Anytown Scouts". `place` drives a small "Skills for life, Anytown" line. Set `copyrightOwner` to your Group's name.

> **Decision: your colour (`palette`).** The theme ships five Scouts-brand palettes. Pick one:
>
> - `classic-purple`: the core Scouts purple. The default, and the right choice for most Groups.
> - `adventure`: Scouts forest green.
> - `coastal`: Scouts navy, intended for Sea Scouts.
> - `vibrant`: Scouts red, high-contrast.
> - `network`: black on orange, for Network-focused Groups.
>
> You can compare all five on the theme's own `/palettes/` page once the site is running. Changing this later is a one-word edit, so don't agonise. 

> **Decision: which sections you run (`[params.scoutSections]`).** Set `enable = true` for the sections your Group actually runs and `false` for the rest. The official section logos ship with the theme, so you don't supply any artwork. Only switch on what's real: an empty "Squirrels" section helps nobody.

**`[params.features]`: keep these off for now.** Every feature (news, events, programmes, galleries and so on) is off by default, on purpose. The theme's own guidance, worth taking to heart, is that stale content damages credibility more than no content. Leave them all `false` for now. We turn on a couple deliberately in Part 5, once you can see what they do.

## Step 4: Add your starter homepage

The home page is built from a file at `content/_index.md`. Instead of HTML, you write a simple list of `[[sections]]`, and the theme renders each one. As with the config, take the current starter from the theme (its README, or `exampleSite/content/_index.md` in the theme repo) rather than relying on this snippet word for word. What's below is a representative version, annotated to explain the pieces:

```toml
+++
title = "1st Anytown Scouts"
+++

[[sections]]
  type    = "hero"
  title   = "Skills for life, in Anytown."
  lede    = "We're 1st Anytown Scouts. Adventure, friendship, and learning that lasts a lifetime."

[[sections]]
  type    = "scout-sections"
  id      = "sections"               # the always-on #sections nav anchor
  title   = "Our sections"
  subtitle = "We run programmes for ages 6 to 14 - find the one that fits."

# "Where we meet" is a section-header (the title) immediately followed by
# an embed (the map). Keep the two adjacent - the header titles the map.
[[sections]]
  type    = "section-header"
  id      = "where-we-meet"          # the always-on #where-we-meet nav anchor
  title   = "Where we meet"

[[sections]]
  type    = "embed"
  url     = "https://snazzymaps.com/embed/123456"   # CHANGE ME - your map
```

What each block is:

- The **hero** is the headline banner. Change the `title` and `lede` (the supporting sentence) to your Group's words.
- **scout-sections** renders the age-group grid from the sections you switched on in Step 3. Nothing to edit here beyond the title and subtitle.
- **section-header** plus **embed** give you a "Where we meet" heading followed by a map. The `url` marked `CHANGE ME` is a placeholder; you'll drop in a real map embed in Part 5.

Don't worry about perfecting the words now. The point of this step is structure; the writing and tweaking is Part 5, where you can see your changes live as you make them.

> **Tip.** Those `id` values (`sections`, `where-we-meet`) are anchors the theme's navigation links to. Leave them as they are.

## What you've got, and what's next

Your site folder now holds: the standard Hugo structure, the Scout theme as a submodule, a `hugo.toml` with your Group's identity and colours, and a starter home page. That's a complete, working skeleton.

Resist the urge to run anything to view it just yet. Firing it up, seeing it in your browser, and making your first real edits (the map, your photos, your colours, switching a feature on) is in Part 5.

> **By the end of this part you'll have:** a Hugo site folder tracked by Git, the Scout theme added as a submodule in `themes/british-scout-group`, a `hugo.toml` carrying your Group's name, place, chosen palette and the sections you run, and a starter `content/_index.md` home page. Nothing online yet, and nothing previewed yet, but the whole skeleton is in place and ready to come to life in Part 5.
