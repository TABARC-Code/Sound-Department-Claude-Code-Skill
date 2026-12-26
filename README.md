# Sound Department

A sound department for games and apps, shipped as a Claude Code plugin and as a single Claude skill. It interviews you about what the project needs, hunts for sound packs and music, writes short tunes and effects, makes accessible alerts, checks licences, and writes the credits and a hand-over note for whoever does the programming.

Most projects get their sound last, with a folder of downloaded clips and nobody quite sure what licence any of them carry. This moves that work to the start. It's seven skills that share two files in your project, the brief and the ledger, so the interview, the hunt, the composing and the credits all work from the same answers.

## What it does

- **Interviews** you, or another agent, and keeps the answers in `sound/brief.json`. Goals carry a "done when" test and get worked in priority order.
- **Maps** every game state against music, ambience, effects, voice, interface sounds and silence, then sorts the ideas into essential, worthwhile and ambitious.
- **Hunts** for sound packs, effects and background music, free or paid. Up to three options per need, each with a link, a price, a licence and a reason.
- **Composes** short scores and renders them to WAV and MIDI, with stems that add up to the full mix. There are thirteen synth voices, seven drum sounds and eight scales.
- **Develops** one motif into a matching set: main loop, tension loop, win, lose and a neutral moment.
- **Makes alerts** for particular people. Each alert differs by rhythm first and pitch second, and gets a vibration pattern and a caption to go with it.
- **Keeps a ledger** of every sound and its licence. A sound stays blocked until its licence is named and read, its source and price are recorded, the owner has approved it, and a copy of the licence is on file. A non-commercial or no-derivatives licence blocks it outright in a commercial project. Then it writes `CREDITS.md`, `credits.json` and a `licences/` folder.

## Requirements

- Python 3. The scripts use only the standard library, so there's nothing to install.
- `ffmpeg` and `ffprobe` on your `PATH`, only for `check`, which measures length, loudness and peaks.
- Web search, for `hunt` and `scout`. Nothing else needs it.
- Claude Code, or the Claude app if you use the single-file version.

## Install

### Claude Code

Unzip the download somewhere permanent. Claude Code reads the plugin from that folder, so leave it where it is.

```
/plugin marketplace add /full/path/to/sound-department-plugin
/plugin install sound-department@tabarc-sound
```

Restart Claude Code afterwards. The marketplace name, `tabarc-sound`, comes from `.claude-plugin/marketplace.json`.

### Claude app

The app takes one file, which you build from the plugin folder:

```
cd sound-department-plugin/plugins/sound-department
python3 scripts/build_skill.py
```

That writes `dist/sound-department.skill`. Upload it in your skills settings. The app version holds the seven skills only, so there are no slash commands and no subagents. Ask in plain words instead.

## First run

In Claude Code, open your project and run:

```
/sound-department:start
```

It creates a `sound/` folder and asks the first question. Running the brief script by hand on a new project shows what it writes:

```text
made sound/brief.json
ask type: What is it: game, app, tool, tabletop companion? Which genre?
no open goals
```

Pick a depth before the interview starts. `quick` asks seven questions and suits one sound or a small app. `standard` asks fourteen and is the default. `full` asks twenty, for when people will be hired or money will be spent.

Answers are marked as stated, observed or a guess, so you can see which ones the department took from you and which it worked out for itself.

## Commands

All commands start with `/sound-department:`.

| Command | What it does |
|---|---|
| `start` | Start or resume the sound department on this project |
| `interview` | Interview me about my game or app and record the sound brief |
| `interview-agent` | Interview another agent about the project |
| `brief` | Show the sound brief, its gaps and open goals |
| `goal` | Work the next sound goal, or add one |
| `hunt` | Hunt for sound packs, effects or music that suit this project |
| `scout` | Look up a sound fact, licence or platform rule |
| `compose` | Write or develop music for the project |
| `develop` | Grow one motif into a matching set: main, tension, win, lose and a neutral moment |
| `alerts` | Make accessible ringtones and alerts |
| `check` | Check audio files and the cue sheet |
| `listen` | Make a listening page, or record what I thought of the sounds |
| `credits` | Check licences and write the credits |
| `handover` | Write the instructions for the programmer |

## Agents

| Agent | Use it to |
|---|---|
| `sound-interviewer` | Question the owner, or another agent, about the project's sound needs |
| `sound-researcher` | Hunt for packs, music, facts and licences without filling the main conversation |
| `sound-composer` | Write and render music or effects from a confirmed brief |

## Usage

### Searching the tracker

