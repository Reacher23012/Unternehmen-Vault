---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-06
status: Analyse, keine Rechtsberatung – Punkte mit ⚖️ vom Anwalt prüfen lassen
---
# Schutz von Idee und App („Zählerklar“)

Erstellt von der Nachtschicht am 06.12.2026, nur Vault, kein Code geändert. Es ist eine Analyse nach meinem Kenntnisstand, **keine Rechtsberatung**. Alles mit ⚖️ ist unsicher oder hängt vom Einzelfall ab. Kosten sind Größenordnungen, bitte vor Entscheidung aktuell prüfen.

**Kurzfassung:** Die *Idee* ist nicht schützbar. Schützbar sind Code, Name und mit Einschränkung das Regelwerk als Geschäftsgeheimnis. Das Regelwerk ist der Kern des Vorsprungs ([[Mein Vorteil]], [[Regelwerk R01–R26]]) und liegt heute **komplett lesbar im Browser des Nutzers**. Das ist der wichtigste Befund. Gleichzeitig zeigt der Stand ([[Validierung & Go-No-Go]]): 0 Gespräche, 0 Fälle. Der größte Verlust droht nicht durch Diebstahl, sondern dadurch, dass nie jemand zahlt. Deshalb nur die billigen Maßnahmen jetzt, der Rest nach dem Go.

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Was es bringt | Kosten / Aufwand |
|---|---|---|---|
| **Die Idee** („Foto rein, Einordnung raus“) | keiner | Ideen sind frei. Jeder darf dasselbe bauen. | – |
| **Quellcode, Oberfläche, Texte, Bilder** | Urheberrecht, entsteht automatisch (§ 69a UrhG für Programme) | Wörtliches Kopieren ist verboten. Eine *eigene Neuprogrammierung* derselben Funktion ist erlaubt. | 0 €. Als Nachweis helfen Git-Historie, Datum der Commits. |
| **Name „Zählerklar“** | Marke beim DPMA, sonst nur schwacher Schutz durch Benutzung | Verhindert, dass andere ähnliche Namen nutzen. Wichtig, bevor Flyer gedruckt werden. | Anmeldung online grob 290 € (bis 3 Klassen, Klassen 9 + 42 → [[ADR-0006 Produktname Zählerklar]]), Schutz 10 Jahre, Verlängerung teurer. Vorher Recherche im DPMAregister. Risiko: beschreibende Namen können abgelehnt werden. ⚖️ |
| **Regelwerk R01–R26 als Wissen** | nur als **Geschäftsgeheimnis** (GeschGehG) | Schutz nur, solange es **geheim** ist, einen wirtschaftlichen Wert hat und „angemessene Geheimhaltungsmaßnahmen“ bestehen. Ist es frei im Browser lesbar, ist das schwer zu behaupten. ⚖️ | siehe Punkt 2 und 3 |
| **Regelwerk als Text/Tabelle** (Excel) | Urheberrecht eher schwach: Fakten und Normverweise sind frei, nur die eigene Darstellung ist geschützt | gering | – |
| **Fremde Quellen im Regelwerk** (BDEW-Musterwortlaut, Westnetz-Schulung) | gehören Dritten | Kein Schutz für mich, sondern eine Pflicht: nur Fundstellen, keine Normtexte übernehmen (steht schon in [[ADR-0001 Zählerschrank-App als Validierungswerkzeug]]). Ob die Schulungsunterlage frei weitergegeben werden durfte, ist offen. ⚖️ | – |
| **Patent / Gebrauchsmuster** | Software „als solche“ und reine Geschäfts-/Regelmethoden sind nicht patentierbar; Gebrauchsmuster schließt Verfahren aus | Für diese App praktisch nicht erreichbar. | Patent mehrere tausend Euro mit Anwalt. **Nicht empfohlen.** ⚖️ |
| **Datenbank (Fälle, Trefferquote)** | Datenbankschutz (§§ 87a ff. UrhG) nur bei wesentlicher Investition; schwer nachzuweisen | später relevant | – |

## 2. Technischer Befund: Das Regelwerk liegt beim Nutzer
Geprüft im Code-Repo `zaehlerschrank-check` (Stand `master`, Commit 34e3b80):

