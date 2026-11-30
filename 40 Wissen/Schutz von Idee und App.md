---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
thema: schutz
erstellt: 2026-11-30
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App („Zählerklar“)

> **Wichtig:** Das ist eine Analyse zur Orientierung, **keine Rechtsberatung**. Alles, was unten mit ⚖️ markiert ist, bitte vom Anwalt (Erstberatung, ggf. Fachanwalt für IT-/Urheberrecht) oder von der Handwerkskammer/IHK prüfen lassen. Stand der Rechtslage: aus dem Gedächtnis, nicht tagesaktuell geprüft.

**Kurzfazit:** Die *Idee* ist nicht schützbar. Geschützt werden können Code, Name und – mit Aufwand – das Regelwerk als Geschäftsgeheimnis. Das größte echte Loch ist technisch: Das komplette Regelwerk liegt bei jedem Nutzer im Browser. Der beste Schutz ist ohnehin Tempo, Netzwerk und Daten (→ Abschnitt 5). Gleichzeitig gilt: Vor den Gesprächen nicht übertreiben – Schutzaufwand ist **keine** Validierung ([[Ideen-System]], Regel 1).

## 1. Was ist in Deutschland überhaupt schützbar?
| Gegenstand | Schutz | Kosten / Aufwand | Einschätzung |
|---|---|---|---|
| **Die Idee** („Foto → Einordnung Zählerschrank“) | **Keiner.** Ideen sind frei. | – | Wer die Idee hört, darf sie nachbauen. Deshalb Vorsprung durch Umsetzung. |
| **Quellcode / App** | **Urheberrecht** (§§ 69a ff. UrhG), entsteht automatisch, keine Anmeldung. Schützt vor Kopieren des Codes, **nicht** vor einer eigenen Neuprogrammierung derselben Funktion. | 0 € | Hilfreich gegen 1:1-Kopie. Beweis sichern: Git-Verlauf mit Zeitstempeln (GitHub-Repo) ist ein brauchbares Indiz. |
| **Name „Zählerklar“** | **Marke** (DPMA) oder Schutz als geschäftliche Bezeichnung durch Benutzung. Marke gibt Unterlassungsansprüche gegen Verwechslungsgefahr. | DPMA-Anmeldegebühr online grob **~290 € für bis zu 3 Klassen** (⚖️ aktuelle Gebühr prüfen), + ggf. Anwalt. Dauer einige Monate; Widerspruchsfrist Dritter. | Erst **Recherche** (DPMA-Register, DENIC, Google), dann Anmeldung. Beschreibende Namen („Zähler…klar“) können als schwach/freihaltebedürftig gelten ⚖️. Deckt sich mit der offenen Aufgabe „DPMA-Markenrecherche“ → [[ADR-0006 Produktname Zählerklar]]. |
| **Regelwerk R01–R26** (Entscheidungslogik, Fundstellen, Formulierungen) | **Geschäftsgeheimnis** nach **GeschGehG** – aber nur, wenn es **geheim ist, wirtschaftlichen Wert hat und „angemessene Geheimhaltungsmaßnahmen“** bestehen (§ 2 Nr. 1 GeschGehG). Texte/Datenbank zusätzlich teils urheberrechtlich/Datenbankschutz ⚖️. | Aufwand für Maßnahmen (Abschnitt 2–3) | **Das ist der Kern des Vorsprungs**, wird aber nach heutigem Stand **nicht geschützt**, weil es ungeschützt im Browser liegt (Abschnitt 2). Nachweis der „angemessenen Maßnahmen“ trägt der Inhaber. |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist **nicht patentierbar** (§ 1 Abs. 3 PatG; Gebrauchsmuster schließt Programme ebenfalls aus). Nur technische Neuerungen mit technischem Effekt, hohe Hürde. | Patent: mehrere tausend € + Anwalt, Jahre | **Nicht empfehlenswert.** Einmal veröffentlicht, ist ein Patent-Zug abgefahren; Kosten stehen in keinem Verhältnis zum Stand der Validierung. |
| **Fremde Inhalte** (TAB-Normtexte, Westnetz-Schulung) | Gehören nicht mir. Nur **Fundstellen** nennen, keine Texte kopieren (steht schon in [[Rechtliches]]). | – | Gilt auch umgekehrt: Das Regelwerk ist zum Teil *Auslegung öffentlicher Regeln*. Der geschützte Teil ist die **Auswahl, Verknüpfung und Aufbereitung**, nicht die Norm selbst ⚖️. |

