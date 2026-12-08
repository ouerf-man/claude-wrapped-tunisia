# Claude Wrapped: Tunisian edition 🇹🇳

Your year with Claude, told like Spotify Wrapped, in Tunisian Derja and Tunisian colours. Type `/claude-wrapped` in Claude Code and it turns your claude.ai data export and the Claude Code history on your computer into a story: your hours, top model, most-played skills, your biggest day, the receipts and your Claude personality, with an oud and darbuka soundtrack and a share card at the end.

A Tunisian remix of [nateherkai/claude-wrapped](https://github.com/nateherkai/claude-wrapped). An unofficial fan project, not affiliated with Anthropic or Spotify.

![Claude Wrapped Tunisian edition: cover, hours, top model, biggest day, personality and the share card](docs/hero.jpg)

## What's Tunisian about it

- **Derja everywhere.** Every slide is written in Tunisian Derja in Latin letters: "3aslema", "Yalla nebdew", "7allit Claude 214 nhar hal 3am", "El fatoura elli ma kholastech". Months and days are in Tunisian, and the clock uses 24-hour time.
- **Painted backgrounds.** The big moments sit on Tunisian scenes: kallaline tiles under a horseshoe arch, a Gafsa margoum carpet, Tozeur brick patterns, a bougainvillea wall, Nabeul ceramics, olive branches, Sidi Bou Said, a medina night with lanterns, and a sticker sheet of chechia, harissa, khamsa and bambalouni. Text always sits in the calm part of the picture. Slides full of charts stay on plain colours, Spotify style.
- **The colours.** Flag red, Sidi Bou Said blue, harissa, bougainvillea, Sahara sand, Djerba turquoise, olive, saffron and dark medina blue.
- **The motifs.** On the plain slides: a blue Sidi Bou Said door, the flag, jasmine, khamsa, 8-point stars, a zellige pattern and a carpet frieze along the bottom.
- **The soundtrack.** An oud plays a hijaz melody over a maqsoum darbuka groove (doum, tek), all generated live in the browser. Reveals get an oud strum, and build-ups get an oud run up the scale.
- **Personalities in Derja.** El Mohandes, El Sahhar, El Patron, El Livreur, El Sanay3i, El Kateb, El Inspecteur, El Rahhal and more.
- **The value slide in dinars too.** The API-price estimate also shows an approximate figure in DT.

## What you'll get

Up to 26 full-screen slides you tap through like a story. These screenshots use the built-in sample data from a made-up user, so yours will show your own numbers.

| | | | |
|:---:|:---:|:---:|:---:|
| <img src="docs/cover.jpg" width="180" alt="Cover"> | <img src="docs/intro.jpg" width="180" alt="Intro on a margoum carpet"> | <img src="docs/days.jpg" width="180" alt="Days active on Tozeur bricks"> | <img src="docs/calendar.jpg" width="180" alt="Twelve calendars"> |
| Cover | Intro | Dima 7adher | El calendrier |
| <img src="docs/hours.jpg" width="180" alt="Hours on a bougainvillea wall"> | <img src="docs/words.jpg" width="180" alt="Prompts and words on Nabeul ceramic"> | <img src="docs/model-tease.jpg" width="180" alt="Teaser in Sidi Bou Said"> | <img src="docs/top-model.jpg" width="180" alt="Top model"> |
| 3addit X se3a | El 7ki | Teaser | El model el awel |
| <img src="docs/model-rank.jpg" width="180" alt="Model ranking"> | <img src="docs/projects.jpg" width="180" alt="Top projects"> | <img src="docs/skills.jpg" width="180" alt="Skills on olive branches"> | <img src="docs/big-day.jpg" width="180" alt="Biggest day on a margoum carpet"> |
| Ba9i el équipe | A7sen projets | 3al répétition | A kbar nhar |
| <img src="docs/receipts.jpg" width="180" alt="The receipts"> | <img src="docs/clock.jpg" width="180" alt="Claude clock"> | <img src="docs/persona-tease.jpg" width="180" alt="Teaser in the medina at night"> | <img src="docs/personality.jpg" width="180" alt="Claude personality"> |
| El 7sebet | Se3et Claude | Teaser | Chakhsiyet Claude |

At the end you get a 1080x1920 share card in four colours: flag red, Sidi Bou Said blue, night and whitewash. It leaves out your prompts and project names, so it's safe to post.

| | | | |
|:---:|:---:|:---:|:---:|
| <img src="docs/card-1.jpg" width="180" alt="Share card, flag red"> | <img src="docs/card-2.jpg" width="180" alt="Share card, Sidi Bou Said blue"> | <img src="docs/card-3.jpg" width="180" alt="Share card, night"> | <img src="docs/card-4.jpg" width="180" alt="Share card, whitewash"> |

## Install

You need [Claude Code](https://claude.com/claude-code) and Node 18 or newer (`node --version`; get it at [nodejs.org](https://nodejs.org)).

**Easiest:** open Claude Code and paste this:

```
Install the skill from https://github.com/ouerf-man/claude-wrapped-tunisia into my ~/.claude/skills/claude-wrapped folder
```

**Or do it yourself:**

Mac or Linux:

```bash
git clone https://github.com/ouerf-man/claude-wrapped-tunisia ~/.claude/skills/claude-wrapped
```

Windows (PowerShell):

```powershell
git clone https://github.com/ouerf-man/claude-wrapped-tunisia "$env:USERPROFILE\.claude\skills\claude-wrapped"
```

## Run

### 1. Export your year from claude.ai

claude.ai keeps your chat history, so the export covers the whole year and every computer you used, including old work machines.

1. Open [claude.ai > Settings > Privacy > Export data](https://claude.ai/new#settings/data-privacy-controls/export-data). It can't be done from the phone apps. On Team and Enterprise plans an owner may need to allow exports first.
2. Under "Conversations from", choose **Custom**, from **January 1** to **today**, and click **Export**.
3. Anthropic emails you a download link. It expires after 24 hours, so download right away. Newer exports come as a `manifest-*.json` that lists several zips, each with its own link: you only need `conversations-000.zip` (and `projects-000.zip` for your Projects count). Save them in the same folder as the manifest. You don't need to unzip anything.

### 2. Build your Wrapped

Start a new Claude Code chat and type:

```
/claude-wrapped
```

Claude finds the export in your Downloads folder, checks it with you, adds the Claude Code history on this computer, builds the page and opens it in your browser. Turn the sound on and tap through. At the end, pick a colour and save your card.

You can also run it without Claude:

```bash
node ~/.claude/skills/claude-wrapped/scripts/wrapped.mjs --chat ~/Downloads/manifest-....json
```

`--chat` takes the manifest, any of the export zips, the folder they're in, or the older single `data-*.zip`. Other options: `--year 2025`, `--name Alex`, `--dirs <list>`, `--no-code` (leave out Claude Code on this computer), `--find-export` (print the newest export in Downloads), `--out <folder>`, `--no-open`.

No export? It still runs from your Claude Code history alone, but that only covers this computer and, by default, the last 30 days.

The page is saved to `~/claude-wrapped/claude-wrapped-<year>.html`. It's one file, so you can open it again any time. Add `?demo=1` to its URL to see the sample data.

The export doesn't include models, tools or token counts, so the model, skills, tools, languages, value and top-percent slides come from Claude Code. Claude Code used on other computers isn't in the export, but you can copy their `~/.claude` folders over and merge them with `--dirs`.

## Several Claude profiles? (personal + work)

If you run Claude Code with more than one config folder (for example a work profile through `CLAUDE_CONFIG_DIR`), `--dirs` merges them into one Wrapped:

```bash
node ~/.claude/skills/claude-wrapped/scripts/wrapped.mjs --dirs "~/.claude,~/.claude-work"
```

It reads the transcripts, `history.jsonl` and `stats-cache.json` of every folder in the list.

## Privacy

Everything runs on your computer and nothing is uploaded. The page shows your first prompt of the year, your project folder names and your longest chat's title. The share card leaves all of those out, so it's safe to post.

## Want a full year next time?

Your chats are covered by the export, but Claude Code deletes sessions older than 30 days by default. To keep a whole year of Claude Code, add this to `~/.claude/settings.json` (and to the `settings.json` of any other profile you use):

```json
{ "cleanupPeriodDays": 400 }
```

## Credits

Built on [Claude Wrapped](https://github.com/nateherkai/claude-wrapped) by Nate Herk / AI Automation Society. The Tunisian design, painted backgrounds (made with an image model), Derja copy, oud and darbuka soundtrack and multi-profile support are added in this fork by [Raed Ouerfelli](https://ouerfelli-raed.com).

## License

MIT.
