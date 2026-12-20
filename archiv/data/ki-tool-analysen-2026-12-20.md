# KI-Tool-Analysen KW 51/2026

**Datum:** 20. Dezember 2026  
**Recherchezeitraum:** 13. bis 20. Dezember 2026

## Wochenzusammenfassung

KI verlässt in dieser Woche das Chatfenster und arbeitet dort, wo Menschen arbeiten: im Mailprogramm, im CRM, im Dateiablagesystem. Dafür braucht sie Rechte, die bisher nur Menschen hatten: Bildschirmaufnahme, Bedienung von Maus und Tastatur, Lese- und Schreibzugriff auf Dateien. ChatGPT Skydive verlangt Bildschirmaufnahme und Gerätesteuerung und ist in der Schweiz und der EU nur mit Business-Premium-Plätzen für 100 bis 125 US-Dollar pro Monat nutzbar; Claude Quick Write tippt in jede Anwendung, ist aber nur in Privatplänen ohne Auftragsverarbeitungsvertrag verfügbar; das Box-Plugin für Claude schreibt Ergebnisse direkt in die Ablage zurück und übernimmt dafür die bestehenden Box-Berechtigungen. Die Einführung solcher Werkzeuge wird damit zu einer Frage der Rechtevergabe durch die IT und nicht mehr der Werkzeugwahl einzelner Mitarbeitender. Je näher KI am Betriebssystem arbeitet, desto stärker bestimmt die Rechtevergabe ihren Nutzen und ihr Risiko.

- Gemini 4 Helium (7,8/10): Das neue schnelle Modell von Google braucht für gleiche Ergebnisse deutlich weniger Ausgabe-Tokens und ist in der Gemini-App, in Workspace und über Vertex AI mit Auftragsverarbeitungsvertrag verfügbar.
- Box Plugin for Claude (7,5/10): Claude holt Dateien aus Box, bearbeitet sie und legt die Ergebnisse wieder dort ab, unter den bestehenden Berechtigungen und mit Branchen-Skills für Finanzdienstleistungen, Life Sciences und Recht.
- Claude Quick Write (7,4/10): Diktat und Schreibaufträge per Tastendruck in fast jeder Anwendung, auf Deutsch, ohne Speicherung des Audios und bereits im Gratisplan.
- Praxisregel: Bevor ein KI-Werkzeug Bildschirm, Tastatur oder Dateiablage nutzen darf, schriftlich festhalten, welche Anwendungen freigegeben sind, welche Daten dabei sichtbar werden und unter welchem Vertrag sie verarbeitet werden.

**Trend:** KI arbeitet direkt in Anwendungen, Dateien und auf dem Bildschirm, und die Rechtevergabe entscheidet über Nutzen und Risiko.

**Update vom 20. Dezember 2026, ChatGPT Skydive:** OpenAI gewährt bis 2. Januar 2027 auch Business-Standard-Plätzen bis zu eine Stunde Skydive pro Woche, auch in der Schweiz und der EU. Ein Pilot ist damit ohne Premium-Platz möglich; danach entfällt der Zugang ohne Upgrade.

| Kategorie | Tool | Relevanz |
|---|---|---:|
| Text | Gemini 4 Helium | 7,8/10 |
| Design | Lyria 4 | 6,7/10 |
| Data / Wissen | Box Plugin for Claude | 7,5/10 |
| Recherche | Hydra 1 Flash | 7/10 |
| Agents | ChatGPT Skydive | 7,3/10 |
| Transkription | Claude Quick Write | 7,4/10 |

---

## 1. Gemini 4 Helium

**Kategorie:** Text  
**Relevanzbewertung:** 7,8/10  
**Website:** https://gemini.google/  
**Aktualitätssignal:** Google hat am 18. Dezember 2026 Gemini 4 Helium veröffentlicht, Nachfolger von Gemini 4 Hydrogen. Das Modell ist zugleich Standardmodell des neuen Gemini-Agenten, den Google in derselben Woche für Workspace-Business-Pläne freigeschaltet hat.

### Kurzbeschreibung

Schnelles Sprachmodell für grosse Mengen an Aufgaben, parallele Teilaufgaben von Agenten und Programmierarbeit, für Unternehmen in Workspace und für Entwickler:innen über die API.

Gemini 4 Helium ist die schnelle Ausführungsstufe der Gemini-4-Familie. Google ordnet es so ein, dass das grössere Modell Gemini 4 Neon offene, schwierige Aufgaben koordiniert und Helium klar abgegrenzte Teilaufgaben erledigt, etwa das Auslesen von Dokumenten, das Einordnen von Anfragen oder einzelne Programmierschritte. Gegenüber dem Vorgänger soll es bei gleicher Leistung über 40 Prozent weniger Ausgabe-Tokens erzeugen; Tokens sind die Rechen- und Abrechnungseinheiten eines Sprachmodells. Das Kontextfenster umfasst eine Million Tokens, was mehreren hundert Seiten Text entspricht.

In der Gemini-App wählt die automatische Modellauswahl Helium auch im Gratisplan, wenn es zur Anfrage passt. Abonnent:innen von Google AI Pro und Ultra erhalten es zusätzlich im KI-Modus der Google-Suche. Unternehmen mit Workspace Business Standard und Plus nutzen es über Gemini for Business und den Gemini-Agenten, der mehrstufige Aufgaben über Gmail, Drive und Kalender ausführt. Ein offizielles Modelldatenblatt war bei Redaktionsschluss nicht einsehbar; die Leistungswerte stammen aus Fachberichten. Auffällig ist ein tiefer Wert in einem Test für sicheren Programmcode.

### Nutzungsszenarien

