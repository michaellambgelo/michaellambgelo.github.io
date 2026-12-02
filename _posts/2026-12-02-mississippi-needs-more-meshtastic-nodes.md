---
layout: post
title: "Mississippi Needs More Meshtastic Nodes"
subtitle: "I have one radio in Jackson and nobody in range. The gaps between our towns are the problem."
date: 2026-12-02
image: "/seo/2026-12-02-mississippi-needs-more-meshtastic-nodes.png"
category: community
tags:
- meshtastic
- lora
- mississippi
- homelab
---

## The ask

I want you to buy a small radio, change one setting on it, and leave it plugged in somewhere high. If you live anywhere in Mississippi, that one act helps connect the state.

The radio runs [Meshtastic](https://meshtastic.org), free software that turns a cheap LoRa board into a text messenger that needs no cell service, no internet, no subscription, and no license. Your phone talks to the radio over Bluetooth. The radio talks to other radios. Every radio that hears a message passes it along, so each new one extends how far everyone's messages reach.

That last part is why I am asking, and it is why I am asking the whole state and not only my neighbors. I live in Jackson. A second radio down the street from mine would mostly repeat what I already send. A radio in Vicksburg, Brookhaven, Hattiesburg, Meridian, Starkville, or on a hill between any two of them is what turns separate dots into a network. These radios are built for distance, and distance is what Mississippi has to cover.

## What I have heard so far

My node is a LILYGO T-Beam in my house. It has been listening since September 20, a little over ten weeks.

In that time the radio has heard other people exactly twice.

| When | What arrived | Signal | How it got here |
| --- | --- | --- | --- |
| October 8, 12:31 PM | A battery report from a node ending in `60b4` | -134 dBm | Directly |
| November 2, 7:59 PM | A battery report from a node ending in `91ee` | -141 dBm | Relayed by a third radio |

Those signal numbers are about as weak as LoRa can decode. Both packets were close to not arriving at all. But they did arrive, and they tell me three things.

- **There are at least three other radios out there.** The second packet had already used one of its hops when I got it, and the radio that repeated it was neither mine nor the sender's. So I heard two radios directly, and a third through one of them.
- **At least one of them stays on.** The `91ee` report gave its uptime as 74 days.
- **We are barely out of range of each other.** Two packets in ten weeks means the link works only when conditions are unusually good. One radio in the gap between us would likely make it work every day.

If you are the owner of `91ee` or `60b4`: hello. I am `2494`. I would love to know where you are.

## What the public map says

Meshtastic nodes can report themselves to the internet, and [meshmap.net](https://meshmap.net/#3771737236) plots the ones that do. Here it is, opened on my node. Zoom out and look for the next dot.

<iframe src="https://meshmap.net/#3771737236" title="Public Meshtastic node map, opened on node 2494 near Jackson, Mississippi" width="100%" height="480" loading="lazy" style="border: 0; border-radius: 12px;"></iframe>

As I write this the map lists 9,939 nodes worldwide. Mine is the only one within 200 km of Jackson. The next nearest is about 205 km away, in Louisiana, and the nearest ones inside Mississippi are in the northeast corner of the state, about 300 km from me. Everything in between is open.

The map only shows nodes whose owners connected them to the internet, so it undercounts. The two packets above prove that. Still, it is a fair picture of how thin the mesh is here compared with cities where you can see hundreds of dots. [Open the full map](https://meshmap.net/#3771737236) to compare.

## What sending a message looks like right now

This afternoon I sent a message on the public channel from my phone: "Test from 2494".

Here is what happened next. The radio transmitted the message, waited seven seconds, and heard nobody repeat it. It transmitted again, waited again, and transmitted a third time. Then it gave up and reported `MAX_RETRANSMIT`: sent as many times as allowed, no one answered.

```text
15:16:55  sent
15:17:02  sent   (retry)
15:17:09  sent   (retry)
15:17:16  gave up: MAX_RETRANSMIT
```

That is the whole problem in four lines. The radio works. The software works. There is nobody on the other end.

## What to buy

Any device on the [official supported hardware list](https://meshtastic.org/docs/hardware/devices/) will do. They cost tens of dollars, not hundreds. A few that people commonly start with:

- **Heltec LoRa 32 V3**: a bare board with a small screen. Cheap, and fine for a node that sits on a shelf.
- **RAK WisBlock**: sips power, which makes it the usual choice for solar and battery installs.
- **SenseCAP Card Tracker T1000-E**: a sealed card the size of a credit card. Nothing to assemble.
- **LILYGO T-Beam**: what I use. It has GPS and a holder for a rechargeable cell.

Buy the US version, which uses the 915 MHz band. Boards sold for Europe or Asia use different frequencies and cannot talk to ours.

## How to set it up

The official [getting started guide](https://meshtastic.org/docs/getting-started/) covers each device in detail. The short version is five steps.

1. **Attach the antenna before you power the board.** Transmitting without one can damage the radio.
2. **Install the firmware** with the [web flasher](https://flasher.meshtastic.org). It runs in Chrome or Edge over a USB cable. Some devices ship with it already installed.
3. **Install the Meshtastic app** on your iPhone or Android phone and pair with the radio over Bluetooth.
4. **Set the region to US.** The radio will not transmit until you do.
5. **Leave everything else alone.**

Step five matters most. Two radios can hear each other only if three settings match: the region, the modem preset, and the channel. The defaults are the "LongFast" preset and one public channel, and those are what my node and the two I heard are using. Change them and you are on your own private island.

## Where to put it

Two things matter: how high the radio is, and how far it is from the next one.

**Height.** LoRa is close to line-of-sight, so walls, trees, and hills all cost you range.

- A second-floor window is better than a desk.
- An attic is better than a window.
- A weatherproof box on a roof, a barn, or a mast is better than all of them.

**Distance.** A message can be repeated three times by default, so the mesh reaches furthest when radios are spread out and each one is just within range of the next. The most valuable spots are the ones in between: high ground along the highways that connect our towns, and places where no dot shows on the map yet. If you live out in the county, you may be more useful to the mesh than anyone in a city.

Then leave it powered. A node that is on all the time is worth far more than a better radio that lives in a drawer. A USB phone charger is enough.

## What about privacy

A few things are worth knowing before you turn one on.

- **The default channel is public.** Anyone with a Meshtastic radio in range can read what you send there. Treat it like a CB channel.
- **Direct messages are encrypted** end to end between the two radios.
- **You can make a private channel** with its own key and share it by QR code. Only people who scan it can read it.
- **You control your location.** You can turn position off, or share it at reduced precision so the map shows your neighborhood and not your house. Mine is set that way.

## Tell me when you are on the air

If you set one up, I want to hear about it.

- Join [my Discord server](https://discord.gg/5tYHVRresd) and say roughly where you are. A town or a county is plenty.
- The statewide [Mississippi Meshtastic Discord](https://discord.gg/xmsDfx5Jcr) is where people across the state coordinate.

I will post here again sometime in 2027 to give an update on any neighbors that pop up.
