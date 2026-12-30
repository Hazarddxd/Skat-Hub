# Basically FNF: Remix Botplay

Botplay and a client-side animation gallery for **Basically FNF: Remix**.

## Features

- Reads the four lane bindings from the game’s settings.
- Detects the player’s notes in the live chart and presses the matching lane near the hit line.
- Supports upscroll and downscroll, tap notes, and hold notes.
- Includes adjustable prediction, timing jitter, miss chance, and miss cap settings.
- Lets you remap each input lane to a note animation lane and adjust animation timing offset.
- Includes presets: Noob, Normal, Pro, Pro Max, and Botplay.
- Shows a ten-second black startup splash with the centered `skat` wordmark.
- Provides an animation gallery with previews and a local-only battle overlay.
- Lets you reposition and resize the battle overlay, drag the gallery window, and rotate/zoom the preview camera.
- Shows whether the selected animation pack has Notes/Idle assets and a custom rig setup module.
- Uses the matching Side1 or Side2 animation when it can identify the active battle side.
- Runs a pack’s `AnimPrep.<set>.MicUp` setup when available, for sets with custom rig parts such as Hellclown.

The animation overlay changes only the local display. It does not change the equipped animation set for other players.

## Controls

| Key | Action |
| --- | --- |
| F6 | Toggle botplay |
| F7 | Show or hide botplay settings |
| F8 | Show or hide the animation gallery |

In the gallery, choose an animation set and select **Apply locally** during a live battle. **Stop local** removes the overlay and restores the original character. The gallery must be open once to select a set; hiding it with F8 keeps the overlay active.

In the F7 menu, click an **Input → Anim** button to cycle its animation lane. The animation timing slider shifts the local note animation start by up to 200 ms earlier or later. In the gallery, use the X/Y/Z buttons to offset the local battle overlay and Smaller/Larger to resize it. Drag the gallery title bar to move the window; drag the preview to rotate the camera and use the mouse wheel to zoom.

## Run

Join **Basically FNF: Remix**, then execute the script with a Luau executor that supports the Roblox client APIs it uses. If the script is hosted at the repository’s `Botplay` path, the loadstring form is:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Hazarddxd/Hazarddxd-HazardXD-s-Basically-FNF-Remix-Botplay/refs/heads/main/BotPlay"))()
```

The script starts botplay enabled with the Botplay preset. F6 disables it. Preset and slider changes are not saved between runs.

## Animation notes

The overlay is available only while the player is in an active battle. Some sets need extra rig parts or bones; the script uses the game’s matching animation-preparation module when one is provided. A set without a compatible rig setup may not display correctly on the cloned avatar. The overlay’s appearance has to be checked in a live battle; the README does not claim every catalog set has been visually verified.

## Dead Rails client helper

The hub also routes **Dead Rails** to the local helper at `DeadRails` (place ID `70876832253163`). It includes local labels and highlights for loot, NPC enemies, other players, and a detected train. The optional soft aim targets streamed NPC models only and starts disabled.

| Key or control | Action |
| --- | --- |
| Insert | Show or hide the Dead Rails menu |
| Menu toggles | Enable or disable loot, enemy, player, and train overlays |
| Soft Aim toggle | Enable local camera assist |
| Right mouse | Hold to use soft aim while enabled |

The helper reads streamed client objects. A label can only appear when its object is currently replicated to the client; the train helper reports when no train model is streamed nearby.

Friendly `TurretSoldier` models are excluded from enemy ESP and soft aim. Enemy tags show current health percentage and distance in studs.


## Prison Life helper

The hub routes **Prison Life** (place ID `155615604`) to the `PrisonLife` module. Its menu uses LinoriaLib, matching the UI library examples in the attached archive.

- Player tags show team, health, distance, and equipped gear.
- Item tags cover weapon givers and dropped gear such as key cards and weapons.
- Optional soft aim is disabled by default, skips your team, and uses a hold key (right mouse by default).
- Press End to show or hide the menu.

The helper reads client-visible objects and changes only the local camera and UI. Its Linoria source is bundled at the repository’s `LinoriaLib` path. The supplied archive credits the UI to Inori, with contributions by wally, Stefanuk, and matas3535.

## Copyright

Copyright (c) 2026 Hazarddxd. All rights reserved.

This project is proprietary software.

No permission is granted to copy, modify, distribute, sublicense, or commercially exploit any part of this project's source code without prior written permission from the copyright holder.

Viewing this repository does not grant permission to reuse its contents.