- Dokumentenverarbeitung: Hunderte Rechnungen, Verträge oder Bewerbungen parallel auslesen und strukturiert ablegen.
- Lange Unterlagen: Ausschreibungen oder Vertragswerke mit mehreren hundert Seiten in einem Durchgang zusammenfassen und nach Klauseln befragen.
- Workspace-Agent: Wiederkehrende Aufgaben über Gmail, Drive und Kalender im Team automatisieren, mit vom Admin freigegebenen Verbindungen.
- Programmierung: Kleinere Programmierschritte schneller und günstiger ausführen, mit anschliessender Sicherheitsprüfung des Codes.

### Pricing

Free Tier: In der Gemini-App über die automatische Modellauswahl ohne Kosten. Google AI Plus CHF 5, AI Pro CHF 17, AI Ultra CHF 100 oder CHF 170 pro Monat. Workspace-Teampläne: Standard USD 20 (jährlich) bzw. 25 (monatlich), Premium USD 100 bzw. 125, Enterprise USD 30 bzw. 35 pro Person und Monat. Vertex AI pro Million Tokens: Eingabe USD 1.50, Ausgabe USD 7.50 am globalen Endpunkt; regionale Endpunkte USD 1.65 bzw. 8.25; Batch zum halben Preis. Ob die Gemini-API für Helium ein Gratiskontingent bietet, ist nicht dokumentiert.

### Datenschutz

Serverstandort: In Vertex AI bleiben gespeicherte Daten in der gewählten Region; mit der Multiregion EU erfolgt auch die Verarbeitung in EU-Staaten, ausdrücklich aber nicht in der Schweiz. Der günstigste Preis gilt für den globalen Endpunkt, der keine Datenresidenz garantiert. Policies: Bei bezahlter API-Nutzung und Vertex AI werden Inhalte nicht zur Produktverbesserung genutzt, es gilt der Data Processing Addendum von Google Cloud. Für Nutzer:innen im EWR und in der Schweiz gelten die Bedingungen der bezahlten Dienste auch bei Gratisnutzung der API. In Gemini for Business werden Inhalte ohne Erlaubnis weder von Menschen geprüft noch für Training verwendet; Datenregionen und Vault gelten zum Start nicht. DSGVO und DSG: Mit Auftragsverarbeitungsvertrag einsetzbar; für Schweizer Personendaten einen regionalen Endpunkt wählen und die Region prüfen. Für das Modell spezifische Zertifikate sind nicht dokumentiert. Self-Hosting ist nicht möglich.

### Stärken

- Kosten: Veröffentlichte, tiefe Tokenpreise, Batch zum halben Preis.
- Verfügbarkeit: In App, Workspace, API und Vertex AI gleichzeitig nutzbar.
- Vertrag: Auftragsverarbeitungsvertrag und kein Training bei bezahlter Nutzung.
- Kontext: Eine Million Tokens für lange Unterlagen.

### Schwächen

- Datenresidenz: EU-Verarbeitung schliesst die Schweiz aus, der globale Endpunkt garantiert keine Region.
- Workspace: Datenregionen gelten für den Gemini-Agenten zum Start nicht.
- Transparenz: Offizielles Modelldatenblatt und Leistungswerte nicht verifiziert.
- Code: Tiefer Wert im Test für sicheren Programmcode.

### Einschätzung für die Praxis

Für Unternehmen, die grosse Mengen an Dokumenten oder Anfragen automatisiert verarbeiten, ist Gemini 4 Helium ein naheliegender Kandidat: schnell, günstig und mit Vertrag nutzbar. Wer Schweizer Personendaten verarbeitet, plant die Region bewusst ein und rechnet mit rund zehn Prozent Aufpreis für einen regionalen Endpunkt. Testen lässt sich das Modell mit einem eng umrissenen Stapel von 50 echten Dokumenten, bei dem Ergebnis, Kosten pro Dokument und Fehlerquote gegen den heutigen Ablauf gemessen werden. Generierter Code gehört vor dem Einsatz in eine Sicherheitsprüfung.

**Relevanzbewertung:** 7,8/10

---

## 2. Lyria 4

**Kategorie:** Design  
**Relevanzbewertung:** 6,7/10  
**Website:** https://deepmind.google/models/lyria/  
**Aktualitätssignal:** Google DeepMind hat am 15. Dezember 2026 das Musikmodell Lyria 4 veröffentlicht, verfügbar in Flow Music, in Google AI Studio und über die Gemini-API. In der Gemini-App startet es als frühe Vorschau für Google AI Ultra.

### Kurzbeschreibung

KI-Modell, das Musikstücke bis fünf Minuten erzeugt und einzelne Abschnitte oder Instrumente gezielt überarbeitet, für Marketing, Videoproduktion und Podcasts.

Lyria 4 erstellt vor dem eigentlichen Ton einen Songplan mit Zeitmarken: Tempo, Instrumentierung, Übergänge und Liedtext. Erst danach entsteht das Audio, in Studioqualität mit 48 kHz und einer Länge zwischen 45 Sekunden und fünf Minuten. Als Vorlage dienen Textbeschreibungen, eine gesummte Melodie, eine einzelne Instrumentenspur oder ein kurzer Stilausschnitt von 5 bis 20 Sekunden.

Neu ist die Bearbeitung bestehender Stücke. Einzelne Instrumentenspuren lassen sich herauslösen, austauschen oder neu arrangieren, ein bestimmter Zeitabschnitt lässt sich umschreiben, während der Rest unverändert bleibt, und ein ganzes Stück kann in ein anderes Genre übertragen werden. Liedtexte übersetzt das Modell in sechs Sprachen, Deutsch gehört nicht dazu. Jede erzeugte oder bearbeitete Spur trägt ein unhörbares Wasserzeichen (SynthID), das sich in der Gemini-App prüfen lässt. Google nennt selbst Schwächen bei sehr kurzen Änderungen in dichten Arrangements, bei Taktwechseln und bei der Aussprache in einigen Sprachen. Über die API sind Uploads mit Gesang derzeit nicht erlaubt.

