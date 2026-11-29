---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
stand: 2026-11-29
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App („Zählerklar“)

> **Keine Rechtsberatung.** Das ist eine Sortierung der Lage aus allgemeinem Wissen, nicht gegen aktuelle Gesetzestexte, Gebührentabellen oder deinen Arbeitsvertrag geprüft. Alles, was mit **⚖️ Anwalt** markiert ist, vor einer Entscheidung prüfen lassen. Beträge sind Größenordnungen und vor Nutzung beim DPMA bzw. Anbieter zu prüfen.

**Kurzfazit:** Die Idee selbst ist nicht schützbar. Der Code, der Name und – mit Auflagen – das Regelwerk sind es. Das größte konkrete Loch ist technisch: **Das komplette Regelwerk steckt im Browser-Bundle der App** und wäre mit dem öffentlichen Hosting (Netlify) für jeden lesbar, auch ohne Zugangscode. Dagegen hilft keine Rechtsabteilung, sondern eine Code-Änderung (→ Abschnitt 2, Aufgabe steht in [[Aufgaben]]). Den größten echten Schutz liefert ohnehin Tempo plus Daten aus echten Fällen (→ 5).

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz? | Wie / Grenze | Aufwand |
|---|---|---|---|
| **Idee** („Foto vom Zählerschrank → Maßnahmenliste“) | **Nein.** Ideen sind frei. | Wer sie nachbaut, verletzt nichts. Schutz nur über Vorsprung (5). | – |
| **Quellcode, Oberfläche, Texte** | **Ja**, automatisch als Computerprogramm/Werk (Urheberrecht, UrhG §§ 69a ff.) | Schützt die konkrete Umsetzung, **nicht** die Funktion. Ein Nachbau mit eigenem Code ist erlaubt. Nützlich zum Vorgehen gegen 1:1-Kopien. Eigene Urheberschaft dokumentieren: Git-Verlauf (bleibt erhalten), Datum der Commits. | 0 € |
| **Name „Zählerklar“** | **Marke** über das DPMA (Wortmarke, Klassen 9 und 42, ggf. 35/41) | Erst durch Eintragung stark. Vorher: Recherche im DPMAregister (ohnehin offen in [[ADR-0006 Produktname Zählerklar]]), sonst droht der Streit mit einem älteren Inhaber. Kosten Online-Anmeldung: grob **um 300 € für bis zu 3 Klassen** (prüfen), Schutz 10 Jahre, plus Recherche-/Anwaltskosten, falls beauftragt. Domain und Instagram-Handle sind **keine** Marke. | gering bis mittel |
| **Regelwerk R01–R26** (Auswahl, Kombination, Schwellen, Formulierung) | **Teilweise.** Als **Geschäftsgeheimnis** (GeschGehG), solange es geheim ist **und** „angemessene Geheimhaltungsmaßnahmen“ bestehen. Daneben evtl. Schutz der Zusammenstellung als Datenbank (UrhG § 87a ff.) ⚖️ | Die Einzelregeln beruhen auf **öffentlichen Quellen** (TAB, BDEW-Musterwortlaut, Westnetz-Schulung; Fundstellen stehen sogar in `regeln.json`). Geheim ist nur die **konkrete Auswahl und Verknüpfung**. Wird sie ungeschützt ausgeliefert, fehlt die „angemessene Maßnahme“ → Schutz kann entfallen. Wichtig: Das GeschGehG erlaubt **Reverse Engineering** eines öffentlich verfügbaren Produkts ausdrücklich, **wenn nichts anderes vertraglich vereinbart ist** (→ 3). | Maßnahmen 2 und 3 |
| **Patent / Gebrauchsmuster** | **Praktisch nein.** Software „als solche“ ist ausgeschlossen, Gebrauchsmuster schützt keine Verfahren. | Nur mit technischem Beitrag über die reine Auswertung hinaus, teuer (vierstellig, mit Patentanwalt), Veröffentlichung nach 18 Monaten macht das Regelwerk **öffentlich**. Für dieses Produkt nicht empfohlen. ⚖️ falls doch erwogen | hoch, wenig Nutzen |
| **Fotos/Falldaten der Nutzer** | Eigene Daten sind nur dann Vorsprung, wenn sie zusammenkommen. Beim Sammeln gilt DSGVO ([[Rechtliches]]). | Siehe 5. | – |

