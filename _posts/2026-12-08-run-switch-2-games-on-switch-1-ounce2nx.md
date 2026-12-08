---
title: "How to Install Ounce2NX (.nro) and Run Switch 2 Games on Switch 1"
date: 2026-12-08
categories: [Guides, Homebrew]
tags: [nintendo-switch, switch-2, ounce2nx, atmosphere, homebrew, tinfoil]
---

[Ounce2NX](https://github.com/traumzip/Ounce2NX) allows a modified first-generation Nintendo Switch running **Atmosphère** to run supported Nintendo Switch 2 titles—such as *Pokémon Pokopia*, *Mario Tennis Fever*, and *Fast Fusion*.

Follow these three steps to set up the homebrew app on your microSD card and install your converted game.

---

## 1. Download `ounce2nx.nro` and Game Files

1. Go to the [Ounce2NX GitHub Releases](https://github.com/traumzip/Ounce2NX/releases) page to download the latest `ounce2nx.nro` homebrew file (alongside any required companion files from the release).
2. You can also obtain the required files directly from the [**Magic Monkei**](https://dashboard.magicmonkei.com/pt/signup?ref=opennx) Tinfoil repository.

---

## 2. Copy to the Switch microSD Card

1. Connect your Switch microSD card to your PC (via a card reader, **DBI** MTP Responder, or FTP).
2. Copy `ounce2nx.nro` into your Switch's homebrew directory:
   ```text
   /switch/ounce2nx/ounce2nx.nro
   ```
3. Place your prepared game files (the generated `.nsp` package and compiled shader pack, either self-built or downloaded from the [**Magic Monkei**](https://dashboard.magicmonkei.com/pt/signup?ref=opennx) Tinfoil repository) into:
   ```text
   /switch/ounce2nx/install/
   ```
   *(If you are using a FAT32-formatted microSD card and have files larger than 4 GB, use Ounce2NX's built-in **Copy to the console** option or DBI's MTP transfer so large files are split properly.)*

---

## 3. Install and Launch the Game

1. Reinsert your microSD card and boot into **Atmosphère**.
2. Open the **Homebrew Menu** (`hbmenu`) and launch **DBI**, **Tinfoil** (if installing directly from the [**Magic Monkei**](https://dashboard.magicmonkei.com/pt/signup?ref=opennx) Tinfoil repo), or another compatible NSP installer such as **Sphaira**.
3. If installing manually from your SD card, navigate to `/switch/ounce2nx/install/` and install the game's `.nsp` file.
4. *(Optional)* Open **Ounce2NX** from the Homebrew Menu to verify your per-game graphics settings (default: `960 × 540`, `30 FPS`, Dynamic Resolution enabled).
5. Return to the Switch **HOME** menu and launch the game directly.

> **Note:** Ounce2NX does not include game files or encryption keys. You must provide your own console's `prod.keys` and legally dumped game files.

---
