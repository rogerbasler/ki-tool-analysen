# KI-Tool-Analysen: Wochenlauf

Dieses Repo ist die Website https://tools.fragroger.ai (Deutsch) und https://tools.fragroger.ai/en/ (Englisch),
ausgeliefert über GitHub Pages (Branch `master`, Datei `CNAME`).
Jeden Sonntagmorgen erscheint eine neue Ausgabe mit sechs KI-Tools. Herausgeber ist Roger Basler de Roca (#fragRoger).
Die Website wird ausschliesslich aus `data/weeks/*.json` (DE) und `data/weeks/en/*.json` (EN) gebaut. Generierte HTML-Dateien nie von Hand bearbeiten.

## Ablauf eines Wochenlaufs

1. **Vorbereiten**
   - `pip install --break-system-packages -r pipeline/requirements.txt` (falls Jinja2/Markdown fehlen)
   - Datum = heutiger Sonntag (Europe/Zurich), `DATUM=YYYY-MM-DD`, KW = ISO-Kalenderwoche dieses Datums.
     Läuft der Wochenlauf an einem anderen Tag (z. B. vorgezogen am Samstag), gilt der nächstfolgende Sonntag als Datum; recherchiert wird über die sieben Tage bis heute.
   - Existiert `data/weeks/$DATUM.json` bereits, wird keine neue Ausgabe erstellt. Dann gilt der Abschnitt "Update-Lauf" weiter unten.
   - Letzte Ausgaben ansehen, damit sich keine Tools wiederholen: `ls data/weeks | tail -6` und die Tool-Namen darin.

2. **Recherche (Zeitraum: die sieben Tage bis heute)**
   Mit WebSearch und WebFetch systematisch durchgehen:
   AI Breakfast, There's An AI For That, FutureTools.io, Ben's Bites, Futurepedia.io, Product Hunt (AI),
   Toolify.ai, TopAI.tools, The AI Citizen (Weekly Tool Roundup), sowie AI-Weekly, The Batch, The Sequence,
   AI Tidbits (nur für Tool-Erwähnungen). Ziel sind 15 bis 30 Kandidaten mit Quelle und Datum.
   Rechercheprotokoll speichern unter `research/kwNN-YYYY-source-scan.md` (Kandidat, Kategorie, Quelle, Datum, Signal).

3. **Auswahl**
   - Pro Kategorie genau ein Tool: Text, Design, Data / Wissen, Recherche, Agents, Transkription.
   - Transkription umfasst Meeting-Assistenten, Diktat-, Interview- und Untertitel-Tools (Audio zu Text, Zusammenfassung, Übersetzung).
     Beim Datenschutz zusätzlich festhalten: Wird Audio gespeichert, gibt es einen sichtbaren Bot, wo läuft die Spracherkennung.
     Den rechtlichen Rahmen (Einwilligung aller Teilnehmenden) kennt https://transcribe.fragroger.ai/; dort gelistete Tools dürfen
     gewählt werden, wenn sie in der Woche ein relevantes Update hatten.
   - Nur Tools, die in der Woche neu erschienen, signifikant aktualisiert oder stark erwähnt wurden.
     Gibt es keine relevante Neuerscheinung, ein bestehendes Tool mit wichtigem Update wählen und das Update im Feld `signal` benennen.
   - Kein Tool aus den letzten sechs Ausgaben wiederholen (der Validator prüft das).
   - Relevanz für Unternehmer:innen und Entscheider:innen im DACH-Raum vor Neuheitswert.

4. **Tiefenanalyse pro Tool**
   Offizielle Website, Preisseite, Datenschutzerklärung, AGB/DPA, Trust Center oder Security-Seite lesen.
   Preise in USD oder CHF so angeben, wie sie publiziert sind; Free Tier ausdrücklich nennen oder ausschliessen.
   Datenschutz immer mit: Serverstandort/Region, relevante Policies, Einordnung DSGVO und Schweizer DSG, Self-Hosting ja/nein.
   Was nicht dokumentiert ist, als "nicht dokumentiert" benennen, nie raten. Keine Fakten erfinden.

5. **Wochendatei schreiben**: `data/weeks/$DATUM.json` nach dem Schema unten.

5b. **Englische Fassung schreiben**: `data/weeks/en/$DATUM.json` nach dem EN-Schema unten. Vollständige,
   sinngetreue Übersetzung aller Textfelder in britischem Englisch, gleiche Tool-Namen, gleiche Anzahl Listeneinträge.
   Preise, Zahlen und Namen unverändert übernehmen, Dezimalpunkt statt Komma ("8.4/10").

6. **Prüfen**: `python3 pipeline/validate_week.py data/weeks/$DATUM.json` (prüft DE und EN) so lange korrigieren, bis `OK` erscheint.
   Warnungen ernst nehmen und wo möglich beheben.

7. **Bauen**: `python3 pipeline/build_site.py`. Das erzeugt Startseite, Wochenseite, Archiv, Feed, Sitemap und
   die vollständigen Markdown-Analysen unter `archiv/data/ki-tool-analysen-$DATUM.md` und `...-$DATUM.en.md`. Die Vorwoche bleibt automatisch im Archiv.

7b. **Instagram-Stories**: `python3 pipeline/make_stories.py data/weeks/$DATUM.json` erzeugt drei Stories (1080 x 1920 PNG plus ZIP)
   unter `/home/claude/stories/$DATUM/` (ausserhalb des Repos, nicht committen): Titel mit Trend, Übersicht der sechs Tools mit Bewertung,
   Praxisregel mit Link (ohne Platzhalter-Feld für den Link-Sticker; Roger am 6.12.2026: nie mehr einbauen). Jede PNG ansehen; meldet das Skript eine Warnung zum sicheren Bereich, Texte kürzen und neu erzeugen.
   Die Stories gehen an Roger (Chat, E-Mail an ihn selbst) und werden über die Meta Business Suite auf dem Instagram-Konto @fragroger
   gepostet (von Roger am 28.11.2026 freigegeben; nie auf einem anderen Konto). Auf Story 3 den Link https://tools.fragroger.ai als
   Link-Sticker setzen, wenn der Dialog das anbietet. Nach erfolgreichem Posten aller drei Stories `data/instagram/$DATUM.posted`
   anlegen und committen; fehlt diese Datei, gilt die Woche als nicht gepostet und der nächste Lauf holt es nach. Nie doppelt posten.

8. **Veröffentlichen**
   ```bash
   git add -A
   git commit -m "Weekly update: KW $KW - $DATUM"
   git push origin master    # bei Konflikt: git pull --rebase origin master, neu bauen, erneut pushen
   ```

9. **Abschluss**: kurze Meldung mit KW, den sechs Tools samt Bewertung und den Links https://tools.fragroger.ai und https://tools.fragroger.ai/en/.

## Update-Lauf (Ausgabe existiert bereits)

Von Roger am 29.11.2026 als dauerhafte Regel freigegeben. Gilt für jeden Lauf am Ausgabesonntag, bei dem die Wochendatei schon existiert.

1. **Prüfen**: Für jedes der sechs Tools nachsehen, ob sich seit der Erstellung der Ausgabe (Zeitpunkt des Commits "Weekly update")
   bzw. seit dem letzten Eintrag in `updates` etwas geändert hat: Website, Preisseite, Release Notes bzw. Changelog, Statusseite des Anbieters,
   dazu eine Websuche nach Meldungen der letzten 48 Stunden.
2. **Schwelle**: Ein Update liegt nur vor bei einer inhaltlichen Änderung an einem der sechs Tools, die eine Aussage der Ausgabe
   verändert: Preis oder Plan, neue Version mit Funktionsänderung, Verfügbarkeit (Region, Plan, Beta zu allgemein verfügbar),
   Datenschutz oder Vertragsbedingungen, Sicherheitsvorfall, Einstellung. Beleg: eine offizielle Quelle des Anbieters oder zwei
   voneinander unabhängige redaktionelle Quellen. Kein Update sind weitere Berichte über den bekannten Launch, Gerüchte, einzelne
   Forenbeiträge, Meldungen ohne benannte Quelle und Rabattaktionen, die schon in der Ausgabe stehen. Im Zweifel kein Update.
   Die sechs Tools werden nie ausgetauscht.
3. **Kein Update**: nichts an Website und Instagram ändern, still enden (keine Nachricht, keine Mail, kein Push).
4. **Update**: höchstens ein Update pro Lauf und höchstens zwei pro Ausgabe.
   - In `data/weeks/$DATUM.json` die betroffenen Felder des Tools korrigieren (`pricing`, `datenschutz`, `signal` usw.; `bewertung` nur,
     wenn die Änderung sie trägt) und im Feld `updates` einen Eintrag anhängen:
     `{"datum": "YYYY-MM-DD", "tool": "Name wie in tools", "text": "Was sich geändert hat und was daraus folgt, höchstens 260 Zeichen.", "quelle": "APA 7 mit URL"}`.
     Die Quelle zusätzlich in `quellen` des Tools aufnehmen.
   - In `data/weeks/en/$DATUM.json` dieselben Felder übersetzen und `updates` mit gleich vielen Einträgen führen: `{"text": "..."}`.
   - Schreibregeln wie immer. `python3 pipeline/validate_week.py`, `python3 pipeline/build_site.py`,
     Commit "Update: KW $KW - $DATUM (Toolname)", Push. Die Website zeigt den Nachtrag unter der Wochenzusammenfassung mit Datum.
   - Befund im Rechercheprotokoll der Woche unter "Nachprüfung" festhalten, auch wenn kein Update daraus wird.
5. **Update-Story**: `python3 pipeline/make_stories.py --update data/weeks/$DATUM.json` erzeugt eine einzelne Story
   (`..._update-N.png`, N = Nummer des Eintrags in `updates`). Ansehen und prüfen wie die Wochen-Stories. Über die Meta Business Suite
   ausschliesslich auf @fragroger posten, Link-Sticker https://tools.fragroger.ai, wenn der Dialog das anbietet.
   Die drei Wochen-Stories werden bei einem Update nie erneut gepostet. Nach sichtbarer Bestätigung
   `data/instagram/$DATUM.update-N.posted` anlegen, committen ("Instagram update story posted: KW $KW, Update N") und pushen.
   Existiert diese Datei, ist die Update-Story gepostet: nie doppelt. Fehlt sie zu einem vorhandenen Eintrag, holt der nächste Lauf nur das Posten nach.

## Schema `data/weeks/YYYY-MM-DD.json`

```json
{
  "kw": 43,
  "jahr": 2026,
  "datum": "2026-10-25",
  "zeitraum": "18. bis 25. Oktober 2026",
  "zusammenfassung": "3 bis 5 Sätze. These, Mechanismus, Evidenz, Konsequenz; letzter Satz als verdichtete Kernaussage.",
  "highlights": [
    "Toolname (8,6/10): warum es diese Woche heraussticht, ein Satz.",
    "Praxisregel: eine konkrete Handlungsregel für Entscheider:innen."
  ],
  "trend": "Ein Satz zum Muster der Woche.",
  "quelle": "Claude",
  "updates": [
    {"datum": "2026-10-25", "tool": "Toolname", "text": "Optional, nur nach einem Update-Lauf.", "quelle": "Anbieter. (2026, 25. Oktober). Titel. https://..."}
  ],
  "tools": [
    {
      "kategorie": "Text",
      "name": "Toolname",
      "url": "https://offizielle-website",
      "bewertung": 8.4,
      "signal": "Was diese Woche passiert ist, mit Datum (Launch, Update, Erwähnung).",
      "kurzbeschreibung": "Ein Satz: konkrete Funktion und Zielgruppe.",
      "beschreibung": "Ein bis zwei Absätze (Leerzeile trennt Absätze). Fachbegriffe einfach erklären.",
      "nutzungsszenarien": ["Kurzlabel: konkretes Praxisbeispiel.", "... (3 bis 5)"],
      "pricing": "Pläne mit Preisen in USD oder CHF, inklusive Free Tier.",
      "datenschutz": "Serverstandort, Policies, DSGVO/DSG, Self-Hosting.",
      "staerken": ["...", "..."],
      "schwaechen": ["...", "..."],
      "einschaetzung": "Einschätzung für die Praxis: für wen, unter welchen Bedingungen, wie testen.",
      "quellen": [
        "Anbieter. (2026, 22. Oktober). Titel der Seite. https://...",
        "Anbieter. (o. D.). Datenschutzerklärung. https://..."
      ]
    }
  ]
}
```

## Schema `data/weeks/en/YYYY-MM-DD.json`

Nur die Textfelder, Struktur (Kategorie, Bewertung, URL, Quellen) kommt aus der deutschen Datei:

```json
{
  "umfang": "voll",
  "zeitraum": "18 to 25 October 2026",
  "zusammenfassung": "3 to 5 sentences ...",
  "highlights": ["Toolname (8.6/10): ...", "Rule of thumb: ..."],
  "trend": "...",
  "updates": [{"text": "Optional, gleich viele Einträge wie in der DE-Datei."}],
  "tools": [
    {
      "name": "Toolname (identisch zur DE-Datei)",
      "signal": "...", "kurzbeschreibung": "...", "beschreibung": "...",
      "nutzungsszenarien": ["Label: ..."], "pricing": "...", "datenschutz": "...",
      "staerken": ["..."], "schwaechen": ["..."], "einschaetzung": "..."
    }
  ]
}
```

Englische Schreibregeln: gleicher Ton (analytisch, ruhig, ohne Buzzwords), keine Gedankenstriche, gerade Anführungszeichen,
kein "according to", kein "[1]", keine Konstruktion "not only ..., but", keine deutschen Umlaute im Text.
Archivwochen vor KW 43/2026 haben `"umfang": "uebersicht"`: nur Zusammenfassung und Kurzbeschreibungen sind übersetzt,
die englische Seite verweist für die Details auf die deutsche Fassung.

Gültige Werte für `kategorie`: Text, Design, Data / Wissen, Recherche, Agents, Transkription (genau sechs Tools, je eines).
Reihenfolge der Tools: Text, Design, Data / Wissen, Recherche, Agents, Transkription. `bewertung` ist eine Zahl von 1 bis 10 (eine Nachkommastelle erlaubt).
In Listen wird ein Präfix bis zum ersten Doppelpunkt fett dargestellt ("Vertrieb: ...").

## Schreibregeln (verbindlich)

- Sprache Deutsch, Schweizer Orthografie: ä, ö, ü, immer "ss" statt "ß", Gender mit Doppelpunkt (Nutzer:innen).
- Keine Gedankenstriche (— oder –), keine typografischen Anführungszeichen, nur gerade "".
- Ton: analytisch, ruhig, präzise, ohne Pathos. Keine Buzzwords (Game Changer, revolutionär, bahnbrechend, disruptiv), keine Marketing-Sprache, keine unnötigen Adjektive.
- Keine Floskeln wie "Das eigentliche Problem ist nicht ..., sondern ...", "Was oft unterschätzt wird", "Der entscheidende Unterschied liegt in", "hier zeigt sich", "dieses Muster".
- Keine Quellenangaben im Fliesstext (kein "[1]", kein "laut X"). Quellen nur im Feld `quellen`, im APA-7-Format mit URL.
- Keine Vergleiche zwischen Tools. Jedes Tool steht für sich.
- Kurze bis mittellange Sätze. Jeder Satz liefert einen Erkenntnisgewinn.
- Die Wochenzusammenfassung beginnt mit einer Beobachtung oder These, nie mit einer Definition, und endet mit einer verdichteten Kernaussage statt einem Appell.

## Aufbau des Repos

```
data/weeks/YYYY-MM-DD.json     eine Datei pro Ausgabe (Quelle der deutschen Seite und der Struktur)
data/weeks/en/YYYY-MM-DD.json  englische Texte zur selben Ausgabe
data/legacy-redirects.json     alte, unregelmässig benannte Archiv-URLs -> neue Wochenseiten
pipeline/build_site.py         baut die statische Website (DE im Wurzelverzeichnis, EN unter en/)
pipeline/i18n.py               Pfade und Oberflächentexte DE/EN
pipeline/validate_week.py      prüft Pflichtfelder, Kategorien, Stil und Wiederholungen
pipeline/legal.py              Texte für Methode, Impressum, Datenschutz
templates/, assets/            Vorlagen und CSS im fragRoger-CI
research/                      Rechercheprotokolle
archiv/data/*.md               Markdown-Analysen je Woche
```

Wochen mit `"quelle": "Manus-Archiv (migriert)"` stammen aus der Zeit vor Oktober 2026; ihre Markdown-Fassungen
werden unverändert als Vollanalyse-Seite angezeigt und nicht neu erzeugt.
