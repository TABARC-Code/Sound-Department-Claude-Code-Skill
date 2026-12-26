# Sound Department: project description

## The short version

A sound department for games and apps, built as a plugin that copies the shape of a real one. There's an interviewer, a scout, a composer, an accessibility person and a credits clerk, with a maestro deciding who does what. They share two files in the project, not a conversation, and they send problems back to each other as well as forward. Most of the design follows from that.

## The problem

Sound goes wrong in predictable ways. Nobody writes down what the game should sound like. Clips get downloaded with no note of the licence. Music arrives late and gets bolted on. The programmer receives a folder and no instructions.

The plugin takes on the decisions and the paperwork. It doesn't do the mixing, and it can't hear, so the person judging the sound is still a person.

## The approach

Two files carry the state: `sound/brief.json` for the brief and goals, and `sound/assets.json` for the ledger. The conversation is treated as disposable. The programmer reads the files, so the files are what has to be right.

The interview runs before the work. The brief holds goals, each with a "done when" test, and a goal that is waiting for someone to listen is marked `needs-ears`, not `done`. That's the distinction that stops a sound being counted as finished when nobody has heard it.

The yes on the brief is recorded with a digest of the answers and the level. Change either and the earlier yes is reported as stale until it's confirmed again.

Licences are enforced in code, not left to a checklist. `credits.py` refuses to clear a sound until its licence is named and read, its source and price are recorded, the owner has approved it, and a copy of the licence is on file.

Music is a text score rendered by Python. A score is plain text, so it can be read, diffed and edited by hand. The cost is that the output sounds like a synth.

## Architecture

| Part | Count | Role |
|---|---|---|
| Skills | 7 | The working parts: maestro, interview, scout, credits, tracker, composer, alerts |
| Commands | 14 | Slash commands that call into the skills |
| Agents | 3 | Subagents for interviewing, researching and composing, each in its own context |
| Scripts | 12 Python files | Brief, search, licence ledger, composer, alerts, audio measurement, listening page |

The maestro, `game-audio-maestro`, decides which part does a job. The parts write their outputs into `sound/`, and the credits part reads what the others have produced and writes the end-of-project files.

The app bundle is built from `claude-skill/SKILL.md` and the `skills/` folder. Commands and agents are left out, because the app has neither.

## Data and control flow

```text
interview > brief.json > maestro > scout / composer / alerts > assets.json > credits > CREDITS.md, HANDOVER.md
```

The parts are meant to pass problems back as well as forward. The maestro's guide says so, and the shared brief is where the problem gets recorded.

## Design decisions

**Standard library only.** The scripts say so in their own docstrings and the code keeps to it, so the install is a folder copy. The one outside tool is `ffmpeg`, and it's needed only to measure audio files.

**The yes is a record, not an identity check.** `brief.py` can't tell who is typing, so it stores the name it's given. The plugin says this in its own documentation, and the guard it provides is against carelessness, not against someone lying to it.

**Hunting never spends money or makes accounts.** Buying, signing up and downloading all need a yes from the owner, because each one commits the project to something.

**Alerts are told apart by rhythm first and pitch second.** That's the accessible-sound guide's stated design. For the `low` profile, the guide's table gives the reason: high pitches get missed, so the profile uses a square wave on 520 Hz.

**The app bundle is one file.** A `.skill` file is built by `scripts/build_skill.py`. It holds the seven skills, and the commands and agents stay in the Claude Code plugin.

## Trust and boundaries

The plugin owns the files under `sound/`. It writes its outputs there and to any folder named on the command line.

The scripts open no network connections. `credits.py` imports the URL parser, but only to read addresses it's given. Web search is run by Claude, not by the plugin, so anything fetched from the web passes through Claude's tools and not through the plugin's code.

The owner owns the decisions that cost money or create accounts, and the brief records when they said yes. The code has no credential handling.

The one deletion in the code removes a MIDI file that the alerts script has just written for a beep.

## Current state

Working, as far as the code and the guides show:

- The interview brief: starting a brief, recording answers and goals, and reporting the next gap. The brief script prints the output shown in the README when run on a new project.
- The tracker search, which filters the resource list by word and by the commercial, credit, free and paid flags.
- The ledger and credits writer, with the licence blocks listed above.
- The alert, composer and develop scripts, as the guides and docstrings describe them.

Partial or outside the code's own reach:

- Judging how a sound sounds is left to a person, through the listening page.
- The paid and music sources in the tracker come from search summaries, and the terms on each site need checking by a person.

The author marks nothing as experimental or planned.

## Operational notes

The plugin runs inside Claude Code or the Claude app. Under Claude Code, the commands run the scripts for you. In the app, the seven skills are available and the work is asked for in plain words.

Scripts take their paths on the command line, and the guides ask for full paths.

The depth of the interview is set once and stored in the brief. It can be changed later, but changing it stales any yes already given.

## Limitations and awkward bits

The ledger is only as good as what goes into it. A licence that nobody has read will block the sound, but a wrong entry that nobody checks will clear it.

The composer is a synth, so the tunes are sketches. Its voices, strings and piano included, are synthesised rather than recorded, so they sound like a synth and not like a player.

The alert checks cover lookalike rhythms and pitches outside a person's range. They don't say how that person hears the result.

The interview has twenty questions at its deepest, which sounds a lot until you've bought the wrong pack.

The plugin folder carries two READMEs. The root one is the entry point on GitHub, and the one inside `plugins/sound-department/` is the plugin's own notes, which overlap with it.
