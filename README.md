<p align="center">
  <img src="media/banner.jpg" alt="Nebulunch Diner, a neon-lit diner on a floating asteroid. A co-op game about running a diner for aliens. Designed and built by Kfir Brandt in Unreal Engine 5.">
</p>

<p align="center">
  <a href="https://github.com/kfirBr/nebulunch-diner/releases/latest"><b>Download for Windows</b></a>
  &nbsp;·&nbsp; <a href="#a-day-at-the-diner">The game</a>
  &nbsp;·&nbsp; <a href="#how-i-built-it">How I built it</a>
  &nbsp;·&nbsp; <a href="#play-it">Play it</a>
</p>

## A day at the diner

You are a squishy one-eyed alien with two rubbery tentacles for arms. You and your friends run the only diner on the rock.

<table>
  <tr>
    <td width="50%"><img src="media/diner.jpg" alt="In-game view of the diner: a long counter with red stools, a jukebox, and the day, quota and money counters"></td>
    <td width="50%"><img src="media/tablet.jpg" alt="The Supply Link tablet, showing kitchen equipment to buy and upgrade"></td>
  </tr>
  <tr>
    <td valign="top"><b>Open the diner.</b> You start with two tentacles, some alien shekels and a quota to meet.</td>
    <td valign="top"><b>Stock up on the tablet.</b> Buy ingredients, unlock and upgrade equipment, and browse the menu and the black market.</td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="media/landing-saucer.gif" alt="An armoured saucer landing on the pad beside the diner"></td>
    <td width="50%"><img src="media/shelf.jpg" alt="In-game view of the storage shelf, with a Quota Smashed message on screen"></td>
  </tr>
  <tr>
    <td valign="top"><b>1. Customers land.</b> They sit down, order, and a ticket prints in the kitchen.</td>
    <td valign="top"><b>2. Grab the ingredients.</b> Each mouse button controls one tentacle, so everything has to be reached for, carried and not dropped.</td>
  </tr>
  <tr>
    <td><img src="media/splort.jpg" alt="In-game view of the SPLORT-O-MATIC, a red machine with two big eyes"></td>
    <td><img src="media/end.jpg" alt="The end screen with a graph of the run and a joke title for each player"></td>
  </tr>
  <tr>
    <td valign="top"><b>3. Cook it, more or less.</b> Chop, grill, fry, bake and blend, then feed the SPLORT-O-MATIC. It serves the dish on its tongue. The closer to the order, the better it pays.</td>
    <td valign="top"><b>4. Make the quota.</b> It climbs every day. Miss it and the diner closes, and everyone leaves with a title they earned, such as The Butcher or The Maid. <i>(Shown with test data.)</i></td>
  </tr>
</table>

### The regulars

<table>
  <tr>
    <td width="33%"><img src="media/blorvan.gif" alt="A green jelly Blorvan wobbling"></td>
    <td width="33%"><img src="media/skreeple.gif" alt="An orange Skreeple walking on four thin legs"></td>
    <td width="33%"><img src="media/grumbo.gif" alt="A shaggy blue Grumbo with a trunk"></td>
  </tr>
  <tr>
    <td valign="top"><b>Blorvan.</b> A polite dome of jelly. It flops over the plate, and you can watch the food go down.</td>
    <td valign="top"><b>Skreeple.</b> A mouth like a suitcase on four nervous legs. It slaps its dinner with its tongue.</td>
    <td valign="top"><b>Grumbo.</b> A shaggy boulder with a trunk like a vacuum cleaner. Never impressed, always finishes.</td>
  </tr>
  <tr>
    <td><img src="media/eat-blorvan.jpg" alt="In-game: a Blorvan slumped over its plate"></td>
    <td><img src="media/eat-skreeple.jpg" alt="In-game: a Skreeple with its tongue on the plate"></td>
    <td><img src="media/eat-grumbo.jpg" alt="In-game: a Grumbo hoovering up its food"></td>
  </tr>
</table>

### On the menu

<p align="center">
  <img src="media/menu.png" width="820" alt="Mains, priced in alien shekels: Dangleborp Dog 20, The Grobble Stack 28, Quargon Over-Wheezy 26, Flurbjacks 42, Sproingetti 38, Stick of Regret 52, Bottomless Flurbshake 38, Zibnut Pie 46, Soup of the Void 36, Squelk Ramen't 150, Pizza Gutza 230, Brain Freeze 190">
</p>

### After closing time

