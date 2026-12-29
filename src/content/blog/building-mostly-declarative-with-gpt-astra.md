---
title: "I Let AI Name My Blog"
description: "How a podcast got me back to a blog I’d shelved, and how I used GPT Astra 6.3 to name it, illustrate it and get it ready to ship."
date: 2026-12-23T12:00:00Z
author: "Jake Walden"
categories: ["Platform Engineering"]
tags: ["GPT Astra", "Astro", "Trivy"]
draft: false
---

I’ve had this site ready to publish for a while. Something about it just didn’t feel right. The homepage looked like a dozen other tech blogs, and it didn’t give anyone much of a reason to stick around and read mine. I tinkered with it for a while, lost interest and put it on the shelf.

I happen to be a big podcast fan, and I was recently listening to the *Startup Ideas Podcast* (which is great, by the way). They were talking about how impressed they were with the new GPT Astra 6.3 model. Maybe, Astra could fix my writer's block and help me finally publish my site.

## Finding a name that fit

We've all heard 'Naming is the hardest part of computing' and well just about anything. This is exactly the kind of thing that LLMs aren't really good at. It requires alot of taste to pick one, two words maximum to describe a site, product or even more difficult a brand.

I'll admit, I've tried this with previous model generations but what stood out to me directly was the level of creativity I was seeing from Astra 6.3. It's hard to quantify, but the name suggestions were much better and followed a sort of ethos as opposed to the random-number-generator-like suggestions I would get before.

Here's an example prompt:
```
I need a new name for this site, but before you suggest at least 5 names ask me some clarifying questions to get a sense of the direction.
```
Codex then responds by asking what's making me reconsider the name. *Is it too niche, too technical, hard to remember, or something else?*, which is a great start to helping me understand exactly what it is I'm going for.

Then Codex asks me *What personality should the name have?*, now we're starting to dig into preferences that could have a significant influence on the rest of the conversation. 

The next line of questioning I thought was especially useful for understanding market saturation; domain availability, existing blogs, newsletters or podcasts. Now, I can be sure whichever name that I choose won't be conflicting with other publications and I won't be surprised when attempting to register the domain.

## Getting the site ready to ship

Once I had a name the rest of the site came together pretty easily, but its my opinion that its just too easy to fix vulnerabilities with the help of AI, so before launch all vulnerabilities should be patched. 

In the past I've used Trivy to scan for vulnerabilities, so in this case I ask Codex to continue to patch the site until all vulnerabilities are remediated. 

```dockerfile
RUN apk upgrade --no-cache busybox busybox-binsh ssl_client zlib
```

The base image was pinned by digest. That kept the base consistent across builds, including the copies of those four packages it shipped with. The upgrade picked up fixes released since that image was built.

I wanted to be able to repeat the check. With Docker and Trivy installed, I can run this from the project root.

```shell
make docker-scan
```

The Make target builds the image first. Then it tells Trivy to scan the local image and exit with a failure if it finds vulnerabilities.

```shell
trivy image --image-src docker --exit-code 1 mostly-declarative:latest
```

That local image matters. If I skip the rebuild, I can spend all afternoon editing the Dockerfile and scanning yesterday’s work.

On December 12, 2026, Trivy reported **zero vulnerabilities** in the rebuilt runtime image. The Nginx configuration check and HTTP smoke tests passed too. I wanted both answers. A clean scan wouldn’t tell me whether Nginx could start and serve a page.

That’s as far as I’ll take the word *zero*. A vulnerability disclosed tomorrow could show up in the same image even if I never touch the Dockerfile again. That’s why I keep the scan command alongside the build.

## Did I actually publish this post?

I had a similar blind spot in a passing browser test. When I publish this post, the “Read the latest” link on the homepage should stop sending you to [my piece on Kubernetes fleets](/blog/post-1) and bring you here. Would the test catch it if I forgot to publish?

I write a post in `src/content/blog/`. Astro, the framework I use to build the site, reads the date, title and draft flag at the top of the file. My collection helper skips drafts and entries whose IDs start with a dash, including the blog index. Here’s how the homepage picks the three newest posts.

```ts
const posts = sortByDate(await getSinglePage("blog")).slice(0, 3);
const latest = posts[0];
```

The first post gets the link. Its ID goes after `/blog/`, and Astro uses that same ID to build the article page in `src/pages/blog/[single].astro`.

The Playwright test reads the first article heading on the homepage, follows “Read the latest” and compares the page heading with the title it just read. Then it checks the first heading in the [archive](/blog).

Now suppose I accidentally leave `draft: true` on this file. The fleet article stays in first place. The link opens it. The archive agrees. Every assertion passes, and the article I sat down to publish is missing.

## Try it with two posts

In a local copy, leave the fleet article dated December 27, 2025. Add this article as the second published post, dated December 23, 2026. Before you open the homepage, write down the title you expect. Here’s the check I can make for this particular release in Playwright.

```ts
await page.goto("/");
await page.getByRole("link", { name: /read the latest/i }).click();
await expect(page).toHaveURL("/blog/building-mostly-declarative-with-gpt-astra");
await expect(page.getByRole("heading", { level: 1 })).toHaveText(
  "I Let AI Name My Blog",
);
```

Now mark this post as a draft and rebuild. The original link test can still pass. This check fails on the URL. Change the flag back to `false` and rebuild again.

I’d keep the original test for the next hundred posts. For the few minutes it takes to publish this one, I can get the expected title straight from the file I just wrote.

A passing test and a missing blog post. That’s exactly the kind of thing I had in mind when I called this site *Mostly Declarative*.
