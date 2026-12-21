+++
title = "Launch your Scout Group website, Part 5: Preview and first edits"
date = 2026-06-19T09:00:00+04:00
draft = true

categories = ["posts"]
tags = ["hugo", "scouts", "tutorial", "websites", "safeguarding"]
keywords = ["hugo serve", "edit hugo homepage", "Scout website photos", "photo consent", "Hugo live preview", "Scout website palette"]

# Optional cover image (supported by your single.html)
# cover = "cover.webp"
# coverCaption = "Seeing it live, and making it yours"

# Set true to render a table of contents
toc = true

# Series metadata
series       = ["Launch a Scout Group website"]
series_order = 5
+++

This is the fun part. You're going to see your site in a web browser for the first time, change things, and watch them update as you type. Nothing here touches the internet yet; it's all running privately on your own machine, so you can experiment freely and break nothing.

We'll fire it up, edit the homepage, try a different colour, switch a feature on, and add photos. That last one comes with real responsibilities around young people's images, and the theme actually helps you get it right, so we'll give it proper attention.

## What you'll need for this part

- The site you built in Part 4, with the theme added.
- Your terminal, in the site folder (`cd` into it if you've closed it since).
- Your text editor.
- A map embed link and a few photos, if you want to add them now (optional).
- An hour or so to potter.

## Step 1: See your site

In your terminal, from inside the site folder, run:

```sh
hugo serve --buildDrafts=false --buildFuture=false
```

Then open your browser at **http://localhost:1313**. There's your site.

`hugo serve` runs a tiny web server on your own computer (`localhost` means "this machine, nobody else can see it"). Leave it running. The clever bit: every time you save a change to a file, the page reloads itself with your edit. So the way to work is two windows side by side, your editor and your browser, and you watch your changes appear.

> **Tip.** To stop the server, click the terminal and press `Ctrl+C`. To run other commands while it's serving, just open a second terminal window in the same folder. And note the `--buildDrafts=false` part means anything marked `draft = true` won't show in the preview; that's deliberate, and it's how you keep half-finished pages hidden until they're ready.

## Step 2: Make your first edits

Open `content/_index.md` (the home page you set up in Part 4). Find the hero block and change the words to your Group's:

```toml
[[sections]]
  type    = "hero"
  title   = "Skills for life, in Anytown."
  lede    = "We're 1st Anytown Scouts. Adventure, friendship, and learning that lasts a lifetime."
```

Save the file, glance at your browser, and the headline has changed. That loop, edit, save, see, is the whole rhythm of running the site.

Now the map. Find the `embed` block and swap the placeholder `url` for a real one:

```toml
[[sections]]
  type    = "embed"
  url     = "https://www.google.com/maps/embed?pb=..."   # your meeting place
```

To get that link: in Google Maps, find your meeting place, choose **Share**, then **Embed a map**, and copy the address inside the `src="..."` part of the code it gives you. Paste it as the `url`.

> **A small privacy note.** An embedded map is one of the few things on the site that loads content from a third party (Google, in this case), which slightly cuts against the theme's no-trackers design. It's a fair trade for a useful map, but if you'd rather keep the site entirely third-party-free, you can link to a map instead of embedding one. We come back to privacy properly in Part 9.

## Step 3: Try a different colour

Remember the `palette` line in `hugo.toml`? Change it, save, and refresh your browser:

```toml
[params]
  palette = "adventure"      # was "classic-purple"
```

The whole site re-tints instantly. To see all five side by side, visit **http://localhost:1313/palettes/**, the theme's built-in palette showcase. Try a few, keep the one that fits your Group, and move on. It really is a one-word change, so it's not worth a committee meeting.

## Step 4: Switch on a feature (only what you'll keep up)

In Part 4 we left every feature in `[params.features]` switched off. Now you can turn one on and see what it does. The golden rule, which is the theme's own design principle, bears repeating: **only switch on what you'll actually maintain.** An out-of-date "Events" page that still advertises last spring's camp does more harm than having no events page at all.

Turn a feature on by setting its flag to `true` in `hugo.toml`, save, and watch the navigation update itself (the theme builds the menu from your feature flags, so you never edit a menu by hand). The theme's README lists every feature and the exact settings each one takes; switch them on one at a time, give each a real purpose, and you'll keep the site honest.

## Step 5: Add photos, safely

Photos make a Scout site, and they're also where the most care is needed, because many of them show young people. The theme is built around that responsibility, so let's do it properly.

### The simple way: a picture in a section

For a single photo in a section, put the image file in your site's `assets/images/` folder and point a section's image block at it:

```toml
  [sections.image]
    src = "images/beavers-knots.webp"
    alt = "Beavers learning to tie knots"
```

The `alt` text (a short written description, read aloud by screen readers and shown if the image fails to load) is not optional: the theme's build will **fail** if an editorial image has no `alt`. That's a feature, keeping the site accessible by default.

> **On your Group's badge.** The official section logos (Squirrels through Network) ship with the theme already, so you don't add those. Your site's main identity is your Group's name in the hero. If you have your own Group crest and want it on the page, add it as a photo with the image block above. The theme documents the exact fields for each section type in the theme repo.

### The proper way: galleries, with consent built in

For camp and event photos, the theme has a **galleries** feature, and this is where its safeguarding really shows. Switch it on in `[params.features]`, then create a gallery and drop your photos into its folder (the README's "Photo Galleries" section gives the exact, current commands and settings, so take them from there).

Here's the part that matters: **the site will refuse to build a gallery unless you have recorded photo consent for it.** In each gallery you set `photo_consent = true` and a `consent_log` pointing to where your signed consent records are kept. Miss either, and the build stops with an error rather than publishing the photos. The consent log is never shown on the site; it exists only to make you confirm, every time, that you have permission.

> **Safeguarding: the checklist before any gallery goes up.**
>
> - Every identifiable face has consent on file, **or** the faces are obscured.
> - `photo_consent = true` is set, and `consent_log` records where the signed consent lives.
> - Photo filenames are plain numbers (`001.jpg`), never a young person's name.
> - Captions don't name young people.
> - The original photos have had their hidden data stripped (EXIF, which can include the exact GPS location and time a photo was taken) before they go anywhere near the site.
> - Your site has a photo-consent policy page. The theme **ships a starter one** for you (along with other policies like privacy) under its `policies` feature. The starter wording arrives marked as unreviewed and as a draft, so nothing goes live until you've read it through with your safeguarding lead and Trustees and adopted it as your Group's own. You edit a sensible starting point rather than facing a blank page, and the gallery links to it via `consent_policy_url`.
>
> This isn't bureaucracy for its own sake. A public website is public to everyone, and these few habits are what keep your young people safe in it. The theme enforces the first two so a forgotten consent form can't quietly become a published photo.

## The theme keeps you honest

You'll have noticed a theme here (no pun intended): the site actively stops you doing the unsafe or sloppy thing. It won't:

- build with a missing image description. 
- publish a gallery without recorded consent. 

These aren't obstacles, they're the difference between a site you have to police and one that polices itself, which matters enormously when it's run by a rota of busy volunteers.

---

You now have a site you can see, in your Group's colours, with your words and (carefully!) your photos. It's still private to your computer, though. Part 6 is where we will put it on the internet, for free, where the rest of the world can finally see it.

> **By the end of this part you'll have:** your site running live on your own machine via `hugo serve`, your homepage edited to your Group with a real map, your chosen palette applied, at least one feature switched on with intent, and a clear, safe approach to photos, including how the theme's build-time consent and alt-text checks keep you on the right side of safeguarding and accessibility.
