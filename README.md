<p align="center"><img src="readme-logo.png" alt="Blink & Seek" width="420"></p>

# Blink & Seek

**A friendly first-person hide and seek game for kids (6+).**

Everyone plays on the same Wi-Fi or LAN: one player hosts and friends join with the host's address. You can also
play alone against bots. There are no weapons and nothing scary. Being found is the only way to be "out". Built
with Unreal Engine 5.

You play in the **Neon City**, a big city at night with purple and blue neon, wet streets, warm lamps and toys
everywhere. In it are flats, a diner, an arcade, a warehouse, sixteen little shops, a cinema, a fire station, a
library, playgrounds, parks and a building site. There are lots of places to hide.

This repository holds the **downloads** only. Get them from [Releases](../../releases/latest).

---

## Download

| File | What it is |
|---|---|
| `BlinkSeek-<version>-Setup.exe` | **The game.** Installs it with the Visual C++ runtime and a LAN firewall rule (needs admin). It updates an older *Hide & Seek* or *Blink & Seek* install in place. |
| `BlinkSeek-<version>.zip` | The game without an installer: unzip it and run `HideSeek.exe`. |

The installer is not signed, so Windows SmartScreen warns about it: click **More info → Run anyway**.

**Requirements:** Windows 10 or 11 (64-bit) and a DirectX 12 graphics card.

**Everyone playing together needs the same version.** Different versions can't connect to each other.

---

## Starting a game

- **Host:** on the home page, type your name and pick a colour. Dress up in **MY LOOK**: a hat,
  something on your face and something on your back, in any colour. Set the hide time, the seek time and the number of
  rounds. Then press **Play in the Neon City!**. Your address is shown under the Play button.
- **Friends:** choose **Join a friend** and type the host's address. Pick your team: the **Host's team** (you seek
  when the host seeks and hide when they hide), the **Other team** (the opposite), or **Either** (take turns).
  Joining in the middle of a round is fine: you hide straight away, and your team counts from the next round.
- **Players panel** (top right):
  - **Bots:** Off, Easy, Medium or Hard. Easy bots are slow and never run, so a 6-year-old can beat them. Hard bots
    hear running feet, run away and free their friends. Friends who join take a bot's place.
  - **Players hiding:** how many hide.
  - **Seekers:** Auto, or 1 to 3. Auto gives one seeker for up to 5 hiders, two for 6-10 and three for more.
  - **You:** I seek, I hide, or Turns (everyone takes turns). Friends on a team keep to it; a friend on Either means
    everyone takes turns.
- **Time:** Night (the default) or Day. At night it's dark and only the seeker has a flashlight.
- **Sparkles:** On or Off. Sparkles are the power-ups (see below).
- When everyone is in, the host presses **Enter** (or *Start* in the Esc menu).

## How to play

1. Each round, the seekers count with their eyes closed in the **Seeker's Den**, the glowing clubhouse with the big
   eye on its roof, in the corner of the plaza. Everyone else runs off to hide.
2. Then the seekers look. A seeker walks right up to a hider and **clicks** to find them.
3. Found players go to the Seeker's Den, **chained to the spot** with a ball and chain, so they can't move.
   **Laser bars** across its door keep them in too. They can watch the others play (click to switch players).
4. **Freeing your friends** takes two steps:
   - **Turn off the lasers:** press the **big green button** beside the door (walk up to it and click). The lasers
     keep hiders out too, so this comes first. They switch off for **12 seconds**, and an alarm goes off that
     everyone hears.
   - **Unchain them:** run into the Den, look at a chained friend and **click**. Do it for each friend.

   Every unchained friend who runs out of the door while the lasers are off is free and can hide again. When the
   lasers flicker they're about to come back on, and anyone still inside stays in (a hider inside can still walk
   out). The button needs a few seconds' rest before it works again.
5. The alarm is fair to the seekers too. They know to hurry back, they get 10 more seconds for each friend who
   escapes, and freed friends can be found again. Friends who were just freed can't be tagged for a moment, so a
   seeker standing at the door can't catch them straight back.
6. If the seekers find everyone, they win the round. If anyone is still hidden when the time runs out, the hiders
   win.
7. **Points:** a seeker scores for every find, plus a bonus for finding everyone. A hider scores for time hidden, a
   bonus for never being found, and points for every friend they unchain who gets away. The most points after the
   last round wins.

### Listen!

Everyone hears everyone's footsteps, even through walls. Running can be heard from far away and walking from
closer. Crouching is silent. You can hear someone coming, and the seekers can hear you too.

### Sparkles

Spinning icons hidden in hiding spots while the seekers look. Walk into one to pick it up, then press **Q** to use
it. Everyone is told when a Sparkle is used.

| Sparkle | What it does |
|---|---|
| Ghost Cloak | Nobody can see you for 30 seconds (you can still be tagged) |
| X-Ray Specs | See everyone through walls (30 s for hiders, 10 s for seekers) |
| Zoom Bolt | Run faster for 30 seconds |
| Bouncy Spring | Jump higher for 30 seconds |
| Bubble | Hiders only: the next tag just pops your bubble |
| Stretchy Glove | Seekers only: reach twice as far for 20 seconds |
| Tiny Potion | Shrink to half size for 30 seconds and squeeze into tiny places |
| Sneaky Shoes | Nobody hears your footsteps for 30 seconds |

### Controls

| Action | Keyboard / mouse | Gamepad |
|---|---|---|
| Move / look | WASD / mouse | Left stick / right stick |
| Jump (you can climb through any window) | Space | A |
| Crouch (squeeze under beds and tables) | C or Ctrl | B |
| Run | Shift | Click left stick |
| Find a hider (seeker). Press the Den's button, or click on a chained friend to unchain them (hider). Watch the next player (found) | Left click or E | Right trigger or X |
| Use your Sparkle | Q | Right shoulder |
| Flashlight (seeker, at night) | F | D-pad down |
| Big map, one panel per floor (the small map is always in the corner) | M | D-pad up |
| Scores | Tab | View |
| Menu: colour, look speed, volume, leave | Esc or P | Menu |
| Start the match (host) | Enter | Y |

On the maps, hiders see the other hiders and seekers see each other. Found players see everyone.

### If joining fails

- The host's firewall is the usual cause. The installer sets it up. With the zip, allow `HideSeek-Win64-Shipping`
  in Windows Security → Firewall → Allow an app, for Private **and** Public networks.
- Both PCs must be on the same network. Guest Wi-Fi often blocks devices from seeing each other.
- The game uses UDP port 7777.

---

## Credits

- The first-person character and its animations come from Epic Games' Unreal Engine First Person template, under
  the Unreal Engine EULA.
- The City's textures and props are from [Poly Haven](https://polyhaven.com), CC0 (public domain). Thank you to
  their authors.
