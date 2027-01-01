# Local tado Auto-Assist Replacement & HomeKit Watchdog Pack

[![Watch the 94-second demo](https://img.youtube.com/vi/gr-9l2dUP_w/maxresdefault.jpg)](https://youtu.be/gr-9l2dUP_w)

By jamieanderson.eth ([@CryptnologyDev](https://x.com/CryptnologyDev))

Read the [launch announcement on X](https://x.com/CryptnologyDev/status/2138954318136959462).

A paid Home Assistant pack for tado V3/V3+ heating. This repository is a product overview only: it does not contain the Blueprints or setup guide.

**[Buy the full pack on Gumroad — £12 launch price (£15 standard), one-off purchase](https://jamieandersoneth.gumroad.com/l/hxaivb)**

## The problem

Cancelling tado Auto-Assist removes automatic open-window detection and Care & Protect alerts, and limits tado's cloud API to 100 requests a day. Separately, the tado Internet Bridge's local HomeKit feed can freeze silently, or a single radiator valve can stop updating. A HomeKit reload or Home Assistant restart can refresh `last_updated` while returning the same stale temperature, so checking that timestamp can miss the problem.

## Features

- **Open-window detection:** Detects a possible open window from a falling room temperature using a Derivative helper. No window contact sensors are required.
- **Care & Protect alerts:** Alerts for a room not reaching its target, offline devices and low batteries.
- **HomeKit bridge watchdog:** Tracks actual changes in temperature rather than relying on `last_updated`. If two or more rooms are suspect and the problem remains after a five-minute confirmation, it can power-cycle a smart plug dedicated to the bridge. Without a plug, an optional HomeKit reload is available. Automatic fixes are limited to once every two hours by default.
- **Single stuck-valve detector:** Distinguishes one stuck valve from a wider bridge freeze and alerts you which room needs attention.
- **Scheduled cloud refresh:** An optional fifth Blueprint refreshes the free tado cloud integration on a schedule.
- **Companion tracker and setup guide:** The tracker is needed by the bridge watchdog and stuck-valve detector. The guide is provided in Markdown and PDF.

Open-window heating actions and automatic bridge power-cycling are not enabled by default. If you enable power-cycling, use a plug connected only to the bridge.

## Local-only mode

The four main Blueprints can run using only local HomeKit data. Stale or unavailable cloud readings are ignored. Local-only detection is less precise, and tado's own battery status requires the tado cloud. The pack cannot guarantee control during an internet outage: this depends on your Home Assistant, bridge and home network, so test your own setup before relying on it.

## Staying within 100 cloud requests a day

Without Auto-Assist, tado's free cloud integration allows 100 requests a day. Turn off automatic polling and refresh on a schedule. The default is once a day at 08:45.

In one home with nine zones, each refresh used about 25 requests. One daily refresh, plus one Home Assistant restart (about 19) and one cloud fallback write (about 26), is an estimated 70 requests. Smaller homes can refresh more often after measuring their own usage. With daily refreshes, cloud comparisons and tado battery warnings can be up to a day behind.

Before reducing polling, move cloud-based boost and boiler commands to local HomeKit control. Switch automations that need frequent cloud-only data, such as tado cloud humidity, to local or dedicated sensors.

## Requirements

- Home Assistant 2024.10.0 or newer. Tested on 2026.12.4.
- tado V3/V3+ paired locally through the HomeKit Device integration. Older bridges with serial numbers starting with GW may not support HomeKit. The pack is not designed for tado X.
- Optional: the free tado cloud integration with automatic polling disabled.
- Optional: a smart plug dedicated to the bridge, preferably with local control.

## Screenshots

![Open-window detection setup](https://files.catbox.moe/ip2opg.png)

![The five Blueprints](https://files.catbox.moe/hojhtc.png)

![Cloud refresh settings in local-only mode](https://files.catbox.moe/fmbkrc.png)

![Example open-window notification](https://files.catbox.moe/wzk9cs.png)

## Limitations

The pack aims to keep a similar heating routine, but it does not copy tado's behaviour exactly and some thresholds may need tuning. It does not include heating schedules, presence-based heating or boiler-demand logic. Set it up and test it before cancelling Auto-Assist.

**[Get the pack on Gumroad](https://jamieandersoneth.gumroad.com/l/hxaivb)**

See the [changelog](CHANGELOG.md) for release notes.

---

This is an independent project, not affiliated with tado or Home Assistant. The pack's Blueprints, companion tracker and setup guide are available only through purchase. Nothing in this repository grants a licence to those files. All rights reserved except for rights granted to buyers under the purchase terms.