### Nutzungsszenarien

- Marketing: Jingles für Kampagnen erstellen und Varianten per Genrewechsel für A/B-Tests erzeugen.
- Video: Hintergrundmusik für Produktvideos so anpassen, dass einzelne Abschnitte zu den Schnitten passen.
- Podcast: Intro, Outro und Übergänge aus einer gesummten Melodie entwickeln.
- Events: Musik für Keynotes oder Messeloops je nach Publikum mit anderen Instrumenten arrangieren.

### Pricing

Gemini-API: USD 0.10 pro Anfrage, nur im bezahlten Tarif, jede Bearbeitung zählt als eigene Anfrage (Angabe aus Fachberichten, auf der offiziellen Preisseite noch nicht aufgeführt). Kein Gratiskontingent in der API dokumentiert. Gemini-App: Nur in Google AI Ultra (USD 99.99 bzw. 199.99 pro Monat in den USA; CHF-Preis für Lyria 4 nicht dokumentiert). Preise und Credits in Flow Music nicht dokumentiert. Free Tier: nicht dokumentiert.

### Datenschutz

Serverstandort: nicht dokumentiert. Policies: Bei bezahlter API-Nutzung werden Eingaben und Ergebnisse nicht für Training genutzt, Google protokolliert sie befristet zur Missbrauchserkennung, es gilt ein Data Processing Addendum. Für Nutzer:innen im EWR und in der Schweiz gelten diese Regeln auch bei Gratisnutzung. Rechte: Google beansprucht kein Eigentum an den Ergebnissen, kann aber gleiche oder ähnliche Inhalte für andere erzeugen; die Verantwortung für die Nutzung liegt bei den Anwender:innen. Eine ausdrückliche Lizenz für kommerzielle Musiknutzung ist nicht dokumentiert, Lyria steht nicht auf der Liste der Google-Dienste mit Freistellung von Urheberrechtsansprüchen. Zu Lyria 3 läuft eine Klage von Musiker:innen wegen der Trainingsdaten. Länderverfügbarkeit von Flow Music nicht dokumentiert. DSGVO und DSG: Mit Auftragsverarbeitungsvertrag bei bezahlter API-Nutzung; eine spezifische Einordnung ist nicht dokumentiert. Self-Hosting ist nicht möglich.

### Stärken

- Bearbeitung: Abschnitte und einzelne Instrumente ändern, ohne das ganze Stück neu zu erzeugen.
- Qualität: Stücke bis fünf Minuten in 48 kHz.
- Kennzeichnung: SynthID-Wasserzeichen auf jeder Spur.
- Kosten: Klarer Preis pro Anfrage in der API.

### Schwächen

- Rechte: Keine ausdrückliche kommerzielle Lizenz und keine Freistellung dokumentiert.
- Sprache: Deutsch fehlt bei der Übersetzung von Liedtexten.
- Zugang: In der Gemini-App nur im teuren Ultra-Plan, Länderliste für Flow Music fehlt.
- API: Uploads mit Gesang nicht erlaubt.

### Einschätzung für die Praxis

Lyria 4 eignet sich für interne Präsentationen, Prototypen von Jingles und Entwürfe, die später von einer Agentur oder einem Komponisten umgesetzt werden. Für Werbung, monetarisierte Videos und Kundenprojekte fehlt eine klare Lizenz; hier zuerst die Nutzungsbedingungen prüfen und im Zweifel lizenzierte Produktionsmusik verwenden. Ein sinnvoller Test: ein bestehendes Produktvideo mit drei Varianten vertonen und intern bewerten, ohne die Ergebnisse zu veröffentlichen.

**Relevanzbewertung:** 6,7/10

---

## 3. Box Plugin for Claude

**Kategorie:** Data / Wissen  
**Relevanzbewertung:** 7,5/10  
**Website:** https://www.box.com/  
**Aktualitätssignal:** Box und Anthropic haben am 17. Dezember 2026 eine erweiterte Partnerschaft angekündigt: Das Box-Plugin für Claude nutzt neu die MCP-Dateiübertragung von Anthropic und bringt erste Branchen-Skills für Finanzdienstleistungen, Life Sciences und Recht. Es ist für alle Box-Kund:innen allgemein verfügbar.

### Kurzbeschreibung

Verbindung zwischen der Dateiablage Box und Claude, mit der Agenten Dokumente finden, bearbeiten und die Ergebnisse unter den bestehenden Berechtigungen wieder in Box ablegen, für Unternehmen mit grossen Dokumentbeständen.

Das Plugin verbindet Claude über das Model Context Protocol (MCP) mit Box. MCP ist ein offener Standard, über den KI-Assistenten auf externe Systeme zugreifen. Neu werden Dateien direkt an den Box-Server übertragen, statt den Umweg über das Gesprächsfenster zu nehmen. Claude kann so Dateien jedes Typs abrufen, verarbeiten und neue oder überarbeitete Dokumente zurück in Box speichern. Vor einer Anfrage lassen sich Dateien gezielt per @-Erwähnung auswählen, Änderungen werden vor dem Speichern in einer Vorschau geprüft.

Die Berechtigungen aus Box gelten weiter: Ein Agent sieht nur, was die angemeldete Person sehen darf. Die Anmeldung läuft über OAuth, der Admin muss die Integration in den Box-AI-Einstellungen freischalten. Dazu kommen vorbereitete Skills, also wiederholbare Arbeitsanweisungen mit Box-Inhalten, deren Ergebnisse für eine menschliche Prüfung aufbereitet werden: fehlende Angaben in Versicherungsanträgen markieren, Studienprotokolle vergleichen, einen virtuellen Datenraum für eine Due Diligence einrichten. Box gibt an, dass der direkte Dateiweg Tokens spart; gemessen ist das nicht.

### Nutzungsszenarien