- `web/src/regeln.json` (ca. 14 KB) enthält pro Regel Name, **Bedingung**, **Maßnahme**, Stufe, **Fundstelle**, Geltung, Status.
- `web/src/regelwerk.ts` (ca. 5 KB) enthält die Auswertung (`ausgeloesteRegeln`, `bewerte`, `schlimmsterFall`).
- `web/src/main.ts` und `web/src/demo.ts` importieren `bewerte` direkt. Beides wird vom Build in das Browser-Bundle gepackt. Die Auswertung läuft **im Browser**. Die Edge Function (`supabase/functions/api/index.ts`) kennt nur `/analyse`, `/faelle`, `/warteliste`, aber keine Regelauswertung.
- Die App läuft laut README auch **ohne Backend lokal**. Sobald sie auf Netlify liegt, kann jeder, der die Adresse kennt, das Bundle öffnen (DevTools genügt) und das **gesamte Regelwerk samt Fundstellen** kopieren. Ein Zugangscode schützt das nicht, denn der Code steckt im ausgelieferten Bundle. Auch die geplante Netlify-Veröffentlichung von Landingpage + App zusammen macht es leicht auffindbar.
- Dasselbe gilt für das Demo-Artifact (`build:demo`), solange es privat bleibt, ist das unkritisch.

**Bewertung des Risikos**
- *Wahrscheinlichkeit, dass jemand abschreibt:* heute niedrig (App nicht öffentlich, Nische klein). Mit Marketing und Wartelisten-Reichweite steigt sie.
- *Schaden:* mittel. Das Regelwerk hat Wert, ist aber großteils aus öffentlichen Quellen (TAB, Schulung) ableitbar. Der Aufwand, es selbst zu bauen, ist für einen Elektriker mit KI überschaubar. Der Kopierer hätte aber **nicht** die Datenbasis, das Netzwerk und die Trefferquote.
- *Rechtlich:* Wer das Regelwerk ungeschützt ausliefert, schwächt seine Position nach GeschGehG. Reverse Engineering eines öffentlich bereitgestellten Produkts ist nach § 3 GeschGehG grundsätzlich erlaubt, **wenn es vertraglich nicht ausgeschlossen ist**. Darum zählen Nutzungsbedingungen (Punkt 3). ⚖️

**Lösungsskizze: Regelauswertung in die Edge Function**
1. Neue Route `POST /bewerte` in `supabase/functions/api/`: Eingaben rein (Typ `Eingaben`), Ergebnis raus.
2. `regelwerk.ts` und `regeln.json` ziehen in die Edge Function um (gemeinsames Modul, Tests laufen weiter mit `vitest`).
3. Antwort enthält nur, was die Oberfläche braucht: Ampel, `Ergebnis`, je ausgelöster Regel **ID, Name, Maßnahme, Fundstelle, Stufe** und die „Vor Ort klären“-Liste. **Nicht** die `bedingung` und nicht die nicht ausgelösten Regeln.
4. Die App ruft `/bewerte` statt `bewerte()`. Route nur mit `x-app-code` (später Login).
5. Rate-Limit je Code/IP, damit sich das Regelwerk nicht durch tausende Probeabfragen „abtasten“ lässt.
6. Demo-Build bekommt feste Beispielergebnisse statt der echten Regeln.

**Was das nicht löst / Nachteile**
- Wer viele Eingaben durchprobiert, kann das Regelwerk trotzdem **nachbauen** (Abtasten). Die Hürde steigt, absolut sicher wird es nicht. Rate-Limit und Login bremsen das.
- **Offline-Modus** (steht unter „Offen“ in [[App & Technik]]) und das Nachsenden bei Funkloch brauchen dann Netz für die Auswertung. Auf Baustellen im Keller ist das ein echter Nachteil und muss gegen den Schutz abgewogen werden.
- Mehr Last und ein zusätzlicher Ausfallpunkt im Free-Tier von Supabase (Pausierung bei Inaktivität, Zeitlimit).
- Umbau-Aufwand grob 0,5–1 Tag mit Tests, keine neue Abhängigkeit nötig.
- Das Marketing zeigt bewusst einzelne Regeln als Rätsel ([[Instagram-Posts 1–10]]). Das ist gewollter Teil-Einblick, aber auch Teil der Preisgabe. Vollständige Regeln nie veröffentlichen.

