---
typ: wissen
thema: schutzkonzept
projekt: "[[Zählerschrank-Check]]"
erstellt: 2026-12-05
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App („Zählerklar“)

> **Keine Rechtsberatung.** Was unsicher ist, ist mit ⚖️ **Anwalt prüfen** markiert. Stand: Analyse der Nachtschicht am 05.12.2026, Regelwerk und Bundle-Befund aus dem Code-Repo gelesen, keine Rechtsquellen online geprüft (Kosten und Fristen bitte beim Anwalt/DPMA gegenprüfen).

**Kurzfazit:** Eine *Idee* ist nicht schützbar. Schützbar sind *Code*, *Name* und – nur unter Bedingungen – das *Regelwerk als Geschäftsgeheimnis*. Der größte reale Hebel ist nicht das Recht, sondern (a) das Regelwerk nicht ungeschützt an den Browser auszuliefern und (b) Tempo + Kundennähe. Die wichtigste offene Frage ist die **Arbeitgeber-Frage** (Abschnitt 4), weil sie über das Eigentum am Ganzen entscheiden kann.

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Einschätzung für Zählerklar |
|---|---|---|
| **Idee** („Foto → Maßnahmenliste für Zählerschränke“) | kein Schutz; Ideen sind frei | Jeder darf dieselbe Idee bauen. Schutz nur über Vorsprung. |
| **Code** (Web-App, Edge Function) | Urheberrecht entsteht automatisch (§ 69a UrhG, Computerprogramme), keine Anmeldung | Schützt gegen 1:1-Kopie, **nicht** gegen Nachbau mit eigenem Code. Gehört dem Urheber – bei Anstellung evtl. nicht dir, siehe Abschnitt 4. |
| **Name/Logo** („Zählerklar“) | Marke beim DPMA (Wortmarke, Klassen 9 und 42 laut [[ADR-0006 Produktname Zählerklar]]); Schutz erst ab Eintragung (Rangfolge: Anmeldedatum) | Sinnvoll, sobald der Name feststeht und die Recherche sauber ist. Online-Anmeldung kostet im Basisfall grob 290 € für bis zu drei Klassen (aus dem Gedächtnis, vor Anmeldung auf dpma.de prüfen), plus Recherche. Ohne Anmeldung nur schwacher Schutz über Benutzung/Verkehrsgeltung. ⚖️ Anwalt/Markenrecherche vorher. |
| **Regelwerk R01–R26** (Inhalt, Zusammenstellung) | Geschäftsgeheimnis nach GeschGehG – **nur**, wenn (1) nicht allgemein bekannt, (2) wirtschaftlicher Wert wegen der Geheimheit, (3) „angemessene Geheimhaltungsmaßnahmen“ (§ 2 GeschGehG) | **Schwach.** Die Fundstellen in `regeln.json` zitieren öffentliche Quellen (BDEW-Musterwortlaut, Westnetz-Schulung, DIN/VDE). Die einzelne Regel ist also bekannt; geschützt wäre allenfalls die *Auswahl, Verknüpfung und Auslegung*. Und ohne Geheimhaltungsmaßnahmen (siehe 2 und 3) fällt auch das weg. ⚖️ Anwalt: wie viel davon realistisch als Geheimnis gilt. |
| **Datenbank / Sammlung** | Datenbankherstellerrecht (§ 87a UrhG) bei wesentlicher Investition | Interessant erst später für die gesammelten Fälle (Abschnitt 5), jetzt nicht relevant. |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist nicht patentierbar (§ 1 Abs. 3 PatG); technische Wirkung nötig. Gebrauchsmuster: Programme ausgeschlossen. | Praktisch ausgeschlossen: Kosten und Aufwand hoch, Erfolgsaussicht gering, Regelwerk ist eine Auswertung von Normtexten. **Nicht verfolgen.** ⚖️ nur falls ein technisches Verfahren entsteht. |