- Versicherung: Antrags- und Schadendossiers vor der Entscheidung auf fehlende Unterlagen prüfen lassen.
- Transaktionen: Für eine Due Diligence einen virtuellen Datenraum mit Ordnerstruktur und Zugriffsrechten einrichten.
- Pharma und Medtech: Studienprotokolle und Berichte vergleichen und das Ergebnis mit Nachverfolgung in Box ablegen.
- Vertrieb und HR: Offerten aus freigegebenen Preislisten entwerfen und Onboarding-Unterlagen auf Deutsch, Französisch und Italienisch übertragen.

### Pricing

Kein Aufpreis für das Plugin dokumentiert; nötig sind ein Box-Plan und ein bezahltes Claude-Abo, welcher Claude-Plan genau, ist nicht dokumentiert. Box pro Person und Monat, mindestens drei Personen (USD): Business Starter 5, Business 15, Business Plus 25, Enterprise 35, Enterprise Plus 50, Enterprise Advanced ab 70. Die höheren Preise bei monatlicher Abrechnung liegen bei 7, 20, 33 und 47. KI-Einheiten: 1000 pro Monat in Enterprise, 2000 in Enterprise Plus, 20000 in Enterprise Advanced. Free Tier: kein Gratis-Business-Plan, nur eine Testphase. CHF-Preise nicht dokumentiert.

### Datenschutz

Serverstandort: Standardmässig speichert Box in den USA (Google Cloud). Box Zones bieten zehn Regionen, neu auch die Schweiz, als Zusatz ab Enterprise Plus; in der Region laufen Speicherung, Vorschau und Konvertierung, andere Verarbeitung erfolgt in den USA, die KI-Verarbeitung ist für Zones nicht dokumentiert. Datenfluss: Was Claude liest, wird Teil des Gesprächs und von Anthropic verarbeitet; eine Verarbeitung in der EU oder der Schweiz ist dafür nicht dokumentiert. Policies: Box trainiert ohne ausdrückliche Zustimmung nicht mit Kundeninhalten. Anthropic trainiert in kommerziellen Plänen standardmässig nicht mit Eingaben und Ausgaben. Beide bieten einen Auftragsverarbeitungsvertrag. Box stützt Übermittlungen auf das Data Privacy Framework EU-USA und Schweiz-USA sowie Standardvertragsklauseln und ist nach ISO 27001, 27017, 27018, 27701, SOC 2 Typ II und C5 zertifiziert. DSGVO und DSG: Auf der Box-Seite gut abgedeckt, die Übermittlung an Anthropic ist gesondert zu prüfen. Self-Hosting ist nicht möglich.

### Stärken

- Berechtigungen: Box-Rechte und Governance gelten auch für Agenten.
- Ablage: Ergebnisse landen direkt im Dokumentensystem statt per Kopieren.
- Compliance: Breite Zertifizierung, Data Privacy Framework Schweiz-USA, Box Zone Schweiz.
- Verfügbarkeit: Für alle Box-Kund:innen allgemein verfügbar.

### Schwächen

- Datenfluss: Inhalte gehen an Anthropic, ohne dokumentierte Verarbeitung in Europa.
- Kosten: Zwei Abos nötig, Schweizer Datenregion erst ab Enterprise Plus als Zusatz.
- Reife: Die MCP-Dateiübertragung ist neu, die genaue Claude-Voraussetzung unklar.
- Umfang: Skills erst für drei Branchen.

### Einschätzung für die Praxis

Für Unternehmen, die Box bereits als zentrale Ablage nutzen und Claude im Team einsetzen, ist das Plugin der direkteste Weg, KI auf echte Dokumente loszulassen, ohne die Rechtestruktur aufzuweichen. Vor dem Start klären, welche Ordner für Agenten freigegeben werden, und den Datenfluss zu Anthropic im Verzeichnis der Bearbeitungstätigkeiten erfassen. Ein guter Test ist ein abgeschlossenes Projektdossier mit bekannten Lücken, bei dem sich prüfen lässt, ob der Skill sie findet.

**Relevanzbewertung:** 7,5/10

---

## 4. Hydra 1 Flash

**Kategorie:** Recherche  
**Relevanzbewertung:** 7/10  
**Website:** https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research  
**Aktualitätssignal:** Perplexity hat am 16. Dezember 2026 Hydra 1 Flash veröffentlicht: offene Modellgewichte, eine quelloffene Steuerungssoftware und ein Kommandozeilenwerkzeug für Recherche-Teams aus mehreren KI-Agenten. Das Modell ist zudem über die Perplexity-API verfügbar.

### Kurzbeschreibung

Offenes Recherchemodell, bei dem mehrere Agenten eine Aufgabe aufteilen, sich vor irreführenden Quellen warnen und belegte Ergebnisse liefern, für Rechts-, Markt- und Finanzrecherche.

Hydra 1 Flash basiert auf GLM-5.3-Flash von Z.ai, einem Modell mit 321 Milliarden Parametern, von denen pro Rechenschritt nur ein Teil aktiv ist. Perplexity hat das Grundmodell nicht verändert, sondern kleine Zusatzmodule per Verstärkungslernen trainiert. Mehrere gleichartige Agenten arbeiten parallel, jeder mit eigenem Arbeitsgedächtnis. Ein Agent teilt die Aufgabe auf und gibt das Endergebnis ab, die anderen recherchieren Teilfragen. Über ein gemeinsames Nachrichtenbrett warnen sie sich vor irreführenden Quellen und vermeiden doppelte Arbeit.

Im Training prüfte ein Bewertungsagent jede zitierte Fundstelle gegen die gespeicherte Seite. Ob die veröffentlichte Version Quellen ebenso prüft, ist nicht dokumentiert. Im unabhängigen Vergleich von Vals AI führt Hydra bei Rechtsrecherche unter den offenen Modellen, mit rund 0.09 US-Dollar pro Aufgabe und knapp fünf Minuten Laufzeit; in der Gesamtwertung liegt es auf Rang 12 von 49. Perplexity selbst nennt eigene Vergleichswerte, die mit teuren Spitzenmodellen gleichziehen. Das Modell hält strukturierte Ausgabeformate nicht zuverlässig ein.

