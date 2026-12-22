# Vokabeln – Web-App

Web-App (Handy und Desktop) zum Sammeln englischer Vokabeln beim Lesen. Gespeicherte Wörter landen als
JSON-Datei im (privaten) Vokabel-Repo; ein GitHub-Actions-Ablauf ergänzt sie per Gemini und legt
die Anki-Karten direkt in AnkiWeb an. Diese Seite enthält keine Daten und keine Schlüssel – GitHub- und
Gemini-Schlüssel werden nur im Browser des jeweiligen Geräts gespeichert.

## Bereiche

- **Lesen** – Lesemodus (freihändig: Satz vorlesen, „word“ + Wort sagen), sofortige Übersetzung, „more“ für eine kurze Erklärung.
- **Buch** – EPUB hochladen (synchronisiert über das Vokabel-Repo), Lesestand, Originalseite und Seitentext,
  Buchgespräch (rundenweise) und **Live-Gespräch** (Gemini Live API, Echtzeit-Audio) mit Rückmeldung zum Englisch.
- **Üben** – Sprech-Training mit den eigenen Wörtern, Wochenrückblick, Anweisung für einen NotebookLM-Podcast.
  Umschalter **Englisch | Ελληνικά**: auf Griechisch üben Training, Live-Gespräch (Thema wählbar) und Podcast mit den
  in Anki gelernten griechischen Wörtern (`griechisch.json`, vom Anki-Abgleich nur lesend erzeugt).
- **Wörter** – alle nachgeschlagenen Wörter, durchsuchbar, mit Aussprache.

## Technik

- Eine Datei (`index.html`), kein Build. `sw.js` cacht die Seite (network-first); bei Änderungen `CACHE` hochzählen.
- Gemini-Modelle: Die App prüft einmal am Tag die Modellliste und wechselt auf die neueste **stabile**
  Flash-/Flash-Lite-Version. Standard ist das schnelle Modell, das gründliche wertet nur
  Live-Gespräche am Ende aus. Bei Störung: einmal wiederholen, dann das andere Modell (`geminiJson`);
  Fehler stehen in den Einstellungen unter „Letzte Gemini-Fehler“.
- Natürliche Stimme: Gemini-TTS, getrennt einschaltbar für Training/Buchgespräch und für den Lesemodus; sonst (und bei Limit) die Stimme des Geräts.
- Live-Gespräch: WebSocket `BidiGenerateContent`, Mikrofon als 16-kHz-PCM, Antwort als 24-kHz-PCM mit Mitschrift.
  Live-Modell: automatisch das neueste oder in den Einstellungen gewählt; Wiedergabe mit 0,25 s Vorrat.
- Tastatur am Desktop: `1`–`4` Bereiche, `Leertaste` Lesemodus, `/` Suche.
