# KI-Tool-Analysen KW 49/2026

**Datum:** 6. Dezember 2026  
**Recherchezeitraum:** 29. November bis 6. Dezember 2026

## Wochenzusammenfassung

KI-Agenten verlassen diese Woche das Chatfenster und übernehmen dauerhafte Rollen: Sie schreiben in Dokumenten mit, betreuen Kreativprojekte mit eigenem Gedächtnis und arbeiten im Hintergrund weiter, wenn niemand zuschaut. Damit bestimmt weniger die einzelne Anweisung das Ergebnis als die Voreinstellung, mit der ein Werkzeug ausgeliefert wird. OpenAI schaltet Dots in Enterprise-Arbeitsbereichen standardmässig ein und öffnet sie erstmals für Einzelpläne in der Schweiz, Krea lässt Bots aus Feedback lernen, und in AWS Quick Docs gelten Änderungsvorschläge von Agenten erst nach menschlicher Freigabe. Notion speichert Besprechungsaudio standardmässig nicht, und Chronos-3 sowie DR Tulu 2 laufen mit offenen Gewichten auf eigener Infrastruktur. Wer Agenten einführt, entscheidet zuerst über Voreinstellungen und erst danach über Funktionen.

- Notion Notetaker (8,2/10): Besprechungen werden ohne Bot direkt am Gerät aufgenommen, Audio bleibt standardmässig nicht gespeichert, und Enterprise-Kund:innen können Daten in Frankfurt halten.
- ChatGPT Dots (7,9/10): Die dauerhaft arbeitenden Agenten sind seit dem 2. Dezember auch in Plus und in der Schweiz verfügbar und in Enterprise-Arbeitsbereichen standardmässig eingeschaltet.
- Chronos-3 (7,4/10): Offene Prognosemodelle unter Apache 2.0, die Absatz- oder Lastprognosen mit Textkontext wie Aktionen oder Feiertagen anpassen und lokal laufen.
- Praxisregel: Bei jedem neuen Agenten zuerst prüfen, was standardmässig eingeschaltet ist, und diese Voreinstellungen schriftlich festlegen, bevor die erste Person ihn produktiv nutzt.

**Trend:** Agenten erhalten dauerhafte Rollen und Gedächtnis, und die Voreinstellungen bestimmen, wie weit sie reichen.

| Kategorie | Tool | Relevanz |
|---|---|---:|
| Text | AWS Quick Docs | 7,2/10 |
| Design | Krea Bots | 7/10 |
| Data / Wissen | Chronos-3 | 7,4/10 |
| Recherche | DR Tulu 2 | 6,8/10 |
| Agents | ChatGPT Dots | 7,9/10 |
| Transkription | Notion Notetaker | 8,2/10 |

---

## 1. AWS Quick Docs

**Kategorie:** Text  
**Relevanzbewertung:** 7,2/10  
**Website:** https://aws.amazon.com/quick/  
**Aktualitätssignal:** AWS hat Quick Docs am 30. November 2026 an der re:Invent vorgestellt. Die Kunden-Preview startet im Dezember 2026 auf Antrag der Quick-Administration, Quick Sheets und Quick Slides folgen im Januar 2027.

### Kurzbeschreibung

Dokumenteneditor in AWS Quick, in dem Menschen und KI-Agenten gleichzeitig am selben Dokument arbeiten, für Unternehmen, die Berichte und Unterlagen aus Geschäftsdaten erstellen.

Quick Docs entwirft ein Dokument aus früheren Arbeiten und Geschäftsdaten der Person, die es anfordert, und übernimmt dabei ihren Schreibstil. Das Team bearbeitet den Entwurf gemeinsam in Echtzeit. Ein Agent ist hier ein KI-Programm, das selbständig Arbeitsschritte ausführt. Quick und spezialisierte Agenten, etwa für eine juristische Prüfung, lesen das Dokument gegen und schlagen Korrekturen vor. Wer Quick in einem Kommentar erwähnt, erhält die Antwort im selben Kommentarverlauf. Jede Änderung zeigt, wer sie gemacht hat und woher die Information stammt.

Zahlen im Dokument lassen sich mit Datenquellen verbinden, etwa Amazon S3, Amazon Aurora oder Anwendungen, die an Quick angebunden sind. Ändern sich die Werte, schlägt ein Agent eine Aktualisierung mit Link zur Quelle vor, die erst nach menschlicher Freigabe gilt. Agenten haben denselben Datenzugriff wie die Menschen im Dokument und arbeiten mit eigenem Cursor und nachverfolgten Änderungen. Die zugrunde liegende Technik nutzen nach Angaben von AWS monatlich über 150'000 Amazon-Mitarbeitende. Quick Docs läuft im Web und als Desktop-Anwendung, der Austausch mit Word ist angekündigt, aber nicht näher beschrieben.

### Nutzungsszenarien

- Finanzen: Einen Monatsbericht mit Kennzahlen aus einer Aurora-Datenbank verknüpfen und Aktualisierungen erst nach Prüfung übernehmen.
- Recht: Einen Vertragsentwurf von einem spezialisierten Prüf-Agenten auf Abweichungen von internen Vorgaben durchsehen lassen.
- Vertrieb: Angebotsunterlagen führen, die bei einer neuen Opportunity im CRM Änderungsvorschläge mit Quellenlink erhalten.
- Projektleitung: Im Statusbericht offene Fragen per Kommentar an Quick stellen und die Antworten im Verlauf dokumentieren.