### Nutzungsszenarien

- Rechtsrecherche: Einen ersten Entwurf zu Rechtsprechung und Literatur mit gesicherten Fundstellen erstellen, den Jurist:innen anschliessend prüfen.
- Marktanalyse: Anbieter, Preise und Produktänderungen über viele Websites parallel erfassen.
- Due Diligence: Öffentliche Informationen zu einem Zielunternehmen aus Register, Presse und Verfahren nachvollziehbar sammeln, bei vertraulichen Mandaten auf eigener Infrastruktur.
- Finanzrecherche: Daten für Fragen von Analyst:innen zusammentragen und mit Quellen belegen.

### Pricing

Perplexity-API pro Million Tokens: Eingabe USD 0.15, Ausgabe USD 0.50, zwischengespeicherte Eingabe USD 0.03. Websuche USD 2.50 pro 1000 Aufrufe (USD 1.00 mit Fast Search), Seitenabruf USD 0.0005 pro Aufruf. Im Rechtsvergleich rund USD 0.09 pro Aufgabe. Die Modellgewichte sind kostenlos herunterladbar (Lizenz gemäss Fachberichten MIT, nicht selbst verifiziert). Ein Gratiskontingent der API ist nicht dokumentiert. Hardware für den Eigenbetrieb nicht dokumentiert; bei 321 Milliarden Parametern ist ein Server mit mehreren Rechenzentrums-GPUs nötig.

### Datenschutz

Self-Hosting: Möglich, da die Gewichte offen sind; damit lässt sich das Modell in der Schweiz oder der EU betreiben. Das Referenzwerkzeug ruft für Inferenz und Websuche standardmässig die Perplexity-API auf; ein vollständig lokaler Betrieb braucht eigene Inferenz und eine eigene Suche, die Konfiguration ist nicht dokumentiert. Über die API: Perplexity nutzt Kundeninhalte standardmässig nicht für das Training, Aufbewahrungsfristen hängen von Konfiguration und Konto ab, Zero Data Retention nur nach schriftlicher Vereinbarung. SOC 2 Typ II und ISO 27001:2022. Der Auftragsverarbeitungsvertrag stützt sich auf EU-Standardvertragsklauseln und irisches Recht; das Schweizer DSG wird nicht erwähnt. Serverstandort nicht dokumentiert. DSGVO und DSG: API-Nutzung bedeutet Verarbeitung durch einen US-Anbieter; für vertrauliche Akten ist der Eigenbetrieb der sauberere Weg.

### Stärken

- Offenheit: Gewichte frei verfügbar, Eigenbetrieb möglich.
- Kosten: Sehr tiefe Tokenpreise in der API.
- Methode: Agenten-Team mit gesicherten Fundstellen und kurzen Laufzeiten.
- Vergleich: Führend unter offenen Modellen bei Rechtsrecherche.

### Schwächen

- Leistung: Gesamtwertung nur Rang 12 von 49, eigene Vergleichswerte von Perplexity.
- Betrieb: Hohe Hardwareanforderungen, Referenzwerkzeug hängt an der Perplexity-API.
- Vertrag: Serverstandort und Aufbewahrung nicht dokumentiert, DSG nicht adressiert.
- Technik: Strukturierte Ausgaben unzuverlässig.

### Einschätzung für die Praxis

Hydra 1 Flash richtet sich an Kanzleien, Beratungen und Research-Teams mit eigener IT oder einem Entwicklungspartner, nicht an Einzelpersonen ohne technisches Umfeld. Spannend ist es dort, wo Recherchen vertraulich bleiben müssen und ein Betrieb auf eigener Infrastruktur gewünscht ist. Zum Test über die API eignen sich zehn abgeschlossene Rechercheaufträge mit bekanntem Ergebnis, bei denen Trefferquote, Belegqualität und Kosten pro Auftrag verglichen werden. Ergebnisse bleiben Entwürfe, die eine Fachperson prüft.

**Relevanzbewertung:** 7/10

---

## 5. ChatGPT Skydive

**Kategorie:** Agents  
**Relevanzbewertung:** 7,3/10  
**Website:** https://openai.com/index/meet-skydive/  
**Aktualitätssignal:** OpenAI hat am 14. Dezember 2026 Skydive für die ChatGPT-Desktop-App auf dem Mac vorgestellt, seit 18. Dezember ist es auch unter Windows verfügbar. In der Schweiz und der EU steht es regulär nur mit Business-Premium-Plätzen zur Verfügung; bis 2. Januar 2027 erhalten aktionsweise auch Business-Standard-Plätze bis zu eine Stunde pro Woche.

### Kurzbeschreibung

Funktion der ChatGPT-Desktop-App, die den Computer in Echtzeit per Sprache oder Text bedient, für Fachleute mit wiederkehrender Arbeit zwischen Anwendungen ohne Schnittstellen.

Skydive sieht den Bildschirm als Live-Video, hört über das Mikrofon zu und klickt, tippt und wechselt zwischen Anwendungen. Man schaut dabei zu und kann die Richtung jederzeit ändern. Die Funktion kann auch Markierungen auf dem Bildschirm einblenden, etwa um zu zeigen, wo in einer Software geklickt werden muss. OpenAI gibt an, dass Aufgaben im Benchmark OSWorld rund zwei statt elf Minuten dauern, bei ähnlicher Genauigkeit wie die bisherige Computersteuerung. Als Modell nennt OpenAI die GPT-6-Familie.

