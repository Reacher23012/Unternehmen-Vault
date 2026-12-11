---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-11
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App

> **Analyse, keine Rechtsberatung.** Alles mit 🔶 „vom Anwalt prüfen lassen“ ist unsicher oder hängt vom Einzelfall ab. Erstellt von der Nachtschicht am 11.12.2026 aus dem Vault- und Code-Stand; Gesetzesangaben und Gebühren vor Verwendung gegenprüfen.

**Kurzfassung:** Die *Idee* ist nicht schützbar. Schützbar sind Code, Name und – mit Aufwand – das Regelwerk als Geschäftsgeheimnis. Der größte konkrete Hebel ist **technisch**: Das komplette Regelwerk steckt heute im App-Bundle. Der größte offene Punkt ist **rechtlich**: Wem gehört das Ganze, wenn es neben einer Anstellung entstanden ist? Realistisch schützt vor allem **Tempo plus Daten aus echten Fällen** – siehe [[Mein Vorteil]], [[Ideen-System]].

## 1. Was ist in Deutschland schützbar?
| Was | Schutz | Einschätzung für [[Zählerschrank-Check]] |
|---|---|---|
| **Idee / Konzept** („Foto rein, Maßnahmen raus“) | gar kein Schutz; Ideen sind frei | Jeder darf dieselbe Idee bauen. Kein Hebel. |
| **Quellcode, Texte, Grafiken** | Urheberrecht entsteht automatisch (§§ 69a ff. UrhG für Software) | Schützt vor 1:1-Kopie, nicht vor einer eigenen Neuprogrammierung mit gleicher Funktion. Kostenlos. |
| **Name „Zählerklar“** | Marke beim DPMA (Wortmarke, Klassen 9 und 42); sonst nur schwacher Schutz durch Benutzung | Anmeldung online ca. 290 € für bis zu 3 Klassen, je weitere Klasse +100 € (Stand prüfen). **Erst Recherche** (steht schon in [[ADR-0006 Produktname Zählerklar]]), dann anmelden – vor dem Druck der Flyer ist es am billigsten. 🔶 Kollisionsrisiko vom Anwalt/Markenrecherche prüfen lassen. |
| **Regelwerk R01–R26 als Wissen** | Geschäftsgeheimnis nach GeschGehG – **nur mit „angemessenen Geheimhaltungsmaßnahmen“** (§ 2 Nr. 1 b) | Nur so lange es wirklich geheim ist. Heute nicht (siehe Abschnitt 2). 🔶 |
| **Regelwerk als Sammlung** | ggf. Datenbank-/Sammelwerkschutz (§§ 87a ff., § 4 UrhG) | unsicher, hängt von Auswahl und Aufwand ab. 🔶 |
| **Normtexte, TAB-Texte** | fremde Rechte (DIN, BDEW, Netzbetreiber) | Nicht übernehmen, nur Fundstellen – steht schon in [[Rechtliches]]. Gilt auch für die Regeltexte in `regeln.json`: keine Zitate. |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist ausgeschlossen (§ 1 Abs. 3 PatG, § 1 Abs. 3 GebrMG) | Praktisch irrelevant: „Foto → KI → Regelwerk“ ist kaum patentierbar, Kosten und Dauer unverhältnismäßig. **Nicht verfolgen.** 🔶 nur falls später ein echtes technisches Verfahren entsteht. |

**Wichtig – Reverse Engineering:** Nach § 3 Abs. 1 Nr. 2 GeschGehG darf man ein frei erhältliches Produkt untersuchen und nachbauen, **es sei denn, ein Vertrag verbietet es**. Ohne Nutzungsbedingungen ist das Auslesen des Regelwerks aus der App also erlaubt. 🔶

## 2. Technischer Befund: Regelwerk liegt beim Nutzer im Browser
**Geprüft im Code (`zaehlerschrank-check`, Stand 11.12.2026):**
- `web/src/regelwerk.ts` importiert `./regeln.json` (14 KB: Bedingung, Maßnahme, Stufe, Fundstelle, Geltung je Regel) und enthält die Auswertung (`ausgeloesteRegeln`, `bewerte`, `messkonzept`).
- `web/src/main.ts` ruft `bewerte(...)` im Browser auf. Die Edge Function `supabase/functions/api/index.ts` liefert nur KI-Vorschlag und Fälle, wertet **keine** Regeln aus.
- Folge: Wer die Seite öffnet, bekommt das **gesamte Regelwerk als JavaScript** (Browser-Entwicklerwerkzeuge reichen, Minifizierung schützt nicht). Der Schutz durch den `APP_CODE` greift nur beim Backend, nicht beim Bundle – das Bundle wird von Netlify öffentlich ausgeliefert.
- Das Demo-Artifact auf claude.ai enthält das Regelwerk ebenfalls (privat, aber geteilt = offen).