### Pricing

Quick Docs ist in bestehenden Quick-Abos ohne Aufpreis enthalten. Organisationspläne (mit AWS-Konto) kosten zusätzlich USD 250 pro Konto und Monat Infrastrukturgebühr: Essentials USD 3 pro Person und Monat (1 Agentenstunde, bis 31. Januar 2027 drei, 1 GB Speicher), Professional USD 20 (8 Agentenstunden, 25 GB), Enterprise USD 40 (18 Agentenstunden, 50 GB). Pläne für Einzelpersonen und Teams ohne AWS-Konto: Free USD 0 (1 GB), Plus USD 20 jährlich bzw. USD 25 monatlich, Max USD 100 bzw. USD 125. Eine Enterprise-Testphase läuft 30 Tage für bis zu 25 Personen ohne Gebühren. Ob die Docs-Preview an bestimmte Pläne gebunden ist, ist nicht dokumentiert, CHF-Preise ebenfalls nicht.

### Datenschutz

Serverstandort: Die Preview läuft in den Regionen N. Virginia, Oregon, Irland, London und Sydney. Eine Schweizer Region gibt es nicht. Professional und Enterprise bieten eine Regionswahl über die AWS-Konsole. Training: AWS verwendet Daten in keinem Quick-Plan für das Training von Modellen. Welches Modell Quick Docs antreibt und ob Anfragen regionsübergreifend verarbeitet werden, ist nicht dokumentiert. Policies: Datenschutzangaben in den Quick-FAQ, Verweise auf AWS Trust Center und Compliance-Seiten. DSGVO und DSG: Mit der Region Irland ist eine Verarbeitung in der EU möglich; eine Aussage zu DSGVO, DSG oder Auftragsverarbeitung speziell für Quick Docs fehlt auf den geprüften Seiten. Self-Hosting ist nicht möglich, die Desktop-Anwendung ist nur ein Zugang zum Clouddienst.

### Stärken

- Nachvollziehbarkeit: Jede Änderung zeigt Urheber und Quelle, Vorschläge von Agenten brauchen eine Freigabe.
- Datenanbindung: Zahlen bleiben mit S3, Aurora und angebundenen Anwendungen verknüpft.
- Kosten: Ohne Aufpreis in bestehenden Quick-Abos, Einstieg ab USD 3 pro Person.
- Region: Betrieb in Irland und London möglich.

### Schwächen

- Reife: Nur Preview auf Antrag, kein Termin für allgemeine Verfügbarkeit.
- Transparenz: Modell, Speicherort der Dokumente und Word-Austausch nicht dokumentiert.
- Fixkosten: Organisationspläne mit USD 250 Grundgebühr pro Monat.
- Schweiz: Keine Schweizer Region, kein Hinweis zum DSG.

### Einschätzung für die Praxis

Quick Docs passt zu Organisationen, die bereits auf AWS arbeiten und Berichte aus Datenbanken oder CRM-Daten erstellen. Für eine Einführung fehlt noch zu viel: Modell, Speicherort und Vertragsgrundlage der Preview sind offen. Sinnvoll ist ein Preview-Antrag mit einem klar begrenzten Bericht aus Testdaten in der Region Irland, bei dem geprüft wird, wie verlässlich die Quellenlinks und Änderungsvorschläge sind. Produktive Kundendaten gehören erst nach Klärung der Vertragsbedingungen hinein.

**Relevanzbewertung:** 7,2/10

---

## 2. Krea Bots

**Kategorie:** Design  
**Relevanzbewertung:** 7/10  
**Website:** https://www.krea.ai/krea-bots  
**Aktualitätssignal:** Krea hat die Bots am 3. Dezember 2026 vorgestellt und für die Pläne Max, Business und Enterprise freigeschaltet.

### Kurzbeschreibung

Dauerhafte KI-Teammitglieder in Krea, die aus einem Briefing Bilder, Videos, Motion Graphics, Ton und 3D erzeugen, für Marketing- und Kreativteams.

Ein Krea-Bot hat einen Namen, eine Rolle, ein Gedächtnis und einen eigenen Linux-Rechner in der Cloud. Er plant die Arbeitsschritte, wählt pro Schritt das passende Bild- oder Videomodell, schneidet und konvertiert Videos und arbeitet weiter, wenn das Browserfenster geschlossen ist. Jeder Arbeitsbereich erhält sechs vorgefertigte Bots: Clapper für Art Direction, Wobble für Motion Graphics, Thumby für Grafikdesign, Präsentationen und Storyboards, Pirouette für Bild- und Videogenerierung, Thrum für Ton und Musik sowie Meta Optimizer für Performance-Marketing. Eigene Bots entstehen aus einer Rollenbeschreibung von höchstens 500 Zeichen.

Das Gedächtnis hat drei Ebenen: Lektionen pro Bot aus Feedback, wobei Lektionen anderer Personen die Freigabe der Eigentümerin oder des Eigentümers brauchen, Projektnotizen (die neuesten 40) und ein Hausstil mit bis zu 30 Regeln, den Admins festlegen. Mit Freeze memory lässt sich das Lernen stoppen. Bots arbeiten über die verbundenen Apps der Person, für die sie tätig sind, etwa Slack, Notion, Linear, Figma, Google Drive und Gmail, und kennzeichnen versandte Nachrichten als von KI gesendet. Sie laufen auch nach Zeitplan und lassen sich über Krea MCP und eine Bots-API ansteuern. Ein allgemeiner Freigabeschritt vor dem Versand ist nicht dokumentiert.