**Wichtig zu GeschGehG:** Reverse Engineering eines **öffentlich verfügbaren** Produkts ist grundsätzlich **erlaubt** (§ 3 Abs. 1 Nr. 2 GeschGehG), außer vertraglich ausgeschlossen. Was jeder Nutzer ungehindert aus dem Browser ziehen kann, gilt eher als offenkundig als geheim ⚖️.

## 2. Technischer Befund: Das Regelwerk liegt im Browser
**Befund (am Code geprüft, 30.11.2026):**
- `web/src/regeln.json` (Texte, Bedingungen, Maßnahmen, **Fundstellen**, Geltung, Status aller 26 Regeln) wird von `web/src/regelwerk.ts` importiert und beim Build ins Bundle der App eingebettet.
- Die **Auswertung** (`ausgeloesteRegeln`, `bewerte`, `messkonzept`, Worst-Case-Logik) läuft komplett clientseitig; `web/src/main.ts` und `web/src/demo.ts` rufen `bewerte()` direkt auf.
- Die Edge Function `supabase/functions/api/index.ts` macht nur Foto-Analyse (KI-Vorschlag), Fälle und Warteliste – **sie kennt das Regelwerk nicht.**
- Folge: Wer die App-Seite öffnet, hat das **gesamte Regelwerk** (JSON + Logik) in den Browser-Entwicklertools – ohne Login. Der Zugangscode schützt nur die API (`x-app-code`), nicht das ausgelieferte JavaScript. Das **Demo-Artifact** enthält es ebenfalls (privat, aber: wer den Link bekommt, bekommt alles).
- Zusätzlich: Wer die App öffentlich auf Netlify stellt, ist das Regelwerk **für jeden Besucher** lesbar, nicht nur für Kunden.

**Risiko-Bewertung:**
| Aspekt | Einschätzung |
|---|---|
| Wahrscheinlichkeit | Heute **gering**: kein öffentlicher Link, Testgruppe klein. Steigt mit öffentlichem Hosting + Instagram. |
| Schaden | **Mittel bis hoch**: das Regelwerk *ist* der Vorsprung (Score „Vorsprung = 5“ in [[Zählerschrank-Check]]). Ein Konkurrent könnte es 1:1 übernehmen und nur die Foto-KI davor setzen. |
| Rechtsfolge | Ohne Geheimhaltungsmaßnahmen kaum Geschäftsgeheimnisschutz ⚖️; Urheberrecht hilft nur gegen Abschreiben, nicht gegen Neuformulieren. |
| Ehrlich dazu | Auch serverseitig wird ein hartnäckiger Konkurrent das Regelwerk per **Testfälle** („Black-Box“) nachbauen können: Die Ausgabe (Maßnahme + Fundstelle) verrät die Logik Stück für Stück. Serverseitig macht das **teuer und zäh**, nicht unmöglich. |

**Lösungsskizze „Regelwerk serverseitig“:**
1. `regeln.json` und die Regelauswertung (`regelwerk.ts`) aus dem Web-Bundle entfernen und in die Edge Function (oder eine zweite, geschützte Funktion) verlagern; Daten **nicht** im öffentlichen Repo-Bundle ausliefern.
2. Neue Route `POST /bewertung`: App sendet nur die **Eingaben** (Schrank-Felder + Vorhaben), bekommt **nur das Ergebnis** zurück (Ampel, ausgelöste Maßnahmen mit Fundstelle, offene Punkte, Messkonzept) – keine Bedingungen, keine Regeln, die nicht ausgelöst wurden.
3. Zugriff nur mit Login/Zugangscode (heute `x-app-code`; später echtes Login, siehe „Irgendwann“ in [[Aufgaben]]); Rate-Limit je Konto, Protokoll auffälliger Massenabfragen (gegen Black-Box-Abgriff).
4. Tests: `regelwerk.test.ts` läuft weiter gegen das Modul (Logik als reines TypeScript, in `supabase/functions/_shared/` oder per Build ins Funktionspaket); Test, dass das Web-Bundle **keine** Regeltexte enthält (z. B. nach dem Build nach „R01“/Fundstellen suchen).
5. **Kosten/Nachteile ehrlich:** (a) Ergebnis braucht Netz → bei Funkloch entfällt die Sofort-Auswertung (heute funktioniert sie offline; Fälle werden lokal gespeichert und nachgesendet – Auswertung dann nachziehen). (b) Demo-Build (`build:demo`) braucht eine **abgespeckte** Fassung mit Beispielergebnissen statt echtem Regelwerk. (c) Etwas mehr Latenz, Edge-Function-Aufrufe im Free Tier zählen.
6. Dazu gehört: **Git-Repo prüfen.** `zaehlerschrank-check` liegt bei GitHub; ist es **privat**? Wenn öffentlich, liegt das Regelwerk dort ohnehin offen (⚠️ vom Nutzer zu prüfen, nicht von mir feststellbar). Regelwerk-Daten ggf. in privates Repo/Secret-Speicher auslagern.

