---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-03
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App („Zählerklar“)

> **Hinweis:** Das ist eine Arbeitsanalyse aus dem Vault, **keine Rechtsberatung**. Alles mit ⚖️ ist unsicher oder hängt vom Einzelfall ab und gehört vor einer Entscheidung zum Anwalt. Genannte Kosten sind Größenordnungen aus dem Gedächtnis (Stand prüfen).

**Kurzfassung:**
1. Die *Idee* ist nicht schützbar. Schützbar sind Code, Name, Regelwerk-Aufbereitung und (mit Aufwand) Geheimnisse.
2. **Größte echte Lücke:** Das komplette Regelwerk (`regeln.json` + `regelwerk.ts`) steckt im Browser-Bundle. Wer die App öffnen kann, kann es kopieren. Lösung: Auswertung auf den Server verlegen (siehe Abschnitt 2).
3. **Wichtigste offene Frage vor allem anderen:** Gehört die Idee (teilweise) dem Arbeitgeber? ⚖️ Abschnitt 4.
4. Realistischer Schutz ist Tempo, Netzwerk und Daten aus echten Fällen (Abschnitt 5), nicht Paragrafen.

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Wie / Kosten | Bewertung für Zählerklar |
|---|---|---|---|
| **Die Idee** („Foto → Zählerschrank-Einordnung“) | **keiner.** Ideen sind frei | – | Jeder darf dasselbe bauen. Schutz nur über Vorsprung (Abschnitt 5) |
| **Quellcode, App** | Urheberrecht als Computerprogramm (§§ 69a ff. UrhG), entsteht automatisch | 0 €; Vermerk „© Name, alle Rechte vorbehalten“ und Git-Historie als Beleg | schützt vor 1:1-Kopieren des Codes, **nicht** vor Nachbau mit eigenem Code. Das Repo hat bisher keine `LICENSE`/Urhebervermerk |
| **Name / Logo „Zählerklar“** | Marke (DPMA), alternativ nur Titelschutz/Unternehmenskennzeichen durch Benutzung | DPMA-Anmeldung online grob 290 € für bis zu 3 Klassen, jede weitere +100 €, Laufzeit 10 Jahre (⚖️ Gebühren prüfen); Klassen 9 und 42 (laut [[ADR-0006 Produktname Zählerklar]]) | **erst nach Recherche** (Aufgabe steht schon). Eine Marke verhindert, dass jemand anderes den Namen nutzt, nicht den Nachbau. „Zählerklar“ ist eher beschreibend-anklingend; Eintragungsfähigkeit ⚖️ |
| **Regelwerk R01–R26** (Auswahl, Formulierung, Verknüpfung) | (a) Urheberrecht nur wenn eigene geistige Schöpfung, bei reinen Fakten/Normverweisen dünn. (b) Datenbankschutz (§ 87a UrhG) nur bei wesentlicher Investition, bei 26 Regeln fraglich. (c) **Geschäftsgeheimnis** (GeschGehG) | (c) kostet nichts, **verlangt aber angemessene Geheimhaltungsmaßnahmen** | (c) ist der einzige realistische Hebel, und der greift nur, solange das Regelwerk **nicht offen im Browser liegt** (Abschnitt 2) |
| **Normtexte, TAB, Westnetz-Schulung** | gehören den Herausgebern, nicht uns | – | Weiter: nur Fundstellen, keine Texte (steht in [[ADR-0001 Zählerschrank-App als Validierungswerkzeug]]). Unsere Eigenleistung ist die Einordnung, nicht die Quelle |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist ausgeschlossen (§ 1 Abs. 3 PatG, § 1 Abs. 2 GebrMG). Nur bei technischem Beitrag | Patent: mehrere tausend € mit Anwalt, Jahre | **nicht sinnvoll.** Regelauswertung + Foto-KI ist kein technischer Beitrag im patentrechtlichen Sinn (⚖️ nur zur Sicherheit einmal fragen) |
| **Trefferdaten, Fotos echter Fälle** | Geschäftsgeheimnis / faktisch Besitz; personenbezogene Daten beachten (DSGVO) | – | **der wertvollste Teil mit der Zeit** (Abschnitt 5) |

**Geschäftsgeheimnis im Detail (§ 2 Nr. 1 GeschGehG):** Geschützt ist nur, was (1) nicht allgemein bekannt/zugänglich ist, (2) wirtschaftlichen Wert wegen der Geheimhaltung hat und (3) **durch angemessene Geheimhaltungsmaßnahmen** geschützt wird. Liegt das Regelwerk lesbar im ausgelieferten JavaScript, fehlt Punkt 3 mit hoher Wahrscheinlichkeit. ⚖️ Außerdem: **Reverse Engineering eines öffentlich verfügbaren Produkts ist erlaubt** (§ 3 Abs. 1 Nr. 2 GeschGehG), **es sei denn, es ist vertraglich ausgeschlossen.** Deshalb Nutzungsbedingungen (Abschnitt 3).

