# Game Buddies — Releases

Installable APKs for **Game Buddies**, a free offline play suite for children aged **2-8**: 23 playable activities across seven worlds — 21 hands-on guided games plus a **Playroom** of open-ended multi-touch toys — with no ads, no paywall and no in-app purchases.

> **This repository contains release binaries and install notes only. No source code lives here.** The source is maintained in a private repository.

## Download

- **Latest release:** [github.com/DalePetzerDev/GameBuddies-Releases/releases/latest](https://github.com/DalePetzerDev/GameBuddies-Releases/releases/latest)
- **All releases:** [github.com/DalePetzerDev/GameBuddies-Releases/releases](https://github.com/DalePetzerDev/GameBuddies-Releases/releases)
- **Privacy policy:** [PRIVACY.md](PRIVACY.md)

## Current build — v3.3.1

| | |
| --- | --- |
| File | `GameBuddies-3.3.1.apk` |
| Size | 4.66 MB (4,886,646 bytes) |
| SHA-256 | `623EF40C1276C3CD757D0E1B6D9952CF3D43FFD0CFB09CE2188BCF74282AC45F` |
| Package | `com.dale.gamebuddies` |
| Version | 3.3.1 (versionCode 12) |
| Android | 6.0+ (minSdk 23, targetSdk 36) |
| Build type | Release-signed, R8-optimized, no native libraries |
| Signing certificate SHA-256 | `a6a6014f07b4fe61e7691cdcbf5cd6ec68e28442d918d8cf49369f7596291842` |

### Install

**On a phone or tablet**

1. Open the [latest release page](https://github.com/DalePetzerDev/GameBuddies-Releases/releases/latest) on your Android device.
2. Download `GameBuddies-3.3.1.apk` (or the latest version offered).
3. Allow installation from that source when Android asks, then open **Game Buddies**.
4. Tap **Grown-ups: set up**, pass the parental gate, add a child and choose a play level. You can allow update notifications during setup.

**With adb**

```powershell
adb install -r GameBuddies-3.3.1.apk
```

Verify the download:

```powershell
Get-FileHash .\GameBuddies-3.3.1.apk -Algorithm SHA256
```

The hash should match the SHA-256 above.

**A note about sideloading:** Game Buddies is self-signed and not distributed through Google Play. Android may show a "Play Protect" or "unknown app" warning the first time you install it or an update. Only install the APK if its SHA-256 matches the value above. The in-app updater opens Android's own installer for each update, so Android will always ask you to confirm.

## What's inside

- **Three play levels in one app:** Tots 2-3 (big targets, simple drag-and-tap gestures, no reading), Preschool 4-5 (counting to 10, multi-step hands-on tasks) and Big Kids 6-8 (reading, play money, planning, riddles). Switch levels with one tap on the home screen; a grown-up can lock the pill.
- **23 playable activities** (Tots see 16, Preschool 23, Big Kids 20):
  - **Sparkle Studio:** **Unicorn Dress-Up** — the flagship **Sparkle Studio** hub with seven interactive rooms: Friends, Hair Spa (9 hairstyles, 9 colours), Makeup (drag face paints and colours onto your friend), **Nail Art** (slide a finger across five nails with 8 colours and 4 finishes), Closet (drag outfits, hats and extras onto your friend, plus colours and fabric patterns), Boutique with pretend Sun Coins, and Stage (poses, curtains and runway, Lookbook). A five-step Look Quest pays bonus Sun Coins and earns Style Star levels. The v3.3 wardrobe has 16 outfits (new Ballet Tutu, Doctor Coat, Chef Apron, Winter Coat), 12 hats (new Tiara, Cat Ears, Beanie, Cowboy Hat), 12 extras (new Puppy, Handbag, Kite, Bunny), 9 scenes (new Candy Land, Snowy Mountain, Under the Sea), 8 unicorns (new Starlight, Luna), 12 face paints (new Tiger, Mermaid, Sunshine, Whiskers), a new 8-colour Eye Colour row, 15 hairstyles (new Ponytail, Space Buns, Afro, Pixie, Side Braid, Half-up), 12 hair colours (new Lavender, Rose Gold, Emerald), 10 nail colours, 6 nail patterns and 16 style friends (new Nia, Leo, Yuki, Amara). **Sparkle Merge** — drag a sparkle onto its match on a 4×4 board (Star → Ring → Crown → Gem → Unicorn) with gentle idle hints, no timers and 2–4 unicorns to make depending on play level. **Unicorn Care** — a proper hands-on bath: grab the soap and scrub the mud into foam, spray the bubbles away with the bottle, rub dry with the towel; brush the mane and decorate it with flowers; drag snacks to the unicorn's mouth.
  - **Number Nook:** **Snack Cafe** (drag ingredients into the bowl, hold the milk over it to pour, stir in circles, drag the bowl to the customer), **Counting Critters** (drag each critter into the basket, then drag the right number tile), **Shape Bakery** (roll the dough flat, drag the matching cutter onto it, slide the oven door open, bake, drag the cookie to the plate), **Pattern Parade** (drag the next shape into the first empty spot, then the second - every pattern has two missing shapes), **Market Day** (drag the item on your list into the trolley, drag coins into the till and the bank card onto the reader).
  - **Letter Lagoon:** **Sound Safari** (drag the matching animal, picture or rhyme card to the target; 20 real recorded animals - cow, pig, duck, dog, cat, sheep, lion, horse, chick, bird, frog, goat, owl, wolf, rooster, turkey, monkey, donkey, goose and elephant - shuffled into a fresh order with fresh choices every session; the animal rounds say what to do first, then play the real animal call; tap the sound box to hear the call again), **Trace & Race** (finger tracing from star to flag), **Story Builder** (drag character, place and event cards into Who? / Where? / What happens? frames).
  - **Curious Lab:** **Sink or Float** (drag objects into the water tank, with an optional Float/Sink prediction pad for older children), **Bridge Builder** (drag planks and blocks onto the bridge, then drag the bunny across), **Color Mix Lab** (drag paint tubes into the jar, stir in circles, drag the jar onto the picture).
  - **Cozy Corner:** **Pet Clinic** (drag the right tool to the pet: brush its fur, hold the stethoscope on its chest, rub a bandage around the paw, drop a snack at its mouth, hold the heart for a cuddle), **Feelings Friends** (drag the matching face to your friend, then drag a comfort gift), **Brush & Bedtime** (drag the soap or toothbrush to your friend, then keep moving the tool in circles on the face or teeth while a big progress bar fills - stop and it slips back; turn 2-3 story pages, slide the pyjama zip up, pull the blanket up and slide the lamp down, with the progress bar on every step).
  - **Make & Move:** Color Splash (finger painting by dragging), **Beat Makers** (a multi-touch music room: switch between a full **drum kit**, hand drums, a rainbow xylophone and six silly synth pads — play with both hands, up to six fingers), Puzzle Pals (drag each piece to its spot), Memory Garden (drag one card onto another to find the pairs).
  - **Playroom (new in v3.0.0):** open-ended, no-rules digital toys with **up to six fingers at once**. **Busy Board** — a light switch and glowing bulb, a boop button that pops out surprise stickers, a 5×4 pop-it that flips itself over when every bubble is popped, a six-note rainbow xylophone, meshing gears that spin down with a clockwork tick, a plasma orb whose lightning follows your fingers, peek-a-boo curtains hiding a panda, and a springy doorstop that goes *boing*. **Marble Run** — press the jar for glass marbles, drag ramps, a bowl and a bumper peg out of the tray, move them around and twist their round handles to rotate them, then watch marbles roll, bounce and chime into the tray. No scores, no timers, no wrong way to play.
- **Grown-ups area with optional locks:** behind a hold-and-answer parental lock that is **on by default** and can be switched off in **Grown-ups → Locks** (the home button's padlock shows whether it is locked). Also up to four child profiles, a per-child optional **play-level pill lock** (off by default; when on, the home-screen age pill shows a padlock badge and tapping it asks for a grown-up), optional daily time limit (off by default), voice/music/SFX volume, reduce-motion, plain-language progress, "Try this offline" ideas, privacy text, delete-all-data, and app updates.
- **Offline play:** every game, sticker, song, sound effect and core voice prompt is bundled. No internet is needed to play, and there are no ads, analytics, accounts or purchases.
- **New in v3.3.1 — animal sounds fixed and verified:** several recordings added in v3.3.0 did not sound like the animal on the card (the cat clip sounded like a sheep, the chick clip like a cough, the frog clip like a boat engine, the bird clip like wind, the owl cut included the wrong call, and the pig and monkey clips were weak). All were replaced or re-cut with clearer real recordings — a genuine cat meow, hen clucks, a robin's song, two clear frog croaks, a great horned owl's "hoo hoo hoo", pig grunts, a gibbon whoop, the full donkey bray and the full elephant trumpet — and every one of the 20 animal calls was checked with two independent audio-recognition models on the final file and now matches its animal (for cow, sheep, rooster and turkey the AudioSet classifier is decisive at 62–98% and the second model's first choice is a related farm-animal description). All 20 clips are loudness-matched at about −17 LUFS with true peaks at or below −1.6 dBFS. Credits were updated below.
- **New in v3.3.0 - bigger Sound Safari, fuller Sparkle Studio, real scrubbing:** **Sound Safari** now has **20 real recorded animals** (adding bird, frog, goat, owl, wolf, rooster, turkey, monkey, donkey, goose and elephant) shuffled into a different order every session, with more rounds (Tots 5, Preschool 6, Big Kids 7). **Unicorn Dress-Up / Sparkle Studio** has a much bigger wardrobe: 15 hairstyles, 12 hair colours, 12 face paints, a new eye-colour picker, 16 outfits, 12 hats, 12 extras, 9 scenes, 8 unicorns, 10 nail colours, 6 nail patterns and 16 friends. **Brush & Bedtime** now keeps the toothbrush or soap in your child's hand - they rub it in circles on the face or teeth while a big progress bar fills (and slips back if they stop), and story time has 2-3 pages. **Pattern Parade** asks for two missing shapes per pattern, and the other games reshuffle their content every play-through.
- **New in v3.2.1 — Busy Board logo + Sound Safari speaks first:** **Busy Board** has its own logo now — a little control panel of knobs and switches — instead of borrowing the Beat Makers drum. In **Sound Safari**, the animal-sound rounds now tell the child what to do first ("Drag the animal to the sound box!") and play the real animal call the moment the instruction finishes; the speaker button repeats in the same order, and tapping the sound box still replays just the call.
- **New in v3.2.0 — real animal recordings + background music steps aside:** Sound Safari's ten animal calls are now **real recordings of real animals** (cow moo, pig grunt, mallard quacks, dog barks, Siamese cat meow, sheep bleats, lion roar, horse whinny, hen clucks and bird chirps), taken from Wikimedia Commons recordings, cut to the clean call, faded and loudness-normalised to a consistent comfortable volume. The spoken confirmations are unchanged. And the background music now **auto-mutes completely** while a child plays anything that makes its own sound or music — **Beat Makers, Sound Safari, Busy Board and Marble Run** — coming back automatically on the home and world screens. Full recording credits and licences are in the Credits section below and in the app's Grown-ups → About card.
- **New in v3.1.0 — Beat Makers music room + first wordless animal calls (calls replaced by real recordings in v3.2.0):** Sound Safari's animals stopped saying words; the computer-synthesised calls introduced here have been replaced by real recordings in v3.2.0. Beat Makers is a free-play, multi-touch music room with four selectable instruments: a full **Drum Kit** (crash, hi-hat, ride, snare, two rack toms, floor tom and kick drum), **Hand Drums** (djembe, conga, bongos, tambourine, claves), an 8-bar **Xylophone** and six **Silly Synth** pads (boing, laser, bubble, twang, chime, drip) — with synthesised drums, ripples, wobbling cymbals and room for both hands.
- **New in v3.0.1 — voice prompt fix:** spoken instructions were cutting off mid-sentence (for example Puzzle Pals only said "Drag each…"). The recording trimmer was stopping at the first short pause in a sentence; it now trims only leading and trailing silence, and all 224 bundled voice clips were regenerated from a cleaned script. Puzzle Pals now says the whole "Drag each piece to its matching spot!", Busy Board reads its full welcome, and every clip was checked end-to-end. Nothing else changed.
- **New in v3.0.0 — Playroom:** a seventh world with two calming, open-ended toys in the spirit of Montessori busy boards and marble runs, built for several fingers at once: **Busy Board** (eight tactile doodads with gentle sounds and animations) and **Marble Run** (drag-and-rotate wooden ramps, a bowl and a peg, press the jar for marbles, and watch real gravity-and-bounce play with soft chimes). Adds a gentle on-the-fly tone synthesiser for pitched chimes, gear ticks, marble bells and boings, and two new voice clips. Everything from earlier versions — the hands-on games, Sparkle Studio, optional Grown-ups locks — is unchanged.
- **New in v2.0.0 - hands-on play:** every round of all 21 games now uses real finger actions instead of tapping answers. Drag objects onto glowing targets, scrub mud into foam with the soap, spray-rinse and towel-dry, roll dough and drag it through the oven, pour by holding the milk over the bowl, stir in circles, zip pyjamas, pull up the blanket, slide the lamp dimmer, drag tiles together to merge or match. Ghost-finger hints appear if a child pauses, wrong drops bounce back gently, and there are still no timers or "lose" screens. 55 voice prompts were added or re-recorded to match the new actions.
- **New in v1.2.0:** a **Locks** card in Grown-ups, directly under Players & play levels. The **Grown-ups lock** (hold 3 seconds + answer a simple sum) is now optional — on by default, switchable off for a parent's own device, with the home-screen padlock drawn open while it is off. The **play-level pill lock** is now easier to find: one clearly labelled switch per child with a plain-language status line, a Locked/Unlocked status on each player card, and a small padlock badge on the home-screen age pill when locked. Also fixed Grown-ups layout glitches so player names, sound labels and progress rows show properly, and the About card now says 21 little games.
- **New in v1.1.0:** Sparkle Studio (room hub, Look Quest + Style Star, Hair Spa, Makeup, Nail Art, Closet patterns, expanded catalogue), the new Sparkle Merge game, round-progress pips or a "Free play" label in every game's top bar, and softer dimmed overlays on the "You did it!" card, play-level chooser and rest screen. Existing profiles, coins, items and saved looks are kept on update.
- **Inclusive by design:** girls and boys (and grown-up friends) can wear every outfit; skin tones, hair textures, a hijab, glasses, a hearing aid and a wheelchair are free, always-visible options, never shop items or random rewards.

## In-app updates + update notifications

Game Buddies keeps itself up to date from this public repository:

- **When it checks:** when the app opens (at most every 6 hours), from **Grown-ups → App updates → Check now**, and in the background about **once an hour while the device is online** through Android's built-in JobScheduler. Background checks are skipped when offline.
- **Update notification:** when a newer release is found, the app posts **one alert per release version** on its "App updates" channel: *"Grown-ups: Game Buddies vX.Y.Z is available"*. It never alerts for the version already installed, never repeats the same version, and never sends marketing or child-facing notifications. Android may delay background work for battery optimisation (Doze); opening the app or tapping **Check now** checks straight away.
- **Update now:** from the grown-ups area (or by tapping the notification and passing the parental gate), **Update to vX.Y.Z** downloads the APK from this repository, verifies GitHub's SHA-256 digest plus the package name, signing key and a higher version code, then hands it to Android's installer. Android asks you to confirm. Profiles, progress, Sun Coins, saved looks and settings are preserved.
- **Notification permission:** Android 13+ asks for notification permission so the update alert can appear. If you decline, updates still work from the grown-ups area; you can enable alerts later in the app or in Android settings.
- **Install permission:** Android asks once to allow "Install unknown apps" for Game Buddies when you choose **Update now**. The app opens that setting for you and starts the download when you return.

**How to publish a future release (maintainer):** bump the version, build the signed release APK with the same key, and publish a GitHub release on this repository with the APK named `GameBuddies-<version>.apk`. Existing installs pick it up automatically on the next check. The source repository contains `tools/ship.py` to do this in one step.

## Permissions

| Permission | Why |
|---|---|
| Internet | Check GitHub for a newer version and download the update you ask for. |
| Network state | Required by JobScheduler for the network condition on the hourly update check. |
| Notifications | Optional: the single "update available" alert per release. |
| Receive boot completed | Lets Android restore the periodic update-check job after a reboot. |
| Install unknown apps | Hand a downloaded, verified update to Android's installer. |

Game play requires no permissions. Game Buddies does not request location, camera, microphone, contacts, phone state or storage. See [PRIVACY.md](PRIVACY.md) for the full privacy policy.

## Credits

Sticker artwork by [OpenMoji](https://openmoji.org) (CC BY-SA 4.0). Voice prompts generated with Windows SAPI; dynamic phrases use the device's on-device English TextToSpeech voice. Music and sound effects are original synthesised tones.

**Animal calls** are real recordings from Wikimedia Commons (public domain, CC0, CC BY or CC BY-SA), trimmed, faded and loudness-normalised for the app — not synthesised — and every one of the 20 calls was verified against its animal with audio-recognition models in v3.3.1. Attribution and licence links:

- **Cow** (`moo`) — "Single Cow Moo.ogg" by MichaeltheFox8621, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), [source](https://commons.wikimedia.org/wiki/File:Single_Cow_Moo.ogg)
- **Pig** (`oink`) — "Boar.Grwls(1).ogg" by GrWolf1129, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), [source](https://commons.wikimedia.org/wiki/File:Boar.Grwls(1).ogg)
- **Duck** (`quack`) — "Anas platyrhynchos - Mallard - XC62258.ogg" by Jonathon Jongsma (xeno-canto XC62258), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), [source](https://commons.wikimedia.org/wiki/File:Anas_platyrhynchos_-_Mallard_-_XC62258.ogg)
- **Dog** (`woof`) — "Barking of a dog.ogg" by Amada44, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), [source](https://commons.wikimedia.org/wiki/File:Barking_of_a_dog.ogg)
- **Cat** (`meow`) — "Meow.ogg" by Dan Crosby (Dcrosby), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), [source](https://commons.wikimedia.org/wiki/File:Meow.ogg)
- **Sheep** (`baa`) — "Sheep bleating.ogg" by earthcalling, [public domain](https://creativecommons.org/publicdomain/mark/1.0/), [source](https://commons.wikimedia.org/wiki/File:Sheep_bleating.ogg)
- **Lion** (`roar`) — "Lion raring-sound1TamilNadu178.ogg" by த*உழவன், public domain (released by the author), [source](https://commons.wikimedia.org/wiki/File:Lion_raring-sound1TamilNadu178.ogg)
- **Horse** (`neigh`) — "Wiehern.ogg" by Hü., [public domain](https://creativecommons.org/publicdomain/mark/1.0/), [source](https://commons.wikimedia.org/wiki/File:Wiehern.ogg)
- **Chick** (`cluck`) — "Chickens demanding food.ogg" by alys (PDSounds), [public domain](https://creativecommons.org/publicdomain/mark/1.0/), [source](https://commons.wikimedia.org/wiki/File:Chickens_demanding_food.ogg)
- **Bird** (`tweet`) — "American Robin (Turdus migratorius) - Guelph, Ontario.mp3" by Ryan Hodnett, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), [source](https://commons.wikimedia.org/wiki/File:American_Robin_(Turdus_migratorius)_-_Guelph,_Ontario.mp3)
- **Frog** (`ribbit`) — "Rana temporaria 120329-015849.ogg" by Gilles San Martin, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), [source](https://commons.wikimedia.org/wiki/File:Rana_temporaria_120329-015849.ogg)
- **Goat** (`maa`) — "Herd of goats bleating.ogg" by stephan, [public domain](https://creativecommons.org/publicdomain/mark/1.0/), [source](https://commons.wikimedia.org/wiki/File:Herd_of_goats_bleating.ogg)
- **Owl** (`hoot`) — "Bubo virginianus - Great Horned Owl XC450919.mp3" by Michael & Katie LaTour (xeno-canto XC450919), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), [source](https://commons.wikimedia.org/wiki/File:Bubo_virginianus_-_Great_Horned_Owl_XC450919.mp3)
- **Wolf** (`howl`) — "Wolf howls.ogg" (U.S. Fish and Wildlife Service), [public domain](https://creativecommons.org/publicdomain/mark/1.0/), [source](https://commons.wikimedia.org/wiki/File:Wolf_howls.ogg)
- **Rooster** (`crow`) — "Rooster crowing.ogg" by Filo gèn', [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), [source](https://commons.wikimedia.org/wiki/File:Rooster_crowing.ogg)
- **Turkey** (`gobble`) — "Gobbler.ogg" by bod (PDSounds), [public domain](https://creativecommons.org/publicdomain/mark/1.0/), [source](https://commons.wikimedia.org/wiki/File:Gobbler.ogg)
- **Monkey** (`oohooh`) — "Hylobates-pileatus-pileated-gibbon-calling-singing-1.oga" by Rushenb (a gibbon whoop), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), [source](https://commons.wikimedia.org/wiki/File:Hylobates-pileatus-pileated-gibbon-calling-singing-1.oga)
- **Donkey** (`heehaw`) — "157763 felix-blume a-donkey-is-braying-in-his-enclosure-in-south-of-france.wav" by felix-blume, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), [source](https://commons.wikimedia.org/wiki/File:157763_felix-blume_a-donkey-is-braying-in-his-enclosure-in-south-of-france.wav)
- **Goose** (`honk`) — "Oca Vulgar.ogg" by Vulcano, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), [source](https://commons.wikimedia.org/wiki/File:Oca_Vulgar.ogg)
- **Elephant** (`trumpet`) — "Elephant voice - trumpeting.ogg" by தகவலுழவன், [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), [source](https://commons.wikimedia.org/wiki/File:Elephant_voice_-_trumpeting.ogg)

Changes: each recording was cut to the call, faded at the edges and loudness-normalised to about −17 LUFS with a peak ceiling; the sheep clip joins two bleats into a "baa baa" and the frog clip joins two croaks into a "ribbit ribbit". The CC BY-SA excerpts remain under their share-alike licences. No endorsement by the original recordists is implied. The same list is bundled inside the app as `assets/credits/ANIMAL_SOUNDS.txt`.

No third-party advertising, analytics or tracking libraries are included.

## Requirements and limitations

- Android 6.0+ (API 23+), built and targeted for API 36. No native libraries; one APK works on 32- and 64-bit devices.
- Update checks need an internet connection; game play does not.
- On Android 6-7, some dynamic spoken phrases depend on an English TextToSpeech engine; bundled core prompts and all visual instructions still work offline.
- Background update checks are periodic (about hourly when online, via Android's JobScheduler), not instant server push. Android's battery optimisation can delay them; opening the app checks immediately (throttled to once every 6 hours unless you tap **Check now**).
- The in-app update install uses Android's package installer, which may show Play Protect warnings for any app installed outside Google Play. Confirm the SHA-256 of downloaded releases if in doubt.