**Reihenfolge:** Das ist **Infrastruktur**. Nach der Regel „erst verkaufen, dann bauen“ gilt: **vor** dem *öffentlichen* Hosting (Netlify/Instagram) erledigen, **nicht** vor den Gesprächen. Solange nur Kollegen mit Zugangscode testen und das Regelwerk nicht öffentlich liegt, ist das Risiko vertretbar.

## 3. Verträge
| Maßnahme | Zweck | Hinweis |
|---|---|---|
| **NDA / Geheimhaltungsvereinbarung** für Tester und Kollegen | Zeigt „angemessene Geheimhaltungsmaßnahmen“ (GeschGehG), verpflichtet zur Vertraulichkeit | Einfaches 1-Seiten-Muster; ⚖️ **vom Anwalt prüfen**. Realistisch: Kollegen im Handwerk werden ungern unterschreiben – dann nur Tester mit Zugang unterschreiben lassen, Gespräche ohne Regelwerk-Details führen. |
| **Nutzungsbedingungen / AGB** | Kein Kopieren, kein Reverse Engineering, keine Weitergabe des Zugangs, keine automatisierte Massenabfrage; Haftungsausschluss (App ersetzt keine Prüfung vor Ort) | Vertraglichen Ausschluss von Reverse Engineering erlaubt § 3 GeschGehG ausdrücklich („soweit nicht vertraglich beschränkt“). AGB-Recht (Verbraucher/Unternehmer) ⚖️ prüfen lassen. |
| **Zugang nur mit Login** | Ohne Konto keine Auswertung, Konten sind zuordenbar | Heute nur gemeinsamer `APP_CODE` → Login ist die nötige Voraussetzung, bevor Kollegen testen („Irgendwann“-Aufgabe in [[Aufgaben]]). |
| **Impressum/Datenschutz** | Ohnehin nötig → [[Rechtliches]] | Hier nicht neu aufrollen. |

## 4. Arbeitgeber-Frage – offene Frage für Anwalt/Steuerberater ⚖️
**Frage:** Wem gehören Idee, Regelwerk und App, wenn sie im Zusammenhang mit einer Anstellung im Elektrohandwerk entstanden sind? (Quelle der Fachkenntnis, evtl. Schulungsunterlagen, Arbeitszeit, Arbeitsmittel.)

Punkte, die ein Anwalt klären sollte – **keine Antworten von mir**, nur die Fragen:
- **Arbeitsvertrag lesen:** Nebentätigkeitsklausel (Anzeige-/Genehmigungspflicht), Wettbewerbsverbot (Zählerschrank-Einordnung für Elektriker kann im Wettbewerbsbereich des Arbeitgebers liegen), Verschwiegenheit über Betriebsinterna, Rechteübertragung.
- **Software:** § 69b UrhG – Programme, die ein Arbeitnehmer **in Wahrnehmung seiner Aufgaben oder nach Anweisung** schafft, nutzt der Arbeitgeber; wer privat in der Freizeit entwickelt, ist grundsätzlich selbst Rechteinhaber, aber der **Bezug zur Arbeit** (Wissen, Zeit, Geräte, Kundenfälle) ist die heikle Stelle.
- **Arbeitnehmererfindung (ArbnErfG):** gilt für patent-/gebrauchsmusterfähige Erfindungen; bei reiner Software meist wenig relevant, aber Meldepflicht/Inanspruchnahme prüfen, falls etwas Technisches entsteht.
- **Betriebsgeheimnisse im Regelwerk:** Stammt Wissen aus **internen** Unterlagen des Arbeitgebers, aus der **Westnetz-Schulung** (09/2025) oder aus Kundenfällen des Betriebs? Öffentliche TAB/BDEW sind unkritisch, interne Preislisten, Fotos von Kundenanlagen, interne Checklisten **nicht**. → Fotos von Kundenschränken nur ohne Adresse/Namen/Zählernummer (steht schon in [[Aufgaben]]) und nur mit Erlaubnis des Betriebs/Kunden.
- **Selbstständigkeit:** Nebengewerbe anmelden, Steuer (Gewerbe/Umsatzsteuer, Kleinunternehmer) → **Steuerberater**, mit dem ersten Euro ohnehin nötig.
- **Praxis-Tipp (kein Rechtsrat):** Wenn der Arbeitgeber Kunde/Partner werden könnte, ist ein **offenes Gespräch + schriftliche Freigabe** oft billiger als ein späterer Streit. Das ist eine Entscheidung des Nutzers, nicht von mir.