## 2. Technischer Befund: Regelwerk liegt im Browser
**Geprüft im Code (Repo `zaehlerschrank-check`, 03.12.2026):**
- `web/src/regelwerk.ts` importiert `./regeln.json` (262 Zeilen: id, Name, Bedingung, Maßnahme, Stufe, Fundstelle, Geltung, Status je Regel) und enthält die komplette Auslösungslogik `ausgeloesteRegeln(e)`.
- `web/src/main.ts` ruft `bewerte` direkt im Browser auf. Beides landet beim `npm run build` im Bundle (Vite, keine Verschleierung, `base: "./"`).
- Die Edge Function `supabase/functions/api/index.ts` kennt nur `/analyse` (Foto → Felder), `/faelle`, `/warteliste`. **Sie wertet keine Regeln aus.**
- Zusätzlich enthält der Demo-Build (`npm run build:demo`, Artifact-HTML) Regelwerk und Beispieldaten; die Landingpage enthält es nicht.

**Risiko-Bewertung:**
| Aspekt | Einschätzung |
|---|---|
| Heute | **gering**: App ist nicht online, nur Entwicklungsrechner und privates Demo-Artifact |
| Sobald die App bei Netlify öffentlich liegt | **hoch**: Das Bundle ist ohne Login abrufbar (`APP_CODE` schützt nur die Edge Function, nicht die Auslieferung der statischen Dateien). Jeder, der die URL kennt, bekommt Logik + alle Texte + Fundstellen per „Seite speichern“ |
| Folgen | Kopie des Kerns in Minuten; zusätzlich rechtlich schwächer, weil „angemessene Geheimhaltung“ nicht belegbar ist |
| Was ein Konkurrent *nicht* sofort hat | die Pflege (neue TAB-Fassungen), die Fotoerkennung, Trefferdaten, Kundenbeziehung |

**Lösungsskizze: Regelauswertung in die Edge Function**
1. `regelwerk.ts` + `regeln.json` ziehen nach `supabase/functions/api/` (oder gemeinsames Modul, das nur die Funktion importiert). Neue Route `POST /bewerten` (mit `x-app-code`): Eingaben rein → Ergebnis raus (Ampel, ausgelöste Regeln mit Name, Maßnahme, Stufe, **Fundstelle**, Offene Punkte, Hinweise).
2. App bekommt nur das Ergebnis. **Aus dem Bundle verschwinden:** `regeln.json`, `ausgeloesteRegeln`, Bedingungstexte. In der App bleibt nur die Anzeige (`regelHtml`).
3. Tests (`regelwerk.test.ts`, 13 Tests) laufen weiter gegen dasselbe Modul, ggf. mit Deno-Testlauf oder zuerst unverändert in `web/` und per Skript in die Function kopiert.
4. Antwort dosieren: nur die greifenden Regeln liefern, nicht die ganze Liste; **Rate-Limit/Login** nötig, sonst kann jemand mit vielen Eingabekombinationen die Regeln ausspielen („Orakel“). Das Regelwerk ist nie hundertprozentig verbergbar (26 Regeln, systematisches Abfragen möglich), aber das schwächt das Kopieren stark und belegt Geheimhaltungsmaßnahmen.
5. **Preis dafür:** Auswertung braucht Netz. Heute funktioniert die App bei Funkloch (lokal speichern, später senden). Entscheidung nötig: Offline nur erfassen, Auswertung nachträglich? Passt zur Baustelle eher schlecht, deshalb **erst nach Go** umsetzen oder bewusst als Ausnahme „Bewertung erscheint, sobald Netz da ist“.
6. Die Demo (`build:demo`) darf **nicht** das echte Regelwerk enthalten, sondern nur 1–2 erfundene/gekürzte Beispiele, sobald sie jemand Fremdes sieht.

**Zeitpunkt:** Vor dem öffentlichen Hosting und vor dem Test durch Kollegen (siehe [[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]]: Zugangscode ist nur ein einfacher Schutz). Bis dahin: **die gebaute App nicht öffentlich ablegen und keine Bundle-Dateien weitergeben.**