### Nutzungsszenarien

- Kampagnen: Aus einem Briefing Moodboard, Key Visual und kurze Social-Videos in mehreren Formaten erstellen lassen.
- Markenführung: Den Hausstil als Regeln hinterlegen, damit alle Bots Farben, Tonalität und Bildsprache einhalten.
- Präsentationen: Storyboards und Folienentwürfe für Kundentermine vorbereiten lassen.
- Social Media: Wöchentlich nach Zeitplan Varianten bestehender Videos für verschiedene Kanäle zuschneiden.

### Pricing

Free Tier: USD 0 mit 100 Compute Units pro Tag. Basic USD 9 monatlich bzw. USD 5 bei jährlicher Zahlung (5'000 Units pro Monat), Pro USD 35 bzw. USD 21 (20'000), Max USD 105 bzw. USD 63 (60'000), Business USD 200 bzw. USD 160 pro Person (80'000, erweiterbar bis 1,5 Millionen), Enterprise auf Anfrage. Bots kosten keine eigene Gebühr, sie verbrauchen Compute Units wie manuelle Generierungen plus das Sprachmodell des Bots. Wer mit Bots in Max oder Business startet, erhält 30 Tage lang 10'000 zusätzliche Units. Limits lassen sich pro Bot und Projekt setzen. Die Preisseite führt Bots in allen Plänen, Blog und Dokumentation nennen nur Max, Business und Enterprise; das ist vor dem Kauf zu klären. CHF-Preise nicht dokumentiert.

### Datenschutz

Serverstandort: Die Dienste werden in den USA gehostet und betrieben, Übermittlungen stützen sich teilweise auf das EU-U.S. Data Privacy Framework. Wo die Cloud-Rechner der Bots stehen, ist nicht dokumentiert. Policies: Datenschutzerklärung mit Stand 20. Mai 2024, AGB nach kalifornischem Recht mit Schiedsverfahren in San Francisco. Krea ist Verantwortliche und nennt Rechte für Personen aus EU, UK und Schweiz. Ob Eingaben und Ergebnisse für das Training verwendet werden, regeln weder AGB noch Datenschutzerklärung. Nutzer:innen räumen Krea eine unbefristete, gebührenfreie Lizenz an ihren Inhalten ein, und ohne Private Mode können Inhalte für andere sichtbar sein. Ein Auftragsverarbeitungsvertrag ist in der Datenschutzerklärung nicht erwähnt, SAML-SSO gibt es ab Business. DSGVO und DSG: Für Kundenmaterial erst nach Klärung von Training, Sichtbarkeit und Auftragsverarbeitung geeignet. Self-Hosting ist nicht möglich.

### Stärken

- Arbeitsteilung: Rollen für Art Direction, Motion, Grafik, Ton und Marketing greifen ineinander.
- Steuerbares Gedächtnis: Lektionen anderer brauchen Freigabe, Lernen lässt sich einfrieren.
- Kostenkontrolle: Limits pro Bot und Projekt, keine Gebühr pro Bot.
- Anbindung: Slack, Notion, Figma, Google Drive, MCP und API.

### Schwächen

- Rechtstexte: Datenschutzerklärung von 2024, Training auf Nutzerinhalten nicht geregelt.
- Sichtbarkeit: Ohne Private Mode können Inhalte öffentlich einsehbar sein.
- Kontrolle: Kein dokumentierter Freigabeschritt vor dem Versand über verbundene Apps.
- Planangaben: Widersprüchliche Angaben, in welchen Plänen Bots enthalten sind.

### Einschätzung für die Praxis

Krea Bots eignen sich für Marketing- und Kreativteams, die viele Varianten in mehreren Formaten brauchen und einen festen Hausstil haben. Vor einem Test sollten Private Mode, Trainingsfrage und Auftragsverarbeitung schriftlich geklärt sein. Ein sinnvoller Pilot nutzt öffentliches Material wie bereits veröffentlichte Kampagnenbilder, einen einzigen Bot mit Compute-Limit und keine verbundenen Postfächer. Nach zwei Wochen zeigt der Vergleich mit dem bisherigen Aufwand, ob sich der Einsatz trägt.

**Relevanzbewertung:** 7/10

---

## 3. Chronos-3

**Kategorie:** Data / Wissen  
**Relevanzbewertung:** 7,4/10  
**Website:** https://amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language  
**Aktualitätssignal:** Amazon hat Chronos-3 am 4. Dezember 2026 mit offenen Gewichten unter der Lizenz Apache 2.0 veröffentlicht.

### Kurzbeschreibung

Offene Prognosemodelle für Zeitreihen von Amazon, die neben historischen Zahlen auch Textkontext berücksichtigen, für Datenteams in Planung, Controlling und Betrieb.

Eine Zeitreihe ist eine Folge von Messwerten über die Zeit, etwa Tagesumsätze oder Stromverbrauch pro Stunde. Chronos-3 ist ein vortrainiertes Modell, das solche Reihen ohne vorheriges Training auf den eigenen Daten fortschreibt. Neu ist die Steuerung mit Text: Ein Sprachmodell übersetzt Hinweise wie eine geplante Aktion oder einen Feiertag in ein festes Vokabular, das Chronos-3 als Zusatzinformation verarbeitet. Eine Aggregationsschicht beantwortet direkt Fragen zu Summen, Höchst- oder Tiefstwerten über einen Zeitraum, statt Einzelprognosen nachträglich zu addieren.

