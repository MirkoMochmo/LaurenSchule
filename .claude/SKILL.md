---
name: schul-lernunterlage
description: Erstelle eine druckfertige Lernunterlage als PDF und optional eine MP3-Audiodatei fuer Schueler der Klasse 8 aus einer hochgeladenen Checkliste zur Klassenarbeit. Verwende diesen Skill immer wenn eine Checkliste oder Ich-kann-Liste hochgeladen wird und eine Lernunterlage, Zusammenfassung oder Vorbereitung erstellt werden soll. Auch bei Lernskript, Klassenarbeit vorbereiten oder Podcast zum Lernen nutzen.
---

# Schul-Lernunterlage Generator

Erstellt Lernunterlagen (PDF 3-4 Seiten) und Lern-Audio (MP3) aus Schulchecklisten.
Zielgruppe: Lauren, 14 Jahre, Klasse 8, Oberschule Rockwinkel, Bremen.
LRS-Beruecksichtigung: kurze Saetze, einfache Sprache, Fremdwoerter immer erklaeren.

---

## Schritt 1 - Checkliste erfassen

Aus dem hochgeladenen Foto oder PDF lesen:
- Fach (Chemie, Mathe, Deutsch, Englisch, Biologie etc.)
- Thema der Klassenarbeit
- Jahrgang (Standard: Jg. 8)
- Alle Ich-kann-Punkte vollstaendig und in Reihenfolge

---

## Schritt 2 - Fach-Typ bestimmen

Textlastige Faecher -> PDF und MP3 erstellen:
  Biologie, Chemie Theorie, Deutsch, Englisch, Geschichte, Erdkunde, Politik

Rechenlastige Faecher -> nur PDF, kein Audio:
  Mathe, Physik, Chemie Rechnen

---

## Schritt 3 - Lerninhalt schreiben

Regeln fuer LRS und Klasse 8:
- Maximal 15 Woerter pro Satz
- Fremdwoerter sofort in Klammern erklaeren
- Aktive Sprache: "Atome bestehen aus..." nicht "Es wird unterschieden..."
- Je Punkt: Ueberschrift + 2-3 Kernsaetze + ein Merksatz
- Ca. 80-150 Woerter pro Punkt
- Gesamt 3-4 Seiten, alle Punkte bearbeiten, keinen weglassen

Beispiel Biologie Gasaustausch:
  3. Den Gasaustausch in den Lungenblaschen erklaeren
  In der Lunge gibt es winzige Blaschen. Sie heissen Lungenblaschen oder Alveolen.
  Sauerstoff geht vom Blaschen ins Blut. Kohlenstoffdioxid geht vom Blut ins Blaschen.
  Merksatz: Sauerstoff rein - Kohlenstoffdioxid raus. Das ist Gasaustausch.

---

## Schritt 4 - PDF erstellen

Abhaengigkeiten:
  pip install reportlab pypdf --break-system-packages

Design:
  Hauptfarbe Dunkelblau #1B3A6B
  Akzentfarbe Orange #E87722 fuer Merksaetze und Trennlinien
  Merksatz-Hintergrund Hellgelb #FFF8E7
  Schrift Helvetica 11pt Zeilenabstand 1.4
  Raender 2.5cm links/rechts, 2cm oben/unten (breite Raender sind LRS-freundlich)
  Kopfzeile jede Seite: Oberschule Rockwinkel | Jg. 8 | [Fach] | Klassenarbeit: [Thema]

Seitenstruktur:
  Seite 1: Kopfzeile, Titel gross dunkelblau, Trennlinie orange, Inhalt ab Punkt 1
  Seite 2 bis 4: Kopfzeile klein grau, Inhalt fortlaufend
  Letzte Seite: Trennlinie, Checkliste "Das kannst du jetzt!", Abschlussgruss Lauren

Python-Code ReportLab:

  from reportlab.lib.pagesizes import A4
  from reportlab.lib.units import cm
  from reportlab.lib.colors import HexColor
  from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, HRFlowable
  from reportlab.lib.styles import ParagraphStyle

  fach = "Biologie"
  thema = "Atmung"
  out = f"/mnt/user-data/outputs/Lernunterlage_{fach}_{thema}.pdf"

  doc = SimpleDocTemplate(out, pagesize=A4,
      leftMargin=2.5*cm, rightMargin=2.5*cm, topMargin=2*cm, bottomMargin=2*cm)

  titel     = ParagraphStyle('T', fontName='Helvetica-Bold', fontSize=16,
                textColor=HexColor('#1B3A6B'), spaceAfter=4)
  abschnitt = ParagraphStyle('A', fontName='Helvetica-Bold', fontSize=12,
                textColor=HexColor('#1B3A6B'), spaceBefore=14, spaceAfter=4)
  text      = ParagraphStyle('X', fontName='Helvetica', fontSize=11,
                leading=15, spaceAfter=6)
  merksatz  = ParagraphStyle('M', fontName='Helvetica-Bold', fontSize=11,
                textColor=HexColor('#E87722'), backColor=HexColor('#FFF8E7'),
                borderPadding=(6,8,6,8), leftIndent=8, spaceAfter=10)
  kopf      = ParagraphStyle('K', fontName='Helvetica', fontSize=8,
                textColor=HexColor('#888888'), spaceAfter=6)

  story = []
  story.append(Paragraph(f"Oberschule Rockwinkel | Jg. 8 | {fach}", kopf))
  story.append(HRFlowable(width="100%", thickness=2,
                color=HexColor('#E87722'), spaceAfter=10))
  story.append(Paragraph(f"{fach} - {thema}", titel))
  story.append(Paragraph("Lernunterlage zur Klassenarbeit - Jg. 8", text))
  story.append(Spacer(1, 0.3*cm))

  # Pro Abschnitt einfuegen:
  # story.append(Paragraph("1. Punkt-Ueberschrift", abschnitt))
  # story.append(Paragraph("Erklaertext hier.", text))
  # story.append(Paragraph("Merksatz: ...", merksatz))

  # Abschluss
  story.append(HRFlowable(width="100%", thickness=1,
                color=HexColor('#CCCCCC'), spaceBefore=16))
  story.append(Paragraph("Das kannst du jetzt!", abschnitt))
  story.append(Paragraph("Viel Erfolg bei der Klassenarbeit, Lauren!", merksatz))
  doc.build(story)