## 3. Verträge
| Vertrag | Zweck | Inhalt (Stichpunkte) | Aufwand |
|---|---|---|---|
| **NDA für Tester/Kollegen** | schafft „angemessene Geheimhaltungsmaßnahme“, bindet die 4 wartenden Tester | Gegenstand (App, Regelwerk, Ergebnisse), Nutzung nur zum Testen, keine Weitergabe, keine Screenshots öffentlich, Laufzeit (z. B. 2–3 Jahre), Rückgabe/Löschung, Vertragsstrafe optional ⚖️ | 1 Seite, am besten vom Anwalt geprüft; **unter Kollegen einfach per Textform/WhatsApp-Zustimmung** besser als nichts |
| **Nutzungsbedingungen (AGB light)** | verbieten Kopieren, Scraping, Reverse Engineering, Weitergabe des Zugangs; Haftungsrahmen: „ersetzt keine Prüfung vor Ort“ | Lizenz nur zum eigenen Gebrauch, Zugang personengebunden, Kündigung bei Missbrauch, kein Normtext-Ersatz | gehört zu [[Rechtliches]]; AGB-Recht (§§ 305 ff. BGB) ⚖️ prüfen lassen |
| **Zugang nur mit Login** | technische Seite derselben Maßnahme | statt Zugangscode eigenes Login je Tester (steht schon unter „Irgendwann“), Widerruf einzelner Zugänge | mittel; Supabase Auth |
| **Urhebervermerk/Lizenz im Repo** | Klarheit: alle Rechte vorbehalten | `LICENSE`/Kopfzeile, privates Repo lassen | 10 Minuten |
| **Auftragsverarbeitung** | Anthropic, Supabase, Netlify | steht schon in [[Rechtliches]] | – |

## 4. Arbeitgeber-Frage ⚖️ (offen, zuerst klären)
**Frage:** Wem gehört die Idee/das Regelwerk/der Code, wenn das Wissen aus meiner Tätigkeit als Angestellter im Elektrohandwerk stammt und die App neben dem Job entsteht?

Zu klären (alles ⚖️, nichts hier ist entschieden):
- **Arbeitsvertrag lesen:** Klauseln zu Nebentätigkeit (Anzeige- oder Genehmigungspflicht), Wettbewerbsverbot, Verschwiegenheit, Überlassung von Arbeitsergebnissen, Schul-/Schulungsunterlagen.
- **Urheberrecht an Software:** Programme, die ein Arbeitnehmer **in Wahrnehmung seiner Aufgaben oder nach Weisung** schafft, nutzt allein der Arbeitgeber (§ 69b UrhG). Beim Code hier ist das eher unwahrscheinlich (Freizeit, eigene Mittel, nicht Aufgabe), hängt aber an der Stellenbeschreibung ⚖️.
- **Arbeitnehmererfindungsgesetz:** gilt nur für patent-/gebrauchsmusterfähige Erfindungen; bei Software meist nicht einschlägig. Eventuell Bedeutung, falls die Auswertung als technisch gelten würde (unwahrscheinlich).
- **Wettbewerb:** Solange das Arbeitsverhältnis besteht, darf ich dem Arbeitgeber keine Konkurrenz machen (Treuepflicht, § 60 HGB analog). Wenn die App Elektrobetrieben Angebots-/Prüfarbeit abnimmt und der Arbeitgeber selbst Zählerschränke bewertet, ist das ein Thema. Der Arbeitgeber ist evtl. auch Zielkunde.
- **Betriebsinternes Wissen:** Regeln, die ich aus internen Unterlagen, Kundendaten oder Schulungen des Arbeitgebers habe (z. B. nicht öffentliche Netzbetreiber-Unterlagen), können Geschäftsgeheimnisse **des Arbeitgebers** sein. **Prüfen, aus welchen Quellen R01–R26 stammen** (Fundstellen im [[Regelwerk R01–R26]] ansehen, öffentliche Quellen von Betriebsinternem trennen).
- **Fotos:** Fotos von Kundenanlagen aus der Arbeit gehören nicht mir allein (Kundenzustimmung, Datenschutz, ggf. Arbeitgeber).

**Empfehlung:** Arbeitsvertrag lesen und die Fragen oben notieren, dann **ein einmaliger Termin bei einem Fachanwalt für Arbeitsrecht/IT-Recht** (Erstberatung grob 100–300 €, ⚖️ Preis erfragen) **bevor** Kollegen testen oder jemand zahlt. Bei Unsicherheit: Nebentätigkeit schriftlich anzeigen/genehmigen lassen. Das ist günstiger als ein späterer Streit. Ob offen mit dem Arbeitgeber sprechen sinnvoll ist, ist eine Abwägung für den Anwaltstermin.
Dazu passt: Rat der Handwerkskammer/Innung für Gründer im Handwerk (oft kostenlos) und, für Marken, die Patentinformationszentren/Erfinderberatung der Kammern.

