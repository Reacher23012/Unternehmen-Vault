---
typ: wissen
thema: schutz
projekt: "[[Zählerschrank-Check]]"
erstellt: 2026-12-10
status: Analyse von Claude, keine Rechtsberatung – alles mit „⚖ Anwalt“ vor einer Entscheidung prüfen lassen
---
# Schutz von Idee und App (Zählerklar)

Zurück zu [[Zählerschrank-Check]] · [[App & Technik]] · [[Rechtliches]] · [[Mein Vorteil]]

> **Hinweis:** Das ist eine strukturierte Analyse, keine Rechtsberatung. Paragrafen und Gebühren stammen aus dem Gedächtnis des Modells und müssen vor jeder Entscheidung geprüft werden. Unsicheres ist mit **⚖ Anwalt** markiert.

## Kurzfazit
1. **Die Idee selbst ist nicht schützbar.** Wer „Foto vom Zählerschrank → Maßnahmenliste nach TAB“ nachbauen will, darf das. Schützbar sind nur konkrete Ausdrucksformen: Code, Texte, Name, und mit Einschränkungen das Regelwerk als Know-how.
2. **Der größte reale Hebel ist Tempo, Netzwerk und Datenbasis**, nicht Recht. Rechtlicher Schutz ist hier billig bis mittel, löst aber das Kopierrisiko nur teilweise.
3. **Technischer Befund:** Das gesamte Regelwerk (`regeln.json` + `regelwerk.ts`) steckt im öffentlich abrufbaren App-Bundle. Jeder, der die App-Adresse kennt, kann es lesen. Das ist das konkreteste Problem und mit einem überschaubaren Umbau lösbar (siehe Abschnitt 2). **Aber:** Vor den Gesprächen/Validierung ist es nicht dringend (siehe Priorisierung).

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Kosten / Aufwand | Einschätzung |
|---|---|---|---|
| **Idee / Konzept** („Foto → KI → Regeln → Ampel“) | **kein Schutz** (Ideen sind frei) | – | Nachbau legal. Schutz nur durch Vorsprung. |
| **Quellcode** (App, Edge Function) | Urheberrecht, entsteht automatisch (Computerprogramme, §§ 69a ff. UrhG) | 0 € | Schützt gegen **Kopieren des Codes**, nicht gegen einen eigenen Nachbau mit gleicher Funktion. Beweisbarkeit: Git-Historie, Datum der Commits aufbewahren. |
| **Regelwerk als Texte** (`regeln.json`: Bedingung, Maßnahme, Fundstelle) | evtl. Urheberrecht an den Formulierungen, evtl. Datenbank(herstellerrecht) (§§ 87a ff. UrhG) | 0 € | ⚖ Anwalt: Die Fakten dahinter (TAB, Normen) sind öffentlich und frei. Schutzfähig ist höchstens die eigene Auswahl, Aufbereitung und Formulierung. Schöpfungshöhe bei knappen Fachsätzen fraglich. |
| **Regelwerk als Know-how** (die Logik R01–R26, Pflege, Grenzfälle) | **Geschäftsgeheimnis** (GeschGehG) – aber nur, wenn es **geheim ist und angemessene Geheimhaltungsmaßnahmen** bestehen (§ 2 Nr. 1 GeschGehG) | 0 € + Maßnahmen | Aktuell **schwach**: Regeln im öffentlichen Bundle ohne Zugangsschutz sind schwer als „angemessen geheim gehalten“ zu verteidigen. Außerdem ist **Reverse Engineering eines öffentlich verfügbaren Produkts grundsätzlich erlaubt, wenn es nicht vertraglich ausgeschlossen ist** (§ 3 GeschGehG) – deshalb sind Nutzungsbedingungen wichtig. ⚖ Anwalt. |
| **Name „Zählerklar“** | Marke (DPMA-Anmeldung), Klassen vermutlich 9, 42 (Software/SaaS), evtl. 41 (Schulung) | grob 290 € Anmeldegebühr bei bis zu drei Klassen, jede weitere Klasse ca. 100 € (Stand Gedächtnis, **auf dpma.de prüfen**); Schutz 10 Jahre; dazu Recherche (Ähnlichkeiten!) | Sinnvoll **erst nach** Namensprüfung (siehe [[ADR-0006 Produktname Zählerklar]]) und eher nach erstem Signal der Nachfrage. Ohne Marke entsteht Schutz höchstens durch Benutzung (Verkehrsgeltung) – bei einer neuen Marke unrealistisch. Beschreibende Namen können abgelehnt werden. ⚖ Anwalt, besonders bei Klassenwahl und Ähnlichkeitsrecherche. |
| **Domain** `zaehlerklar.de` | Registrierung bei DENIC/Registrar (kein Markenrecht) | wenige € / Jahr | schon als Aufgabe offen. Sichern vor Bekanntwerden des Namens. |
| **Patent** | Software „als solche“ nicht patentfähig (§ 1 Abs. 3 PatG); nur mit technischem Beitrag | mehrere Tausend € | **Nicht empfehlenswert.** Der Kern ist Regelauswertung + Bilderkennung, kein technischer Effekt im Patentsinn. ⚖ ggf. Erstberatung, wenn überhaupt. |
| **Gebrauchsmuster** | Computerprogramme sind ausgeschlossen | – | Nicht anwendbar. |
| **Design / Geschmacksmuster** | für die Oberfläche möglich | gering | Kaum Nutzen, Nachrang. |

