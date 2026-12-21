# Envoq

This repository holds the Envoq website: plain HTML and CSS pages in `public/`, published by Cloudflare. Started by [Envoq.com](https://envoq.com) on 2026-12-21.

## How it is published

Cloudflare is linked to this repository: it builds a preview of every pull request and posts the preview address on it. A change asked for in the website's room arrives here as a pull request with a preview. It goes live when someone presses Publish on the website's page in Envoq (or merges the pull request here on GitHub), or, if the site's owner chose so, by itself as soon as Cloudflare's preview build passes. A change that also edits how the site is published or protected (any file outside `public/` other than this `README.md`, or `public/_headers` or `public/_redirects`, or a `.gitattributes` or `.assetsignore` file in `public/`) waits for a person: the website's page in Envoq lists such changes with their files, and does not publish one until someone has looked at those files. Cloudflare's link publishes only what reaches the default branch. No keys are stored here.

Cloudflare must build a preview of every change. In Cloudflare, under the Worker's Settings, then Build: keep Enable Preview Builds ticked (under Branch control), and leave the build watch paths as Cloudflare sets them, every file included (`*`), nothing excluded. A change with no preview build cannot be published from the website's page, and never goes live by itself.

## How to change it

Ask for the change in the website's room: the agent there makes it on a branch and opens a pull request. You can also edit the files yourself and open a pull request. The website's page shows only the room's changes, so publish your own by merging it here on GitHub once its preview looks right.

## The rules

`AGENTS.md` holds the rules every change follows, by a person or an agent: static pages only, nothing loaded from other sites, the security rules in `public/_headers` kept strict, no keys or personal data in any file.
