---
title: My Stream Deck+ Stopped Living on My Desk
date: '2026-12-13'
excerpt: >-
  I built four open-source tools around Elgato's Stream Deck+: a panel for the
  coding agents I run all day, one for my 3D printers, a small bus so they can
  tell each other what needs me, and a Mac app that brings the whole deck along
  when I leave the desk.
tags:
  - Stream Deck
  - macOS
  - Open Source
  - AI
  - Claude
bsky:
  uri: 'at://did:plc:e5jrggjpsfusibn5ejp6ajte/app.bsky.feed.post/3n4l5pyrhca2e'
  author: alexmcpt.bsky.social
---

It started with the agents.

Most days I have several coding agents running side by side in [Rex](https://www.superlogical.com/rex), each in its own pane, each on its own task. The work isn't the problem. The problem is noticing when one of them is done, stuck, or asking me something, while I'm deep in another.

And it only gets worse. Agents get faster and more capable every day, so the bottleneck is more and more the human, maybe only behind the hardware. Anything I can find that takes me out of the way is a plus.

I had a Stream Deck+ on the desk doing very little. Eight keys, four dials and a touch strip: that's a status board waiting to happen.

---

## Rex Deck: the agents on eight keys

[Rex Deck](https://github.com/AlexMC/rex-deck) pins Rex panes to keys. Each key shows what its agent is doing, the Inbox key collects the ones that need me, and pressing it takes me straight to the next one. The dials page through the panes and preview the ones I focused recently, and an Actions key sends the prompts I type over and over.

It started as a port of herdr-streamdeck, a plugin for the Herdr terminal by Jonathan Liebig, and kept its layout, keys and dials, drawn in an 8-bit arcade style because a status board should be fun to look at.

![Rex Deck on a Stream Deck+](https://alexmc.github.io/stream-deck/images/rex-deck-home-1600.webp)

---

## Print Deck: the printers, without the app

Then I wanted the same thing for my two Bambu Lab printers. [Print Deck](https://github.com/AlexMC/print-deck) shows both at a glance: progress, the plate being printed, the AMS spools, temperatures with their recent history, and alerts when a print finishes, fails or needs me. Pause, stop, the light and the speed are a key or a dial away.

It talks to the printers on the local network only. No Bambu account, no cloud, no telemetry.

---

## deck-attention: plugins that talk to each other

With two panels, a new problem showed up. When I'm looking at the printers, I can't see that an agent is waiting, and the other way around. Stream Deck has no way for plugins to talk to each other: a plugin draws only on its own keys and switches only to its own profiles.

So I wrote [deck-attention](https://github.com/AlexMC/deck-attention), a tiny local bus. Anything on the Mac writes a small JSON file to a shared folder saying "this needs you". Every participating plugin shows everyone's items, and pressing one asks its owner, through a Stream Deck deep link, to switch to its profile and show it. It's a [short spec](https://github.com/AlexMC/deck-attention/blob/main/SPEC.md) and a [library on npm](https://www.npmjs.com/package/deck-attention) with no dependencies, and any program can use the folder without the library.

---

## Pocket Deck: the deck comes along

Then I picked up the laptop and went to the sofa, and the whole thing stayed on the desk.

[Pocket Deck](https://github.com/AlexMC/pocket-deck) is the answer to that: the Stream Deck+ in a floating Mac window. It shows my real profiles from the Stream Deck app, with their pages, icons and titles, and runs their plugins, my own ones and others like Spotify or Clocks. It floats above every app without taking focus, and shrinks down to a single key when I only care about the Inbox.

On other Macs it shows the same panel over [Tailscale](https://tailscale.com), while the plugins keep running on the Mac with the deck. When the deck is plugged in, the panel rests, so nothing runs twice.

![Pocket Deck's floating panel](https://alexmc.github.io/stream-deck/images/pocket-deck-panel-1112.webp)

---

## How it was built

Honestly, 99.9% of this was written by Claude Opus 5.5, running in OMP. The value I brought was knowing what to ask for.

The clearest example is the bus: a shared protocol through which the plugins could talk to each other wasn't evident to Opus. Once I asked for it, Opus built it.

A few things I learned on the way:

- **The Stream Deck SDK is just Node and WebSockets.** That's what made Pocket Deck possible: it plays the part of the Stream Deck app, so unmodified plugins run in it.
- **Shipping is its own project.** Signing and notarizing a Mac app, packaging plugins for Elgato's Marketplace, and writing a site took about as long as some of the features.

---

## Try them

All four are open source under the MIT license, and there's [one page about all of them](https://alexmc.github.io/stream-deck/):

- **Pocket Deck:** a [signed and notarized download](https://github.com/AlexMC/pocket-deck/releases/latest) for macOS 14 or later.
- **Rex Deck** and **Print Deck:** download the plugin from their GitHub releases and open it in the Stream Deck app.
- **deck-attention:** `npm install deck-attention`.

If you build Stream Deck plugins, I'd love for yours to join the bus.

Everything is on GitHub. A star would be super nice, but a pull request with improvements would just make my day.