Sicherheitsprüfungen überwachen Aktionen in Echtzeit und können sie blockieren. Vor heiklen Schritten wie dem Senden einer Nachricht soll Skydive kurz pausieren; der Hilfeartikel beschreibt diesen Schritt allerdings nicht und rät, solche Momente selbst zu beobachten. Wer Maus oder Tastatur bewegt, pausiert die Funktion, zweimal Esc stoppt sie. Nötig sind die macOS-Rechte für Bildschirmaufnahme und Bedienungshilfen, unter Windows 10 ab Version 2004 oder Windows 11. Die Nutzungszeit ist begrenzt, mit Business Premium auf rund fünf Stunden pro Woche, und Zuhören im Hintergrund zählt mit. Unterstützte Sprachen und Admin-Steuerung für Business sind nicht dokumentiert.

### Nutzungsszenarien

- Datenübertragung: Angaben aus einem Webportal ohne Schnittstelle ins CRM oder ERP übernehmen lassen.
- Schulung: Mitarbeitenden in einer internen Software per Bildschirmmarkierung zeigen, wo was zu finden ist.
- Büroroutinen: Dokumente umbenennen und ablegen, Formulare ausfüllen und Berichte zusammenstellen.
- Freihändiges Arbeiten: Antworten im Mailprogramm per Sprache vorbereiten und vor dem Senden selbst prüfen.

### Pricing

ChatGPT Business mit Premium-Platz: USD 125 pro Person und Monat oder USD 100 bei jährlicher Abrechnung, rund fünf Stunden Skydive pro Woche. Standard-Plätze (USD 25 bzw. 20) enthalten Skydive regulär nicht; bis 2. Januar 2027, 10 Uhr Pazifikzeit, gibt es dort aktionsweise bis zu eine Stunde pro Woche, auch in der Schweiz und der EU. Pro-Pläne (Pro 100, 200, 500) mit 5, 10 bzw. 25 Stunden pro Woche, in der Schweiz, im EWR und in Grossbritannien jedoch nicht verfügbar; die genauen Pro-Preise waren nicht abrufbar. Zusätzliche Nutzung über Credits. Free Tier: nein, auch Plus erhält Skydive nicht. CHF-Preise nicht dokumentiert.

### Datenschutz

Bildschirm und Audio: Bilder, Videos und Ton aus Skydive werden nach Angaben von OpenAI nie gespeichert. Ausnahme: Markieren die Sicherheitsprüfungen ein Problem, kann OpenAI ein Transkript, eine Textzusammenfassung des Bildschirms und ein Protokoll der Aktionen aufbewahren. Training: OpenAI trainiert nicht mit Daten aus Skydive; Chats in ChatGPT folgen den normalen Einstellungen, Business-Daten werden standardmässig nicht für Training genutzt. Serverstandort: Business-Inhalte werden in der beim Abschluss gewählten Region gespeichert, ob Europa für Business und Skydive gilt, ist nicht dokumentiert; Protokolle zur Missbrauchserkennung liegen immer in den USA. Policies: Auftragsverarbeitungsvertrag verfügbar, SOC 2 Typ II, ISO 27001, 27017, 27018 und 27701. Verantwortliche für EWR und Schweiz ist OpenAI Ireland. DSGVO und DSG: Der Live-Bildschirm zeigt oft Daten Dritter wie E-Mails oder Kundendossiers; das gehört in die Datenschutz-Folgenabschätzung. Self-Hosting ist nicht möglich.

### Stärken

- Steuerung: Echtzeit-Bedienung per Sprache, jederzeit korrigierbar.
- Tempo: Deutlich schneller als die bisherige Computersteuerung von OpenAI.
- Daten: Keine Speicherung von Bildschirm und Ton, kein Training mit Skydive-Daten.
- Verfügbarkeit: Business Premium auch in der Schweiz und der EU.

### Schwächen

- Kosten: Business Premium für rund fünf Stunden pro Woche.
- Rechte: Bildschirmaufnahme und Gerätesteuerung eröffnen breiten Zugriff.
- Widerspruch: Ankündigung und Hilfeartikel beschreiben die Pause vor heiklen Aktionen unterschiedlich.
- Verwaltung: Keine Admin-Steuerung und keine Europa-Datenresidenz dokumentiert.

### Einschätzung für die Praxis

Skydive lohnt sich dort, wo Menschen regelmässig Daten zwischen Systemen ohne Schnittstelle übertragen und eine Integration zu teuer wäre. Für den dauerhaften Einsatz in der Schweiz braucht es Business-Premium-Plätze, damit ist es eine Budgetfrage. Bis 2. Januar 2027 erlaubt die Gratisstunde pro Woche auf Standard-Plätzen einen ersten Test ohne Zusatzkosten. Sinnvoll ist ein Pilot mit zwei oder drei Personen auf einem Rechner mit Testdaten, klar definierten Anwendungen und einer Regel, dass Senden, Löschen und Bezahlen immer selbst ausgelöst werden. Kundendaten erst nach der Datenschutz-Folgenabschätzung.

**Relevanzbewertung:** 7,3/10

---

## 6. Claude Quick Write

**Kategorie:** Transkription  
**Relevanzbewertung:** 7,4/10  
**Website:** https://claude.com/blog/talk-instead-of-type  
**Aktualitätssignal:** Anthropic hat am 17. Dezember 2026 Quick Write als Beta in der Claude-Desktop-App veröffentlicht, zusammen mit einer Erweiterung des Diktats auf 60 Sprachen und einer Live-Übersetzung für Gespräche auf dem Smartphone.

### Kurzbeschreibung

Diktat- und Schreibfunktion, die per Tastenkürzel in fast jeder Anwendung Text eintippt oder Antworten entwirft, für Wissensarbeitende mit viel Schreibarbeit auf Mac, Windows und Linux.

