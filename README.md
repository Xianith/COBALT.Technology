<div align="center">

<img src=".github/assets/cobalt-icon.png" alt="COBALT" width="96">

# COBALT Technology

**Built around the server you play on.** Cobalt Search, the Rust wiki, and a Rust+ team bot with a live web dashboard.

[![Site](https://img.shields.io/badge/site-v0.1.0-1f6feb?style=flat-square)](https://cobalt.technology) [![Browser extension](https://img.shields.io/badge/browser%20extension-v1.0.3-1f6feb?style=flat-square)](https://cobalt.technology) [![Stream Deck plugin](https://img.shields.io/badge/stream%20deck%20plugin-v1.2.0-1f6feb?style=flat-square)](https://cobalt.technology) [![Status](https://img.shields.io/badge/status-live%2C%20invite%20only-2ea043?style=flat-square)](https://cobalt.technology)
<br>
[![Open issues](https://img.shields.io/github/issues/Xianith/COBALT.Technology?style=flat-square&label=open%20feedback)](../../issues) [![Closed issues](https://img.shields.io/github/issues-closed/Xianith/COBALT.Technology?style=flat-square&label=resolved)](../../issues?q=is%3Aissue+is%3Aclosed)

[cobalt.technology](https://cobalt.technology) · [Send feedback](../../issues/new/choose) · [Known issues](../../issues)

</div>

> [!NOTE]
> **This repository is for feedback only.** COBALT's source code lives in a private repository. Issues here come from the **Feedback** button on the site or are opened by hand. They are read, labelled and copied into the private tracker where the work is planned.

## What COBALT is

COBALT is a companion site for the game [Rust](https://rust.facepunch.com/). Sign in with Steam and link your Rust+ account, and it keeps a bot connected to your server around the clock.

<table>
<tr>
<td width="50%"><a href="https://cobalt.technology/wiki"><img src=".github/assets/showcase/search.jpg" alt="Cobalt Search" width="420"></a></td>
<td width="50%">

<sub>ASK ANYTHING ABOUT RUST</sub><br>
<h3>Cobalt Search</h3>
<ul>
<li>Plain questions, straight answers: raid costs, crafting, recycling, monuments, wipe dates.</li>
<li>Built from Rust’s own game files, so the numbers match the current patch.</li>
<li>A full wiki behind it: items, weapons, vehicles, NPCs, missions, CCTV codes.</li>
</ul>
<a href="https://cobalt.technology/wiki">Open Cobalt Search →</a>

</td>
</tr>
<tr>
<td width="50%">

<sub>EVERY MONUMENT, ROOM BY ROOM</sub><br>
<h3>Monuments in 3D</h3>
<ul>
<li>Fly through a 3D model of each monument with X-ray, labels, power and radiation layers.</li>
<li>Keycard puzzles step by step, with the loot behind each door.</li>
<li>Simulate a loot respawn and see where crates, barrels and blueprint books land.</li>
</ul>
<a href="https://cobalt.technology/wiki/monuments">Explore the monuments →</a>

</td>
<td width="50%"><a href="https://cobalt.technology/wiki/monuments"><img src=".github/assets/showcase/monuments.jpg" alt="Monuments in 3D" width="420"></a></td>
</tr>
<tr>
<td width="50%"><a href="https://cobalt.technology/s/demo/map"><img src=".github/assets/showcase/map.jpg" alt="Live map and team dashboard" width="420"></a></td>
<td width="50%">

<sub>YOUR BASE AND YOUR TEAM, LIVE</sub><br>
<h3>Live map and team dashboard</h3>
<ul>
<li>Teammates, events, vending machines, death markers and your own base notes on the real map.</li>
<li>Team chat with 100+ bot commands, smart switches, alarms, storage monitors and TC upkeep.</li>
<li>Turret interference, phase timers and Discord alerts. Try it all on the Test Server.</li>
</ul>
<a href="https://cobalt.technology/s/demo/map">Try the Test Server →</a>

</td>
</tr>
<tr>
<td width="50%">

<sub>DRESS UP, THEN CHECK THE NUMBERS</sub><br>
<h3>Armour and outfits</h3>
<ul>
<li>Put an outfit on a 3D character, with skins, to see how it really looks.</li>
<li>Protection by damage type, what fits together, and armour insert slots.</li>
<li>Shots to kill for every weapon, and a link to share the loadout.</li>
</ul>
<a href="https://cobalt.technology/wiki/armour">Build an outfit →</a>

</td>
<td width="50%"><a href="https://cobalt.technology/wiki/armour"><img src=".github/assets/showcase/armour.jpg" alt="Armour and outfits" width="420"></a></td>
</tr>
</table>

**Also on COBALT:** a raid calculator, a circuit builder, skin prices across five marketplaces, tech tree unlocks shared with your team, clan and alliance, Discord alerts and voice announcements, a browser extension that links Rust+ in one click, a Stream Deck plugin for your smart devices, and a public API for developers.

Everything is free to use, with some limits: sign-up is invite only for now and the public API is rate-limited. The wiki, Cobalt Search and the Test Server are open to everyone, no invite needed.

## Current iteration

| Part | Version | What it is |
| --- | --- | --- |
| Site and bot | **0.1.0** | Server, dashboard, wiki and Cobalt Search |
| Browser extension | **1.0.3** | Rust+ account linking |
| Stream Deck plugin | **1.2.0** | Smart device keys for Elgato Stream Deck |

COBALT went live in November 2026 and is updated several times a week. The newest work focuses on keeping Rust+ connections reliable: one shared gate for all traffic to Facepunch, clearer link states, and a **Re-link** button when a link stops working.

## Built with

- **Languages:** JavaScript, Python, CSS, HTML, Shell
- **Server:** Node.js 20, Express, WebSockets, SQLite (better-sqlite3)
- **Game data:** Rust+ companion API (protobuf), Steam login and server queries, BattleMetrics, Python tools that read the game files
- **Front end:** build-free ES-module single-page app, three.js
- **Integrations:** Claude API, discord.js (bots and voice), Elgato Stream Deck SDK, Chrome extension

## How to send feedback

- **From the site:** use the **Feedback** button in the corner of any page. It opens an issue here for you, with the page you were on and some details about your browser. You don't need a GitHub account, and your name is not posted.
- **From GitHub:** [open an issue](../../issues/new/choose) and pick Suggestion, Bug report or Feedback.

> [!WARNING]
> Everything here is public. Please don't post passwords, invite codes, door codes, Rust+ tokens or anything else you wouldn't want others to read.

## What happens next

Issues are read and labelled. A suggestion that gets built, or a bug that gets fixed, is closed with a note saying so. Add a 👍 to an existing issue if you want the same thing: it helps decide what comes first.

---

<sub>COBALT is a fan project and is not affiliated with Facepunch Studios. Rust is a trademark of Facepunch Studios.</sub>
