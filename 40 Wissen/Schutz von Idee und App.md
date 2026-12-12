---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-12
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App („Zählerklar“)

> **Keine Rechtsberatung.** Erstellt von der Nachtschicht aus allgemeinem Wissen, ohne Recherche im Netz. Alles mit **[Anwalt]** ist unsicher und gehört vor einer Entscheidung geprüft. Gebühren sind Richtwerte und vor Anmeldung bei DPMA zu prüfen.

**Kurzfazit:** Die *Idee* ist nicht schützbar. Schützbar sind Code, Name und Geheimnisse – aber Geheimnisse nur, wenn man sie wirklich geheim hält. Genau da steht heute ein Befund im Weg: **das ganze Regelwerk liegt im App-Bundle** (siehe 2). Tempo, Netzwerk und echte Falldaten sind der realistischste Schutz (5). Vorrang haben weiter die Gespräche aus [[Validierung & Go-No-Go]]; vor Diebstahl muss man erst sein, wenn es etwas zu stehlen gibt, das Geld verdient.

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Kosten / Aufwand | Einschätzung |
|---|---|---|---|
| **Idee** („Foto → Maßnahmenliste“) | keiner. Ideen sind frei, auch der Gedanke, ein Regelwerk per KI abzufragen | – | Nachbauen darf jeder, der es selbst programmiert |
| **Code** | Urheberrecht (§§ 69a ff. UrhG), entsteht automatisch, ohne Anmeldung | 0 € | schützt gegen Kopieren, nicht gegen Nachprogrammieren derselben Funktion |
| **Name „Zählerklar“** | Marke beim DPMA (Wort-, ggf. Wort-/Bildmarke), Klassen 9 und 42 (laut [[ADR-0006 Produktname Zählerklar]]); alternativ Schutz durch Benutzung, schwächer | Richtwert Online-Anmeldung ca. 290 € bis 3 Klassen, Schutz 10 Jahre, Verlängerung deutlich teurer; Anwalt optional | sinnvoll **erst nach** Namensprüfung und erstem Zahlungsbeleg. Recherche im DPMAregister vorher gratis |
| **Regelwerk / Know-how** (R01–R26, Zuordnung Regel → Maßnahme → Fundstelle, Excel-Entscheidungsbaum) | **Geschäftsgeheimnis** nach GeschGehG – aber nur mit „angemessenen Geheimhaltungsmaßnahmen“ (§ 2 Nr. 1 b). Wer nichts tut, hat keinen Schutz | 0 € Geld, aber Disziplin: Zugriff begrenzen, NDA, Doku | der eigentliche Wert. Bedingung wird heute **nicht** erfüllt (2) |
| **Datenbank / Sammlung** | Datenbankherstellerrecht möglich (§§ 87a ff. UrhG) bei wesentlicher Investition – für 26 Regeln unwahrscheinlich, **[Anwalt]** | – | nicht darauf bauen |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist nicht patentierbar (§ 1 Abs. 3 PatG), Gebrauchsmuster schließt Programme ebenfalls aus. Technische Wirkung (Neuerung am Schrank) liegt hier nicht vor | Patent teuer, Jahre | **nicht verfolgen** |
| **Fundstellen und Normen** | Normtexte (DIN/VDE) und TAB sind fremdes Urheberrecht; die App führt nur Fundstellen, keine Texte (so bereits geregelt in [[Rechtliches]]) | – | beibehalten. Auch: Das Regelwerk ist *Auslegung* öffentlicher Vorgaben, kein Geheimnis im Kern, sondern eine Arbeit der Zusammenstellung |

**Ehrlich:** Die Fundstellen (BDEW-Musterwortlaut, Westnetz-Schulung) sind öffentlich bzw. Kollegen bekannt. Ein Wettbewerber kann das Regelwerk mit Fachkenntnis in einigen Wochen nachbauen. Das Geheimnis verschafft **Vorsprung**, keine dauerhafte Sperre.

