+++
title = "Launch your Scout Group website, Part 7: Connecting your domain"
date = 2026-06-21T09:00:00+04:00
draft = true

categories = ["posts"]
tags = ["hugo", "scouts", "tutorial", "websites", "dns", "domains"]
keywords = ["GitHub Pages custom domain", "point domain at GitHub Pages", "DNS A record CNAME", "HTTPS GitHub Pages", "DNS propagation"]

# Optional cover image (supported by your single.html)
# cover = "cover.webp"
# coverCaption = "Putting your own name on the door"

# Set true to render a table of contents
toc = true

# Series metadata
series       = ["Launch a Scout Group website"]
series_order = 7
+++

You have two things now: a live site at `yourusername.github.io` (Part 6) and a domain name of your own (Part 2). This part marries them, so your site answers to `1stanytown.org.uk` instead of the GitHub address. It's two small jobs (tell GitHub your domain, tell your domain to point at GitHub), then a bit of patience while the internet catches up.

If your Group already had a domain pointing at an old site, this is also where you move it across. Nothing here is irreversible.

## What you'll need for this part

- Your domain from Part 2, and the login for wherever you manage its DNS (your registrar, or Cloudflare, or whoever).
- Your live GitHub Pages site from Part 6.
- About half an hour of work, then up to a day of waiting (usually much less).

## A 60-second refresher on DNS

In Part 2 we met DNS as the internet's phonebook: it turns a name people type (`1stanytown.org.uk`) into the address of the computer that serves the site. You control that phonebook entry through **DNS records**. The two you need here:

- An **A record** points a domain straight at a numeric address (an IP address). You use these for your "apex" domain, the bare `1stanytown.org.uk` with nothing in front.
- A **CNAME record** points one name at another name. You use this for `www.1stanytown.org.uk`, pointing it at your GitHub address.

Changes to these don't take effect instantly; they spread across the internet over time, which is called **propagation**. More on that at the end.

## Step 1: Tell GitHub your domain

1. On GitHub, open your repository, go to **Settings**, then **Pages**.
2. In the **Custom domain** field, type your domain (for example `1stanytown.org.uk`) and click **Save**.

GitHub adds a small `CNAME` file to your repository recording the domain. That's expected.

## Step 2: Point your domain at GitHub

Now go to wherever you manage your domain's DNS (your registrar's control panel, or Cloudflare if that's where your domain lives). You're adding two sets of records.

**For the apex domain** (`1stanytown.org.uk`), add four **A records**, all with the same name (often shown as `@` or blank, meaning the bare domain), pointing at GitHub's addresses:

```text
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

If your DNS provider offers IPv6, you can also add these as **AAAA records**:

```text
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

**For `www`**, add one **CNAME record** with the name `www`, pointing at your GitHub address (note the trailing dot is sometimes required):

```text
www   CNAME   yourusername.github.io
```

That gives visitors both `1stanytown.org.uk` and `www.1stanytown.org.uk`, and GitHub redirects one to the other automatically.

> **These addresses are GitHub's, and could change.** The four A-record addresses above are current at the time of writing, but GitHub is the source of truth. Before you rely on them, glance at GitHub's own guide, "Managing a custom domain for your GitHub Pages site", and use the addresses it lists.

> **Warning for Cloudflare users.** If your domain's DNS is on Cloudflare, set these records to **DNS only** (the grey cloud, not the orange one) at least until HTTPS is working. Cloudflare's proxy sitting in front of GitHub can stop GitHub issuing the security certificate, and the grey-cloud setting avoids that whole class of confusing failure.

## Step 3: Turn on HTTPS

**HTTPS** is the padlock in the browser bar: it encrypts the connection so nobody can snoop on or tamper with your pages in transit. GitHub provides it free, automatically, but it needs your DNS to be working first.

Once the records above have taken effect, GitHub issues a security certificate for your domain on its own. Then go back to **Settings**, **Pages**, and tick **Enforce HTTPS** so every visitor gets the secure version. That tickbox can take up to 24 hours to become available after you set the domain; if it's greyed out, it isn't broken, it's waiting.

## Step 4: Update your site's address

Open your `hugo.toml` and set `baseURL` to your real domain, so everything the site generates uses it:

```toml
baseURL = "https://1stanytown.org.uk/"
```

Then commit and push the change, exactly as in Part 6:

```sh
git add -A
git commit -m "Set custom domain"
git push
```

The deploy workflow runs, and a minute or two later the live site is using your domain.

## Step 5: Wait, and check

DNS changes can take up to 24 hours to spread fully, though in practice it's often minutes to an hour or two. During that window the site may load for you but not for someone else, or load on `www` but not the bare domain. That's normal; it's the change rippling out, not a fault.

To check progress, just visit your domain in a browser. If you want more detail, a free "DNS checker" website will show you whether your records have reached servers around the world yet. Resist the urge to keep changing things while you wait; give it a few hours before assuming something's wrong.

> **Optional but sensible: verify your domain with GitHub.** GitHub lets you "verify" that a domain is really yours by adding one `TXT` record it gives you. This prevents anyone else's GitHub account from ever claiming your domain. It's a five-minute job in your GitHub account settings, and worth doing for a Group's long-lived domain.

---

That's the whole connection made. Your Scout Group website now lives at your own address, secured with HTTPS, rebuilding itself whenever you change it, all for the price of the domain alone.

The site is built. What's left is the thing that makes it last: getting other volunteers helping with it, which is Part 8.

> **By the end of this part you'll have:** your custom domain registered with GitHub, the right A and CNAME records pointing it at your site, HTTPS enforced so visitors get the padlock, your `baseURL` updated, and an understanding of why a change can take a little while to appear everywhere. Your Group's website is now live on its own name.
