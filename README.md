# Ableton Live Agent Skill

![Ableton Live agent skill: Clips + Arrangement, Sound + Mixing, Push + Automation](.github/readme-banner.png)

Gives Claude Code, Codex and other coding agents the Ableton Live 12 manual as 492 topic pages, so they can answer with the control names, device parameters and steps Live uses for clips, warping, MIDI, mixing, devices, Max for Live and Push.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\ableton-live` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-ableton-live --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `ableton-live`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-ableton-live "$env:DEVSKILLS\ableton-live"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill ableton-live --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\ableton-live" -Target "$env:DEVSKILLS\ableton-live"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\ableton-live" -Target "$env:DEVSKILLS\ableton-live"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/ableton-live` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-ableton-live --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `ableton-live`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-ableton-live "$DEVSKILLS/ableton-live"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill ableton-live --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/ableton-live" ~/.claude/skills/ableton-live
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/ableton-live" ~/.agents/skills/ableton-live
```

</details>

## Use

Ask your agent about Ableton Live as usual; it loads the skill when a task matches. You can also call it by name with `/ableton-live` in Claude Code or `$ableton-live` in Codex.

- "How do Chance A and Chance B decide which Follow Action fires in Live 12?"
- "Which warp mode suits a drum loop, and what does its Preserve setting do?"
- "How do I duck background music under a voiceover with Compressor's sidechain?"
- "Which stems does Live 12's stem separation create, and does it need an internet connection?"

## What's inside

| Area | Pages | Covers |
| --- | ---: | --- |
| [Getting started and navigation](references/topics-getting-started-and-navigation.json) | 33 | Setup, views, shortcuts and accessibility |
| [Browser and project files](references/topics-browser-and-project-files.json) | 34 | Sounds, Packs, libraries, Live Sets and project files |
| [Arrangement and clip performance](references/arrangement-and-clip-performance-index.md) | 21 | Arrangement timeline, Session clips, launch settings and Follow Actions |
| [Audio clips and editing](references/topics-audio-clips-and-editing.json) | 33 | Audio clip editing, warping, stem separation and video |
| [MIDI notes and expression](references/topics-midi-notes-and-expression.json) | 56 | Note editing, MIDI Tools, MIDI effects, MPE, groove and tuning |
| [Recording, routing, and mixing](references/recording-routing-and-mixing-index.md) | 32 | Recording, audio and MIDI routing, comping and mixing |
| [Devices, racks, and plug-ins](references/devices-racks-and-plug-ins-index.md) | 27 | Devices, plug-ins, Racks and Macro Controls |
| [Automation and modulation](references/automation-and-modulation-index.md) | 15 | Automation recording and editing, clip envelopes and modulation |
| [Audio effects](references/topics-audio-effects.json) | 74 | Built-in audio effects and their controls |
| [Instruments and sound design](references/topics-instruments-and-sound-design.json) | 71 | Built-in instruments, synthesizers and samplers |
| [Max for Live](references/topics-max-for-live.json) | 14 | Max for Live setup, devices and MIDI Tools |
| [Controllers and synchronization](references/topics-controllers-and-synchronization.json) | 20 | Controller mapping, Link and MIDI sync |
| [Push 1](references/push-1-index.md) | 20 | Playing, sequencing, recording and control with Push 1 |
| [Push 2](references/push-2-index.md) | 29 | Playing, sequencing, sample editing and control with Push 2 |
| [Performance and signal integrity](references/topics-performance-and-signal-integrity.json) | 13 | CPU load, dropouts, signal changes, MIDI latency and jitter |

Every page follows the Live 12 manual. The [reference index](references/INDEX.md) lists each area with the tasks it answers.

## When agents load this skill

Use for Ableton Live 12 (the DAW): Arrangement and Session views, clips and Clip View, warping and tempo, MIDI and MPE editing, MIDI tools, audio-to-MIDI, comping, stem separation, recording, routing and I/O, mixing, automation and clip envelopes, instrument/drum/effect racks, browser and file management, built-in instruments and effects, Max for Live, Push 1 and 2, Link, tuning systems, shortcuts and accessibility. Not for other DAWs.

## The work behind the references

The Live manual material is interpreted into topic references and task-oriented catalogs. Editing retained device parameters, units and control names while repairing identified keyboard-label and list-boundary defects, making those details usable without loading the entire manual.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a page that is wrong or out of date and the Live manual section it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://www.ableton.com/en/live-manual/12/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