## 2. Technischer Befund: Regelwerk liegt im Bundle
**Befund (aus dem Code, Stand `master`):**
- `web/src/regelwerk.ts` importiert `regeln.json` (26 Regeln, ~14 KB: Bedingung, Maßnahme, Stufe, Fundstelle, Geltung, Status). `bewerte()` läuft **im Browser** (`main.ts`, `demo.ts`).
- Vite bündelt die JSON in die ausgelieferte JS-Datei. Sobald die App bei Netlify liegt, kann **jeder, der die URL kennt, das gesamte Regelwerk lesen**, auch ohne `APP_CODE`. Der Zugangscode schützt nur die Edge Function (Fotoanalyse, Fälle), nicht die statischen Dateien.
- Zusätzlich: Das Demo-Artifact ([[App & Technik]], `build:demo`) enthält das Regelwerk als Einzeldatei; die Excel-Grundlage liegt unter `Anhänge/` im Vault. Beides ist nur dann ein Thema, wenn es weitergegeben wird.
- Minifizieren oder Obfuskieren ändert daran nichts Wesentliches (Daten bleiben als Text lesbar).

**Risikobewertung (ehrlich):**
- **Schaden bei Abfluss: mittel.** Die Regeln fußen auf öffentlichen Quellen. Ein Kollege mit Zeit könnte sie aus TAB und Schulung selbst nachbauen. Dein Vorsprung ist Zeitersparnis und Sorgfalt, kein Geheimnis von Weltrang.
- **Folge für den Rechtsschutz: hoch.** Wer das Regelwerk selbst frei ausliefert, kann später schwer behaupten, es sei durch „angemessene Maßnahmen“ geschützt.
- **Aufwand der Lösung: klein.** Die App braucht das Regelwerk nicht lokal, sie braucht das Ergebnis.

**Lösungsskizze „Regelwerk serverseitig“:**
1. `regelwerk.ts` + `regeln.json` in die Edge Function (`supabase/functions/api/`) verschieben; neue Route `POST /bewerten` (Eingaben rein → Ergebnis: Ampel, Maßnahmen, „Vor Ort klären“, Hinweise **mit Fundstelle** raus). Zugang weiter über `x-app-code` (später Login, siehe 3).
2. Die App zeigt nur das Ergebnis; sie bekommt nie die Regelliste mit Bedingungen. Wichtig: Die Antwort enthält nur die **ausgelösten** Regeln, nicht die Bedingungslogik.
3. Tests (`regelwerk.test.ts`, 13 Tests inkl. Excel-Beispielzeile) laufen weiter gegen den Server-Code (gleiche Funktionen, vitest) bzw. werden verschoben.
4. **Preis dafür:** Ohne Netz keine Bewertung. Der Review vom 29.09. hat „Fälle gehen bei Funkloch nicht verloren“ gebaut; die Eingabe bleibt möglich, das Ergebnis erscheint nach Nachsenden. Auf der Baustelle ist das ein echter Nachteil. Entscheidung dafür oder dagegen erst nach den Gesprächen: Wenn Kollegen sagen, sie brauchen Offline, kippt die Abwägung.
5. Demo-Build (`build:demo`) bleibt bewusst eine Ausnahme mit Beispieldaten; nicht öffentlich verteilen.
6. Auch **unbekannte** Regelfunde dürfen nicht über Fehlermeldungen oder Debug-Ausgaben herauslaufen; ein Rate-Limit auf `/bewerten` verhindert das systematische Abtasten aller Eingabekombinationen (bewusst offen laut [[App & Technik]]).

Grenze: Auch serverseitig kann ein Nutzer das Regelwerk durch viele Testfälle **nachmessen**. Das ist nie ganz zu verhindern, kostet aber Zeit und fällt mit Login, Rate-Limit und Nutzungsbedingungen (3) rechtlich unter „vertraglich verboten“.