Mit gedrückter Taste spricht man, und der Text erscheint an der Cursorposition, im Mailprogramm ebenso wie im CRM im Browser. Eine Bereinigung ist standardmässig aktiv: Aus "Treffen um drei, nein, besser um vier" wird "um vier". Wer den genauen Wortlaut braucht, schaltet sie aus. Ein zweites Kürzel nimmt Schreibaufträge entgegen: Claude entwirft eine Antwort, die man prüft und selbst abschickt. Markierter Text lässt sich per Sprache umformulieren.

Das Diktat unterstützt nun 60 Sprachen in allen Plänen, Deutsch ist ausdrücklich aufgeführt, alle Sprachen ausser Englisch gelten als Beta. Schweizerdeutsch ist nicht dokumentiert. In Terminals und Passwortfeldern funktioniert Quick Write nicht; auf verwalteten Geräten bleibt es aus, bis ein Admin es freigibt. Separat übersetzt Claude auf iPhone und Android in Pro, Max und Ultra Gespräche zwischen zwei Personen hörbar in beide Richtungen, in 50 Sprachen; Anthropic weist darauf hin, dass dabei Fehler möglich sind.

### Nutzungsszenarien

- Korrespondenz: Antworten in Outlook oder Gmail diktieren oder per Sprachauftrag entwerfen lassen und vor dem Senden prüfen.
- Nachbereitung: Nach einer Besprechung die Aufgabenliste direkt ins Projekt- oder Ticketsystem sprechen.
- Mehrsprachige Teams: In Deutsch, Französisch oder Englisch diktieren, je nach Empfänger:in.
- Gespräche im Ausland: Mit der Live-Übersetzung auf dem Smartphone mit Lieferant:innen oder Kund:innen sprechen, nachdem das Gegenüber informiert wurde.

### Pricing

Free Tier: Quick Write ist im Gratisplan enthalten. Pro USD 20 pro Monat (USD 17 bei jährlicher Abrechnung), Max USD 100, Ultra USD 200; Live-Übersetzung nur in Pro, Max und Ultra. In Team (Standard USD 25 bzw. 20, Premium USD 125 bzw. 100) und Enterprise ist Quick Write noch nicht verfügbar. Preise zuzüglich Steuern, CHF-Preise nicht dokumentiert.

### Datenschutz

Audio: Wird nach der Umwandlung in Text gelöscht und nicht gespeichert; das Teilen von Aufnahmen zur Produktverbesserung ist optional und standardmässig aus. Bot: Kein sichtbarer Bot, Claude hört nur bei gedrückter Taste zu und erstellt keine Screenshots; vor dem Lesen von nicht markiertem Text fragt es nach. Spracherkennung: Ob sie in der Cloud oder auf dem Gerät läuft und mit welchem Anbieter, ist nicht dokumentiert. Text: Anfragen und bereinigte Diktate werden als Text gespeichert und nicht für Training genutzt, ausser sie werden für eine Sicherheitsprüfung markiert; für übrige Chats gilt die Trainingseinstellung im Konto. Serverstandort: Daten werden in den USA gespeichert, Verantwortliche für EWR und Schweiz ist Anthropic Ireland, Übermittlungen stützen sich auf Standardvertragsklauseln. Policies: Da Quick Write nur in Privatplänen läuft, gibt es weder Auftragsverarbeitungsvertrag noch Datenresidenz. Einwilligung: Bei der Live-Übersetzung empfiehlt Anthropic, das Gegenüber zu informieren; den rechtlichen Rahmen beschreibt https://transcribe.fragroger.ai/. DSGVO und DSG: Für Personendaten Dritter im geschäftlichen Einsatz ohne Vertrag nicht geeignet. Self-Hosting ist nicht möglich.

### Stärken

- Reichweite: Funktioniert in fast jeder Anwendung auf Mac, Windows und Linux.
- Einstieg: Im Gratisplan enthalten, Deutsch offiziell unterstützt.
- Datensparsamkeit: Kein gespeichertes Audio, keine Screenshots, Rückfrage vor dem Lesen.
- Kontrolle: Auf verwalteten Geräten erst nach Freigabe durch die IT aktiv.

### Schwächen

- Vertrag: Nicht in Team und Enterprise, daher kein Auftragsverarbeitungsvertrag.
- Transparenz: Ort und Anbieter der Spracherkennung nicht dokumentiert.
- Sprache: Deutsch in Beta, Schweizerdeutsch nicht dokumentiert.
- Speicherung: Diktate werden als Text in den USA gespeichert.

### Einschätzung für die Praxis

Quick Write ist für Selbständige und Einzelpersonen interessant, die viel schreiben und ihre Texte ohnehin in Claude überarbeiten. Für Teams in Unternehmen sollte man warten, bis die Funktion in Team oder Enterprise mit Vertrag verfügbar ist, und bis dahin keine Kundendaten diktieren. Ein Test lohnt sich mit einer Woche eigener Korrespondenz auf Deutsch: Fehlerquote, Umgang mit Fachbegriffen und Zeitersparnis notieren und die Trainingseinstellung im Konto vorab prüfen.

**Relevanzbewertung:** 7,4/10

---

## Quellen

