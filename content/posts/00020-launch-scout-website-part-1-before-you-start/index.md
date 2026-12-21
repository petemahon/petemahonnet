+++
title = "Launch your Scout Group website, Part 1: Before you start"
date = 2026-06-15T09:00:00+04:00
draft = false

categories = ["posts"]
tags = ["hugo", "scouts", "tutorial", "websites"]
keywords = ["Scout Group website", "Hugo for beginners", "free Scout website", "volunteer website"]

# Optional cover image (supported by your single.html)
# cover = "cover.webp"
# coverCaption = "A website for your Scout Group, built for free"

# Set true to render a table of contents
# toc = false

# Series metadata
series       = ["Launch a Scout Group website"]
series_order = 1
+++

So your Group needs a website. Maybe the old one quietly died when a parent moved away and took the login with them. Maybe you've never had one and you're tired of running everything through a Facebook group nobody outside the Group can see. Either way, you've been told it's a big job, and you're not a web developer.

It isn't a big job, and you don't need to be.

This series walks you through building a proper website for your Scout Group, from nothing to a live site on your own domain, using a free, open-source theme I built for exactly this purpose: **[Hugo British Scout Group](https://github.com/petemahon/hugo-british-scout-group)**. You can see a finished site built with it at **[adscouts.org](https://adscouts.org)** (Abu Dhabi Scouts).

> You will not write any code. 

You will copy some commands, fill in your Group's details, and make a few decisions along the way. That's it.

This first part is the reassuring one. No commands yet! Just what you're getting into: the cost, the time, and the skills you do and don't need.

## What you'll need for this part

- Ten minutes and a cup of tea.
- That's genuinely it. Nothing to install yet.

## What a "static site" actually is

A normal website you might think of (a Wordpress site, an online shop) runs software on a server every time someone visits. Someone has to keep that software patched (updated), backed up, and online. That's the bit that breaks, gets hacked, or quietly stops working when the volunteer who set it up leaves.

A **static site** is different. It's just a set of plain web pages, built once and served as-is. There's no database, no login on the live site, no software running in the background that can fall over. It's about as low-maintenance as a website gets, which is exactly what you want for something a rota of volunteers will look after for years.

**Hugo** is the tool that builds the pages. You write your content in simple text files, Hugo turns them into a finished website. A **theme** is a ready-made design and structure that Hugo uses, so you don't start from a blank page. The Hugo British Scout Group theme is built specifically for UK Scout Groups: it already knows what a Scout Group site needs (sections for Squirrels through to Network, a joining page, events, news, and so on), in Scouts brand colours, and you switch the bits you want on and leave the rest off.

> **Tip.** You don't need to understand how any of this works under the bonnet to use it, any more than you need to understand an engine to drive. Later parts give you the exact commands to copy. Part 1 is just orientation.

## What it will cost

Close to nothing. Here's my breakdown:

| Thing | Cost |
| --- | --- |
| Hugo (the site builder) | Free, open source |
| Git and a GitHub account | Free |
| The Hugo British Scout Group theme | Free, open source (CC BY-SA 4.0 licence) |
| Hosting (putting it online) | Free |
| A domain name (your Group's web address) | The only real cost |

The domain is the one thing you pay for, and it's modest: a `.org.uk` address runs to roughly **£8 to £15 a year** (approximate, prices vary by registrar, check current rates when you get to Part 2). If your Group already owns a domain, even that cost disappears.

So the realistic total is the price of a sandwich, once a year. There is no catch, no premium tier you'll get nudged into, and nothing that starts free and then bills you. The hosting options in Part 6 are genuinely free for a site this size.

## How long it takes

Spread across the series, expect a few evenings rather than one marathon. Roughly:

- **An afternoon** to get from nothing to a working preview on your own laptop (Parts 3 to 5).
- **An evening** to put it live on the internet for free (Part 6).
- **A short wait, then minutes** to point your domain at it (Part 7). The wait is the internet catching up, not you working.

You don't have to do it all at once, and you can't break anything by stopping halfway. Each part ends at a sensible resting point.

## The skills you need (and the ones you don't)

You need to be able to:

- Follow clear, step-by-step instructions.
- Copy and paste a command into a terminal (a text window where you type commands). We'll show you exactly what to type.
- Create a free account on GitHub (like signing up for any website).
- Type your Group's details into a plain text file. If you can write a Word document, you can do this.

You do **not** need to know:

- HTML, CSS, or JavaScript (web development code). None of it. The theme handles all the design and code. 
- How to program. There's no programming in this.
- How web servers, DNS, or hosting work. We explain just enough as we go, and define every bit of jargon the first time it appears.
- Anything about graphic design. The theme already looks right, in proper Scouts brand colours.

If a parent, a section leader, or your Group Lead is happy to follow a recipe, they can do this. It does not need to be the most technical person you know.

> **Safeguarding note.** A Scout Group website that includes photos of young people brings real responsibilities, and we don't gloss over them. The theme is built with this in mind: it actually refuses to build a photo gallery unless you've recorded that you have photo consent. We cover consent, GDPR basics, and a no-tracking, no-cookie-banner setup properly in Part 5 and Part 9. This is being flagged now so you know it's handled and not bolted on.

## One thing to be clear about up front

This theme is for **genuine Scout Groups** to build their own sites. It ships the official section logos for that purpose. It is not affiliated with, and does not imply endorsement by, The Scout Association. When you choose a domain name in Part 2, we'll steer you away from anything that suggests you *are* The Scout Association rather than a local Group. Worth knowing before you fall in love with a name you can't use.

## What you're building, across the series

By the time you finish, your Group will have:

- A proper web address of your own.
- A website you fully control, that no single volunteer can lock everyone else out of.
- The site online, hosted free, with secure HTTPS.
- A simple way for other volunteers to help keep it updated, editing pages in their web browser, no technical skills required.

Next up, Part 2: choosing and registering your domain name, the one decision that costs money and the one most worth getting right.

---

> **By the end of this part you'll have:** a clear picture of what you're building, what it costs (about the domain, and nothing else), how long it takes, and the confidence that you have the skills to do it. No tools installed yet, that starts in Part 3.