## 2. Technischer Befund: Regelwerk liegt beim Nutzer im Browser
**Geprüft im Code (12.12.2026):**
- `web/src/regelwerk.ts` importiert `./regeln.json` (14 kB: alle 26 Regeln mit Bedingung, Maßnahme, Stufe, Fundstelle, Geltung, Status).
- `web/src/main.ts` ruft `bewerte(...)` im Browser auf. Die Auswertung läuft komplett clientseitig; die Edge Function (`supabase/functions/api`) macht nur Fotoanalyse und Fall-Speicher (`/analyse`, `/faelle`, `/warteliste`).
- Folge: Wer die App-Seite lädt, bekommt JavaScript-Bundle **mit** Regeltext und Auswertungslogik. „Quelltext anzeigen“ in den Browser-Werkzeugen genügt, kein Hack nötig. Auch das Demo-Artifact (`build:demo`) enthält es.
- Der `APP_CODE` schützt nur die Edge-Function-Routen, **nicht** das statisch gehostete Bundle. Netlify liefert es jedem aus ([[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]]). Die Landingpage enthält laut Stichprobe (`grep` in `landing/`) kein Regelwerk, nur CSS-Klassen und Marketingtext.

**Risiko-Bewertung**
- *Heute* (App läuft nur lokal, nichts online): **gering**, niemand außer dir hat die Dateien.
- *Sobald die App bei Netlify liegt oder Kollegen den Link bekommen*: **hoch für das Geheimnis**. Ein Kollege oder Mitbewerber kopiert das Regelwerk in Minuten, ohne es zu merken. Zusätzlich kann man dann argumentieren, du habest keine „angemessenen Geheimhaltungsmaßnahmen“ getroffen – der Geschäftsgeheimnisschutz wäre wohl hinfällig **[Anwalt]**.
- Quellcode-Schutz durch Verschleierung (Minify, Obfuscation) hilft nicht; der Text der Regeln bleibt lesbar.

**Lösungsskizze: Auswertung serverseitig**
1. `regelwerk.ts` + `regeln.json` in einen gemeinsamen Ordner der Edge Function (`supabase/functions/_shared/`) verschieben; die Tests (`regelwerk.test.ts`, 13 grün) laufen weiter gegen dieselbe Datei.
2. Neue Route `POST /bewerten`: Eingabe = ausgefüllter Fall (`Eingaben`), Ausgabe = Ergebnis (Ampel, Maßnahmenliste, „Vor Ort klären“, Hinweise) mit Fundstelle **nur für die ausgelösten Regeln**. Nicht ausgelöste Regeln bleiben auf dem Server.
3. App ersetzt den lokalen `bewerte`-Aufruf durch den Server-Aufruf; das Bundle enthält kein `regeln.json` mehr.
4. Restrisiko: Wer viele Eingaben probiert, kann das Regelwerk Stück für Stück ausmessen. Gegenmittel: Login statt Zugangscode, Rate-Limit pro Konto, Protokoll auffälliger Nutzung, Nutzungsbedingungen (3).
5. Preis: Bewertung braucht Netz. Die bisherige Funklochfestigkeit (Fälle lokal speichern, später nachsenden, Review 29.09.) bleibt für Fälle erhalten, die Bewertung aber nicht – bei Funkloch Entwurf speichern, Ergebnis später holen. Ein Offline-Modus, der Regeln lokal braucht, ist mit Geheimhaltung unvereinbar (steht schon als „erst nach Go“ in [[App & Technik]]).
6. Kosten: Edge Function läuft im Free Tier; die Auswertung ist reine Rechenarbeit ohne API-Kosten.

Gehört in **eine** Code-Aufgabe, siehe Maßnahmenliste (Nr. 3).