Validierung:
  from pypdf import PdfReader
  r = PdfReader(out)
  assert len(r.pages) >= 3, f"Nur {len(r.pages)} Seiten - zu wenig!"
  print(f"OK: {len(r.pages)} Seiten")

---

## Schritt 5 - Audiodatei erstellen (nur textlastige Faecher)

ElevenLabs Konfiguration:
  VOICE_ID = "QIhD5ivPGEoYZQDocuHI"
  MODEL_ID = "eleven_multilingual_v2"

Audio-Skript Regeln:
  - Keine Sonderzeichen, Emojis, Tabellen oder Symbole - alles entfernen
  - Uebergaenge: "Kommen wir jetzt zu Punkt zwei."
  - Merksaetze ankuendigen: "Jetzt kommt der Merksatz. Bitte gut aufpassen."
  - Anfang: "Hallo Lauren! Hier ist deine Lernunterlage fuer [Fach]: [Thema]."
  - Ende: "Das war deine Lernunterlage. Viel Erfolg bei der Klassenarbeit!"

Python-Code ElevenLabs API:

  import requests

  def create_audio(script, fach, thema, api_key):
      url = "https://api.elevenlabs.io/v1/text-to-speech/QIhD5ivPGEoYZQDocuHI"
      headers = {
          "Accept": "audio/mpeg",
          "Content-Type": "application/json",
          "xi-api-key": api_key
      }
      payload = {
          "text": script,
          "model_id": "eleven_multilingual_v2",
          "voice_settings": {
              "stability": 0.75,
              "similarity_boost": 0.75,
              "style": 0.2,
              "use_speaker_boost": True
          }
      }
      print(f"Skript-Laenge: {len(script)} Zeichen")
      if len(script) > 9500:
          print("Warnung: Nahe am Zeichenlimit des kostenlosen Tarifs!")
      r = requests.post(url, json=payload, headers=headers)
      if r.status_code == 200:
          path = f"/mnt/user-data/outputs/Lernunterlage_{fach}_{thema}.mp3"
          open(path, "wb").write(r.content)
          return path
      raise Exception(f"ElevenLabs Fehler {r.status_code}: {r.text}")

---

## Schritt 6 - API-Key abfragen

Falls kein ElevenLabs API-Key angegeben wurde, vor dem Audio-Schritt fragen:
  "Fuer die Audiodatei benoetigt der Skill deinen ElevenLabs API-Key. Bitte eingeben."
Falls kein Key vorhanden: Nur PDF erstellen und darauf hinweisen.

---

## Schritt 7 - Ausgabe

Mit present_files bereitstellen:
  1. Lernunterlage_[Fach]_[Thema].pdf - zum Ausdrucken und Lernen
  2. Lernunterlage_[Fach]_[Thema].mp3 - zum Anhoeren (nur textlastige Faecher)

Abschlussnachricht an Lauren:
  PDF: X Seiten fertig
  Audio: ca. X Minuten - oder - kein Audio fuer Mathe, Aufgaben schriftlich ueben
  Tipp: PDF ausdrucken und MP3 beim Lernen anhoeren. Das hilft besonders gut!

---

## Anpassungstabelle

Mehrere Faecher gleichzeitig    -> Je Fach ein separates PDF und MP3
Sehr viele Checklisten-Punkte   -> Thematisch gruppieren, max. 4 Seiten
Kein ElevenLabs API-Key         -> Nur PDF, Hinweis ausgeben
Anderer Schueler oder Schule    -> Name und Schule in Kopfzeile und Gruss anpassen
Andere Stimme gewuenscht        -> VOICE_ID in Schritt 5 ersetzen
Englisch-Checkliste             -> Audio auf Deutsch mit englischen Fachbegriffen
Mathe mit Formeln               -> Formeln als Klartext im PDF, kein Audio
