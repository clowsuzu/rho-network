# Rho Network

Your Obsidian vault as a living 3D star system. Each top folder is an orbit, each note a planet, and the links between notes the faint lines across the sky.

![Rho Network: a vault as a star system](hero.png)

[Buy me a coffee](https://buymeacoffee.com/rhonetwork) if it earns its place in your vault.

## Install

In Obsidian: Settings > Community plugins > Browse, search for **Rho Network**, Install, then Enable. The first time it's on, the map opens by itself. After that, open it from the globe icon in the ribbon (if the ribbon is hidden, as newer Obsidian versions do in a new vault, a globe sits in the status bar at the bottom right instead; on a phone it's in the menu button at the bottom right; on a tablet, switch the ribbon on under Settings > Appearance), the command palette ("Rho Network: Open") or the **Open Rho Network** button in its settings. It opens in a tab of its own: it doesn't replace Obsidian's graph view, which stays as it was.

By hand: put `main.js`, `manifest.json` and `styles.css` from the latest release into `<your vault>/.obsidian/plugins/rho-network/`, then switch it on.

Works on desktop, phones and tablets. On touch: drag to orbit, pinch to zoom, tap to read, hold for the menu.

## What it does

- **See your vault.** A globe in the middle, one orbit per top folder, a planet per note. Notes you open often shine brighter.
- **Read and write in it.** Click a planet and the note opens in a glass panel over the map. Press EDIT to write in it.
- **Find things.** Press `/` to search. After three letters it also lists notes that mention what you typed.
- **Never lose your place.** Notes with unticked tasks glow and the last three sit in an Open notes strip. Notes with a due date are listed bottom right, soonest first.
- **Sit back.** Press A and the camera drifts through the system on its own. Press T to watch your vault grow in the order you made it.
- **Share it.** Press Y (or CLIP at the bottom of the map; on a phone or tablet, CLIP in the **?** sheet) to record a 10-second video of the whole map at your screen's shape: it pulls out of the globe as your vault grows, turns, and ends on how many notes you have, with no note names and no sound, plus a still image. Both go into a "Rho Network exports" folder in your vault.
- **Help your own AI find its way (optional, off by default).** Switch on **AI map** and the plugin keeps one plain note, `AI Map.md`, at the top of your vault: a map of your notes (names, links, headings, tags, sizes and dates, never what your notes say) for an AI assistant *you* point at your vault, so it opens fewer notes and spends fewer tokens. Rho Network has no AI in it and never sends your notes or the map anywhere. See [Privacy](#privacy) for what stays out.

![A note open on top of the map](note-open.png)

![The Open notes strip and the due date list](open-notes-and-due-dates.png)

### Due dates

Give a note a property called `due`, `deadline`, `due-date`, `dueDate` or `due_date`, or put a date on a task line: `📅 2026-11-03` or `[due:: 2026-11-03]`. Ticking the task, or `done: true` / `status: done`, takes it off the list.

### Is the AI map working?

- **Look under the switch.** In Settings > AI, a quiet line under **AI map** reads like "● Up to date · 142 notes mapped, 18 kept out · updated 14:02". That's whether the map has caught up with your notes, how many are in it, how many stayed out (the folders under **Kept out of the AI map** and notes with `ai-map: false`), and when it last changed. After an edit it says "Updating shortly" and catches up within about a minute. If something stops it, the line says what.
- **Read it yourself.** `AI Map.md` is a plain note at the top of your vault, so what you see is exactly what your AI gets.
- **Ask your AI.** Press **Copy** next to "Tell your AI about it", paste the line into your AI's instructions (a `CLAUDE.md`, an `AGENTS.md`, a chat's custom instructions), then ask it which file it read first. If it says `AI Map.md`, it's working.

## Themes

Deep space, Dusk, Ember and Paper (the light one), plus six planet colour sets: Sand, Black & white, Dusk, Christmas, Age and Classic.

![Ember](theme-ember.png)

![Dusk](theme-dusk.png)

![Paper](theme-paper.png)

## Settings

Settings > Rho Network, or the gear on the map. Both show the same single list in six parts: the names at the top glide to their part, and the search box finds any setting by name.

