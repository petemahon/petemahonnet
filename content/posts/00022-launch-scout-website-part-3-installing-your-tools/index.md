+++
title = "Launch your Scout Group website, Part 3: Installing your tools"
date = 2026-06-17T09:00:00+04:00
draft = true

categories = ["posts"]
tags = ["hugo", "scouts", "tutorial", "websites", "git", "github"]
keywords = ["install Hugo extended", "install Git", "create GitHub account", "Hugo Windows macOS Linux", "Scout website tools"]

# Optional cover image (supported by your single.html)
# cover = "cover.webp"
# coverCaption = "Three free tools, then you're ready to build"

# Set true to render a table of contents
toc = true

# Series metadata
series       = ["Launch a Scout Group website"]
series_order = 3
+++

This is the part where you install some software. It is also the part people dread most and need to least, because it is three downloads and a sign-up, all free, and then you never have to think about any of it again.

We're putting three things in place:

- **Hugo** builds your website from text files into finished web pages.
- **Git** keeps track of every change you make and is how your computer talks to GitHub.
- A **GitHub account** is the free home for your site's files, and (in Part 6) the thing that puts it online for nothing.

Pick the section for your computer (Windows, macOS, or Linux), follow it, and skip the other two. Set aside about forty minutes the first time.

> **A note on commands.** From here on you'll meet the **terminal** (also called a command line, Command Prompt, or PowerShell on Windows, Terminal on macOS and Linux). It's a window where you type instructions instead of clicking. Open it, type or paste the command exactly as shown, and press Enter. 

## What you'll need for this part

- A computer running Windows, macOS, or Linux.
- Permission to install software on it (your own laptop is ideal; a locked-down work machine may not let you).
- An email address for the GitHub account, ideally a **shared Group email**, not a personal one. However, you can always add more people to the GitHub account as fellow owners at a later stage.
- About forty minutes.

## Step 1: Install Hugo (the extended version)

One thing matters here above all else: you need **Hugo extended**, not plain Hugo. The Scout theme needs the extended version (it handles styling and images that plain Hugo can't), and it needs version **0.156 or newer**. Installing the wrong one is the single most common stumble, so we'll check for it at the end.

### Windows

The simplest route is **winget**, the installer built into modern Windows. Open **PowerShell** (press Start, type "PowerShell", open it) and run:

```powershell
winget install Hugo.Hugo.Extended
```

If you don't have winget, install [Scoop](https://scoop.sh) or [Chocolatey](https://chocolatey.org) and use `scoop install hugo-extended` or `choco install hugo-extended`.

### macOS

The simplest route is [Homebrew](https://brew.sh). If you don't have it, the Homebrew site gives you a one-line install. Then, in **Terminal**:

```sh
brew install hugo
```

Homebrew's `hugo` is the extended version, so you're covered.

### Linux

Distribution packages (the `apt`/`dnf` version) are often too old, so the reliable route is the official binary. Either use snap:

```sh
sudo snap install hugo
```

or download the **extended** build for your machine from the [Hugo releases page](https://github.com/gohugoio/hugo/releases) (look for a file named like `hugo_extended_0.1xx_linux-amd64.deb` or `.tar.gz`) and install that. Avoid `sudo apt install hugo` unless you've checked the version it gives you is 0.156 or newer and says "extended".

### Check it worked

In your terminal (on windows you can use Command Prompt or Powershell), run:

```sh
hugo version
```

You're looking for two things in the output: a version number of **0.156 or higher**, and the word **`extended`**. Something like:

```
hugo v0.161.1+extended linux/amd64 ...
```

> **Warning.** If you don't see `extended`, stop and reinstall using the steps above. A plain (non-extended) Hugo will appear to work and then fail confusingly when you build the site. The word `extended` is the thing to confirm.

## Step 2: Install Git

**Git** is the tool that records the history of your files and syncs them to GitHub (the host). You'll barely interact with it directly, but it needs to be there.

### Windows

```powershell
winget install Git.Git
```

Or download the installer from [git-scm.com](https://git-scm.com/download/win) and accept the default options.

### macOS

Git often comes with Apple's developer tools. Run this and follow the prompt if it offers to install:

```sh
xcode-select --install
```

Or, if you have Homebrew: `brew install git`.

### Linux

Use your package manager:

```sh
sudo apt install git      # Debian, Ubuntu, Mint
sudo dnf install git      # Fedora
```

### Check it worked, and introduce yourself

Confirm Git is there:

```sh
git --version
```

Any reasonably recent version is fine. Then tell Git who you are (this just labels the changes you make; it isn't a login):

```sh
git config --global user.name "1st Anytown Scouts"
git config --global user.email "web@1stanytown.org.uk"
```

Use the **Group's** name and a shared Group email here, for the same continuity reason as everywhere else: the site's history shouldn't be stamped with one volunteer's personal details.

## Step 3: Create a free GitHub account

**GitHub** is a website that stores Git repositories (collections of project files) online. It's free for what we're doing, and in Part 6 it will also host your live site at no cost.

1. Go to [github.com](https://github.com) and sign up.
2. **Use the shared Group email**, not a personal one. This account belongs to the Group, not to you.
3. Pick a sensible username. It becomes part of your free web address later (a username of `1st-anytown` gives you `1st-anytown.github.io`), so choose something that reads as your Group.
4. Choose the **Free** plan. You will not need a paid one.
5. When prompted, **turn on two-factor authentication** (a code from your phone in addition to the password). GitHub will walk you through it. Save the recovery codes it gives you.

> **Tip: this is the Group's account, not yours.** Create it with the shared Group email, store the password and the 2FA recovery codes in the Group's password manager or handover file, and the account survives any volunteer moving on. Bringing other volunteers in to help is Part 8, and it's much easier when the account was the Group's from day one rather than tied to a person. 

> **A small decision.** For a single maintainer, one shared account is fine. If you already know several volunteers will edit the site, GitHub also offers free **Organisations** (a shared space with named members). You can start with a plain account now and revisit this in Part 8; nothing here locks you out of that.

**Note**: If you are an existing GitHub user, invite your user to the repository with full access if you prefer to edit under your own identity.

## Step 4: One quick check that everything's ready

Run these two commands and compare against what you should see:

```sh
hugo version
git --version
```

| Command | What good looks like |
| --- | --- |
| `hugo version` | A version **0.156+** with the word **`extended`** in it |
| `git --version` | Any version number (for example `git version 2.43.0`) |
| GitHub | You can log in at github.com with the Group's email, 2FA on |

If all three are happy, you have everything you need for the rest of the series.

> **One more thing: a text editor.** In the next part you'll edit a few plain text files. You can use any editor, even Notepad or TextEdit, but a free, friendly option is [Visual Studio Code](https://code.visualstudio.com). It isn't required, but it is a great option.

---

That's the entire toolbox: Hugo extended, Git, and a Group GitHub account, all free, all installed once. Part 4 is where it gets satisfying: we create the site, add the Scout theme, and end with something you can actually look at.

> **By the end of this part you'll have:** Hugo extended (0.156 or newer) and Git installed and version-checked, your Git identity set to the Group's details, and a free GitHub account in the Group's name with two-factor authentication on and its recovery codes stored safely.
