---
# Copy this file to content/projects/<slug>.md — the file name becomes the URL:
#   content/projects/ad-intelligence.md  →  build.orifeinberg.com/projects/ad-intelligence/
# Put every image / PDF / HTML file for the project in public/projects/<slug>/
# and refer to them by name relative to that folder (e.g. frames/frame-01.jpg).
#
# Card fields (shown on the homepage):
title: Short project name
summary: One sentence — what it does, plus the "how is that possible?" hook.
tags: Tool one, Tool two, Tool three
date: 2026-01-31
# Optional:
heading: A longer page title shown above the hook (defaults to title)
stack: Full list for "Built with", if longer than the 3 tags
code: https://github.com/you/public-repo
stack_note: One short line under the stack, e.g. "Built end-to-end by directing Claude Code."
layout: grid
share_image: preview.jpg
draft: true
# date = the day it first goes live on the site. The homepage shows newest first,
# and catalog numbers (cat. 01, 02 …) follow the order shown on the homepage.
# Remove "draft: true" to publish.
# code: use "none" if there's no public repo.
# share_image: the picture shown when the page is shared (LinkedIn, Slack…). Defaults to the first payoff image.
# order: a number that pins the card on the homepage (1 = top); cards without one follow, newest first.
# layout: grid (contact sheet, default) or carousel (a swipeable row; best for decks and slides).
---

## Hook

One bold question that states the problem?

## Insight

The core idea in plain language: how you approached it and why. Two or three sentences.

## Visual payoff

One setup line that tells the reader what they're looking at.

![Caption under the image](your-image.jpg)

*Optional caption that sits directly under the image or grid.*

- [Open the full thing](full-output.html)
- [Download the PDF](output.pdf)

<!--
  One image (or .gif / .mp4) → shown big, full width.
  Two or more images (one per line, no blank lines between) → a contact-sheet grid
  with click-to-enlarge. Add "wide" after the file name to make one span two columns:
  ![End card](end-card.jpg "wide")
  A tile can also be a small HTML file (e.g. an end card): ![End card](end-card.html "wide").
  A "wide" tile placed last fills the rest of its row, so the grid never ends with a gap.
  Paragraphs above the images = setup line; paragraphs below = caption.
  The bullet links become buttons; the first one is the main button.
-->

## How it works

Optional one-line intro.

1. **Verb** what happens in this step.
2. **Verb** what happens next.
3. **Verb** and so on — 3 to 5 steps.

## What I learned

One paragraph on the non-obvious finding.