**Ehrliche Einordnung:** Das, was Zählerklar wertvoll macht – die sorgfältig belegten 26 Regeln und deren Pflege pro Netzbetreiber –, ist zugleich der Teil, der rechtlich am schwersten zu schützen ist, weil die Quellen öffentlich sind. Der Burggraben ist **Aktualität, Genauigkeit, Vertrauen und echte Falldaten**, nicht das einzelne Regelblatt.

## 2. Technischer Befund: Regelwerk liegt im Browser
**Befund (aus dem Code, Stand 10.12.2026):**
- `web/src/regeln.json` (ca. 14 KB: Bedingung, Maßnahme, Stufe, Fundstelle, Geltung, Status je Regel) wird von `web/src/regelwerk.ts` importiert.
- `bewerte()` und `ausgeloesteRegeln()` laufen komplett im Browser (`main.ts`, `demo.ts`). Beim Bauen landet beides im JavaScript-Bundle.
- Die App wird laut Plan auf Netlify öffentlich gehostet ([[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]]). Der **Zugangscode** (`x-app-code`) schützt nur die API (Fotoanalyse, Fälle), **nicht** das ausgelieferte Bundle.
- Das Demo-Artifact (privat) und die Excel-Datei in den Anhängen enthalten das Regelwerk ebenfalls.

**Risiko-Bewertung:**
| Aspekt | Einschätzung |
|---|---|
| Wahrscheinlichkeit, dass jemand es liest | Technisch trivial (DevTools, „Quelltext“). Praktisch nur relevant, wenn jemand es gezielt sucht – im Validierungs-Stadium eher gering. |
| Schaden | Mittel: Ein Wettbewerber könnte Regeln + Fundstellen übernehmen und spart sich Recherche. Er bräuchte aber weiter Fotoerkennung, Hosting, Pflege, Vertrieb. |
| Rechtliche Folge | Schwächt den Geheimnisschutz (nicht „angemessen geheim gehalten“). Urheberrecht an Texten bleibt unberührt. |
| Gesamt | **Mittel, aber nicht dringend** – wird relevant, sobald die App öffentlich läuft und Reichweite entsteht. |