<table>
  <tr>
    <td width="33%"><img src="media/casino.jpg" alt="In-game: the red carpet up to the casino"></td>
    <td width="33%"><img src="media/officer.jpg" alt="In-game: a long-necked alien police officer in the diner"></td>
    <td width="33%"><img src="media/guest.jpg" alt="In-game: a green player alien in a chef hat and moustache"></td>
  </tr>
  <tr>
    <td valign="top"><b>Lose it all at the casino.</b> Take a hover taxi to the next asteroid for slots, blackjack, roulette and Plonko.</td>
    <td valign="top"><b>Hide the evidence.</b> The best-paying dishes use black market food, and the police do inspections.</td>
    <td valign="top"><b>Dress for the job.</b> Pick colours, eyes, hats and antennas. If you die, only your eye is left, and friends can throw it.</td>
  </tr>
</table>

## How I built it

I'm Kfir Brandt, a computer science student. Nebulunch Diner is my game: I came up with it, designed its rules and world, and took it from an empty project to a multiplayer build.

| | |
|---|---|
| **Engine** | Unreal Engine 5.9, Blueprint, C++ |
| **Online** | Steam Online Subsystem, Steam Sockets, Opus |
| **Tooling** | Python, Unreal Editor scripting, Git |
| **Art and audio** | Blender, ElevenLabs |
| **Workflow** | Agentic AI development with Claude |

**Server-authoritative multiplayer.** One player hosts on a listen server, which decides everything that happens in the world. Game state is sent through replicated variables and RPCs, so someone who joins halfway through a meal sees the right half of the dish. Sessions run on Steam lobbies and Steam Sockets, with room codes for joining.

**Procedural tentacle arms.** Each arm is a ten-bone chain that follows a curve from shoulder to tip, solved every frame. A damped spring drives the tip. It uses implicit integration, so the arms stay stable and feel the same at any frame rate.

**Project as code.** Python scripts import the Blender assets and generate the Blueprints from text. Game logic can be compared and versioned in Git like any other source, and rebuilt with a script.

**Automated play tests.** More than 40 scripted scenarios play the real game: cooking an order, surviving ten days in a row, or running a host and a client side by side. Performance changes are also checked by comparing screenshots pixel by pixel.

**Real-time lighting.** Lumen global illumination with software ray tracing, virtual shadow maps, volumetric fog and subsurface scattering on alien skin, budgeted for a GTX 1080.

**Game balance.** The daily quota scales with average income per customer and the size of the next day's crowd. Casino payouts use weighted probability tables, checked with a Monte Carlo simulation of a million rounds.

### Proximity voice chat, end to end

Friends' voices come from their aliens and fade with distance. The engine's built-in voice path cut off quiet microphones, so the game has its own, written in C++.

```mermaid
flowchart LR
  A["<b>Capture</b><br/>WASAPI,<br/>own thread"] --> B["<b>Noise gate</b><br/>adapts to<br/>the room"]
  B --> C["<b>Opus encoder</b><br/>20 ms frames,<br/>24 kbit/s"]
  C --> D["<b>Host relay</b><br/>unreliable RPCs,<br/>only in earshot"]
  D --> E["<b>Jitter buffer</b><br/>grows on bad<br/>connections"]
  E --> F["<b>3D playback</b><br/>from the<br/>speaker's alien"]
```

Each packet repeats the frames before it, so a lost packet can be covered without asking for it again.

### Profiling and optimization

The pass started from GPU timings, changed one thing at a time and re-ran 45 tests before and after. The download also shrank from 484 to 348 MB.

| Frames per second | Before | After |
|---|--:|--:|
| Asteroid | 71 | **83** |
| Landing pad | 104 | **114** |
| Diner | 58 | **61** |
| Kitchen | 68 | **71** |
| Casino | 93 | **97** |

<sub>Highest settings, 1600×900, GTX 1080.</sub>

### What playtesting changed

<table>
  <tr>
    <td width="50%"><img src="media/arms.jpg" alt="A pink tentacle reaching across the counter"></td>
    <td width="50%"><img src="media/slots.jpg" alt="Three slot machines with alien artwork"></td>
  </tr>
  <tr>
    <td valign="top"><b>The arms felt chopped into pieces.</b> I kept the walking tight and moved all the rubberiness into the tentacles, which now bend as one smooth piece.</td>
    <td valign="top"><b>Winning at the casino was a punishment.</b> Big wins would have raised the next quota. Now only money from customers counts.</td>
  </tr>
</table>

I used agentic AI development throughout: I set the requirements, directed Claude coding agents through the implementation, playtested the builds and decided what to change.

## Play it

**[Download the latest version for Windows](https://github.com/kfirBr/nebulunch-diner/releases/latest)**, about 360 MB.

1. Unzip the whole folder and start `Nebulunch Diner.exe`. Windows may warn you that it doesn't recognize the app, because it isn't signed.
2. To play with friends, everyone needs Steam running and the same version. Share the room code from the Esc menu.
3. It was developed on a GTX 1080 with 16 GB of memory. Lower the graphics settings on weaker PCs.

The game is still in development. Some pictures are Blender renders of the game's models. This repository holds the showcase and downloads, not the game's source.