**Empfehlung:** Vor dem öffentlichen Livegang der App umsetzen (nicht vor den Gesprächen). Bis dahin die App nur mit Zugangscode an die vier Tester geben und **nicht** öffentlich hosten.

## 3. Verträge und Zugang
- **Geheimhaltung (NDA) für Tester und Kollegen:** kurze Vereinbarung (1 Seite), bevor sie die App sehen. Inhalt: Zugang nur für den Test, keine Weitergabe von Code, Regeln, Screenshots der Regelwerks-Details, Rückgabe/Löschung nach dem Test. Ohne NDA ist „angemessene Geheimhaltungsmaßnahme“ schwer zu belegen. Vorlage vom Anwalt oder Handwerkskammer-Rechtsberatung. ⚖️ (Ob Kollegen, die selbst Elektriker sind, das als Misstrauen sehen: kurz erklären, Rolle „Mittester“.)
- **Nutzungsbedingungen / AGB:** kein Kopieren, kein Auslesen, kein Reverse Engineering, kein Weiterverkauf, Haftungs- und Nutzungsgrenzen („ersetzt keine Prüfung vor Ort“, siehe [[Rechtliches]]). ⚖️ AGB gegenüber Betrieben (B2B) sind freier gestaltbar als gegenüber Verbrauchern, trotzdem prüfen lassen.
- **Zugang nur mit Login:** der Zugangscode ist ein Notbehelf ([[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]], Aufgabe „Login statt Zugangscode“ steht unter Irgendwann). Mit Einzelkonten sind Weitergabe und Abtasten erkennbar und sperrbar. Vor einem breiteren Test hochziehen.
- **Keine Regeln auf der Landingpage** und nicht im Quelltext öffentlicher Seiten.

## 4. Arbeitgeber-Frage (offene Frage für Anwalt / Steuerberater) ⚖️
Das Regelwerk entstand aus Wissen im Elektrohandwerk. Wem gehört die Idee, wenn sie im Rahmen einer Anstellung entstanden ist?
- **Nicht geklärt, nicht von mir zu beurteilen.** Es hängt von Arbeitsvertrag und Umständen ab. Ich weiß nicht, ob der Nutzer angestellt ist, in welchem Betrieb und was im Vertrag steht.
- Zu klärende Punkte:
  1. **Nebentätigkeit:** Gibt es eine Anzeige- oder Genehmigungspflicht im Arbeitsvertrag? Eine App mit Geldabsicht ist meist eine genehmigungspflichtige Nebentätigkeit.
  2. **Wettbewerb:** Die Zielgruppe sind Elektrobetriebe, also Branche des Arbeitgebers. Ein Wettbewerbsverbot während des Arbeitsverhältnisses ist sehr wahrscheinlich. Die App ist kein klassischer Wettbewerb, aber Kunden/Kollegen des Arbeitgebers als Zielgruppe kann Ärger geben.
  3. **Rechte an der Entwicklung:** Für Programme, die ein Arbeitnehmer in Erfüllung seiner Aufgaben oder nach Weisung schafft, stehen die Nutzungsrechte dem Arbeitgeber zu (§ 69b UrhG). Ausgerechnet der Code wäre hier eher privat (in Freizeit, mit eigenen Mitteln), das **Fachwissen/Regelwerk** kann dagegen aus dienstlichen Quellen stammen.
  4. **Dienstliche Quellen:** Die Westnetz-Schulung „Bewertung von Zählerplätzen in Bestandsanlagen“ (09/2025) und Betriebsunterlagen: Wurden sie dienstlich erhalten? Dann können Vertraulichkeitspflichten bestehen. Fotos aus Kundenobjekten des Arbeitgebers (Kundendaten, Hausrecht, Datenschutz) nicht ohne Erlaubnis verwenden.
  5. **Arbeitnehmererfindungsgesetz:** gilt für patent-/gebrauchsmusterfähige Erfindungen, für Software kaum relevant, aber der Anwalt soll es abhaken.