**Lösungsskizze „Regelauswertung serverseitig“:**
1. `regelwerk.ts` + `regeln.json` in die Edge Function verlegen (`supabase/functions/api/`; Deno kann TypeScript und JSON importieren, gemeinsame Typen ggf. kopieren/teilen).
2. Neue Route `POST /bewerte`: Eingaben (Schrank-Felder + Vorhaben) → Ergebnis (Ampel, Maßnahmen mit Fundstelle, „Vor Ort klären“, Hinweise, Messkonzept). Weiter mit `x-app-code`/Login geschützt.
3. App schickt nur Eingaben und zeigt nur das zurückgelieferte Ergebnis. **Es wird nie das gesamte Regelwerk ausgeliefert**, nur die Treffer des Einzelfalls.
4. Tests: bestehende `regelwerk.test.ts` (13 Tests) läuft weiter, ggf. gegen die serverseitige Funktion bzw. als gemeinsame Bibliothek.
5. **Nebenwirkungen beachten:**
   - **Offline/Funkloch:** Die App speichert Fälle bei Funkloch lokal und sendet nach (Review 29.09.). Mit serverseitiger Auswertung braucht das Ergebnis Verbindung. Für die Baustelle akzeptabel? Mit den Testern klären. Der geplante Offline-Modus („erst nach Go“) wird dadurch schwieriger.
   - **Demo-Build** (`build:demo`) braucht eine eigene, bewusst abgespeckte Auswertung mit Beispieldaten, sonst steckt das Regelwerk weiter in der Demo.
   - **Black-Box-Abfrage:** Wer sich einloggt, kann das Regelwerk durch viele Eingaben „abtasten“. Dagegen helfen Login pro Nutzer, Rate-Limit und AGB-Verbot (Abschnitt 3). Vollständig verhindern lässt es sich nicht.
   - **Kosten:** Edge-Function-Aufrufe sind klein; unkritisch im Free Tier.
6. Aufwand grob: **0,5–1 Tag** Entwicklung + Test, kein neuer Dienst nötig.

**Wichtig:** Der Umbau ist reine Infrastruktur/Absicherung. Nach den Regeln im [[Ideen-System]] („Erst verkaufen, dann bauen“) kommt er **nach** den Gesprächen und frühestens vor dem öffentlichen Livegang, siehe Priorisierung.

## 3. Verträge und Zugang
| Baustein | Zweck | Anmerkung |
|---|---|---|
| **Geheimhaltungsvereinbarung (NDA)** für Mittester | Tester sehen die App und evtl. Regeln; ohne Vereinbarung fehlt die „angemessene Geheimhaltung“ | Kurz halten (1 Seite): Gegenstand, Zweck, keine Weitergabe, kein Kopieren/Screenshots der Regeln, Laufzeit, Rückgabe/Löschung. ⚖ Anwalt für die Endfassung. |
| **Gespräche mit Kollegen** | Ideen erzählen, ohne Details | NDAs in Erstgesprächen sind unüblich und schrecken ab. Sinnvoll: Konzept erklären, **kein Regelwerk zeigen**. Die ersten Gespräche liefen ohne NDA (4 am 04.10.); das ist unkritisch, solange nur die Idee besprochen wurde. |
| **Nutzungsbedingungen (AGB)** | Verbot von Kopieren, Reverse Engineering, automatisiertem Abfragen, Weitergabe der Zugangsdaten; Haftungsrolle „Hilfsmittel, die Fachkraft entscheidet“ | Das Reverse-Engineering-Verbot ist wichtig, weil es sonst nach § 3 GeschGehG erlaubt sein kann. ⚖ Anwalt (AGB-Recht ist streng, besonders im B2B und bei Haftungsklauseln). Zusammen mit [[Rechtliches]] erledigen. |
| **Zugang nur mit Login** | Bundle und API nicht frei abrufbar; Missbrauch zuordenbar | Heute: ein gemeinsamer `APP_CODE`. Besser: Login pro Nutzer (steht unter „Irgendwann“: „Login statt Zugangscode“). Bei Weitergabe gilt: ein Code für alle = keine Zuordnung. Auch die App-Hülle (Bundle) hinter Login/Netlify-Passwortschutz legen, solange das Regelwerk noch clientseitig ist. |
| **Rate-Limit** auf Zugangscode/Analyse | verhindert Brute-Force und systematisches Abtasten | bisher bewusst offen (siehe [[App & Technik]]). |
| **Urheber- und Quellenvermerk** | Regelblatt zeigt Fundstellen, keine Normtexte | Beibehalten („Keine Normtexte übernehmen, nur Fundstellen“). Prüfen, ob Material der **Westnetz-Schulung** (09/2025) oder des BDEW weiterverwendet wird – eigene Formulierungen, keine Kopien. ⚖ Anwalt bei Zweifeln. |