## 3. Verträge und Zugang
- **NDA für Tester/Kollegen:** kurze Vereinbarung (1 Seite): Regelwerk, Ergebnisse und Zugangsdaten vertraulich, nur zum Testen, keine Weitergabe, Rückgabe/Löschung nach Test. Bei den bisherigen 4 Testern vor dem Mittesten unterschreiben lassen (Textform genügt oft, Beweisbarkeit besser mit Unterschrift). **[Anwalt]**: Vertragsstrafe, Wirksamkeit gegenüber Kollegen, die selbst Betriebe führen. Keine Vorlage aus dem Netz ungeprüft verwenden.
- **Nutzungsbedingungen (AGB-Entwurf):** kein Kopieren, kein Auslesen des Regelwerks, kein Reverse Engineering, kein Teilen von Zugangsdaten, Haftungsausschluss „ersetzt keine Prüfung durch die Elektrofachkraft“. Bei Verbrauchern (Variante C in [[Zählerschrank-Check]]) gelten strengere AGB-Regeln. **[Anwalt]**
- **Zugang nur mit Login:** der geteilte `APP_CODE` (steht schon als „Irgendwann: Login statt Zugangscode, bevor Kollegen testen“) reicht nicht, sobald fremde Personen die App nutzen: ein weitergegebener Code ist nicht widerrufbar pro Person. Supabase Auth mit E-Mail-Einladung; jeder Tester ein eigenes Konto, entziehbar.
- **Datenschutz** (Fotos an Anthropic, Speicherung Frankfurt, AV-Verträge) → [[Rechtliches]]. Hier nicht doppelt.

## 4. Offene Frage: Wem gehört die Idee? (Arbeitgeber)
Unbekannt ist, ob die Idee/das Regelwerk **im Rahmen einer Anstellung** im Elektrohandwerk entstanden ist (laut [[Mein Vorteil]] Fachwissen aus dem Elektrohandwerk; ob angestellt oder selbstständig, steht nirgends). Das ist die größte Unsicherheit im ganzen Thema und **nicht aus dem Vault zu beantworten**. Fragen für **Anwalt/Steuerberater**:
1. **Software/Code:** Nach § 69b UrhG stehen Rechte an Programmen, die ein Arbeitnehmer *in Wahrnehmung seiner Aufgaben oder nach Weisung* des Arbeitgebers geschaffen hat, dem Arbeitgeber zu. Hier: privat, in der Freizeit, ohne Betriebsmittel entstanden – nach meinem Verständnis dann nicht betroffen, aber abhängig vom Arbeitsvertrag.
2. **Arbeitnehmererfindung:** gilt nur für patent-/gebrauchsmusterfähige Erfindungen (Software als solche nicht, siehe 1). Wahrscheinlich nicht einschlägig.
3. **Know-how aus dem Betrieb:** Betriebsinterne Unterlagen, Kundenfälle, Preislisten, Schulungsunterlagen des Arbeitgebers dürfen **nicht** ins Regelwerk. Nur öffentlich zugängliche Quellen (TAB, BDEW, Schulung des Netzbetreibers) mit Fundstelle, wie bisher. Prüfen, ob eigene Notizen aus Arbeitszeit/Arbeitsmaterial stammen.
4. **Nebentätigkeit:** viele Arbeitsverträge verlangen Anzeige oder Genehmigung (Teil der Treuepflicht).
5. **Wettbewerb:** während des Arbeitsverhältnisses darf man dem Arbeitgeber keine Konkurrenz machen (Treuepflicht, bei Handlungsgehilfen § 60 HGB). Wenn Zählerklar sich an dieselben Kunden richtet (Elektrobetriebe in der Region) oder der Arbeitgeber selbst zur Zielgruppe zählt, kann das heikel sein. Wie die Erwähnung „Kollegen“ als Zielgruppe zu bewerten ist: **[Anwalt]**.
6. **Nachvertragliches Wettbewerbsverbot** im Vertrag? Dann ein Blick in die Klausel.
7. **Gewerbe/Steuer:** Anmeldung (Gewerbe, Kleinunternehmer), Einkommensteuer, Haftpflicht → Steuerberater; im Impressum-Entwurf steht der Name noch ohne Gewerbebezug ([[Rechtliches]]).
**Empfehlung:** Arbeitsvertrag raussuchen und mit einem Fachanwalt für Arbeitsrecht kurz durchgehen (Erstberatung, oft ein Pauschalpreis; Preis vorher erfragen). Das kostet wenig und beantwortet die Frage, die alle weiteren Investitionen betrifft.

