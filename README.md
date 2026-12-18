# Edict Forty-Four

A records clerk decides which families the state counts.

![Edict Forty-Four key art: a framed portrait of a saluting officer on a stained wall, the title, and "Coming to Steam"](docs/media/edict-forty-four-poster.jpg)

![Gameplay: a clerk at a booth window reads a woman's papers, opens the government code book and brings the stamp holder down onto a file](docs/media/edict-forty-four-trailer.gif)

<p>
  <img src="docs/media/clerks-desk.jpg" width="49%" alt="The clerk's desk on day 20: a woman at the window, her ration book, registry card and identity card laid out, and the interview questions on the left">
  <img src="docs/media/code-book.jpg" width="49%" alt="The government code book open on its State page, with tabs for the window, the code, papers, marks, districts and penalties">
</p>
<p>
  <img src="docs/media/stamp-holder.jpg" width="49%" alt="The stamp holder, with a red and a green stamp, lowered onto a registry card">
  <img src="docs/media/sealed-file.jpg" width="49%" alt="A sealed file with the approved mark, and a printed citation slip hanging from the machine at the top right">
</p>
<p>
  <img src="docs/media/interview-at-the-window.jpg" width="49%" alt="A woman in a headscarf at the window says her book has her family down by one child, with her registry card on the desk">
</p>

## About the game

Edict Forty-Four is a narrative document-inspection game set in the fictional Socialist Republic of Davora. You are a district population-records clerk. Citizens come to your window with a request and a handful of papers. You ask them questions, read the papers against each other and against the Code in force that morning, and bring a stamp down: approve or deny. The same paperwork that feeds a family can be the paperwork that punishes it, and the Code gets stricter as the days go on. The game runs for 44 days, and what you stamp comes back in the morning paper.

Status: Coming to Steam.

## How it's built

The game is written in GDScript on Godot 4, with the GL Compatibility renderer and a 1280×720 pixel-art viewport that scales up to 4K windows. Everything is made of scenes and scripts. The project is split into four top-level folders: `scenes/` for what is on screen, `autoload/` for the systems that live for the whole run, `data/` for the rules, document and story definitions, and `tests/` for the checks.

### Architecture

Thirteen autoload singletons carry the game's state and services, and the scenes only draw and react. They fall into four groups:

- **Services:** fonts, settings, audio, UI helpers and gamepad input.
- **Run state:** the player's money, quota, citations, household and posting, kept in one place, plus a second singleton for the story.
- **Content:** the citizen generator, the document factory, the portrait assembler, the authored day script and the morning newspaper.
- **Rules:** the rule engine.

The `scenes/` folder is organised by area. There is the booth itself and its desk, the street outside the window, the cutscene stages, the menus and the interface overlays. Plain data modules in `data/` describe documents, requests, citizens, endings, keepsakes and the Code, and they hold no behaviour beyond small helpers.

### Documents and rules

A paper is a small resource: a type and a bag of printed fields. There are 11 document types and 5 request types. The document factory draws each one at run time onto one of four kinds of paper stock (sheet, slip, identity card, booklet) and lays the citizen's details on top, so one template gives any number of different papers. The papers can be picked up, dragged around the desk and laid next to each other.

The Code is data. It is a table of 15 rows, each with the day it takes effect, the memo that announces it, the check it makes possible, the requests it applies to, the wording on a citation slip and the line printed in the code book. Rows switch on between day 1 and day 34. To add a rule you add a row.

The rule engine grades a case by reading the papers. It does not trust the generator. When the player stamps, the game compares the stamp with the one the engine derives. A wrong approval prints a citation, and a wrong refusal is logged as a grievance. Each case adds its pay to the day's tally whether or not the stamp was right. At the shutter the tally is banked, less a fine for each citation and each grievance. A rule that is not yet in force is not in the day's list, so its check never runs, and a citizen can never be refused over something the player was never taught. A few rules read the state of the world rather than the paper: a daily allowance, a quota floor, a district under restrictions. Those are announced in a memo and cannot be found by reading.

### Narrative layer

The authored schedule decides who comes to the window on which day. It places named characters, tutorial cases, memos, alerts and the short scenes that open and close a day, and builds them on top of the same documents the random citizens use. A story-state singleton records how the clerk treated each named character and keeps a set of choice axes and flags. Hidden roles are seeded onto a few citizens, so a case that looks ordinary can have a consequence.

The morning newspaper closes the loop. Its lead story changes every day, and its district column answers what was stamped the day before. At night the clerk handles the day's difficult files in a drawer. On day 44 an evaluator picks one of six endings. It uses a precedence of gates that describe how the player worked, not a score, and two of the endings can end the run earlier. Ending text is authored as a sequence of quiet cards.

### Saves

A run is saved to a numbered slot, up to 12 of them, as a plain, versioned config file. Each write goes to a temporary file first, the last good file is kept as a backup, and the temporary file is then renamed into place. On load, the game takes the freshest copy that reads, so a crash during a save never loses the run. A checkpoint is also taken during a shift, so Continue puts the player back on the case they were on. The automated checks write to a separate folder and never touch a real slot.

### Localisation

The game is written in English. Prose lives in authored data and not in scene layouts: memos, newspaper stories, endings and dialogue sit in the `data/` and `autoload/` folders. The in-world papers use invented, Romance-flavoured form titles. There are no translation tables yet.

### Mouse and controller input

The mouse is the original way to play: lift a paper, drag it, pick a question, bring the stamp holder down. A controller works too, with two schemes the player chooses between in Settings.

- **Focus mode** (the default): there is no pointer. A highlight snaps between the real things on the screen, and face buttons confirm, approve or deny. The shoulder buttons slide out the stamp tray and cycle between papers.
- **Free pointer:** the stick drives a cursor that sends the same events a mouse does, so every mouse handler works as it is. A fine-aim button slows it for precise stamping.

The game works out the controller family (Xbox, PlayStation, Nintendo or generic) and draws the matching button glyphs. It hands control back to the mouse the moment the mouse moves. Settings also cover window mode (windowed, borderless, fullscreen), five 16:9 window sizes, integer scaling that keeps pixel art crisp, choice of monitor, vsync and a frame cap.

### Build and export

The export presets target Windows, macOS and Linux desktops, so the game ships as a desktop build. Data files that are read as JSON at run time are listed in the preset's include filters, because an export only packs imported resources, and fonts are loaded from their imported form for the same reason. The checks in `tests/` are standalone scripts that boot the engine from the command line and report pass or fail. There are 220 of them, covering rendering, input, rules, saves and the story.

```mermaid
flowchart TD
    A[Morning: newspaper and memo] --> B[Next citizen at the window]
    B --> C[Interview and read the papers]
    C --> D{Stamp: approve or deny}
    D --> E[Rule engine derives the right stamp from the papers and the Code in force]
    E --> F[Stamp compared with the right one: a mistake prints a citation or a grievance]
    F --> G[Case pay added to the day's tally]
    G --> H{More citizens?}
    H -->|Yes| B
    H -->|No| I[Shutter down: pay banked less the day's fines, then night files, rent, household, quota]
    I --> J[Autosave]
    J --> K{Day 44?}
    K -->|No| A
    K -->|Yes| L[Ending chosen from how the clerk worked]
```

The game's source is private. © 2026 Redjon Mezani. All rights reserved.