## 3. Verträge und Zugang
- **Zugang nur mit Login** statt gemeinsamem Zugangscode: Der Code lässt sich weitergeben, ein Login pro Tester nicht unbemerkt. Steht schon als „Login statt Zugangscode, bevor Kollegen testen“ unter *Irgendwann* – wenn die Tester kommen, gehört er nach vorn (Schutz **und** Datenschutz).
- **Nutzungsbedingungen** für Tester und später Kunden: kein Kopieren, kein Auslesen/Abtasten des Regelwerks, kein Reverse Engineering, keine Weitergabe der Zugangsdaten, keine Nutzung für ein Konkurrenzprodukt. Das schließt die Lücke aus dem GeschGehG (Reverse Engineering ist ohne Vertrag erlaubt). Entwurf ist Textarbeit, Endfassung ⚖️ Anwalt (AGB-Recht, Verbraucher/Unternehmer).
- **Geheimhaltung (NDA) für Tester/Kollegen:** Für die ersten Gespräche über die Idee ist ein NDA meist **unrealistisch** (Kollegen unterschreiben nichts, es schreckt ab, und es ist rechtlich schwer durchsetzbar, wenn die Idee nichts „Geheimes“ enthält). Pragmatisch: im Gespräch das Problem erfragen, **nicht** das Regelwerk zeigen. Erst für Mittester mit Zugang eine kurze Vereinbarung/Zustimmung in den Nutzungsbedingungen. Echtes NDA nur bei Partnern, die Einblick ins Regelwerk bekommen (z. B. Innung, Hersteller). ⚖️
- **Keine Normtexte in die App** (bereits ADR-0001): Fundstellen ja, Zitate/Abdrucke nein. Das schützt auch **dich** vor Urheberrechtsärger durch DIN/VDE.
- Marken-/Namensnutzung: Erst anmelden, wenn die Recherche sauber ist.

## 4. Arbeitgeber-Frage ⚖️ (offen, bitte Anwalt/Steuerberater)
Annahme: Du arbeitest im Elektrohandwerk (laut [[Mein Vorteil]]), ob angestellt oder selbstständig, steht nicht im Vault. **Das ist die wichtigste unbeantwortete Frage.** Ohne Antwort kann ein Streit später das ganze Produkt gefährden.
- **Programme (UrhG § 69b):** Software, die ein Arbeitnehmer **in Wahrnehmung seiner Aufgaben oder nach Anweisung** des Arbeitgebers schafft, gehört (Nutzungsrechte) dem Arbeitgeber. Wer als Elektriker eine Zählerschrank-App privat baut, schafft sie meist nicht in dieser Aufgabe, aber: Das hängt an Arbeitsvertrag und Tätigkeit. Die App baut ausdrücklich auf **Fachwissen aus dem Beruf** und evtl. auf Material des Arbeitgebers (Schulungen, Unterlagen, Fotos von Kundenschränken).
- **Arbeitnehmererfindung (ArbnErfG):** betrifft patentfähige Erfindungen; für diese Software wegen 1 eher nachrangig, aber Meldepflichten bei Diensterfindungen kennen.
- **Nebentätigkeit/Wettbewerb:** Viele Verträge verlangen **Anzeige oder Genehmigung** von Nebentätigkeiten; Wettbewerb zum Arbeitgeber (hier: Software für Elektrobetriebe, evtl. mit Kunden aus der Branche) kann untersagt sein. Folge im schlimmsten Fall: Abmahnung/Kündigung, Schadensersatz.
- **Geheimnisse/Kundendaten des Arbeitgebers:** Fotos oder Zähleranschlüsse aus dem Betrieb **nie** ungefragt für die App verwenden; Rätsel-Posts nur mit eigenen Fotos ohne Adressbezug (bereits so in [[Aufgaben]] geplant).
- **Was jetzt schon hilft (kein Anwalt nötig):** Arbeitsvertrag auf Klauseln zu *Nebentätigkeit*, *Wettbewerbsverbot*, *Erfindungen/Rechte an Arbeitsergebnissen* und *Verschwiegenheit* durchlesen; Git-Verlauf zeigt, dass die App privat und in der Freizeit entstand; kein Material des Arbeitgebers verwenden. Dann **einmal** Anwaltstermin mit konkreten Fragen.