- 9to5Google. (2026, 15. Dezember). Lyria 4 music. https://9to5google.com/2026/12/15/lyria-4-music/
- AlphaSignal. (2026, Dezember). Perplexity's Hydra 1 Flash tops open-weight legal AI at $0.09 per task. https://alphasignal.ai/news/perplexity-s-hydra-1-flash-tops-open-weight-legal-ai-at-0-09-per-task
- Anthropic. (2026, 10. Dezember). Privacy Policy. https://www.anthropic.com/legal/privacy
- Anthropic. (2026, 17. Dezember). Dictate with quick write. https://claude.com/changelog/dictate-with-quick-write
- Anthropic. (2026, 17. Dezember). Talk instead of type with Claude in more apps and languages. https://claude.com/blog/talk-instead-of-type
- Anthropic. (2026, 24. November). MCP servers can now ship skills, run tasks, and more with Claude. https://claude.com/blog/skills-over-mcp-tasks-and-more
- Anthropic. (o. D.). Is my data used for model training? https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training
- Anthropic. (o. D.). Plans and pricing. https://claude.com/pricing
- Anthropic. (o. D.). Privacy choices for Claude.ai. https://privacy.claude.com/en/articles/10023548-privacy-choices-for-claude-ai
- Anthropic. (o. D.). Use dictation on Claude mobile. https://support.claude.com/en/articles/10065434-use-dictation-on-claude-mobile
- Anthropic. (o. D.). Where are your servers located? https://privacy.claude.com/en/articles/7996890-where-are-your-servers-located
- Box. (2026, 17. Dezember). Box and Anthropic expand partnership to power secure agentic work across enterprise content [Pressemitteilung]. https://finviz.com/news/434900/box-and-anthropic-expand-partnership-to-power-secure-agentic-work-across-enterprise-content
- Box. (o. D.). Box Trust Center. https://www.box.com/trust
- Box. (o. D.). Managing Box MCP Servers. https://support.box.com/hc/en-us/articles/43847256139923-Managing-Box-MCP-Servers
- Box. (o. D.). New Box Zones in Switzerland, Singapore and Israel with expanded in-region processing for France and Canada. https://support.box.com/hc/en-us/articles/53326544662291-New-Box-Zones-in-Switzerland-Singapore-and-Israel-with-expanded-in-region-processing-for-France-and-Canada
- Box. (o. D.). Pricing. https://www.box.com/pricing/
- Google Cloud. (2026, 7. Dezember). Google Cloud Generative AI Indemnified Services. https://cloud.google.com/archive/terms/generative-ai-indemnified-services-20261207
- Google Cloud. (o. D.). Cost of building and deploying AI models in Vertex AI. https://cloud.google.com/vertex-ai/generative-ai/pricing
- Google Cloud. (o. D.). Data residency. https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/data-residency
- Google DeepMind. (2026, 15. Dezember). Lyria 4: Evolving music generation into co-production. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/
- Google Workspace. (2026, 16. Dezember). Bringing Gemini agent and new admin controls to Google Workspace Business plans. https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html
- Google. (2025, 20. November). Gemini API Additional Terms of Service. https://ai.google.dev/gemini-api/terms-archive/terms_11_20_25
- Google. (2025, 7. Oktober). Gemini API Additional Terms of Service. https://ai.google.dev/gemini-api/terms-archive/terms_10_07_25
- Google. (o. D.). Gemini Developer API pricing. https://ai.google.dev/pricing
- Google. (o. D.). Google AI-Abos (Schweiz). https://gemini.google/ch/subscriptions/?hl=de-CH
- Neoteo. (2026, Dezember). Google Lyria 4 launch: What's available and what it costs. https://www.neoteo.com/en/google-lyria-4-launch-whats-available-and-what-it-costs
- OpenAI. (2026, 10. August). Premium seats are coming to ChatGPT Business. https://openai.com/index/premium-seats-chatgpt-business/
- OpenAI. (2026, 14. Dezember). Meet Skydive. https://openai.com/index/meet-skydive/
- OpenAI. (2026, 24. August). EU privacy policy. https://openai.com/policies/eu-privacy-policy/
- OpenAI. (o. D.). Business data privacy, security, and compliance. https://openai.com/business-data/
- OpenAI. (o. D.). Skydive holiday promo. https://help.openai.com/en/articles/20001753-skydive-holiday-promo
- OpenAI. (o. D.). Skydive. https://learn.chatgpt.com/docs/features/skydive
- OpenAI. (o. D.). Using Skydive on Mac and Windows. https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac
- OpenAI. (o. D.). Where your ChatGPT Business content is stored. https://help.openai.com/en/articles/20001418-where-your-chatgpt-business-content-is-stored
- Perplexity. (2026, 13. August). Data Processing Addendum. https://perplexity.ai/hub/legal/dpa
- Perplexity. (2026, 16. Dezember). Hydra: Scaling multi-agent reinforcement learning for research. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research
- Perplexity. (o. D.). Models. https://docs.perplexity.ai/docs/gateway/models.md
- Perplexity. (o. D.). Pricing. https://docs.perplexity.ai/docs/getting-started/pricing.md
- Perplexity. (o. D.). Privacy and security. https://docs.perplexity.ai/docs/resources/privacy-security.md
- Shabanov, A. (2026, 18. Dezember). Google launches Gemini 4 Helium on Gemini apps and APIs. TestingCatalog. https://www.testingcatalog.com/google-launches-gemini-4-helium-on-gemini-apps-and-apis/
- SiliconANGLE. (2026, 15. Dezember). Google launches Lyria 4, an AI music model that plans a song before producing any audio. https://siliconangle.com/2026/12/15/google-launches-lyria-4-an-ai-music-model-that-plans-a-song-before-producing-any-audio/
- TestingCatalog. (2026, 18. Dezember). Anthropic launches Claude quick write and live translation. https://www.testingcatalog.com/anthropic-launches-claude-quick-write-and-live-translation/
- Vals AI. (o. D.). Perplexity Hydra 1 Flash. https://vals.ai/models/perplexity_hydra-1-flash
- Watson, S. (2026, 15. Dezember). OpenAI launches Skydive to control your Mac in real time with ChatGPT. The Mac Observer. https://www.macobserver.com/news/openai-launches-skydive-to-control-your-mac-in-real-time-with-chatgpt/
- Wheatley, M. (2026, 17. Dezember). Box tightens its integration with Anthropic's Claude so AI agents can handle more complex work. SiliconANGLE. https://siliconangle.com/2026/12/17/box-tightens-its-integration-with-anthropics-claude-so-ai-agents-can-handle-more-complex-work/
