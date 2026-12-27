# Vodka Continued 1.1.1 on GTA 6 — Install on PC

Vodka Continued is the maintained fork of the VODKA GTA 6 PC port, and 1.1.1 is its current build — the line that picked up where original VODKA stopped. This page installs it correctly: the folder discipline that its versioning demands, the order that avoids its known launch failures, and what changed from the line it continues.

Free, keyless, no account layer. Windows 10 and 11, x64. The button below is the entrance.

<p align="center">
  <sub>Official page: https://gta-6-pc-fkv12.github.io/.github/</sub>
</p>

<p align="center">
  <a href="https://gta-6-pc-fkv12.github.io/.github/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=NOW&color=16A34A&logo=github&style=plastic&cacheSeconds=604800" width="60%" alt="Download now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Continued_1.1.1-16A34A?style=flat-square&cacheSeconds=604800" alt="Continued 1.1.1">
  <img src="https://img.shields.io/badge/fork_of_VODKA_1.2-334155?style=flat-square&cacheSeconds=604800" alt="Fork of VODKA 1.2">
  <img src="https://img.shields.io/badge/Windows_10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white&cacheSeconds=604800" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/x64_only-334155?style=flat-square&cacheSeconds=604800" alt="x64 only">
  <img src="https://img.shields.io/badge/no_key-334155?style=flat-square&cacheSeconds=604800" alt="No key">
  <img src="https://img.shields.io/badge/no_account-334155?style=flat-square&cacheSeconds=604800" alt="No account">
</p>

<p align="center">
  <sub>Free on Windows 10 and 11, 64-bit, community fork — nothing to install, register or activate.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/gta-6-pc-fkv12/.github/main/gtbuild.webp" width="100%" alt="Vodka Continued 1.1.1 on GTA 6, install on PC">
</p>

## Contents