## 5. Realistischer Schutz: Tempo, Netzwerk, Daten
Ehrlich: Ein Elektrobetrieb mit Claude-Zugang kann in Wochen eine ähnliche App bauen. Rechtliche Hürden bremsen höchstens 1:1-Kopien. Der verteidigbare Vorsprung ist:
1. **Tempo:** Wer zuerst bei Kollegen, Innung und Handwerkskammer präsent ist, wird zur Referenz ([[Direktansprache]]). Deshalb Validierung vor Schutz-Perfektion.
2. **Netzwerk und Vertrauen:** Dein Zugang zu Kollegen im Westnetz-Gebiet ([[Mein Vorteil]]) lässt sich nicht kopieren.
3. **Daten aus echten Fällen:** Jeder erfasste Fall mit „deine tatsächliche Entscheidung“ verbessert Regelwerk und Erkennungsquote. Das ist der eigentliche Burggraben, **wenn** die Datenhaltung sauber ist (Einwilligung, Löschkonzept → [[Rechtliches]]).
4. **Pflege:** Aktualität bei neuen TAB/Westnetz-Vorgaben (Aufgabe „Westnetz-TAB beobachten“). Ein Nachbau veraltet; ein gepflegtes Regelwerk nicht.
5. **Marke und Domain:** Wer zuerst als „Zählerklar“ bekannt ist, wird bei der Suche gefunden.

## 6. Maßnahmen, priorisiert
| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | **Arbeitsvertrag lesen** (Nebentätigkeit, Wettbewerb, Rechte an Arbeitsergebnissen) und notieren, ob angestellt/selbstständig | 0 € | 1 h | **sofort**, vor weiteren Investitionen |
| 2 | **Regelwerk serverseitig** (Edge Function `POST /bewerten`) | 0 € | ~1 Tag Code | **vor Livegang/Netlify** |
| 3 | **Namensrecherche** DPMAregister + DENIC (offen aus ADR-0006), danach Marke anmelden | ca. 300 € + ggf. Anwalt | 2 h | vor Druck der Flyer |
| 4 | **Nutzungsbedingungen** für Tester entwerfen, Endfassung prüfen lassen | 0 € Entwurf, Anwalt nach Angebot | 2 h | vor Mitteste-Phase |
| 5 | **Login** pro Tester statt gemeinsamem Code | 0 € (Supabase Auth) | ~1 Tag | vor Kollegen-Test |
| 6 | **Einmaliger Anwaltstermin** (Arbeitgeber-Frage, Nutzungsbedingungen, Marke, Datenschutz zusammen) | Erstberatung meist niedrig dreistellig, Angebot einholen | 1 Termin | wenn Gespräche Go signalisieren |
| 7 | Demo-Artifact und Excel **nicht** öffentlich teilen; nur Beispieldaten zeigen | 0 € | – | laufend |
| 8 | Patent | hoch | – | **nicht empfohlen** |

**Reihenfolge-Hinweis (Mitgründer-Sicht):** Das ist **Infrastruktur**, nicht Validierung. Nichts davon darf die fünf Gespräche verdrängen ([[2026-10-02 Ideen-Check]]). Ausnahme ist 1: Der Arbeitsvertrag ist in einer Stunde gelesen und kann eine ganze Richtung kippen. Maßnahme 2 gehört **vor** den Livegang, nicht davor.

## Offene Fragen für Anwalt / Steuerberater ⚖️
- Angestellt oder selbstständig – wem gehört App und Regelwerk, was verlangt der Vertrag zu Nebentätigkeit/Wettbewerb?
- Reicht das Vorgehen aus Abschnitt 2/3 als „angemessene Geheimhaltungsmaßnahme“ im Sinn des GeschGehG?
- Schutz der Regelwerk-Zusammenstellung als Datenbank/Werk – lohnt eine Dokumentation?
- Markenrisiko „Zählerklar“ (Ähnlichkeiten, Klassen); Eintragung selbst oder über Anwalt?
- Nutzungsbedingungen: AGB-Anforderungen, Haftungsausschluss („Ersteinschätzung, Prüfung durch Elektrofachkraft nötig“).
- Gewerbeanmeldung / steuerliche Behandlung der Einnahmen (Steuerberater).

Siehe auch: [[Zählerschrank-Check]], [[Regelwerk R01–R26]], [[ADR-0001 Zählerschrank-App als Validierungswerkzeug]], [[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]], [[Rechtliches]].