Das Modell gibt es in fünf Grössen von Tiny mit 25 Millionen bis Large mit 1,5 Milliarden Parametern. Base mit 473 Millionen Parametern braucht eine GPU, Tiny und Mini laufen auf normalen Prozessoren. Die Eingabe umfasst bis zu 32'768 Zeitschritte, Feintuning ist angekündigt, aber noch nicht verfügbar. Die Textsteuerung ruft ein Sprachmodell über Amazon Bedrock auf und braucht dafür AWS-Zugangsdaten. Die Benchmark-Angaben stammen von Amazon: Large liegt auf fev-bench, GIFT-Eval und TIME vorn, Textkontext senkt den Prognosefehler auf fev-text im Mittel um etwa 30 Prozent. Die Trainingsdaten reichen bis 15. Januar 2025.

### Nutzungsszenarien

- Handel: Absatzprognosen pro Filiale mit Hinweisen auf Aktionen, Feiertage oder Wetterlagen anpassen.
- Energie: Lastprognosen für Gebäude oder Produktionsanlagen erstellen und Spitzenwerte pro Woche direkt abfragen.
- Controlling: Monatliche Umsatzreihen fortschreiben und die Summe für das Quartal als eigene Prognose ausweisen.
- Logistik: Personalbedarf im Lager aus Bestellreihen und angekündigten Kampagnen ableiten.

### Pricing

Free Tier: Die Gewichte sind unter Apache 2.0 kostenlos nutzbar, auch kommerziell. Kosten entstehen für eigene Rechenleistung. Die optionale Textsteuerung verursacht Kosten pro Token beim gewählten Sprachmodell auf Amazon Bedrock; Amazon beziffert ein Beispiel mit etwa USD 27 pro 1'000 Prognosen. Ein gehostetes Angebot mit eigenem Preis ist für Chronos-3 nicht dokumentiert, CHF-Preise ebenfalls nicht.

### Datenschutz

Serverstandort: Ohne Textsteuerung läuft Chronos-3 vollständig auf eigener Hardware oder in der eigenen Cloud, die Daten verlassen die eigene Infrastruktur nicht. Mit Textsteuerung gehen die Kontexthinweise an ein Sprachmodell auf Amazon Bedrock, der Ort hängt von der gewählten Bedrock-Region ab. Policies: Lizenz Apache 2.0, Modellkarte auf Hugging Face, Code im Repository chronos-forecasting. Ein Vertragsverhältnis mit Amazon besteht für das Modell selbst nicht. DSGVO und DSG: Bei lokalem Betrieb liegt die Einhaltung vollständig in der eigenen Verantwortung und ist gut steuerbar; Zeitreihen enthalten meist keine Personendaten, Kontexttexte sollten ebenfalls keine enthalten. Self-Hosting ist möglich und der Normalfall.

### Stärken

- Offenheit: Apache 2.0, kommerziell nutzbar, lokal betreibbar.
- Kontext: Aktionen und Ereignisse fliessen als Text in die Prognose ein.
- Skalierung: Fünf Grössen, die kleinsten laufen ohne GPU.
- Fragen über Zeiträume: Summen und Spitzenwerte werden direkt prognostiziert.

### Schwächen

- Fachwissen: Einsatz verlangt Python und Grundkenntnisse in Prognosemethoden.
- Textsteuerung: Nur über Amazon Bedrock dokumentiert, Sprachen der Hinweise nicht angegeben.
- Feintuning: Noch nicht verfügbar.
- Evidenz: Benchmarks stammen vom Anbieter.

### Einschätzung für die Praxis

Chronos-3 ist für Unternehmen interessant, die regelmässig planen und bisher mit Tabellen oder einfachen statistischen Verfahren prognostizieren. Ein Test lohnt sich mit einer Datenreihe, für die es bereits Prognosen gibt: Die letzten zwölf Monate zurückhalten, mit Base oder Small prognostizieren und den Fehler mit dem bisherigen Verfahren vergleichen. Die Textsteuerung erst in einem zweiten Schritt prüfen, weil sie einen Clouddienst einbezieht. Ohne interne Datenkompetenz oder externe Begleitung bleibt der Nutzen begrenzt.

**Relevanzbewertung:** 7,4/10

---

## 4. DR Tulu 2

**Kategorie:** Recherche  
**Relevanzbewertung:** 6,8/10  
**Website:** https://huggingface.co/allenai/DR-Tulu2-4B  
**Aktualitätssignal:** Das Allen Institute for AI (Ai2) hat DR Tulu 2 am 1. Dezember 2026 veröffentlicht, als zweite von vier Veröffentlichungen der Reihe Beyond the Model.

### Kurzbeschreibung

Offener Recherche-Agent mit 4 Milliarden Parametern, der im Web sucht, Seiten liest und daraus Antworten mit Belegen erstellt, für Organisationen mit eigener KI-Infrastruktur.