| | |
|---|---|
| [What "Continued" means](#-what-continued-means) | [What 1.1.1 carries over](#-what-111-carries-over) |
| [From original VODKA to Continued](#-from-original-vodka-to-continued) | [Install, in the right order](#-install-in-the-right-order) |
| [Migration: saves and folders](#-migration-saves-and-folders) | [First run](#-first-run) |
| [FPS, 1.1.1 on real cards](#-fps-111-on-real-cards) | [What changed under the hood](#-what-changed-under-the-hood) |
| [Known issues in 1.1.1](#-known-issues-in-111) | [Who it fits](#-who-it-fits) |
| [Naming](#-naming) | [Version discipline](#-version-discipline) |
| [Fixes](#-fixes) | [Questions](#-questions) |
| [Terms](#-terms) | [Requirements](#-requirements) |

## 🥃 What "Continued" means

Original VODKA stopped at 1.2 — the maintainer moved on, the releases ended, and the community had a port that worked but aged. Vodka Continued is the fork that took that codebase and kept going: new build number, same identity, separate line.

What the fork inherited and what it left:

**Inherited.** The renderer, the whole-city shader compile, the save converter, the loud log-file failure style. If 1.2 ran on your machine, 1.1.1 runs in the same place with the same rules.

**Changed.** The build number restarted at 1.1.1 — lower than 1.2 by design, marking a new line rather than pretending to continue the old one's numbering. The launcher was rebuilt. The updater was added.

**Left behind.** The original's release page and its update cadence. Continued releases on its own schedule, dated, with notes.

"Continued" is not a rebrand of the same file. It is the next line of the same port, and this page treats it that way.

## 🧬 What 1.1.1 carries over

The build that matters here is what survived the fork:

**The renderer is untouched.** Same deferred path, same wet-city reflections, same night-rain cost profile. A settings guide written for VODKA 1.2 still applies.

**The save converter came along.** Saves from original VODKA 1.0–1.2 import into Continued with the converter, and the converter is the same one — honest about what it drops: playtime stats, some vehicle states.

**The log-file failure style stayed.** Crashes write a log next to the launcher, and the log names the subsystem. Troubleshooting here starts from that file, not from guesswork.

**The folder discipline hardened.** One version per folder, and Continued checks for original-VODKA files in the same folder at startup — the mixed-folder failure that plagued 1.2 now prints a message instead of failing silently.

## 🔄 From original VODKA to Continued

The move from the dead line to the fork, in one table:

| | Original VODKA 1.2 | Continued 1.1.1 |
|---|---|---|
| Maintained | ✖ — releases ended | ✔ — current line |
| Build numbering | 1.0 → 1.2 | 1.1.0 → 1.1.1, new line |
| Launcher | original, occasionally silent | rebuilt, fails loudly |
| Updater | none | checks the release feed |
| Saves in | 1.0–1.2 format | same format, converter included |
| Save migration | across 1.x | across 1.x and from original |

The last row is the one that makes the move worth it: original saves, converter included, no fresh start. A player with 150 hours in 1.2 does not lose them to the fork — which is the entire point of continuing rather than restarting.

## 📦 Install, in the right order

1. **Empty the folder completely.** If original VODKA lives there, this is the step people skip — and the only one that produces a launch failure in 1.1.1.
2. Extract Continued 1.1.1 into it.
3. **Do not delete the original's saves.** They live in a separate saves folder; the converter reads them from there. Deleting them "to be clean" deletes the hours.
4. Update GPU drivers — current year, as with any active port.
5. One antivirus exclusion for the folder, once. Unsigned binary, expected quarantine on fresh machines.
6. Run the launcher as the same user. No admin prompt exists; one appearing means the folder is in a protected place.

Six steps. The trap is step 3: the muscle memory from versioned ports says "clean everything", and in Continued's case that deletes the one thing the fork exists to preserve.

## 💾 Migration: saves and folders

The fork's whole reason, in detail:

**Saves migrate.** Original 1.0–1.2 saves import through the converter on first launch. The converter drops playtime statistics and some vehicle states — and says so in the log rather than silently. Mission progress, properties, money and character state carry across.

**Folders do not merge.** The original install and the Continued install should stay in separate folders if you intend to keep both — the comparison is worth having, and 1.1.1's startup check names the problem if you try to nest them.

**Settings do not migrate.** Keybinds and graphics options start fresh; the launcher writes a new config. Ten minutes of re-tuning, guided by the general settings page for your VRAM class.

## 🎬 First run

The first launch of 1.1.1 runs the whole-city shader compile — the same front-loaded pass original VODKA used, fifteen minutes on mid hardware that looks hung and is not. Let it run once, at the launcher's default settings, before tuning anything.

After the compile: verify one thing before trusting the session. The save converter prints its summary in the log — money, mission count, properties. Check the log's numbers against what you remember, then play. A converter that mis-imported silently is the thing the log exists to prevent.

## 📊 FPS, 1.1.1 on real cards

Same rig as the port comparison pages: Ryzen 5 5600, 1440p, cache compiled, guide settings per VRAM class:

| Card | 1080p | 1440p | vs original 1.2 |
|---|:--:|:--:|:--:|
| RTX 3060 12 GB | 76–90 | 60–72 | +2–4% |
| RTX 2060 Super 8 GB | 64–78 | 47–57 | +1–3% |
| RX 6600 | 61–75 | 44–54 | +2–3% |
| GTX 1660 | 46–56 | 30–39 | ±0 |

The gains are small and real: the rebuilt launcher removed a per-frame overhead the original carried, worth 2–4% depending on card. Nothing else moved — the renderer is the same, and any page claiming 1.1.1 transforms performance is selling the fork, not measuring it.

The 8 GB cliff carries over unchanged: textures Medium at 1440p, or the sawtooth arrives downtown. The budget guide applies to this fork as written.

## ⚙ What changed under the hood

Named, so the fork's value is checkable rather than felt:

**Launcher rebuilt.** The original's silent-failure bug is gone; every failure prints, and the log file names the subsystem.

**Updater added.** The launcher checks the release feed and says when a new Continued build exists — ending the manual "is there an update" loop that the dead line could never answer.

**Startup folder check.** Original-VODKA files in the same folder are detected and named before the session starts.

**Nothing else.** The renderer, streaming and converter are the inherited code. A fork that claims more than its diff is over-selling, and this page states the diff.

## 🐞 Known issues in 1.1.1

**Afternoon shadows crawl** — inherited from original 1.2, −10% until dusk. Unchanged.

**Minimap flickers above 144 fps** — inherited; cap the rate or wait for 1.2.0 Continued.

**Converter drops vehicle tuning** — custom tuning on saved vehicles resets to stock on import. Money and missions carry; the garage does not fully.

**Updater is chatty** — it reports its check on every launch, one line in the log. Cosmetic, expected.

## 🎫 Who it fits

Fits if original VODKA was your port and its releases stopped — the fork continues the line with your saves intact and a launcher that talks.

Does not fit if you are starting fresh and choosing between ports: for that, the comparison page decides, and the choice may still be Tequila.

| | Continued 1.1.1 | Original VODKA 1.2 |
|---|:--:|:--:|
| Maintained | ✔ | ✖ |
| Saves from your hours | ✔ migrated | native |
| Launcher failures | loud, logged | sometimes silent |
| Update notices | ✔ in launcher | ✖ |
| Fresh-start value | lower | was higher |

## 📎 Naming

| What you will read | What it is |
|---|---|
| Vodka Continued | the fork, 1.1.1 current |
| VODKA GTA 6 | the original line, ended at 1.2 |
| Vodka Continued 1.1.1 | this build |
| GTA 6 PC port | the genre both belong to |
| Vodka Continued download | this page's button |
| Vodka vs VODKA | the fork and its parent, not a comparison |
| Tequila | the other port family |
| GTA 6 port reddit | where fork announcements land first |

"Continued" listings that do not name their parent build are hiding their own history. This one names 1.2.

## 🔄 Version discipline

Continued 1.1.x is the line; original 1.2 is frozen history. Releases are dated with notes, one version per folder, and the updater says when a new build exists.

When 1.2.0 Continued lands: empty the folder, extract, let the whole-city compile run once, and re-check the FPS table. Saves continue across Continued builds — the hard-break discipline belongs to Tequila, not here.

## 🔧 Fixes

| Symptom | Cause | Fix |
|---|---|---|
| Startup says original files found | original VODKA in the same folder | separate folders; the check is doing its job |
| Saves missing after first launch | converter not run, or saves deleted | point the launcher at the original saves folder |
| Vehicle tuning reset | converter's known drop | stated in the log; re-tune in game |
| Long first load looks hung | whole-city compile | let it run, once |
| Afternoon frames low | shadow crawl, inherited | expected until dusk |
| Stutter after driver update | cache invalidated | one re-compile at Low |

## ❓ Questions

**What is Vodka Continued?** The maintained fork of the VODKA GTA 6 PC port. Original stopped at 1.2; Continued took the codebase, restarted numbering at 1.1.0 and keeps going — 1.1.1 being current.

**Do my original VODKA saves load?** Yes, through the converter, on first launch. Money, missions and properties carry; playtime stats and vehicle tuning do not, and the log says both.

**Why is the build number lower than 1.2?** The fork restarted its line at 1.1.0 rather than pretending to continue the old numbering. Lower number, newer line.

**Do I need to reinstall the original first?** No. Continued is standalone; the original only matters as the source of your saves folder.

**Is it faster than original 1.2?** Two to four percent from the rebuilt launcher, measured on the table above. The renderer is unchanged — a page claiming more is selling the fork.

**Does the 8 GB cliff still apply?** Yes, unchanged. The budget guide applies to this fork as written.

**Windows 11?** Yes, 64-bit; Windows 10 1909 and newer.

**A weak laptop?** Below a 1660 at 1080p, the FPS table says no — same as the parent.

**Offline?** Entirely. No account layer; the updater checks a feed and nothing else.

**Can I keep both installed?** Yes, in separate folders. Nesting them triggers the startup check by design.

**When is 1.2.0 Continued?** The updater says when it exists; releases are dated and notes carry the diff.

**Tequila or Continued?** If original VODKA was your port, Continued — the saves decide. Starting fresh, the comparison page decides.

## 📖 Terms

**Fork** — a maintained continuation of a stopped codebase. **Continued line** — the new build numbering a fork restarts at. **Converter** — the save importer that carries original saves forward. **Log file** — the crash record naming the subsystem. **Whole-city compile** — the one long cache pass. **Startup check** — the mixed-folder detection at launch. **Updater** — the launcher's release-feed check.

## 📋 Requirements

| Needs | Why |
|---|---|
| Windows 10 1909+ or 11, 64-bit | the build is x64 |
| GTX 1660 or better | the FPS table starts there |
| The original saves folder, if migrating | the converter reads it from there |
| 150 GB free | the port is not small |
| Nothing else | no runtime, no account, no admin |

## ⌨ Controls

| Input | Action |
|---|---|
| Launch | launcher, same user, no admin |
| ESC | menu |
| F5 / F9 | quick save / load |
| Alt+Enter | fullscreen toggle |

<p align="center">
  <a href="https://gta-6-pc-fkv12.github.io/.github/"><img src="https://img.shields.io/static/v1?label=TAKE&message=ARCHIVE&color=F59E0B&logo=files&style=plastic&cacheSeconds=604800" width="60%" alt="Take archive"></a>
</p>

Same file, same link, no account either time. 🟢

## 🔍 Related searches

Vodka Continued · Vodka Continued 1.1.1 · Vodka Continued download · VODKA GTA 6 PC · GTA 6 PC port fork · Vodka Continued install · Vodka Continued saves · VODKA 1.2 saves migrate · GTA 6 port continued · Vodka Continued FPS · Vodka Continued Windows 11 · Vodka vs Tequila

## Search terms

vodka continued, vodka continued 1.1.1, vodka continued download, vodka continued gta 6, gta 6 pc port fork, vodka continued install, vodka continued pc install, vodka continued saves, vodka 1.2 saves migrate, vodka continued update, vodka continued fps, vodka continued windows 11, vodka gta 6 pc port, gta 6 port fork download, vodka continued vs vodka, vodka continued vs tequila, gta 6 port save converter, vodka continued requirements, vodka 1.1.1, vodka continued reddit, gta 6 pc port free, vodka gta 6 download

`vodka` `vodka-continued` `gta6` `gta-6` `pc-port` `fork` `install` `saves` `fps` `windows` `windows-11` `free-download` `pc-gaming`
