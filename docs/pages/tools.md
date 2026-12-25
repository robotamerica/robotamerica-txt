# robotamerica — text mirror

- source: https://robotameri.ca/tools/
- generated: 2026-12-25 13:16 UTC

---

# a practical, intentional personal computing ecology

---

i operate a **five-node system** with clear roles, boundaries, and strengths. each machine does what it's best at, and i try to resist the temptation to make any one do everything.

these nodes each express **continuity, control, and care**.

**what changed:** i started building the layer between me and the machines. my phone and tablet now run **ghost**, a home screen i made myself. my mac is dressed to match. a plain folder of text files keeps them in step.

---

## ghost :: the shared layer

**role:** one look, one set of notes, across every screen i carry

ghost began as an android launcher and grew into a small family of tools. it has no accounts, no analytics, and no android studio.

* [ghost ⇲](https://github.com/robotamerica/ghost): android launcher. a small java shell around one local html file
* **ghost keys:** my own on-screen keyboard, with prediction, autocorrect, and voice in english and spanish
* **ghost os:** ghost baked into a clean android build for my tablet
* **ghost desk:** the same look on my mac
* **ghost display:** turns the tablet into a second screen for the mac over usb-c
* **zettelmind:** my `dotmd` neovim notes as an android app
* **leaf:** a reader for web pages, feeds, epub, and pdf, with a zine press inside

**how it syncs:** [syncthing ⇲](https://syncthing.net) carries one folder of plain files between devices. no cloud in the middle.

---

## machine 1 :: macbook air (m1) :: 🪪 robotamerica

**role:** mobile command node · writing · coordination · build bench

![spec card for my macbook air](https://bear-images.sfo2.cdn.digitaloceanspaces.com/robotamerica/tools-macbook-air.webp)

### hardware

* **model:** macbook air (m1, 2020)
* **architecture:** apple silicon (arm64)
* **ram:** 8 gb unified
* **thermals:** fanless and silent
* **battery:** all-day, reliable under writing + cli workloads

### operating system

* **macos:** tahoe
* **approach:** stability first, minimal friction, predictable behaviour

### desktop & window management

* **ghost desk:** plain text and paper looks, with a pop-up dock and search bar in place of apple's
* **yabai:** tiling window manager (manual + bsp hybrid)
* **skhd:** keyboard control layer
* **spaces:** separated by task, not by app

### terminal & cli

* **iterm2** + **zsh**
* **core tools:** `git` `gh` `ripgrep` `fd` `bat` `fzf` `htop` `tree` `jq`
* **remote work:** ssh daily driver (mac → linux box)
* **package manager:** homebrew (kept intentionally lean)

### writing & editing

* **neovim:** writing, notes, config edits
* **ovipoet:** poetic writing environment, based on oviwrite
* **dotmd.nvim:** zettelkasten-style field notes and journaling
* **vs code:** bigger builds
* **bear blog:** drafting and publishing
* **markdown-first workflow**

### creative & utility tools

* **imagemagick**, **ffmpeg**, **pandoc**
* **lightroom**, **gimp**
* **mpv**
* **firefox**

### how i use this machine

this machine is my **modular reliable wayfaring layer.** it is quiet, efficient, always at the ready. it is also where the other nodes get built.

---

## machine 2 :: hp t740 (arch linux + hyde) :: 🪪 archforest

**role:** anchored workstation · systems lab · spatial and visual thinking

![spec card for my hp t740](https://bear-images.sfo2.cdn.digitaloceanspaces.com/robotamerica/tools-hp-t740.webp)

### hardware

* **model:** hp t740 thin client
* **cpu:** ryzen embedded v1756b (x86\_64)
* **ram:** 6 gb ddr4
* **storage:** nvme ssd
* **gpu:** integrated vega
* **form factor:** silent, durable, desk-friendly

### operating system

* **arch linux** with systemd
* **filesystem:** btrfs, with snapper snapshots

### desktop & window management

* **hyprland:** wayland compositor
* **hyde project:** curated arch/hyprland ecosystem (decoupled + (re)customised + owned)
* **waybar:** custom-scaled and themed
* **hyprlock / hypridle:** tuned to avoid surprise hibernation and sleep
* **theming:** hyde/wallbash-driven palettes, solarpunk bias

### terminal & cli

* **kitty** + **zsh** + **starship** (restrained)
* **core tools:** `neovim` `git` `fastfetch` `cava` `sl` `btop` `grep` `fd` `jq` `tree`
* **calendar:** `khal` + `vdirsyncer`, with desktop notifications
* **arch tooling:** `pacman`, `yay`
* **system control:** `hydectl`, systemd units

### editors & development

* **neovim (multiple profiles):** main `nvim`, **ovipoet** for writing, **dotmd** for journal and tasks
* **web & scripting:** html / css / javascript, leaflet.js, bash / zsh, python
* **mapping & gis:** qgis, ogr2ogr, mapshaper, geojson / kml workflows

### visual & audio experiments

* cli animations (vhs)
* **strudel** for generative sound
* ansi / crt aesthetics

### networking

* ssh server
* tailscale
* copyparty

### how i use this machine

this is my **digital workshop**.  
it's expressive, configurable, and sometimes a little wild (by design).

---

## machine 3 :: pixel 8 pro (ghost + termux) :: 🪪 mini-robotamerica

**role:** pocket terminal · ambient computing · capture + continuity

this phone isn't a distraction slab. it's a **portable interface** into my system: lightweight, always on me, and tiny but powerful.

### hardware

* **model:** pixel 8 pro
* **processor:** google tensor g3
* **ram:** 12 gb
* **battery posture:** all-day with disciplined use

### launcher & interface

* **ghost:** replaced aio launcher as my home screen
* **modules:** clock and weather, system meters, switches, now playing, notifications, feeds, jots, today, patchbay
* **tty0:** a pop-up terminal for finding and opening apps by name
* **ghost keys:** the keyboard, in the same style

**three faces:** hardware (dials, leds, patch cables), plain text, and plain paper.

![ghost on a phone in its hardware, plain text, and plain paper looks](https://bear-images.sfo2.cdn.digitaloceanspaces.com/robotamerica/tools-ghost-faces.webp)

### terminal & cli

* **termux** + **zsh**
* **core tools:** `git` `neovim` `ripgrep` `fd` `jq` `htop` `tree` `tgpt`
* **newsboat:** indie and bear blog feeds
* **openbook:** my little ebook picker (`fzf` + `epy`)
* **ssh:** remote access into my arch box

### how i use this machine

my phone is my **ambient node**.  
it fills the gaps between desks, walks, buses, and waiting rooms.

a jot made here lands on the mac as a text file. it's not here to replace my computers. instead, it's here to **keep the system continuous** when i'm away from them.

---

## machine 4 :: galaxy tab a7 lite (ghost os) :: 🪪 ghost-tab

**role:** writing slate · reader · second screen

![ghost on the tablet in plain paper](https://bear-images.sfo2.cdn.digitaloceanspaces.com/robotamerica/tools-ghost-tablet.webp)

samsung's software made this cheap little tablet crawl. so in december 2026 i unlocked it, wiped it, and put my own system on it.

### hardware

* **model:** samsung galaxy tab a7 lite (sm-t220, wi-fi)
* **ram:** 3 gb
* **storage:** 32 gb
* **screen:** 8.7 inches, 1340 × 800

### operating system

* **ghost os:** lineageos 21 (android 14) with ghost built in
* **my own:** home screen, keyboard, boot animation, lock screen, system colours, and sounds

### what runs on it

* **zettelmind:** notes and journal, same keys and prompts as my neovim setup
* **leaf:** reading, clipping, and printing zine booklets
* **work:** desktop web apps in a thin side rail, with a hop to firefox
* **termux:** the same cli as my phone
* **ghost display:** a second screen for the mac, with touch

![zettelmind, my notes app, on its start screen](https://bear-images.sfo2.cdn.digitaloceanspaces.com/robotamerica/tools-zettelmind.webp)
![leaf, my reader, open to walden](https://bear-images.sfo2.cdn.digitaloceanspaces.com/robotamerica/tools-leaf.webp)

### how i use this machine

this is my **slow node**. i write on it, read on it, and lean it beside the mac when i need more room.

---

## machine 5 :: anbernic rg40xxv (knulli + arch)

**role:** handheld · experiment · proof that it can be done

* **system:** knulli for games, arch linux in a chroot for everything else
* **dotmd-terminal:** a terminal i wrote in python and pygame so neovim runs on the handheld's screen
* **controls:** gamepad buttons mapped to keys
* **looks:** onedark and e-paper

### how i use this machine

this is my **play node**. nobody needs a zettelkasten on a game console. i have one anyway.

---

## small tools i made

most of these are single scripts. they do one job and i can fix them myself.

* **boom:** music in the terminal (`mpv` + `yt-dlp` + `fzf`)
* **rssprint:** turns rss feeds into printable, foldable booklets
* **audiovis:** terminal audio visualiser
* **today / tomorrow:** my calendar, printed in the terminal
* **impose2up / impose4up:** arranges pdf pages for folding into zines
* **wc26:** a world cup 2026 scoreboard for the terminal
* **slack nvim:** dresses slack up like neovim, mode bar and all
* **claude bbs-crt:** dresses claude up like an old bbs

---

## the pattern

* **macbook air (m1)** → continuity, writing, travel, building
* **hp t740 (arch + hyde)** → experimentation, systems thinking, spatial work
* **pixel 8 pro (ghost + termux)** → ambient access, capture, pocket-scale computing
* **tab a7 lite (ghost os)** → slow writing, reading, second screen
* **rg40xxv (knulli + arch)** → play

---

i'm not chasing "one perfect setup."  
instead i'm maintaining a **small, intentional computing ecology** where each node has its role and does it well. productivity isn't a core goal. flexibility is, because it is what fuels freedom, mobility, and creativity.

making my own tools has only deepened that. when something breaks, i know where it lives.