Ein Deep-Research-Agent beantwortet eine Frage nicht aus dem Gedächtnis, sondern sucht in mehreren Runden, liest Quellen und fasst die Ergebnisse zusammen. DR Tulu 2 nutzt dafür zwei Werkzeuge: eine Suche, die Ausschnitte der zehn besten Treffer liefert, und ein Web-Terminal, das ganze Seiten abruft und mit Befehlen wie grep durchsucht. Das Modell basiert auf Qwen3.5-4B und wurde mit Reinforcement Learning trainiert, also durch Belohnung erfolgreicher Rechercheläufe, ohne ein grösseres Modell nachzuahmen. Ai2 veröffentlicht Gewichte, Code und das Framework DR-Anything, mit dem sich Suchumgebungen für das Training simulieren lassen.

Nach Angaben von Ai2 steigt der Durchschnitt über zehn Benchmarks von 30,8 beim Ausgangsmodell auf 49,3 und liegt damit 0,9 Punkte hinter einem rund hundertmal grösseren Modell. Eine unabhängige Prüfung liegt nicht vor. Das Modell arbeitet nur auf Englisch und ist nicht für Programmieraufgaben oder Antworten aus eigenem Wissen gedacht. Für eine Sitzung mit 128'000 Tokens Kontext empfiehlt Ai2 eine GPU mit 24 GB Speicher, 32 GB Arbeitsspeicher und 10 GB freien Speicherplatz. Die Live-Websuche läuft über die Dienste Serper und Jina, alternativ über einen lokalen Suchindex. Eine gehostete Demo gibt es nicht.

### Nutzungsszenarien

- Marktbeobachtung: Englischsprachige Fragen zu Wettbewerbern oder Regulierung auf eigener Hardware recherchieren lassen.
- Wissensmanagement: Den Agenten mit einem lokalen Suchindex über interne englische Dokumente betreiben, ohne Websuche.
- IT und Innovation: Einen eigenen Recherche-Assistenten aufbauen und das Training mit DR-Anything auf das eigene Fachgebiet ausrichten.
- Hochschulen: Rechercheabläufe nachvollziehbar untersuchen, weil Gewichte, Code und Trainingsdaten offen sind.

### Pricing

Free Tier: Modell und Code sind unter Apache 2.0 kostenlos. Kosten entstehen für Hardware oder Cloud-GPUs und für die Such-APIs Serper und Jina bei Live-Websuche; deren Preise sind in den Ai2-Quellen nicht angegeben. Ein kommerzielles Angebot von Ai2 gibt es nicht, CHF-Preise sind nicht dokumentiert.

### Datenschutz

Serverstandort: Das Modell läuft auf eigener Hardware oder in der gewählten Cloud. Bei Live-Websuche gehen die Suchanfragen und abgerufenen Adressen an Serper und Jina, also an Drittanbieter; mit lokalem Suchindex bleibt alles intern. Policies: Lizenz Apache 2.0, die Modellkarte nennt Forschung und Bildung als vorgesehenen Zweck gemäss den Responsible Use Guidelines von Ai2 und benennt Missbrauchsrisiken wie das Zusammenstellen von Personendossiers. DSGVO und DSG: Bei lokalem Betrieb ohne externe Suche liegt die Einhaltung in der eigenen Hand; bei Live-Suche braucht es eine Prüfung der Suchdienste. Recherchen zu Personen sind datenschutzrechtlich heikel und sollten ausgeschlossen werden. Self-Hosting ist möglich und der vorgesehene Betrieb.

### Stärken

- Offenheit: Gewichte, Code und Trainingsumgebung unter Apache 2.0.
- Datenhoheit: Mit lokalem Suchindex vollständig intern betreibbar.
- Ressourcen: Läuft auf einer einzelnen GPU mit 24 GB.
- Nachvollziehbarkeit: Werkzeugaufrufe sind einsehbar.

### Schwächen

- Sprache: Nur Englisch.
- Aufwand: Kein fertiges Produkt, Einrichtung verlangt Fachwissen.
- Evidenz: Benchmarks stammen von Ai2, keine unabhängige Prüfung.
- Zweck: Die Modellkarte nennt Forschung und Bildung, eine kommerzielle Nutzung ist vorab zu prüfen.

### Einschätzung für die Praxis

DR Tulu 2 ist ein Baustein für IT-Abteilungen, Hochschulen und Beratungen, die Recherche-Agenten selbst betreiben wollen, kein Werkzeug für Fachabteilungen. Für deutschsprachige Recherchen ist es nicht geeignet. Ein Test lohnt sich, wenn eine GPU mit 24 GB vorhanden ist: zehn englische Rechercheaufgaben mit bekannter Antwort stellen, einmal mit lokalem Index und einmal mit Websuche, und Quellenqualität sowie Laufzeit festhalten. Recherchen zu Personen gehören nicht in den Test.

**Relevanzbewertung:** 6,8/10

---

## 5. ChatGPT Dots

**Kategorie:** Agents  
**Relevanzbewertung:** 7,9/10  
**Website:** https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/  
**Aktualitätssignal:** OpenAI hat Dots am 2. Dezember 2026 auf ChatGPT Plus und Business Standard ausgeweitet, sie in Enterprise-Arbeitsbereichen standardmässig eingeschaltet und die Verfügbarkeit auf EWR, Grossbritannien und die Schweiz ausgedehnt. Enterprise-Teams nutzen Dots bis 13. Januar 2027 ohne Zusatzkosten.

### Kurzbeschreibung