- **System:** planet colours, planet and globe size, glow, ring spacing and tilt, orbit brightness, link lines, the second belt and the big vault look.
- **Sky:** theme, darkness, ambient glow, the dark rim, stars, supernovas and the black hole.
- **Motion:** spin, rocket boost and the tour.
- **Map:** grouping, excluded folders, ring names, names near the mouse, the key hints, the viewing spot, the keys sheet, quality and update alerts.
- **Notes:** open notes and due date notes.
- **AI:** the AI map switch, the folders kept out of it, and buttons to write it now or copy a line that tells your AI about it.
- **What it can do** lists the features in one place, **Open Rho Network** opens the map, and **Show the welcome again** brings the first-run tour back.

Updating keeps your settings as you left them.

## Controls

| Key | What it does |
|---|---|
| Scroll | Zoom |
| Drag | Spin the system |
| Double-click | Back to the start view |
| Click a planet | Open its note |
| `/` | Search |
| G | Next grouping |
| A | Tour |
| O | Look mode (just the sky) |
| T | Time-lapse |
| Y | Record a 10 s clip (Y or Esc again cancels it) |
| Backspace | Out of an orbit |
| Esc | Close / stop |

The **?** in the top bar opens a short sheet with all of this, and a four-step welcome shows once per vault the first time you open the map.

## Pairs well with

**Rho Zero**, a dark theme in the same sand and charcoal. Settings > Appearance > Themes > Manage, search for Rho Zero.

## Disclosures

- **Network use:** once a day it asks GitHub (api.github.com) which version of Rho Network is the newest, so the map can tell you once when an update is out. Nothing about you or your vault is sent. Update alerts in the settings turns it off.
- **Support card:** after a few days of use, a small support card can show inside the Network view, twice at most and a month apart. Once you open the link or pick "Don't ask again", it never comes back. Nothing is tracked or sent anywhere.

## Privacy

Rho Network has no telemetry and loads no code, ads or images from anywhere else. Its only network request is the daily update check above; everything else happens inside Obsidian, on your machine.

- **Your vault's files:** it reads the list of notes, their dates, tasks and due dates, and Obsidian's link cache to draw the map; the search suggestions read the text of your notes. It writes to a note only when you type in the note box with EDIT on, and it adds files only when you record a clip (the video and the still go into a "Rho Network exports" folder and nothing is overwritten) or switch on AI map (one note, `AI Map.md`, at the top of the vault).
- **The AI map (off unless you switch it on):** made on your machine from Obsidian's own index: note names, links, headings with the line each starts at, tags, sizes and dates. Never the text of your notes, frontmatter descriptions included. Rho Network contains no AI and sends the map nowhere; only an AI tool you run on your vault yourself reads it. Left out: excluded folders, Obsidian's own Excluded files (Settings > Files and links), the folders in **Kept out of the AI map**, and any note with `ai-map: false` in its properties. Switching AI map off deletes the note the way Obsidian deletes files. If you sync, share or publish your whole vault folder, `AI Map.md` goes with it like any note, and it lists your note names: leave it out there the way you would a private note.
- **Local storage:** a little state of its own, kept per vault: how often notes are opened, the sky's stars and supernova remnants, the notes you dropped from the Open notes strip, when the next visitor passes through, whether the card column is tucked, whether EDIT is on, and the support card's few counters (how many days the map was opened, how often the card showed, whether you answered it).
- **The black hole's graveyard:** the name, folder path and time of up to 2,000 deleted notes, kept in local storage so the graveyard can list them. The notes' text isn't kept.
- **The clipboard:** written to only when you click something marked to be copied. It never reads it.

It also keeps a spare copy of its settings in your vault's config folder, so an update that replaces the plugin folder doesn't lose them.

## Support

Bug reports and ideas are welcome in the [issues](https://github.com/clowsuzu/rho-network/issues). Or [buy me a coffee](https://buymeacoffee.com/rhonetwork).

Built with AI assistance (Claude); designed, directed and tested by Clowsuzu.

## Licence

[PolyForm Strict 1.0.0](https://polyformproject.org/licenses/strict/1.0.0), see [LICENSE](LICENSE). Free to use for yourself and for any other noncommercial purpose. Selling it, passing copies on and publishing changed versions are not allowed.
