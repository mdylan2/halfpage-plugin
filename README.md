# HalfPage for Claude

HalfPage puts an agent in the loop of microscopy image analysis. This plugin
connects Claude to your HalfPage account: Claude segments, colocalizes and
processes your images on HalfPage's managed GPUs, applies your lab's saved
templates, and gets per-cell measurements back as data to work with. It can also
train a model on outlines you corrected and share results as a view-only link.

It reads TIFF and OME-TIFF, Zeiss CZI, Leica LIF, Nikon ND2, PNG and JPEG files up
to 4 GB, with multiple channels, z-stacks and time series.

## Install

In Claude Code:

```
/plugin marketplace add mdylan2/halfpage-plugin
/plugin install halfpage@halfpage
```

In the Claude app, you can also add HalfPage from the connectors directory instead.

## What it contains

- **HalfPage connector** (`.mcp.json`): the hosted MCP server at
  `https://api.halfpagetechnologies.com/backend/mcp`. You sign in to HalfPage in
  your browser and approve the connection. Claude then acts as you, with your
  lab's permissions, and nothing else.
- **halfpage skill** (`skills/halfpage/SKILL.md`): how to segment, poll and export
  well, plus the scientific checks to make before trusting counts.

## What it can do in your HalfPage account

- See your lab's images, models, templates, results and share links.
- Upload images, if your app can send files. They use your plan's storage.
- Run analyses. Segmenting a channel again replaces the outlines the model drew, and keeps the ones you drew or fixed. Processing makes new images, and deletes the originals only if you choose to replace them. The first analysis of each image counts toward your monthly limit.
- Train a new model on outlines you've fixed. If you train on one image, that channel is segmented again the same way.
- Export measurements. Each export is added to the image's history.
- Share an image with a view-only link. Anyone with the link can see the image and its latest results without signing in.
- Turn off a share link. It stops working right away.

It only sees what your lab can see. The tools tell the AI app to check with you before it
runs an analysis or trains a model, and to share or turn off a link only when you ask.
It can't make payments, send messages or change who is in your lab.

## What it sends where

The plugin runs no local code. Claude sends tool calls (image ids, model ids,
channel numbers, settings) to the HalfPage API above. Images you upload go to
HalfPage's storage. HalfPage does not read your conversations. See the
[Privacy Policy](https://halfpagetechnologies.com/privacy) and
[Terms](https://halfpagetechnologies.com/terms).

## Requirements

A HalfPage account (free to start at https://halfpagetechnologies.com).
Usage counts against your HalfPage plan, the same as the app.

## Support

support@halfpagetechnologies.com · [Docs](https://docs.halfpagetechnologies.com/connect-ai-apps)