Dauerhaft arbeitende KI-Agenten in ChatGPT mit eigenem Cloud-Rechner, die Aufgaben über mehrere Tage verfolgen und App-Verbindungen nutzen, für Wissensarbeitende und Teams.

Ein Dot ist ein Agent, der zwischen Gesprächen weiterarbeitet, mehrere Projekte parallel betreut und von sich aus aktiv werden kann. Jeder Dot hat einen eigenen Cloud-Rechner mit Browser. Im Leerlauf sucht er mit reinem Lesezugriff in verbundenen Apps nach Möglichkeiten zu helfen. Eigene Regeln legen fest, welche Aktionen erlaubt, freigabepflichtig oder gesperrt sind; heikle Schritte wie Passwortänderungen bleiben manuell, und die Aktivitätsansicht zeigt, woran ein Dot arbeitet. Nach Freigabe meldet er sich mit gespeicherten Zugangsdaten aus 1Password oder dem ChatGPT-Passwortmanager bei Websites an.

Erreichbar sind Dots in ChatGPT, in Slack, per Sprache in ChatGPT und Apple CarPlay sowie für berechtigte Pro-Nutzer:innen per iMessage oder RCS. Verbunden werden E-Mail und Kalender von Google, Microsoft oder iCloud, Google Drive und über 10'000 Plugins, darunter HubSpot, Atlassian und Figma. Einkäufe über ChatGPT Wallet sind nur in den USA möglich. Eigene E-Mail-Adressen für Dots sind angekündigt, Besprechungsnotizen in Entwicklung. In Plus arbeiten Dots überwiegend mit GPT-6.2 Sol.

### Nutzungsszenarien

- Geschäftsleitung: Einen Dot täglich Posteingang und Kalender lesen lassen und offene Zusagen in einer Liste nachhalten.
- Vertrieb: Vor Kundenterminen Informationen aus HubSpot und dem Web zu einem Briefing zusammenstellen lassen.
- Projektleitung: Offene Punkte in Atlassian-Projekten beobachten und bei Verzug eine Zusammenfassung in Slack schicken lassen.
- Assistenz: Reisen oder Bestellungen recherchieren und vergleichen lassen, die Buchung bleibt bei der Person.

### Pricing

Dots haben keinen eigenen Preis. Enthalten in Plus (USD 20 pro Monat), Pro (USD 100 pro Monat), Business Standard und Business Premium, vorübergehend mit erweitertem Nutzungsumfang; konkrete Limits sind nicht veröffentlicht. Free und Go haben keinen Zugang. Aufgaben, die ein Dot in Codex oder ChatGPT Work startet, zählen zum normalen Kontingent. Enterprise: ohne Zusatzkosten bis 13. Januar 2027, ab 14. Januar 2027 kostenpflichtig, der Tarif ist nicht veröffentlicht. Business-Preise und CHF-Preise nicht dokumentiert.

### Datenschutz

Serverstandort: Für Enterprise und Edu bietet OpenAI Datenresidenz in Europa (EWR und Schweiz) für Speicherung und Inferenz. Für Dots nennt der Hilfeartikel Speicherung in den Residenzregionen und Inferenz in Europa oder den USA. Daten, die über Apps und MCP an Dritte gehen, können ausserhalb der gewählten Region verarbeitet werden. Training: Inhalte aus Business, Enterprise und Edu verwendet OpenAI standardmässig nicht zur Modellverbesserung; in privaten Plänen lässt sich das steuern. Policies: Neues Dots Privacy Center mit Zugriffsübersicht, Entfernen von Plugins und Freigabe vor dem E-Mail-Versand. In Enterprise sind Dots standardmässig aktiv und müssen von Admins abgeschaltet werden, wenn sie nicht gewünscht sind. DSGVO und DSG: Für personenbezogene Daten von Kund:innen kommen nur Business oder Enterprise in Frage, Enterprise mit Datenresidenz Europa; Plus mit Privatkonto nicht. Self-Hosting ist nicht möglich.

### Stärken

- Verfügbarkeit: Erstmals in der Schweiz und im EWR für Einzelpläne nutzbar.
- Kontrolle: Eigene Regeln, Freigaben vor E-Mails und Käufen, Aktivitätsansicht.
- Anbindung: Mail, Kalender, Drive und über 10'000 Plugins.
- Datenresidenz: Speicherung und Inferenz in Europa für Enterprise möglich.

### Schwächen

- Voreinstellung: In Enterprise standardmässig eingeschaltet.
- Transparenz: Nutzungslimits in Plus und Enterprise-Tarif nicht veröffentlicht.
- Angriffsfläche: Zugriff auf Postfächer, Kalender und gespeicherte Logins.
- Rollout: Freischaltung in Plus schrittweise, Wallet nur in den USA.

### Einschätzung für die Praxis

Enterprise-Admins sollten noch vor Weihnachten entscheiden, ob Dots aktiv bleiben, und vor dem 14. Januar 2027 den Tarif klären. Für Teams lohnt ein Pilot mit zwei Personen, reinem Lesezugriff auf Kalender und ein Projektwerkzeug, Freigabepflicht für jeden Versand und einer wöchentlichen Durchsicht der Aktivitätsansicht. Gespeicherte Logins und Zugriff auf Postfächer mit Kundendaten gehören nicht in den Pilot. Einzelpersonen in der Schweiz können Dots mit Plus testen, sollten aber keine Daten Dritter verbinden.

**Relevanzbewertung:** 7,9/10