## 5. Realistischer Schutz: Tempo, Netzwerk, Daten
Rechtlicher Schutz ist hier schwach; die eigentlichen Hebel sind andere (vgl. Score „Vorsprung 5“ in [[Zählerschrank-Check]]):
- **Vorsprung:** wer zuerst bei 20 Betrieben im Westnetz-Gebiet im Alltag ist, wird mitgenutzt, auch wenn es Kopien gibt. Deshalb zählt Validierung vor Schutzbau.
- **Netzwerk:** Kollegen, Innung, Handwerkskammer ([[Direktansprache]], [[Anschreiben Handwerkskammern]]). Ein Nachbau kommt ohne Vertrauen nicht in diese Kreise.
- **Daten aus echten Fällen:** jeder erfasste Fall mit tatsächlicher Entscheidung (Trefferquote, Fotoerkennung) ist ein Datensatz, den ein Kopierer nicht hat. Das ist der Burggraben, der mit der Zeit wächst. Rechtlich: Fotos/Fälle nur mit Einwilligung und ohne Kundendaten speichern; ein Datenschatz bringt auch Pflichten (DSGVO).
- **Pflege:** Regeln ändern sich (TAB 2026, Westnetz). Wer das Regelwerk laufend aktualisiert, ist einem einmaligen Kopierer voraus.
- **Marke und Domain** (`zaehlerklar.de`, Handle): billig und schnell, verhindert plumpes Nachahmen des Namens. Steht schon in [[ADR-0006 Produktname Zählerklar]].

## 6. Maßnahmenliste (priorisiert)
Reihenfolge nach „kein Mittesten/Livegang vor Maßnahme“; Aufgaben stehen in [[Aufgaben]] unter „Als Nächstes“.
| Nr. | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | Gespräche weiterführen, nicht vom Schutz bremsen lassen | 0 € | – | jetzt |
| 2 | **Regelwerk nicht in einem öffentlichen oder verteilten Bundle ausliefern** – bis Nr. 3 fertig ist: App nur lokal oder privat zeigen, bei Netlify zuerst nur die Landingpage | 0 € | gering | vor Netlify-Livegang |
| 3 | **Regelwerk serverseitig** (Code, Edge Function `/bewerten`) | 0 € | mittel, ein bis zwei Nachtschichten | vor Mittesten durch Fremde |
| 4 | Kurz-NDA für die 4 Tester (Entwurf, vom Anwalt prüfen lassen) | gering | gering | vor dem Mittesten |
| 5 | Login statt Zugangscode (Supabase Auth, Einladungen) | 0 € | mittel | vor Mittesten durch Fremde |
| 6 | Arbeitgeber-Frage klären (Arbeitsvertrag, Erstberatung Anwalt) | Richtwert 100–300 € **[Anwalt]** | gering | vor größeren Ausgaben |
| 7 | Nutzungsbedingungen mit Anti-Kopier-Klausel | ggf. Anwalt | gering | vor Livegang |
| 8 | Domain `zaehlerklar.de` sichern, DPMA-Recherche | ca. 10 €/Jahr, Recherche gratis | gering | vor dem Druck |
| 9 | Wortmarke anmelden | ca. 290 € | gering | erst nach Name geprüft und ersten Zahlern |
| 10 | Patent/Gebrauchsmuster | – | – | **nicht tun** |
