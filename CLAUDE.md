# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository contains a single Claude Code skill (`schul-lernunterlage`) that generates printable PDF learning materials and optional MP3 audio files from a school exam checklist ("Ich-kann-Liste"). The target user is **Lauren, 14 years old, Class 8, Oberschule Rockwinkel, Bremen**, with LRS (dyslexia) considerations built into all output.

## Skill Files

- `.claude/SKILL.md` — The active skill definition (plain text, loaded by Claude Code)
- `schul-lernunterlage.skill` — Compressed/packaged version of the skill for distribution

When editing the skill, always edit `.claude/SKILL.md`. The `.skill` file is a ZIP-based package; re-packaging it is manual.

## Skill Pipeline (7 Steps)

1. **Read checklist** — Extract subject (Fach), topic (Thema), grade (Jg. 8), and all "Ich-kann" points from the uploaded photo or PDF.
2. **Determine subject type** — Text-heavy subjects (Biologie, Chemie Theorie, Deutsch, Englisch, Geschichte, Erdkunde, Politik) get PDF + MP3. Calculation-heavy subjects (Mathe, Physik, Chemie Rechnen) get PDF only.
3. **Write content** — Apply LRS rules: max 15 words per sentence, foreign words explained in parentheses, active voice, heading + 2–3 key sentences + one "Merksatz" per checklist point, 80–150 words per point, 3–4 pages total.
4. **Generate PDF** with ReportLab — see design constants below.
5. **Generate MP3** with ElevenLabs API (text-heavy subjects only).
6. **Ask for ElevenLabs API key** if not already provided and audio is needed.
7. **Present files** — PDF for printing, MP3 for listening.

## PDF Design Constants

```
Colors:     Dark blue #1B3A6B (headings, title)
            Orange #E87722 (Merksatz text, divider lines)
            Light yellow #FFF8E7 (Merksatz background)
Font:       Helvetica 11pt, line spacing 1.4
Margins:    2.5 cm left/right, 2 cm top/bottom
Header:     Every page — "Oberschule Rockwinkel | Jg. 8 | [Fach] | Klassenarbeit: [Thema]"
Output:     /mnt/user-data/outputs/Lernunterlage_[Fach]_[Thema].pdf
```

Page 1: Full header, large blue title, orange divider, content from point 1.
Pages 2–4: Small grey header, continuing content.
Last page: Divider, checklist "Das kannst du jetzt!", closing greeting to Lauren.

Validate with `pypdf`: assert at least 3 pages.

## Audio Constants (ElevenLabs)

```
VOICE_ID  = "QIhD5ivPGEoYZQDocuHI"
MODEL_ID  = "eleven_multilingual_v2"
stability = 0.75, similarity_boost = 0.75, style = 0.2, use_speaker_boost = True
Output:   /mnt/user-data/outputs/Lernunterlage_[Fach]_[Thema].mp3
Limit:    Warn if script > 9500 characters (free-tier limit)
```

Audio script rules: no special characters/emojis/tables/symbols; transitions like "Kommen wir jetzt zu Punkt zwei."; announce Merksatz with "Jetzt kommt der Merksatz. Bitte gut aufpassen."; open with "Hallo Lauren! Hier ist deine Lernunterlage für [Fach]: [Thema]."; close with "Das war deine Lernunterlage. Viel Erfolg bei der Klassenarbeit!"

## Dependencies

```bash
pip install reportlab pypdf --break-system-packages
# ElevenLabs: plain requests, no SDK needed
```

## Key Adaptation Rules

| Situation | Behaviour |
|---|---|
| Multiple subjects at once | Separate PDF (and MP3 if applicable) per subject |
| Too many checklist points | Group thematically, hard cap at 4 pages |
| No ElevenLabs API key | PDF only, inform user |
| Different student/school | Replace name and school in header and closing |
| Different voice wanted | Replace `VOICE_ID` in Step 5 |
| English checklist | Audio in German with English technical terms |
| Maths with formulas | Plain-text formulas in PDF, no audio |