The resource tracker holds 44 rows: the original 34 and 10 added for music and paid stores. From the plugin folder, the search script takes words and filters:

```text
python3 skills/free-resources/scripts/find.py rain --free
```

```text
Fits, going by the tracker:
  S02 Freesound | https://freesound.org | Per clip (CC0, CC BY and others) | ...
```

The filters are `--category`, `--commercial`, `--no-credit`, `--free` and `--paid`. Each row shows how far it has been checked.

### Listening before you decide

Run `/sound-department:listen` to make `sound/listen.html`. Open it in a browser, play each sound, mark it keep or change, and say why. Then run the same command again and copy your notes back. The page also has an eyes-shut test, which shows which alerts get confused with each other.

### Credits and the hand-over

`/sound-department:credits` checks every licence in the ledger and writes the credits. `/sound-department:handover` writes the numbered steps for the programmer, with the most blocking step first.

## Configuration

There's no settings file. The depth and the owner's name live in `sound/brief.json`.

If you change the depth after the owner has said yes, the yes goes stale. The brief keeps a digest of the answers and the level, and anything that changes them marks the earlier yes as stale until someone confirms again.

## Project layout

The plugin itself:

```text
sound-department-plugin/
├── .claude-plugin/
│   └── marketplace.json      marketplace listing for Claude Code
├── plugins/
│   └── sound-department/     the plugin
│       ├── .claude-plugin/   plugin manifest
│       ├── agents/           three subagents
│       ├── claude-skill/     source for the Claude app bundle
│       ├── commands/         fourteen slash commands
│       ├── scripts/          builds the .skill file
│       ├── skills/           the seven skills
│       ├── DESCRIPTION.md
│       └── README.md
├── CAPABILITIES.md           feature fact sheet
├── LICENSE
└── README.md                 this file
```

Each skill folder holds a `SKILL.md` for the instructions, a `scripts/` folder where it has code, and sometimes a `references/` folder.

The plugin creates these in your project, all under `sound/`. They don't exist until the department has run.

- `brief.json`: the brief and its goals, shared by every part.
- `assets.json`: the ledger of sounds and their licences.
- `audio-map.md`: game states mapped to sounds.
- `cues.csv`: the cue sheet.
- `scores/`: the text scores the composer writes.
- `out/`: renders.
- `packs/`: sound packs.
- `credits/`: credits and licence copies.
- `listen.html`: the listening page.
- `HANDOVER.md`: instructions for the programmer.

## Security

This is an AI system: it's a Claude plugin and skill, and Claude does the reasoning, the writing and the searching. Here's what that part does and touches.

- **What Claude reads:** the brief, the ledger, your score files and whatever you paste into the conversation.
- **What goes out:** web searches, which Claude runs when you ask it to hunt or look something up. The Python scripts don't open network connections. `credits.py` only parses URLs.
- **What it never does alone:** buy anything, sign up for anything, or download anything without your yes.
- **What the yes means:** the brief records a name you give. The scripts can't tell who is typing, so a yes is a record, not proof of identity.
- **What it deletes:** almost nothing. The one delete in the code removes a MIDI file that the alerts script has just written, because nobody needs MIDI for a beep.
- **Where it writes:** into `sound/` in your project, and to any folder you name on the command line.

> [!CAUTION]
> The alerts aren't for smoke, medical or emergency alarms.

## Known limitations

- It can't hear-ish in regards perrfection. A person has to judge every sound, which is what the listening page is for.
- The renderer is a synth, not a recorded orchestra. Music sounds like a sketch, because it is one.
- It reads licences carefully, but it isn't a lawyer. The licence checks are only as good as what was recorded about each sound.
- The added music and paid sources come from search summaries. Check their terms on the sites themselves.
- The music is made from text scores that Claude writes, rendered by the plugin's own synth. Some stores ask you to declare AI-generated material, and the plugin doesn't do that for you.
- The alert checks flag lookalike rhythms and pitches outside a person's range, but they can't say how a particular person hears the result. The `low` profile uses a square wave on 520 Hz because high pitches get missed.

## Development notes

The Python is plain standard library, which keeps the install to a folder copy. Each script's docstring gives its usage, and each command file says what it does in one line of frontmatter.

The app bundle is built from `claude-skill/SKILL.md` and the `skills/` folder. Commands and agents don't go in the bundle, because the app has neither.

## Licence

MIT. See [LICENSE](LICENSE). The licence file credits Affaan Mustafa for the original work, alongside the 2026 copyright to TABARC-Code. Keep both lines if you copy or fork the code.