---

## 6. Notion Notetaker

**Kategorie:** Transkription  
**Relevanzbewertung:** 8,2/10  
**Website:** https://www.notion.com/releases/2026-12-01  
**Aktualitätssignal:** Notion hat am 1. Dezember 2026 die bisherigen KI-Besprechungsnotizen als Notion Notetaker neu lanciert, mit Kalender-Synchronisation, Sprecherkennzeichnung für Zoom und Google Meet und neuen Admin-Regeln für Einwilligung und Aufbewahrung.

### Kurzbeschreibung

Transkription und Zusammenfassung von Besprechungen direkt in Notion, mit Aufgaben, Projektplänen und Folge-E-Mails aus den Notizen, für Teams, die ihre Arbeit bereits in Notion organisieren.

Notion Notetaker nimmt Online-Besprechungen und persönliche Gespräche auf, transkribiert sie und erstellt eine Zusammenfassung mit Aufgaben. Aufgenommen wird am eigenen Gerät: Die Desktop-App ab Version 4.7.0 für macOS 13 und Windows erfasst Mikrofon und Systemton und funktioniert so mit Zoom, Google Meet und Microsoft Teams. Im Browser und in der Mobile-App wird nur das Mikrofon erfasst, was für Gespräche vor Ort passt. Ein Bot, der dem Meeting als Teilnehmer beitritt, ist nicht vorgesehen. Mit Kalender-Synchronisation startet die Aufnahme automatisch.

Aus den Notizen entstehen geteilte Dokumente, Projektpläne mit Verantwortlichen und Terminen oder Folge-E-Mails im eigenen Ton. Sprecherkennzeichnung gibt es in unterstützten Sprachen, darunter Deutsch, Französisch und Italienisch; Sprechernamen aus Zoom brauchen einen Mac, aus Google Meet ein Chrome-Add-on. Pro Person sind 10 Stunden am Tag möglich, offline funktioniert die Funktion nicht. Audiodateien in AAC, M4A, MP3 und WAV lassen sich hochladen. Verbundene Agenten können Transkripte als Kontext nutzen.

### Nutzungsszenarien

- Führung: Aus der wöchentlichen Teamsitzung direkt Aufgaben mit Verantwortlichen und Terminen im Projektboard anlegen.
- Vertrieb: Nach einem Kundengespräch eine Folge-E-Mail im eigenen Ton entwerfen lassen und vor dem Versand prüfen.
- Workshops: Persönliche Gespräche über die Mobile-App aufnehmen und die Zusammenfassung im Projektdokument ablegen.
- Wissensmanagement: Entscheide aus Besprechungen durchsuchbar machen und Agenten als Kontext zur Verfügung stellen.

### Pricing

Free Tier: Free und Plus (USD 10 pro Person und Monat) enthalten nur eine begrenzte Testversion von Notion AI, Notetaker ist dort nicht aufgeführt. Business: USD 20 pro Person und Monat mit 1'500 Standard- und 500 Select-Credits für KI pro Person und Monat, Notetaker enthalten. Enterprise: Preis auf Anfrage, mit automatischer Transkriptlöschung und Datenresidenz. Bei jährlicher Zahlung bis 20 Prozent günstiger. Kein separater Aufpreis für Notetaker. CHF-Preise nicht dokumentiert.

### Datenschutz

Bot und Audio: Kein sichtbarer Bot, aufgenommen wird am Gerät. Audio wird standardmässig nicht dauerhaft gespeichert: Bei Live-Aufnahmen bleibt eine lokale Kopie bis 24 Stunden, die Subprozessoren speichern kein Audio, bei Fehlern liegt es bis zu drei Tage bei Notion. Mobile Aufnahmen werden nach der Verarbeitung gelöscht, bei Fehlern spätestens nach 30 Tagen. Lokale Audiospeicherung ist standardmässig aus. Spracherkennung: In der Cloud bei Subprozessoren, genannt sind OpenAI, Anthropic, Baseten Labs, X.AI und AssemblyAI, deren Regionen nicht angegeben sind. Bei den Subprozessoren gilt eine Aufbewahrung von einem Tag, in Enterprise Nullspeicherung bei den Sprachmodell-Anbietern. Notion trainiert keine Modelle mit Kundeninhalten. Serverstandort: Datenresidenz nur in Enterprise, mit Frankfurt als Region und Irland als Backup; die Verarbeitung durch Subprozessoren kann ausserhalb erfolgen, und ob Transkripte erfasst sind, ist nicht ausdrücklich dokumentiert. Einwilligung: Notion verlangt die Zustimmung aller Teilnehmenden; Owners können eine automatische Hinweisansage für alle erzwingen. DSGVO und DSG: Für vertrauliche Besprechungen ist Enterprise mit Datenresidenz und Transkriptlöschung die passende Stufe, Business speichert in den USA. Self-Hosting ist nicht möglich.

### Stärken

- Kein Bot: Aufnahme am Gerät, auch für Teams-Besprechungen.
- Audio: Standardmässig keine dauerhafte Speicherung.
- Einwilligung: Automatische Hinweisansage für alle Mitglieder erzwingbar.
- Weiterverarbeitung: Notizen werden direkt zu Aufgaben, Plänen und E-Mails.

### Schwächen

