+++
title = "The Tailscale Fallout from Removing My Domain from Microsoft 365"
date = 2026-12-21T14:00:00+04:00
draft = false

categories = \["posts"]
tags = \["tailscale", "microsoft-365", "entra-id", "identity", "sysadmin"]
keywords = \["tailscale access controls", "tailscale microsoft login", "remove custom domain microsoft 365", "tailscale ssh not working", "onmicrosoft.com"]

# Optional cover image (supported by your single.html)

cover = "cover.webp"

# coverCaption = ""

+++

If you sign in to Tailscale with a Microsoft account, and you've removed your custom domain from the tenant, go and check your Tailscale access controls. Mine still named my old email address, and it took me months to work out that was why nothing on my tailnet would connect (because I was physically away from my devices that I was unable to access).

## What I saw

I still use Azure (Entra ID) to sign in to Tailscale. When I \[moved off Microsoft 365]({{< ref "posts/00010-migrating-inbox-from-m365-to-proton/index.md" >}}) and removed my custom domain, that sign-in carried on working, so I thought no more about it. The login flow automatically started using my onmicrosoft.com domain and authentication worked fine. As far as Tailscale was concerned, the tenant ID and the user account were the same. 

The problem didn't show up straight away. At some point, and I don't know when, RustDesk stopped working. My guess is that it lines up with however long Tailscale lets a device go before it has to sign in again ([180 days by default](https://tailscale.com/docs/features/access-control/key-expiry)), but it is only a guess. Most likely it stopped working as soon as I removed the custom domain and I didn't try RustDesk out until I had left the country where my devices were.

I was away from home for a few months and couldn't work out why RustDesk was dead. When I came home in November it worked on my home Wi-Fi. As soon as I switched to mobile data and went back through Tailscale, it stopped again. I only had minutes to work out the issue, so it didn't get resolved. 

The confusing part was that Tailscale looked healthy. It was connected and authenticated. I could ping machines and see their status. Green lights everywhere.

## Finding it

This time when I got home, I sat down with my laptop and my main server and tried from every device I have. Direct connections on the home Wi-Fi were fine. Then I tried Tailscale SSH (which is incredibly useful, and everybody should use it) and found that it wasn't working either. Nothing could connect to that machine, and then I realised nothing could connect to ANY machine, on home WiFi or mobile data. This had to be a Tailscale service issue.

The [Tailscale SSH documentation](https://tailscale.com/docs/features/tailscale-ssh) says to check your access policies, so I did. They looked right. I'm the only user on my tailnet, and the policy lets me reach every user and device on it.

It was only when I opened the visual policy editor that I noticed the user it named: my old email address, on my own domain. When I clicked in to add a user, the one on offer was my onmicrosoft.com address. I selected that, saved the policy, and everything started working again instantly.

So the sign-in had followed me to the default Microsoft domain, and the access policy hadn't. It was still granting access to an address I no longer sign in with.

## Still stuck with Microsoft

Tailscale has no passwords of its own, so there has to be an identity provider behind it, and mine is still Microsoft.

I contacted Tailscale about changing it. They told me to set up a new tailnet, because changing an identity provider, a domain or a user account is something they only do for paid accounts.

That leaves a few options. I could set up my own OIDC for my personal domain, which Tailscale supports through its [custom OIDC setup](https://tailscale.com/docs/integrations/identity/custom-oidc). It's an interesting one, but it seems like overkill. I could go back to my original Gmail account, but that means a new tailnet unless I set up Google Workspace for my domain, and handing my domain to Google would defeat the purpose of leaving Microsoft, which was privacy.

A new tailnet means new IP addresses for every machine, and updating each of them in RustDesk. It would probably only take 30 minutes. I just can't be bothered!

So I'll stay on Azure for a while. If you're removing your domain from Microsoft, treat this as one last step: open the Tailscale access controls and check which email address your rules name.