## 4. Arbeitgeber-Frage (offen – Anwalt/Steuerberater)
Frage: **Wem gehört die Idee/App, wenn sie neben einer Anstellung im Elektrohandwerk entsteht?**

Punkte, die zu klären sind (alle ⚖ Anwalt, am besten Fachanwalt für Arbeitsrecht / IT-Recht):
1. **Arbeitsvertrag und Tarifvertrag lesen:** Nebentätigkeitsklausel (Anzeige-/Genehmigungspflicht?), Wettbewerbsverbot (während des Arbeitsverhältnisses gilt es auch ohne Klausel; Zählerklar richtet sich an Elektrobetriebe, also potenziell an Wettbewerber/Kunden des Arbeitgebers), Verschwiegenheit, Nutzung von Betriebsmitteln/Unterlagen.
2. **Software im Arbeitsverhältnis:** § 69b UrhG überträgt Rechte an Programmen, die der Arbeitnehmer **in Wahrnehmung seiner Aufgaben oder nach Anweisung** schafft. Bei einem Elektriker ist Softwareentwicklung normalerweise nicht Aufgabe – das spricht für „gehört mir“, wenn es in Freizeit und mit eigenen Mitteln entsteht. Fraglich bei Nutzung von Arbeitszeit, Firmenhandy/-laptop, Firmen-Fotos, Kundenschränken.
3. **Arbeitnehmererfindungsgesetz:** gilt nur für patent- oder gebrauchsmusterfähige Erfindungen; bei Software meist nicht einschlägig (siehe Patent oben), der Vollständigkeit halber nennen.
4. **Know-how und Fotos aus dem Job:** Das Fachwissen darf in aller Regel genutzt werden; **Betriebsgeheimnisse, Kundendaten und interne Unterlagen nicht**. Fotos echter Schränke: Kundenschränke gehören Dritten; Fotos nur mit Einwilligung des Kunden und ohne Adresse/Namen/Zählernummer; evtl. Zustimmung des Arbeitgebers, wenn bei einem Auftrag aufgenommen.
5. **Steuer/Anmeldung:** Nebengewerbe anmelden, Einkünfte erklären, ggf. Kleinunternehmerregel – ⚖ **Steuerberater** (siehe auch [[Geldmodelle für KI-Ideen]]).
6. **Praxis-Empfehlung:** Vor dem ersten Euro Umsatz und bevor Kunden/Kollegen im Umfeld des Arbeitgebers angesprochen werden: **Arbeitsvertrag prüfen, ggf. schriftliche Freigabe des Arbeitgebers** einholen. Das Risiko ist nicht der Schutz der Idee, sondern ein Streit, der das ganze Projekt stoppen kann.