## 5. Realistischer Schutz: Tempo, Netzwerk, Daten
Rechtlicher Schutz ist bei Software-Ideen schwach. Wirksamer ist, was nicht kopierbar ist ([[Mein Vorteil]]):
- **Vorsprung:** 26 Regeln, belegt mit Fundstellen, gepflegt für Westnetz. Jede Änderung der TAB (z. B. neue Westnetz-TAB nach BDEW-Musterwortlaut 2026) schnell einarbeiten. Ein Kopierer hinkt hinterher.
- **Netzwerk:** Kollegen, Innung, Handwerkskammer, Großhändler → Vertrauen und Empfehlung lassen sich nicht kopieren ([[Direktansprache]]).
- **Daten aus echten Fällen:** Je mehr echte Schränke (Fotos + Entscheidung des Elektrikers) gesammelt sind, desto besser Trefferquote und Fotoerkennung. Das ist der eigentliche Burggraben. Datenschutz beachten (Fotos nur ohne Personenbezug, Einwilligung) → [[Rechtliches]].
- **Marke/Name früh sichern**, sobald Recherche sauber ist (günstig, wirksam gegen Trittbrettfahrer).
- **Nicht zu früh alles offenlegen:** Kein öffentliches Repo, keine Regelwerk-Details in Instagram-Posts (Posts erklären *Fälle*, nicht das ganze Regelwerk) → [[Instagram-Posts 1–10]].

## 6. Priorisierte Maßnahmenliste
Kosten grob, ohne Gewähr; Aufwand für den Nutzer (N) bzw. die Nachtschicht (NS).

| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | **Prüfen, ob GitHub-Repo `zaehlerschrank-check` privat ist** (und bleibt); Regelwerk nicht in öffentliche Quellen | 0 € | 5 Min. (N) | **sofort** |
| 2 | **Keine Regelwerk-Details** in Gesprächen/Posts/Demo weitergeben, Demo-Link nicht streuen | 0 € | Disziplin | laufend |
| 3 | **Arbeitsvertrag lesen**, Nebentätigkeit/Wettbewerb klären; Fragen aus Abschnitt 4 an Anwalt | Erstberatung ~ 0–250 € ⚖️ (grobe Spanne) | 1–2 Std. (N) | **vor dem öffentlichen Start** |
| 4 | **Marken-Recherche** DPMA + DENIC + Handle → danach Anmeldung | Recherche 0 €; Anmeldung ~ 290 € ⚖️ | 1 Std. (N) | vor Instagram |
| 5 | **Regelwerk serverseitig** (Abschnitt 2) | 0 € (Free Tier) | mittel (NS, mehrere Stunden) | **vor öffentlichem Hosting** |
| 6 | **Login statt Zugangscode** | 0 € | mittel (NS) | vor Kollegen-Test über den kleinen Kreis hinaus |
| 7 | **NDA-Muster + Nutzungsbedingungen** erstellen, anwaltlich prüfen lassen | NDA/AGB-Prüfung ~ 100–500 € ⚖️ | 2 Std. + Anwalt | vor breiterem Test |
| 8 | **Rate-Limit + Auffälligkeits-Log** für Bewertungs-Route | 0 € | gering (NS) | mit Punkt 5 |
| 9 | **Eigene Datensammlung** aufbauen (echte Schränke mit Einwilligung) | Zeit | laufend | ab Go |
| 10 | **Patent/Gebrauchsmuster** | mehrere tausend € | hoch | **nicht** verfolgen |

## Offene Punkte
- ⚖️ Aktuelle DPMA-Gebühr und Schutzfähigkeit des Namens „Zählerklar“ prüfen lassen.
- ⚖️ Reicht NDA + Nutzungsbedingungen aus, um „angemessene Geheimhaltungsmaßnahmen“ zu belegen? Anwalt fragen.
- ⚖️ Arbeitgeber-Frage (Abschnitt 4).
- Ist das Repo privat? (Nutzer, nicht von der Nachtschicht prüfbar.)
- Zusammenhang: [[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]] (Zugangscode nur einfacher Schutz), [[App & Technik]], [[Regelwerk R01–R26]].