**Risikobewertung:**
- *Schwere:* mittel bis hoch. Das Regelwerk ist laut Projektnotiz der eigentliche Vorsprung („eigenes Regelwerk, schwer zu kopieren“). Im Bundle ist es in 5 Minuten kopierbar; der Arbeitsaufwand (Recherche, Belegen der Fundstellen) wäre geschenkt.
- *Eintrittswahrscheinlichkeit:* heute niedrig (kaum Nutzer, keine Konkurrenz bekannt, noch nicht online), steigt mit jedem Livegang.
- *Rechtlich:* Wer das Regelwerk offen ausliefert, hat kaum „angemessene Geheimhaltungsmaßnahmen“ → Geheimnisschutz wahrscheinlich verloren (🔶).
- *Relativierung:* Das **Ergebnis** (Maßnahmen + Fundstelle) bekommt der Nutzer ohnehin zu sehen; das lässt sich nicht verbergen. Geschützt werden kann die **Gesamtheit** (alle Regeln, Bedingungen, Grenzwerte), nicht jeder einzelne Output. Wer 100 Fälle durchspielt, kann vieles rekonstruieren. Ziel ist deshalb *Erschweren und Nachweisen*, nicht Unmöglichmachen.

**Lösungsskizze „Regelwerk serverseitig“:**
1. `regeln.json` und die Auswertung aus dem App-Bundle nehmen; Auswertung in die Edge Function verlegen (neue Route `POST /bewerte` mit den Eingaben).
2. Die Funktion liefert nur: ausgelöste Regeln (ID, Maßnahme, Stufe, Fundstelle), Ampel, Messkonzept, „Vor Ort klären“ samt Worst-Case-Ergebnis. Keine Rohbedingungen, keine nicht ausgelösten Regeln.
3. Regelwerk liegt als Datei bei der Funktion, nicht im öffentlichen Repository-Teil `web/`. 🔶 Das Git-Repository selbst privat halten (ist es?) und nie öffentlich stellen.
4. Rate-Limit pro Zugangscode (heute bewusst offen, siehe [[App & Technik]]) und Protokoll der Abfragen, damit Massenabfragen auffallen.
5. Preis: App funktioniert dann nur online; der Offline-Betrieb (Funkloch) braucht die bestehende Warteschlange auch für die Bewertung. Die 13 Tests bleiben als Tests der Funktion (Deno) oder gemeinsames Modul.
6. Demo-Build nur mit **Beispiel-Regeln** (3–5 harmlose), nie mit dem vollen Regelwerk.

**Aufwand grob:** 1–2 Tage Code + Tests. **Reihenfolge laut [[Ideen-System]]:** Das ist Infrastruktur und darf die Gespräche nicht verdrängen. Pflicht vor dem öffentlichen Livegang bzw. vor Testern außerhalb des engsten Kreises; bis dahin reicht der Zugangscode plus NDA (Abschnitt 3).

