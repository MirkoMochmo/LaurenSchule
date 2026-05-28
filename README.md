# Comunio Player Analyzer

Persönliches Tool für **TeamMirko** in der Bundesliga-Comunio-Runde. Statt stundenlang Kicker.de und Transfermarkt zu lesen: Daten aus Comunio kopieren, `/comunio` in Claude Code aufrufen, fertige Empfehlungen bekommen.

## Was es kann

- 🟢 **Kaufempfehlungen** — welche Spieler vom Transfermarkt lohnen sich
- 🔴 **Verkaufsempfehlungen** — wen du loswerden solltest bevor der Marktwert fällt
- 💎 **Geheimtipps** — günstige Spieler mit Potenzial
- 📋 **Team-Review** — komplette Aufstellungs-Analyse mit Halten/Verkaufen pro Spieler
- ⚽ **Spieltag-Aufstellung** — wer rein, wer auf die Bank

## So nutzt du's

1. Öffne Claude Code in diesem Repo
2. Tippe einen der Befehle:
   - `/comunio buy` — Kaufempfehlungen
   - `/comunio sell` — Verkaufsempfehlungen
   - `/comunio gems` — Geheimtipps
   - `/comunio team-review` — komplette Team-Analyse
   - `/comunio matchday 5` — Aufstellung für Spieltag 5
3. Wenn der Skill nach Daten fragt: in Comunio die passende Seite öffnen, kopieren, in die entsprechende Template-Datei einfügen ([`templates/`](templates/)), Skill nochmal aufrufen

## Welche Daten brauchst du?

| Datei | Was reinkommt | Wo in Comunio |
|---|---|---|
| [`templates/mein-team.md`](templates/mein-team.md) | Deine aktuelle Aufstellung | Aufstellung → Spielerliste kopieren |
| [`templates/transfermarkt.md`](templates/transfermarkt.md) | Aktuell angebotene Spieler | Transfermarkt → Liste kopieren |
| [`templates/spieltag-performance.md`](templates/spieltag-performance.md) | Punkte letzter Spieltag (optional) | Spieltag → Mein Spieltag |

## Konfiguration

Persönliche Präferenzen (Risiko-Strategie, Formation, etc.) stehen in [`comunio-config.md`](comunio-config.md). Beim ersten Aufruf füllt der Skill die offenen Felder mit dir gemeinsam aus.

## Historie

Snapshots vergangener Analysen landen in [`data/snapshots/`](data/snapshots/). So sieht der Skill Marktwert-Trends über die Saison.

## Wichtig

Empfehlungen basieren auf öffentlichen Daten (Kicker, Transfermarkt, Bundesliga.de) und einer transparenten Scoring-Heuristik. **Keine Garantie auf Erfolg** — am Ende entscheidest du.