## 5. Realistischer Schutz: Tempo statt Paragrafen
Rechtlich ist Zählerklar nur dünn schützbar. Der tatsächliche Vorsprung entsteht so:
- **Tempo:** Erste zahlende Kunden vor jedem Nachahmer. Das deckt sich mit [[Ideen-System]] („erst verkaufen, dann bauen“) und dem Vorrang der Gespräche ([[2026-10-02 Ideen-Check]]). **Schutzmaßnahmen dürfen die Validierung nicht verzögern.**
- **Netzwerk/Zugang:** Die Kollegen und die Innung kennen mich, nicht den Nachahmer ([[Mein Vorteil]], [[Direktansprache]]).
- **Pflege des Regelwerks:** Neue TAB-Fassungen, Westnetz-Änderungen (siehe Aufgabe „Neue Westnetz-TAB beobachten“), weitere Netzbetreiber. Ein Kopierer hat nur den Stand von heute.
- **Daten aus echten Fällen:** Trefferquote, korrigierte Felder, Fotos (mit Einwilligung, ohne Adresse/Namen) → Verbesserung der Erkennung, die niemand kopieren kann. Voraussetzung: sauberes Einwilligungs-/Datenschutzkonzept ([[Rechtliches]]).
- **Marke aufbauen:** Wer den Namen kennt, kauft das Original. Marke nach der Namensprüfung sichern, dann nicht mehr ändern.
- **Mehrwert außerhalb des Codes:** Support, Schulung, Checklisten ([[Geldmodelle für KI-Ideen]]). Das ist zugleich der Fallback bei „No-Go“.

## 6. Maßnahmenliste (priorisiert)
| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | **Arbeitsvertrag lesen, Fragen aus Abschnitt 4 notieren, Anwalts-Erstberatung** ⚖️ | ca. 100–300 € | 1 h + 1 Termin | **vor** Kollegen-Test / erstem Geld |
| 2 | Gebaute App/Bundle **nicht** öffentlich hosten, nichts als Datei weitergeben; Demo nicht mit echtem Regelwerk an Fremde | 0 € | 0 | sofort |
| 3 | Kurz-NDA für die 4 Tester + alle weiteren Kollegen, Zustimmung dokumentieren | 0 € (Anwaltsprüfung optional) | 1 h | vor dem Mittesten |
| 4 | Code-Aufgabe **Regelwerk serverseitig** (Abschnitt 2) | 0 € | mehrere Stunden | vor öffentlichem Hosting; spätestens vor Go |
| 5 | Nutzungsbedingungen mit Kopier-/Reverse-Engineering-Verbot, Zugang nur mit Login | 0–500 € (Prüfung) | 2–3 h | vor Betrieb mit Kollegen |
| 6 | Urhebervermerk + `LICENSE` („alle Rechte vorbehalten“) im Repo | 0 € | 10 Min | beliebig, Nachtschicht |
| 7 | DENIC/DPMA-Recherche, dann Marke anmelden (Wortmarke, Klassen 9/42) | ca. 290 € + ggf. Anwalt | 2 h | nach Namensprüfung, vor Druck/Livegang |
| 8 | Entstehung dokumentieren (Git-Historie, Excel-Datum, Vault-Notizen sichern) | 0 € | 0 | läuft |
| 9 | Datenschutz-/Einwilligungskonzept für Fotos echter Fälle | 0–300 € | 2 h | vor der Fallsammlung |
| 10 | Patent/Gebrauchsmuster | – | – | **nicht tun** (⚖️ einmal beim Anwaltstermin bestätigen lassen) |

## Offen für Anwalt / Steuerberater ⚖️
- Arbeitsverhältnis: Nebentätigkeit, Wettbewerb, § 69b UrhG, Herkunft des Wissens (Abschnitt 4)
- Reicht eine NDA in Textform unter Kollegen? Vertragsstrafe zulässig?
- Nutzungsbedingungen: AGB-sicher formuliert, Haftungsbegrenzung bei Fehleinordnung durch die App
- Marke „Zählerklar“: Unterscheidungskraft, Kollisionsrisiko
- Gewerbeanmeldung/Steuer bei Start der Nebentätigkeit (Steuerberater)
- Datenbankschutz oder Urheberrechtsschutz am Regelwerk: lohnt sich das Nachdenken?

Siehe auch [[Zählerschrank-Check]], [[App & Technik]], [[Rechtliches]], [[Aufgaben]].