## 3. Verträge und Zugang
- **Geheimhaltung (NDA) für Tester/Kollegen:** kurze Vereinbarung (1 Seite), die das Regelwerk ausdrücklich als Geschäftsgeheimnis benennt, Weitergabe und Kopieren verbietet. Für die ersten 4 Tester ausreichend, solange das Regelwerk noch im Bundle steckt. 🔶 Mustertext vom Anwalt oder von der Handwerkskammer/Innung prüfen lassen; keine Haftung für Eigenbau.
- **Nutzungsbedingungen (AGB light):** kein Kopieren, kein Reverse Engineering, kein Auslesen/Scrapen, keine Weitergabe des Zugangs, Haftungshinweis „ersetzt keine Prüfung vor Ort“. Ein vertragliches Reverse-Engineering-Verbot ist die Voraussetzung, dass § 3 GeschGehG nicht zugunsten des Nachbauers greift. 🔶 AGB-Recht (B2B, §§ 305 ff. BGB) vom Anwalt prüfen lassen. Gehört in dieselbe Prüfung wie Impressum/Datenschutz → [[Rechtliches]].
- **Zugang nur mit Login** statt gemeinsamem Zugangscode (steht schon in „Irgendwann“): Ein geteilter Code lässt sich weitergeben; persönliche Konten machen Weitergabe nachweisbar und sperrbar. Vor dem Mittesten durch viele Kollegen sinnvoll; für 4 vertraute Tester nicht zwingend.
- **Vertraulichkeits-Hygiene:** Regelwerk-Entwürfe nicht in öffentliche Chats, nicht in Instagram-Posts im Detail (Posts 1–10 zeigen Einzelfälle; vollständige Regeltabellen nie posten). Vault und Code-Repo privat lassen.

## 4. Arbeitgeber-Frage (🔶 offen – Anwalt / Steuerberater)
**Annahme:** Ich weiß aus dem Vault nicht, ob eine Anstellung besteht (Zählerschrank-Wissen stammt aus dem Elektrohandwerk; „Mein Vorteil“ nennt es nur als Fachgebiet). Falls ja, ist zu klären – nichts davon ist hier entschieden:
1. **Eigentum am Code:** Programme, die ein Arbeitnehmer in Wahrnehmung seiner Aufgaben oder nach Weisung schafft, stehen dem Arbeitgeber zu (§ 69b UrhG). Bei einer Software, die *nicht* zu den dienstlichen Aufgaben gehört (z. B. Elektriker, nicht Entwickler), ist es naheliegend, dass sie dem Verfasser gehört – aber die Abgrenzung ist Einzelfall. 🔶
2. **Arbeitnehmererfindungsgesetz:** gilt nur für patent-/gebrauchsmusterfähige Erfindungen; bei Software praktisch kaum relevant, aber wer „Diensterfindungen“ im Vertrag stehen hat, sollte die Klausel lesen. 🔶
3. **Wissen aus dem Betrieb:** Betriebsgeheimnisse, Kundenlisten, interne Unterlagen des Arbeitgebers dürfen **nicht** ins Regelwerk. Das Regelwerk darf nur auf öffentlichen Quellen (TAB, Normen als Fundstelle, Westnetz-Schulungsunterlagen soweit zulässig) und eigenem Fachwissen beruhen. Prüfen: Stammt etwas aus nicht öffentlichen Schulungen/Unterlagen des Arbeitgebers? 🔶
4. **Nebentätigkeit:** Anzeige- oder Genehmigungspflicht laut Arbeitsvertrag prüfen (auch Selbstständigkeit/Gewerbeanmeldung). Auch Zeit und Arbeitsmittel: nie in der Arbeitszeit oder mit Geräten/Fahrzeugen des Arbeitgebers entwickeln oder testen (Fotos von Kundenschränken *im Auftrag des Arbeitgebers* gehören nicht in die App-Daten!). 🔶
5. **Wettbewerb:** Während der Anstellung gilt das Wettbewerbsverbot (§ 60 HGB analog / Treuepflicht). Zielgruppe sind Elektrobetriebe – evtl. Konkurrenz zum Arbeitgeber, mindestens Interessenkonflikt, wenn der Arbeitgeber selbst Kunde wäre oder Aufträge dadurch verliert. 🔶
6. **Nachvertragliche Klauseln:** Wettbewerbsverbot, Geheimhaltungsklausel im Arbeitsvertrag lesen.

**Empfehlung:** Arbeitsvertrag und Tarifvertrag zusammen mit einer **einmaligen Erstberatung** (Fachanwalt Arbeitsrecht oder IT-Recht, oft Pauschale/Beratungshilfe; Handwerkskammer-Rechtsberatung für Mitglieder kostenlos oder günstig) durchgehen, **bevor** Geld fließt oder die App öffentlich wird. Für Gewerbe/Steuer (Kleinunternehmer, Nebengewerbe) separat den Steuerberater fragen. Kosten ca. 150–400 € – eine Frage, die man nicht erst nach dem ersten Kunden klären will.

