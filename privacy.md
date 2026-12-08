---
title: Privacy Policy — Warframe Prime Rates
permalink: /privacy/
---

# Privacy Policy

**Warframe Prime Rates** · by Gabriel Jovellar

**Effective:** December 8, 2026

## The short version

Warframe Prime Rates has no servers and no accounts of its own. We do not
receive, see or store your data. Everything the app keeps stays on your
computer.

The app does talk to other services on your behalf — warframe.market,
Digital Extremes and a few public reference sources — and it is distributed by
Overwolf, which serves the ads in the app. Those services handle data under
their own policies, described below.

We do not sell data, we do not run analytics of our own, and we do not track
you.

## What the app keeps on your computer

All of this lives in the app's folder on your PC. None of it is sent to us.

- **Market data** — price history and live orders for tradeable items.
- **Your inventory** — read from Warframe through Overwolf's game events
  service, so the app can price what you own.
- **Your trade history** — read from Warframe's own log file (`EE.log`). This
  includes the **in-game names of players you traded with**, the items and the
  platinum involved, because that is what the game records.
- **Game data** — recipes, item details, drop tables and Builds data, as
  Digital Extremes publishes them.
- **Your warframe.market listings, saved builds, plans and settings**
  (such as theme and zoom), and which version of these terms you accepted and
  when.
- **Cached artwork** for items and mastery ranks, downloaded from Digital
  Extremes and the Warframe wiki.
- **Which versions of the game data it last downloaded**, so it can tell when
  something new is out.
- **Window size and position.**
- **A support log**, capped at 1 MB, recording technical events such as the app
  starting or a connection failing. It does not contain your inventory or
  anyone's chat messages.

### Your warframe.market sign-in

If you sign in to warframe.market, your email and password are sent **directly
to warframe.market over an encrypted connection**. The app does not store your
password, and it never reaches us.

warframe.market returns a session token, which the app saves in a file that
only your Windows account can read, so you stay signed in. Signing out deletes
it.

If a sign-in fails, the app may save a short diagnostic file containing the
error codes and the first part of warframe.market's response. It never contains
your password or your token.

### Warframe's log and chat

The app reads Warframe's log file on your computer to detect trades and
incoming whispers. When whisper alerts are on, chat lines are checked to decide
whether to show you a notification and are then discarded — **they are not
saved**.

### The Void Fissure reward screen

To know when that screen opens, the app follows the lines Warframe writes to
Windows' debug output as the game writes them - the same text as its log file,
and read the same way: nothing is kept but the moment the screen opens and
closes.

When Warframe's reward screen opens after a Void Fissure mission, the app takes
**one picture of the game screen** and reads the reward names from it **on your
computer**, using the text recognition built into Windows, so it can show what
each reward is worth. The picture is deleted as soon as it has been read. It is
**not kept and not sent anywhere**. Like any picture of that screen, it can show
other players' names, which are not read or recorded.

You can turn this off under **Settings → Relic reward values**. While it is off,
no picture is taken.

### Rivens

While Warframe's riven cycling screen is open, the app takes **a picture of the
game screen about every second and a half** and reads the riven's stats from it
**on your computer**, using the same Windows text recognition, so it can show
how well each stat rolled. Each picture is deleted as soon as it has been read.
Pictures are **not kept and not sent anywhere**, and they stop when the riven
card leaves the screen. You can turn this off under **Settings → Riven grades
while cycling**. While it is off, no picture is taken.

A picture you drop or paste into the Rivens tab is read the same way and is
not kept either.

The app also keeps the rivens listed in your inventory - each one's weapon and
stats - on your computer, to grade them in the Rivens tab. When you ask what
similar rivens sell for, the app asks warframe.market for that weapon's riven
listings. That request names the weapon and nothing about you or your riven.

### Whether Warframe is running

To tell whether your inventory is current, the app checks whether Warframe is
running and when it was started. Nothing about this is recorded.