- Bezahlstufe: Erst ab Business, Datenresidenz und Transkriptlöschung nur in Enterprise.
- Subprozessoren: Fünf Anbieter ohne Angabe der Verarbeitungsregion.
- Unsichtbarkeit: Ohne Bot sehen externe Teilnehmende die Aufnahme nicht, die Einwilligung hängt an der Disziplin der Nutzer:innen.
- Sprechernamen: Für Zoom nur auf dem Mac, für Meet nur mit Chrome-Add-on.

### Einschätzung für die Praxis

Für Teams, die bereits mit Notion Business oder Enterprise arbeiten, ist der Notetaker die naheliegende Wahl, weil Notizen ohne Umweg zu Aufgaben werden. Vor dem Einsatz sollten Owners die automatische Hinweisansage erzwingen und in Enterprise die Transkriptlöschung nach der Zusammenfassung aktivieren. Ein Test mit internen Sitzungen über zwei Wochen zeigt, wie gut Deutsch und Schweizerdeutsch erkannt werden. Gespräche mit externen Personen erst aufnehmen, wenn das Einwilligungsverfahren festgelegt ist.

**Relevanzbewertung:** 8,2/10

---

## Quellen

- AI Weekly. (2026, 3. Dezember). AI news for Thursday, December 3, 2026. https://aiweekly.co/ai-news-today/edition/2026-12-03
- Ai2. (2026, 1. Dezember). DR Tulu 2. Hugging Face Blog. https://huggingface.co/blog/allenai/dr-tulu2
- Ai2. (o. D.). allenai/DR-Tulu2-4B [Modellkarte]. Hugging Face. https://huggingface.co/allenai/DR-Tulu2-4B
- Amazon Science. (2026, 4. Dezember). Introducing Chronos-3: Steering forecasts with natural language. https://amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language
- Amazon Web Services. (o. D.). AWS Quick FAQs. https://aws.amazon.com/quick/faqs/
- Amazon Web Services. (o. D.). AWS Quick pricing. https://aws.amazon.com/quick/pricing/
- Amazon. (o. D.). amazon/chronos-3 [Modellkarte]. Hugging Face. https://huggingface.co/amazon/chronos-3
- BornCity. (2026, 2. Dezember). AWS Quick: Essentials-Abo kostet 3 US-Dollar pro Nutzer und Monat. https://borncity.com/news/aws-quick-essentials-abo-kostet-3-us-dollar-pro-nutzer-und-monat/
- Classmethod. (2026, 30. November). AWS Quick Docs preview. https://dev.classmethod.jp/en/articles/20261130-aws-quick-docs-preview/
- Data Studios. (2026). ChatGPT dots: Plus worldwide, EU, UK, Switzerland, Enterprise default. https://www.datastudios.org/post/chatgpt-dots-plus-worldwide-eu-uk-switzerland-enterprise-default
- Krea. (2024, 20. Mai). Privacy policy. https://www.krea.ai/privacy
- Krea. (2026, 3. Dezember). Introducing Krea Bots. https://www.krea.ai/blog/introducing-krea-bots
- Krea. (o. D.). Bots overview. https://www.krea.ai/docs/user-guide/bots/overview
- Krea. (o. D.). Pricing. https://www.krea.ai/pricing
- Krea. (o. D.). Terms of service. https://www.krea.ai/terms
- Let's Data Science. (2026, 1. Dezember). Ai2 releases DR Tulu 2, open 4B deep research agent. https://letsdatascience.com/news/ai2-releases-dr-tulu-2-open-4b-deep-research-agent-4b8632cd
- Notion. (2026, 1. Dezember). December 1, 2026 [Release Notes]. https://www.notion.com/releases/2026-12-01
- Notion. (o. D.). AI Meeting Notes security & privacy. https://www.notion.com/help/ai-meeting-notes-security-and-privacy
- Notion. (o. D.). An admin's guide to setting up Notion Notetaker. https://www.notion.com/help/guides/an-admins-guide-to-setting-up-notion-notetaker
- Notion. (o. D.). Data residency for Notion. https://www.notion.com/help/data-residency
- Notion. (o. D.). How to use Notion Notetaker. https://www.notion.com/help/how-to-use-notion-notetaker
- Notion. (o. D.). Pricing. https://www.notion.com/pricing
- OpenAI. (2026). Introducing dots. https://openai.com/index/introducing-dots/
- OpenAI. (2026, 2. Dezember). Bringing dots to more people in ChatGPT. https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/
- OpenAI. (o. D.). Data residency and inference residency for ChatGPT. https://help.openai.com/en/articles/9903489-data-residency-for-chatgpt-enterprise-and-edu
- Reworked. (2026). AWS Quick expands into workplace productivity with three new apps. https://www.reworked.co/collaboration-productivity/aws-quick-expands-into-workplace-productivity-with-three-new-apps/
- Tech or Coffee. (2026, 1. Dezember). Notion launches Notetaker: AI meeting notes that file themselves into your workspace. https://techorcoffee.com/blog/notion-launches-notetaker-ai-meeting-notes-that-file-themselves-into-your-workspace
- TechRepublic. (2026, 30. November). AWS Quick unveils AI Docs, Sheets, and Slides. https://www.techrepublic.com/article/news-aws-quick-docs-sheets-slides-preview/
- TestingCatalog. (2026, 2. Dezember). OpenAI brings dots to ChatGPT Plus and expands in Europe. https://testingcatalog.com/openai-brings-dots-to-chatgpt-plus-and-expands-in-europe