## 5. Realistischer Schutz: Tempo, Netzwerk, Daten
Gesetz und Technik schützen nur begrenzt. Was ein Nachahmer nicht einfach kopieren kann:
- **Vorsprung in der Zeit:** Wer zuerst bei den Kollegen im Gebiet ist und zuverlässig liefert, wird zur Referenz. Deshalb: **Gespräche und Pilot vor Absicherungs-Perfektionismus** (Regel „erst verkaufen, dann bauen“).
- **Netzwerk/Vertrauen:** Direktansprache, Innung, Handwerkskammer → [[Direktansprache]]; Kollegen empfehlen weiter, ein Kopierer startet bei null.
- **Daten aus echten Fällen:** Trefferquote, Korrekturen („Deine tatsächliche Entscheidung“), seltene Fälle – daraus wird das Regelwerk laufend besser. Das ist der eigentliche Burggraben, vorausgesetzt Fotos/Fälle sind datenschutzkonform gespeichert und die Nutzungsbedingungen die Auswertung erlauben (🔶 Einwilligung, Anonymisierung).
- **Pflege:** Neue TAB-Fassungen (z. B. Westnetz-TAB nach BDEW-Musterwortlaut 2026) schnell einarbeiten; ein kopiertes Regelwerk veraltet.
- **Marke und Domain:** Wer „Zählerklar“ früh sichert, verhindert, dass ein Nachahmer den Namen besetzt.
- **Ehrlich:** Ein gut finanzierter Wettbewerber könnte das nachbauen. Das ist ein Nischenmarkt mit begrenztem Anreiz; die Gefahr ist eher ein Kollege mit ähnlicher Idee als ein Konzern. Absicherung darf die Validierung nicht blockieren.

## 6. Maßnahmenliste (priorisiert)
| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | Arbeitgeber-Frage klären (Vertrag lesen, Erstberatung) | ca. 150–400 € | 1 Std. + Termin | **vor dem ersten Euro / öffentlichen Livegang** |
| 2 | NDA-Vorlage 1 Seite für Tester/Kollegen | 0 € (Entwurf) + ggf. Anwaltsprüfung | 1–2 Std. | vor dem Mittesten durch Dritte (4 Tester warten) |
| 3 | Nutzungsbedingungen (kein Kopieren/Reverse Engineering), mit Impressum/Datenschutz prüfen lassen | in Anwaltsprüfung enthalten | 2–3 Std. Entwurf | vor Livegang |
| 4 | **Regelwerk serverseitig** (Code) | 0 € | 1–2 Tage | vor Livegang / Testern außerhalb des Kreises |
| 5 | Markenrecherche + DPMA-Anmeldung „Zählerklar“ | ca. 290 € (bis 3 Klassen) | 1 Std. | vor dem Druck der Flyer |
| 6 | Rate-Limit + Protokoll Massenabfragen | 0 € | ½ Tag | mit 4 |
| 7 | Login statt Zugangscode | 0 € | 1–2 Tage | vor größerem Testerkreis |
| 8 | Demo-Artifact auf Beispiel-Regeln beschränken | 0 € | ½ Std. | vor Teilen der Demo |
| 9 | Patent/Gebrauchsmuster | – | – | **nicht verfolgen** |

Priorität nach Nutzen/Aufwand: **1 → 2 → 5 → 4 → 3 → 6/7/8.** Nichts davon schlägt die 5 Gespräche (→ [[Validierung & Go-No-Go]]); die Aufgaben stehen in [[Aufgaben]] unter „Als Nächstes“.

## Offene Fragen an den Anwalt (Sammelliste)
- [ ] 🔶 Besteht ein Arbeitsverhältnis, und was regelt der Vertrag zu Nebentätigkeit, Wettbewerb, Geheimhaltung, Erfindungen?
- [ ] 🔶 Gehört der Code/das Regelwerk mir allein (§ 69b UrhG), wenn Wissen aus dem Beruf stammt?
- [ ] 🔶 Reichen NDA + Nutzungsbedingungen als „angemessene Geheimhaltungsmaßnahmen“ für das Regelwerk?
- [ ] 🔶 Marke „Zählerklar“: Kollisionen? Klassen 9/42/35?
- [ ] 🔶 Darf ich Auswertungsdaten aus Kollegen-Fällen für die Verbesserung nutzen (Einwilligung, Datenschutz)?
