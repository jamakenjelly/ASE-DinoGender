# ASE-DinoGender

/cg swaps the gender of the tamed dino you are looking at (male to female and back). Own tribe only; admins can change any tamed dino. Refused while pregnant or mating.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
- Look at a tamed dino and type `/cg` to swap it male <-> female.
- Only dinos owned by your tribe (admins can change any tamed dino), and only species that have a gender.
- Refused while the dino is pregnant or mating, so eggs and babies already on the way aren't broken.
- The new gender is pushed to every player straight away, so the info box turns pink/blue without reloading the dino.
- Also re-sends each newborn baby's real gender to players shortly after it spawns, fixing the incubator showing the wrong gender.
- `Debug` in `config.json` logs each change.
## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/DinoGender/` and run `plugins.load DinoGender` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