## 5. Realistischer Schutz durch Tempo
Rechtlich bleibt vieles dünn. Tatsächlich schützt dich:
- **Vorsprung:** Regelwerk R01–R26 mit Fundstellen ist bereits erarbeitet; ein Nachbauer müsste Fachwissen und Recherche aufbringen (Wert: „Vorsprung 5“ im Score, siehe [[Zählerschrank-Check]]).
- **Netzwerk und Glaubwürdigkeit:** Kollege unter Kollegen, Innung, Großhandel, Handwerkskammer ([[Direktansprache]]). Das kopiert niemand per Download.
- **Daten aus echten Fällen:** Jeder Fall mit „tatsächlicher Entscheidung“ verbessert Trefferquote und Regeln. Diese Falldaten (nicht das Regelwerk) sind langfristig der Graben. Beim Sammeln auf Datenschutz achten ([[Rechtliches]]).
- **Pflege je Netzbetreiber:** Aktualität nach neuen TAB (z. B. [[Aufgaben]]: neue Westnetz-TAB beobachten) ist Dauerarbeit, die ein Einmal-Kopierer nicht leistet.
- **Marke + Domain** früh sichern, damit die Bekanntheit nicht jemand anderem nützt.
- **Nicht übertreiben:** Zu viel Geheimniskrämerei kostet Validierungs-Tempo. Wichtiger als jeder Schutz ist, **in den nächsten Wochen zu klären, ob jemand zahlt** ([[Validierung & Go-No-Go]]).

## 6. Priorisierte Maßnahmenliste
| # | Maßnahme | Kosten | Aufwand | Wann | Wer |
|---|---|---|---|---|---|
| 1 | Arbeitsvertrag lesen, Nebentätigkeit/Wettbewerb klären, ggf. Freigabe einholen | 0 € (lesen) / Erstberatung ca. 100–300 € ⚖ | 1–2 h | **vor Umsatz und vor öffentlichem Livegang** | du + Anwalt |
| 2 | Git-Historie sichern (Commits, Remote bei GitHub), Entwürfe datieren | 0 € | gering | laufend | du |
| 3 | Domain `zaehlerklar.de` sichern, Namens-/Markenrecherche (DPMA-Register) | wenige € | 1 h | vor Druck/Livegang (steht schon unter „Jetzt“) | du |
| 4 | Fotos echter Schränke nur mit Einwilligung, ohne Adresse/Namen | 0 € | – | laufend | du |
| 5 | Mittester: kurze NDA + Nutzungsregeln (Entwurf Claude, Endfassung Anwalt) | Entwurf 0 € / Prüfung ⚖ | 2–3 h | vor dem Mittesten durch Dritte | Claude + Anwalt |
| 6 | Nutzungsbedingungen mit Verbot von Kopieren/Reverse Engineering/automatisierten Abfragen, Haftungsrolle | Prüfung ⚖ ca. 200–600 € (Schätzung) | 3–4 h | vor öffentlichem Livegang, mit [[Rechtliches]] | Claude + Anwalt |
| 7 | **Code: Regelwerk serverseitig** (Abschnitt 2) | 0 € | 0,5–1 Tag | **vor öffentlichem Livegang**, nicht vor den Gesprächen | Nachtschicht |
| 8 | Login pro Nutzer statt gemeinsamem Code, Rate-Limit | 0 € | 1 Tag | vor öffentlichem Livegang | Nachtschicht |
| 9 | Marke beim DPMA anmelden | grob 290 € + Recherche ⚖ | 2–3 h | nach erstem Zahlungssignal | du + Anwalt |
| 10 | Patent / Gebrauchsmuster | – | – | **nicht empfohlen** | – |

**Offene Fragen für den Anwalt** (Sammelliste):
1. Nebentätigkeit/Wettbewerb im Elektrohandwerk: Genehmigung nötig? Wem gehört Code und Regelwerk? (§ 69b UrhG)
2. Genügt die Kombination aus Login + AGB-Verbot + NDA für „angemessene Geheimhaltungsmaßnahmen“, wenn das Regelwerk serverseitig liegt?
3. Ist das Regelwerk als Datenbank/Sammlung eigenständig schützbar?
4. Dürfen Inhalte aus Westnetz-Schulung und BDEW-Muster-TAB in eigener Formulierung weiterverwendet werden (nur Fundstellen)?
5. Markenanmeldung „Zählerklar“: Klassen, Ähnlichkeitsrisiko, Unterscheidungskraft.
6. Haftung/Disclaimer für das Hilfsmittel („Fachkraft entscheidet“), Datenschutz bei Fotos mit Kundenbezug.