### Discord status

If the Discord app is running on your computer, Warframe Prime Rates tells it
what to show on your Discord profile: "Playing Warframe Prime Rates", which tab
of the app is open (for example "Grading rivens"), and how long the app has
been open. It is sent only while the app's window is on screen or Warframe is
running.

This goes to the Discord app on your own computer, which shows it to people
who can see your Discord activity. It never includes your in-game name, your
platinum, your items or anything else from your account. Turn it off under
Settings → Discord status, or hide your activity in Discord's own settings.

### KIM

The KIM tab's conversation data ships inside the app. Using it contacts no
service, and nothing you choose in it is sent anywhere.

### Imported history

Some trade history may have been added from an export file produced by another
tool. The app no longer imports these. Any such trades already in your history
were read from your computer, and they stay there.

## Services the app contacts

| Service | Why | What they receive |
|---|---|---|
| **warframe.market** | Prices, orders, item pictures, your profile and messages, your online status, and sign-in | Your requests, and — when you are signed in — your account token. Listings and order changes you make are sent under your account. |
| **Digital Extremes** (`warframe.com` servers, and the download host its drop tables page points to) | Public game data, drop tables, the in-game world state, item artwork | Standard web request details such as your IP address |
| **Warframe wiki** and **GitHub** (community data) | Public reference data for builds, mastery rank artwork and the platinum symbol | Standard web request details |
| **Discord** (the Discord app on your computer, if it is running and the setting is on) | Your Discord status | "Playing Warframe Prime Rates", the name of the tab you have open, and when the app was opened |
| **Overwolf** | Distributes the app, provides game events, serves ads | See below |

Requests to warframe.market identify the app by name and version, as
warframe.market's rules require.

Links you choose to open, such as an item's page on the Warframe wiki or on
warframe.market, open in your web browser under that site's own policy.

Each of these services processes data under its own privacy policy, not this
one.

### Checking for updates

Once the app has data, it checks about once an hour whether warframe.market's
item list, Digital Extremes' game data or Digital Extremes' drop tables have
changed. Each check asks only for a version number and sends nothing about you
beyond standard web request details. If something has changed, the app
downloads it when automatic updates are on, and otherwise tells you an update
is available.

## Overwolf and advertising

Warframe Prime Rates uses services provided by Overwolf Ltd. (“Overwolf”). Any information Overwolf processes in connection with those services is governed by [Overwolf’s privacy policy](https://legal.overwolf.com/docs/overwolf/website/privacy-policy/).

Warframe Prime Rates is distributed through **Overwolf**, and the ads in the
app are served by Overwolf's advertising platform. Overwolf and its advertising
partners may collect information such as device identifiers, usage data and
how you interact with ads, under **Overwolf's privacy policy**
([legal.overwolf.com](https://legal.overwolf.com/docs/overwolf/website/privacy-policy/)).

Where the law requires it, the app asks for your consent before any ad is
shown. You can review or change your choice at any time in the app under
**Settings → Ad privacy → Manage**.

## Your choices

- **Sign out** of warframe.market in the app to delete your session token.
- **Change ad consent** under Settings → Ad privacy → Manage.
- **Turn off reward screen reading** under Settings → Relic reward values.
- **Turn off riven screen reading** under Settings → Riven grades while cycling.
- **Turn off your Discord status** under Settings → Discord status.
- **Delete your data** by removing the app's folder:
  `%APPDATA%\Warframe Prime Rates\`
- **Uninstall** the app at any time.

Because we hold none of your data, there is nothing for us to export or delete
on your behalf — it is all already in your hands.

## Children

The app is not directed at children under 13, and we do not knowingly collect
information from them.

## Changes to this policy

If this policy changes, the updated version will be posted at this address
with a new effective date. Material changes will be noted in the app's release
notes.

## Contact

Questions about this policy: steamonlyitgamer@gmail.com