## 2. Technischer Befund: Das Regelwerk liegt im Browser
**Befund (geprüft im Code):** `web/src/regelwerk.ts` importiert `./regeln.json` (Zeile 3) und wertet die Regeln im Browser aus (`ausgeloesteRegeln`, `bewerte`). Vite bündelt die JSON damit in das öffentliche JS-Bundle. Die Datei enthält je Regel `bedingung`, `massnahme`, `fundstelle`, `geltung`, `status` – also das **gesamte Regelwerk im Klartext**. Dazu liegt die Auslösungslogik (`ausgeloesteRegeln`) als lesbares/leicht rückübersetzbares JavaScript beim Nutzer.

**Bewertung:**
- Jeder, der die App öffnen darf, kann das Regelwerk in 30 Sekunden über die Entwicklerwerkzeuge herunterladen. Aktuell gibt es *keinen* Login, nur einen gemeinsamen Zugangscode für die Edge Function – das Bundle selbst liefert Netlify aber **ohne** Code aus (`x-app-code` schützt nur die API-Aufrufe, nicht die statischen Dateien).
- Folge 1: Der Wettbewerbsvorsprung („Vorsprung 5“ im [[Zählerschrank-Check#Score (vorläufig, 03.10.2026)|Score]]) ist kopierbar, sobald die App öffentlich ist.
- Folge 2 (rechtlich): Wer sein Regelwerk offen ausliefert, hat kaum „angemessene Geheimhaltungsmaßnahmen“ – der Geschäftsgeheimnis-Schutz aus Abschnitt 1 entfiele. ⚖️ Anwalt.
- Minderung durch Verschleierung (Minify, Obfuscation) hilft kaum; nicht als Schutz verkaufen.
- Relativierung: Die Regeln beruhen auf öffentlichen Normen. Der echte Wert liegt in der Auslegung und im Zusammenspiel mit echten Fällen, nicht in einzelnen Sätzen. Das Risiko ist **mittel**, steigt aber mit jedem Tester und mit Veröffentlichung.

**Lösungsskizze (Regelauswertung serverseitig):**
1. `regeln.json` und `regelwerk.ts` (Auswertung) wandern in die Edge Function (neue Route `POST /bewerte`, gleicher `x-app-code`-Check, später Login).
2. Die App sendet nur die Eingaben (`Eingaben`) und bekommt `Ergebnis` zurück: Ampel, Maßnahmen, Fundstelle je ausgelöster Regel, „Vor Ort klären“, Messkonzept. **Kein** Regeltext für nicht ausgelöste Regeln, keine Bedingungen.
3. Tests: `regelwerk.test.ts` laufen weiter gegen dieselbe Logik (gemeinsames Modul, das sowohl Function als auch Tests importieren; Deno-Kompatibilität prüfen).
4. Demo-Build (`build:demo`, Beispieldaten) darf eine **Mini-Regelmenge** behalten, nie das volle Werk.
5. Restrisiko: Wer viele Eingaben durchprobiert, kann das Regelwerk per „Black-Box“ rekonstruieren (Abfrage-Scraping). Gegenmittel: Login, Rate-Limit (fehlt laut [[App & Technik]] noch), Nutzungsbedingungen (Abschnitt 3). Aufwand 1–2 Tage, keine neuen Abhängigkeiten.
6. Nebeneffekt: Regeländerungen (z. B. neue Westnetz-TAB) ohne App-Update; die Edge-Function-Einspielung ist ohnehin offen (Härtung vom 03.10.).

## 3. Verträge und Zugang
- **Geheimhaltung (NDA) für Tester/Kollegen:** kurze, einseitige Vereinbarung („Mittesten gegen Vertraulichkeit“): Regelwerk, Ergebnislogik und Zugangscode vertraulich, nicht weitergeben, Zweckbindung, Laufzeit (z. B. 3 Jahre), Rückgabe/Löschung. Unterschrift reicht auch per Foto/WhatsApp-Bestätigung (Beweisbarkeit!). ⚖️ Muster vom Anwalt prüfen lassen; ein Vertragsmuster aus dem Internet ist ein Anfang, kein Ersatz. Wichtig für die 4 wartenden Tester: **vor** Weitergabe des Zugangscodes bestätigen lassen.
- **Nutzungsbedingungen / AGB:** kein Kopieren, kein Reverse Engineering/Scraping, kein Weiterverkauf, kein Teilen von Konten. Hinweis: § 69e UrhG erlaubt Dekompilierung zur Interoperabilität zwingend; „kein Reverse Engineering“ ist also nicht absolut durchsetzbar. Außerdem AGB-Recht (B2B-Klauseln). ⚖️ Anwalt, zusammen mit Impressum/Datenschutz ([[Rechtliches]]).
- **Zugang nur mit Login:** Heute gemeinsamer `APP_CODE` (Einzelnutzer-Logik). Für Tester reicht das kurz; ab dem zweiten Tester ist es Geheimhaltungs-Theater (Code wird weitergereicht, nicht widerrufbar pro Person). Login mit Supabase Auth, ein Konto je Tester, widerrufbar, plus Protokoll. Ist ohnehin als „Login statt Zugangscode, bevor Kollegen testen“ vorgemerkt – **das Argument Schutz erhöht die Priorität.**
- **Grundsatz:** Geheimhaltungsmaßnahmen müssen *tatsächlich gelebt* sein (Zugriff begrenzen, Verträge, Dokumentation), sonst zählt es nicht als angemessen.

## 4. Arbeitgeber-Frage (offen, wichtigster Punkt)
Fragen, die **ich nicht beantworten kann** und die vor einem Livegang geklärt sein sollten – alles ⚖️ **Anwalt/Steuerberater**:
1. **Gehört der Code/das Regelwerk dem Arbeitgeber?** Bei Computerprogrammen, die ein Arbeitnehmer *in Wahrnehmung seiner Aufgaben oder nach Weisung* schafft, stehen die Verwertungsrechte nach § 69b UrhG grundsätzlich dem Arbeitgeber zu. Wer privat, außerhalb der Arbeitszeit und ohne Betriebsmittel entwickelt, ist meist besser dran – aber „im Rahmen der Anstellung im Elektrohandwerk“ entstandenes *Fachwissen* (Zählerschränke, TAB) und gelernte Methoden sind ein Grenzfall. Entscheidend: Arbeitsvertrag (Klauseln zu Erfindungen/Nebentätigkeit/Verwertungsrechten), tatsächliche Aufgaben, Arbeitszeit und Arbeitsmittel (Fotos von Kundenschränken des Arbeitgebers?).
2. **Arbeitnehmererfindung:** gilt für patent-/gebrauchsmusterfähige Erfindungen (ArbnErfG); bei Software meist nicht einschlägig, aber Vertragsklauseln prüfen.
3. **Nebentätigkeit:** Anzeige-/Genehmigungspflicht laut Arbeitsvertrag; ein Gewerbe/Unternehmen neben der Anstellung braucht oft Zustimmung. Prüfen.
4. **Wettbewerbsverbot:** Während des Arbeitsverhältnisses gilt ein vertragsunabhängiges Konkurrenzverbot. Konkurriert Zählerklar mit dem Angebot des Arbeitgebers (Zählerplatz-Bewertungen für Kunden)? Zielgruppe sind Elektrobetriebe – evtl. auch der eigene Arbeitgeber oder dessen Konkurrenten.
5. **Fotos/Daten aus der Arbeit:** Schrankfotos von Arbeitgeber-Kunden dürfen nicht ohne Weiteres in Trainings-/Testdaten oder Marketing (Betriebsgeheimnisse, Datenschutz, Kundendaten). Eigene Fotos „ohne Adresse, Namen, Zählernummer“ sind laut [[Aufgaben]] vorgesehen.
6. **Schriftliche Klärung:** Idealerweise eine schriftliche Freigabe/Bestätigung des Arbeitgebers (oder Klärung per Anwalt), bevor Geld fließt. Offen: *Bin ich überhaupt angestellt, mit welchem Vertrag?* – In [[Mein Vorteil]] stehen Zeit/Budget/No-Gos noch auf „?“; bitte ergänzen.

## 5. Realistischer Schutz: Tempo, Netzwerk, Daten
Ehrlich: Rechtlicher Schutz ist hier dünn; das Geschäft schützt sich eher durch:
- **Vorsprung:** erste im Markt mit Westnetz-Regelwerk, schnelle Regelpflege nach TAB-Änderungen (Aufgabe „Neue Westnetz-TAB beobachten“). Kopieren dauert, aber nicht ewig – ein Fachmann mit KI baut sich das in Tagen nach.
- **Netzwerk/Vertrauen:** persönliche Kontakte zu Kollegen, Innung, Handwerkskammern ([[Direktansprache]]) – das kopiert niemand per Download.
- **Daten aus echten Fällen:** Erfasste Fälle samt *tatsächlicher Entscheidung* (Trefferquote!) sind der eigentliche Burggraben. Sie liegen serverseitig in Supabase, nicht im Bundle. Ab ca. 100+ geprüften Fällen entsteht ein Datensatz, den ein Nachahmer nicht hat. Datenschutz/Einwilligung für die Nutzung der Fälle klären (⚖️ im Datenschutz verankern).
- **Marke:** Wer früh unter „Zählerklar“ bekannt ist, ist schwerer zu verdrängen als der Code.
- **Nicht tun:** Zu früh Geld in Patente/Anwalt stecken, bevor die Validierung ([[Validierung & Go-No-Go]]) steht – der Schutz einer nicht validierten Idee ist verschenktes Geld. Priorität bleibt: **erst 5 Gespräche, dann schützen**. Ausnahme: NDA/Login-Vorbereitung vor Weitergabe an Tester, und die Arbeitgeber-Frage, weil sie billig ist und alles andere entwerten kann.

## 6. Maßnahmenliste (priorisiert)
| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | **Arbeitsvertrag lesen** (Nebentätigkeit, Erfindungen, Wettbewerb), ggf. Erstberatung Anwalt/Fachanwalt für Arbeitsrecht oder IT-Recht (Arbeitgeber-Frage) | Erstberatung grob 0–250 € (ungeprüft, regional verschieden) | 1–2 h + Termin | **vor Livegang**, am besten jetzt |
| 2 | **NDA-Kurzvereinbarung** für die 4 Tester und weitere Kollegen, vor Weitergabe des Zugangscodes | 0 € (Muster) bis ca. 150–300 € mit Anwalt | 1–2 h | vor dem Mittesten |
| 3 | **Regelwerk serverseitig** (Edge Function, App bekommt nur Ergebnis + Fundstelle) | 0 € | 1–2 Tage (Code) | vor öffentlichem Hosting |
| 4 | **Login statt Zugangscode** (Supabase Auth, Konto je Tester, widerrufbar) | 0 € | 1–2 Tage | vor Mittesten mit Fremden |
| 5 | **Nutzungsbedingungen** (kein Kopieren/Scraping/Weitergabe) zusammen mit Impressum/Datenschutz prüfen lassen | Anwalt/Rechtstexte ca. 100–500 € (Schätzung) | 2–3 h | beim Livegang |
| 6 | **Rate-Limit** auf API und Warteliste | 0 € | 0,5 Tag | mit Punkt 3 |
| 7 | **Marke „Zählerklar“**: DENIC, DPMA-Recherche, Anmeldung Wortmarke (Klassen 9, 42) | DPMA-Gebühr ca. 290 € + ggf. Recherche | 2–3 h | nach Namenscheck, vor Druck/Livegang ([[ADR-0006 Produktname Zählerklar]]) |
| 8 | **Quellen im Repo sauber trennen**: Regelwerk und Rohdaten nicht in öffentlichen Repos/Demo, Repo bleibt privat | 0 € | 0,5 h | sofort prüfen |
| 9 | Patent/Gebrauchsmuster | – | – | **nicht verfolgen** |

## Offene Annahmen der Analyse
- Ich nehme an, dass der Nutzer **angestellt** im Elektrohandwerk ist (laut Aufgabenbeschreibung); Vertragsinhalt unbekannt.
- Gebührenangaben sind Schätzungen aus dem Gedächtnis, nicht online geprüft.
- Das Code-Repo `zaehlerschrank-check` wurde auf Sichtbarkeit nicht geprüft (privat/öffentlich?) → siehe Maßnahme 8.
- Nicht geprüft, ob Netlify das Bundle später hinter Login legen kann (üblicherweise nein bei reiner Static-Auslieferung) – deshalb die serverseitige Lösung.