- **Konkrete Frage an den Anwalt (Erstberatung):** „Ich arbeite angestellt im Elektrohandwerk und entwickle nebenbei eine App für Zählerschrank-Einordnung für Elektrobetriebe. Brauche ich eine Genehmigung? Gehören dem Arbeitgeber Rechte? Wie sichere ich mich ab (Freigabe schriftlich)?“ Eine **schriftliche Freigabe des Arbeitgebers** klärt vieles billig, kann aber Fragen auslösen. Reihenfolge mit dem Anwalt abstimmen.
- Steuerlich/Gewerbe (Gewerbeanmeldung, Kleinunternehmer) gehört zu Steuerberater, nicht hierher.

## 5. Realistischer Schutz: Tempo und Vorsprung
Bei Software mit freier Idee gilt: **Kopieren lässt sich nicht verhindern, nur verlangsamen und weniger wertvoll machen.** Der echte Schutz:
- **Daten aus echten Fällen:** jede erfasste Entscheidung („Deine tatsächliche Entscheidung“) und die Trefferquote sind etwas, das ein Kopierer nicht hat. Das erste Ziel, 20 reale Schränke, ist deshalb auch Schutzmaßnahme.
- **Netzwerk und Vertrauen:** Gespräche, Innung, Handwerkskammer ([[Direktansprache]], [[Anschreiben Handwerkskammern]]). Das ist der Vorteil aus [[Mein Vorteil]].
- **Aktualität:** wer das Regelwerk laufend mit neuen TAB-Ständen pflegt (R07, R09, R11, R19 belegen, Westnetz-TAB 2026), ist besser als jede Kopie von gestern.
- **Netzbetreiber-Spezifik und Haftungsrahmen:** Je mehr Netzbetreiber und Praxiswissen, desto aufwendiger der Nachbau.
- **Marke und Domain** schützen den Auftritt, nicht die Funktion.
- Ehrlich: Ein großer Anbieter (Hersteller, Softwarehaus der Branche) könnte das mit KI schnell nachbauen. Verteidigung ist Nähe zur Zielgruppe, nicht Recht.

## 6. Maßnahmenliste (priorisiert)
| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | App **nicht öffentlich hosten**, nur Zugangscode an Tester; Regeln nicht auf Landingpage/Instagram vollständig zeigen | 0 € | 0 | sofort |
| 2 | **Arbeitgeber-Frage** klären (Vertrag lesen, Erstberatung Anwalt) | Erstberatung grob 100–250 € ⚖️ | 1–2 h + Termin | vor dem Livegang/vor bezahlten Kunden, am besten vor dem Mittesten durch Fremde |
| 3 | **NDA für Mittester** (1 Seite) | 0–200 € je nach Anwalt | 1 h | vor dem Mittesten durch die 4 Tester |
| 4 | **Marke recherchieren** (DPMAregister, DENIC) – steht schon in [[Aufgaben]] | 0 € | 1 h | vor Druck der Flyer |
| 5 | **Regelwerk serverseitig** (Edge Function, siehe Punkt 2) | 0 € | 0,5–1 Tag Code | vor öffentlichem Livegang |
| 6 | **Nutzungsbedingungen** (AGB) mit Rechtstexten prüfen lassen, gemeinsam mit [[Rechtliches]] | Prüfung 0–300 € ⚖️ | 2 h | vor Livegang |
| 7 | **Login statt Zugangscode**, Rate-Limit | 0 € | 1–2 Tage | vor Livegang / bei mehr als 4 Testern |
| 8 | **Marke anmelden** (DPMA) | ca. 290 € | 1 h | erst nach Go und freier Recherche |
| 9 | Patent/Gebrauchsmuster | – | – | nicht empfohlen |

**Reihenfolge laut [[Ideen-System]]:** Erst verkaufen, dann bauen. Maßnahmen 1, 2 und 4 kosten fast nichts und blockieren keine Gespräche. Maßnahmen 5 bis 8 erst vor dem Livegang bzw. nach Go. Der Umbau „Regelwerk serverseitig“ darf die [[Validierung & Go-No-Go|Gespräche]] nicht verdrängen.

## Offene Fragen
- Ist der Nutzer angestellt, wo, und was steht im Vertrag zu Nebentätigkeit? (nur er kann das beantworten)
- Woher stammen R07, R09, R11, R19 und die Westnetz-Schulung, und darf das Material verwendet werden?
- Code-Repo `zaehlerschrank-check` auf GitHub: **privat** (geprüft 06.12.2026). Das muss so bleiben, sonst läge das Regelwerk offen.
