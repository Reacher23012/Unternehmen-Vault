---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-01
status: analyse – keine Rechtsberatung, mit ⚖ markierte Punkte vom Anwalt prüfen lassen
---
# Schutz von Idee und App (Zählerklar)

> Analyse der Nachtschicht vom 01.12.2026, **keine Rechtsberatung**. Alles mit ⚖ ist unsicher und gehört vor einer Entscheidung zu Anwalt/Steuerberater (oder zur kostenlosen Erstberatung bei IHK/HWK/Gründerberatung).

**Kurzfazit:** Die *Idee* ist nicht schützbar. Schützbar sind Code, Name und – mit Einschränkungen – das Regelwerk als Geschäftsgeheimnis. Der größte konkrete Befund: **Das komplette Regelwerk liegt heute im Browser-Bundle jedes Nutzers** und ist damit praktisch nicht geheim. Der wirksamste Schutz ist ohnehin Tempo und Netzwerk, nicht Recht. Und: Die Arbeitgeber-Frage (Abschnitt 4) sollte vor dem ersten Euro Umsatz geklärt sein.

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Kosten / Aufwand | Einschätzung |
|---|---|---|---|
| **Idee / Konzept** („Foto → Regelwerk → Maßnahmenliste“) | gar keiner. Ideen sind frei | – | jeder darf das Prinzip nachbauen |
| **Quellcode** der App | Urheberrecht (§§ 69a ff. UrhG), entsteht automatisch mit dem Schreiben | 0 € | schützt gegen Kopieren des Codes, nicht gegen Nachbau mit eigenem Code |
| **Name „Zählerklar“** | Marke beim DPMA; sonst nur schwacher Schutz als Werktitel/Unternehmenskennzeichen durch Benutzung | DPMA-Anmeldung ca. 290 € (bis 3 Klassen), Stand bitte aktuell prüfen; Recherche vorab nötig | lohnt erst nach Go; Recherche und Domain stehen schon in [[Aufgaben]] / [[ADR-0006 Produktname Zählerklar]] |
| **Regelwerk R01–R26** (Auswahl, Bedingungen, Auslegung der TAB) | Geschäftsgeheimnis nach GeschGehG, **nur wenn** „angemessene Geheimhaltungsmaßnahmen“ getroffen sind (§ 2 Nr. 1 b GeschGehG); ggf. Datenbank-/Sammelwerkschutz ⚖ | Aufwand für Maßnahmen, kein Gebührenposten | Schutz hängt daran, dass es wirklich geheim gehalten wird – siehe Abschnitt 2 |
| **Normtexte, TAB-Texte** | gehören den Herausgebern (DIN/VDE, BDEW, Netzbetreiber) | – | **nicht** übernehmen, nur Fundstellen – gilt schon laut [[ADR-0001 Zählerschrank-App als Validierungswerkzeug]]. Und: Das Regelwerk ist eine Auslegung öffentlicher Vorgaben; was jeder in der TAB nachlesen kann, ist kein Geheimnis |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist nicht patentfähig; technische Anwendung theoretisch ja, aber teuer und unsicher ⚖ | Patent mehrere Tausend € mit Anwalt | **nicht empfohlen** für dieses Produkt |

## 2. Technischer Befund: Regelwerk liegt im Browser
Geprüft im Code-Repo (Stand `master`, 01.12.2026):
- `web/src/regeln.json` (261 Zeilen: Bedingung, Maßnahme, Fundstelle je Regel) wird über `web/src/regelwerk.ts` importiert und von Vite **ins ausgelieferte JavaScript gebaut**.
- `regelwerk.ts` enthält zusätzlich die **Auswertungslogik** (`ausgeloesteRegeln`, `bewerte`, `messkonzept`) – also nicht nur Texte, sondern die komplette Entscheidung.
- Auch `main.ts` und `demo.ts` binden das ein; die Auswertung läuft vollständig im Client, der Server kennt nur Analyse (KI) und Fälle.
- Der Zugangscode (`x-app-code`) schützt nur die API (Analyse, Fälle), **nicht** die ausgelieferten Dateien: Sobald die App auf Netlify liegt, kann jeder die Seite aufrufen und `regeln.json` samt Logik aus dem Bundle lesen – mit Browser-Entwicklertools, ohne Login, ohne Hack. Minifizieren hilft nicht ernsthaft.

**Bewertung:**
- *Risiko mittel für das Geschäft, hoch für den Rechtsstatus.* Wer die App nur öffnen kann, hat das Regelwerk. Als „Geschäftsgeheimnis“ wäre es kaum zu halten, weil es nicht „angemessen geheim“ ist (§ 2 GeschGehG) ⚖. Eine eigene Auslegung, die jeder aus dem Browser kopieren darf, gibt auch Dritten ein starkes Argument („rechtmäßig erlangt“).
- Realistisch bleibt der Schaden begrenzt: Das Regelwerk ist ein Auslegungsstand, den man aus TAB und Schulungsunterlagen auch selbst erarbeiten könnte; der Aufwand dafür war aber real (26 Regeln, Belege).
- Bis zur Validierung (nur bekannte Tester, keine öffentliche App) ist das akzeptabel. **Vor einer öffentlichen App oder einem zahlenden Kunden sollte es behoben sein.**

**Lösungsskizze „Regelwerk serverseitig“:**
1. `regelwerk.ts` und `regeln.json` nach `supabase/functions/` verschieben (Server-Modul, nicht im Client-Build). Die Funktion `bewerte` wird zu einer Route (z. B. `POST /bewerte`), geschützt durch `x-app-code` (später Login).
2. Die App schickt nur die **Eingaben** (Schrank-Felder, Vorhaben, Netzform …) und bekommt **Ergebnis + Maßnahmen + Fundstelle** zurück – nicht die Regeln und nicht die Bedingungen.
3. Offene Punkte: Die „Vor Ort klären“-Logik (Regeln, die bei Unbekanntem im schlimmsten Fall greifen) liefert dem Client indirekt Regelinhalte; akzeptabel, aber im Hinterkopf behalten. Einzelabfragen lassen sich nie ganz verhindern: Wer viele Eingaben probiert, kann Regeln rekonstruieren (**Ausprobieren statt Auslesen**) – daher Rate-Limit und Login, nicht nur Code.
4. Tests (`regelwerk.test.ts`, 13 Tests) laufen weiter gegen das Server-Modul (Deno- und Node-kompatibel schreiben), plus Gleichheitstest „Excel-Beispielzeile“.
5. Demo-Build (`build:demo`) braucht eine Sonderlösung: Beispiele **vorberechnet** einbetten statt die Logik.
6. Offline-Betrieb auf der Baustelle (ohne Funk) entfällt für die Auswertung – der Offline-Modus steht ohnehin erst „nach Go“ auf der Liste; ggf. Entwürfe lokal puffern wie heute.
- Aufwand: grob 1 Tag; Kosten 0 €. Die Abhängigkeit vom Server macht „Funkloch“ wichtiger (Fälle werden heute schon nachgesendet, siehe [[App & Technik]]).

## 3. Verträge und Zugang
- **NDA für Tester/Kollegen** (Mittesten, Gespräche): kurze, einseitige Geheimhaltungsvereinbarung, die auch **das Regelwerk ausdrücklich als vertraulich** benennt. Das ist zugleich eine „angemessene Geheimhaltungsmaßnahme“ ⚖. Muster vom Anwalt oder aus einem seriösen Vorlagenanbieter, einmal prüfen lassen. Kosten: ca. 0–300 €. Praktisch: nur wo es nicht das Gespräch erstickt – bei Erstgesprächen reicht „bitte nicht weitergeben“, die Vertraulichkeit gehört in die Testvereinbarung.
- **Nutzungsbedingungen / AGB:** kein Kopieren, kein Auslesen, kein Reverse Engineering, kein Teilen des Zugangs; Haftungs- und Hinweistext „ersetzt keine Prüfung durch den Errichter“ (siehe [[Rechtliches]]). Wichtig: AGB gegenüber Unternehmern sind einfacher als gegenüber Verbrauchern ⚖. Erstellung/Prüfung durch Anwalt, ca. 300–1.000 €.
- **Zugang nur mit Login:** Heute gibt es einen einzigen gemeinsamen `APP_CODE`; der ist leicht weitergegeben. Vor öffentlichem Betrieb: Login je Nutzer (steht bei „Irgendwann“: „Login statt Zugangscode“, wäre vorzuziehen), Rate-Limit, Protokoll der Abfragen.
- Landingpage und Warteliste enthalten kein Regelwerk – dort kein Handlungsbedarf.

## 4. Arbeitgeber-Frage ⚖ (offen für Anwalt/Steuerberater)
Wem gehört die Idee, wenn sie im Rahmen einer Anstellung im Elektrohandwerk entstanden ist? Das Wissen zum Regelwerk stammt aus Berufserfahrung und Schulungen (z. B. Westnetz-Schulung 09/2025, Fundstellen im Regelwerk). Zu klären, **bevor** jemand Geld bezahlt:
1. **Arbeitsvertrag lesen:** Nebentätigkeitsklausel (Anzeige- oder Genehmigungspflicht), Wettbewerbsverbot, Verschwiegenheit, Regelung zu „Arbeitsergebnissen“.
2. **Wettbewerb:** Während des Arbeitsverhältnisses gilt ein Wettbewerbsverbot; ob ein Werkzeug *für* Elektrobetriebe Konkurrenz zum Arbeitgeber ist (der selbst Elektrobetrieb ist, ggf. mit eigener Zählerschrank-Beratung), muss geprüft werden.
3. **Arbeitnehmererfindung / Urheberrecht:** Bei Software gilt § 69b UrhG: Was ein Arbeitnehmer **in Wahrnehmung seiner Aufgaben oder nach Anweisung** schafft, steht dem Arbeitgeber zu. Ein privat in der Freizeit entwickeltes Produkt gehört grundsätzlich dem Entwickler, **aber** Grenzfälle: Nutzung von Arbeitszeit, Firmenmaterial, Firmenwissen, Fotos von Kundenschränken aus dem Betrieb. Das Regelwerk ist Fachwissen aus dem Beruf: Schutz als Geschäftsgeheimnis des Arbeitgebers ist denkbar, wenn Firmeninternes einfließt ⚖.
4. **Datenquelle:** Für die 20 Schränke und Gespräche keine Firmen- oder Kundendaten verwenden, ohne Erlaubnis (Fotos ohne Adresse/Namen, siehe [[Bildrechte im Marketing]]).
5. **Praktisch:** Erst-Check beim Anwalt (Arbeitsrecht, ca. 100–250 €) mit Vertrag in der Hand, anschließend Entscheidung: Arbeitgeber informieren / schriftlich freigeben lassen / Nebentätigkeit anzeigen. Steuerberater: Gewerbeanmeldung, Kleinunternehmerregelung, Abgrenzung Nebentätigkeit.
- Ohne diese Klärung kein Verkauf; Testen im kleinen Kreis ist vorher vertretbar, aber auch nicht rechtlich geprüft.

## 5. Realistischer Schutz durch Tempo
Rechtlicher Schutz greift selten gegen jemanden, der das Prinzip selbst nachbaut. Was wirklich trägt:
- **Vorsprung:** Regelwerk, belegt mit Fundstellen, plus die Mühe der Pflege (neue TAB, BDEW-Musterwortlaut 2026, Westnetz) – Aktualität ist schwer zu kopieren.
- **Netzwerk:** Kollegen, Innung, Handwerkskammer, Netzbetreiber-Kontakte; Vertrauen in einer kleinen Branche.
- **Daten aus echten Fällen:** Trefferquote, korrigierte KI-Felder, Fotos (mit Einwilligung) – verbessern Erkennung und Regeln und sind das eigentliche Burggraben-Material.
- **Marke und Domain** früh sichern (kostet wenig).
- Gegenrechnung: Wer die App kopiert, muss trotzdem das Regelwerk pflegen. Wer zuerst bei den Kollegen ist, hat den Markt.

## 6. Maßnahmenliste (priorisiert)
| # | Maßnahme | Wann | Kosten | Aufwand |
|---|---|---|---|---|
| 1 | Arbeitsvertrag lesen, Erstberatung Arbeitsrecht (Abschnitt 4) | vor erstem Verkauf, am besten vor Go | ca. 100–250 € | 1–2 Std. + Termin |
| 2 | Regelwerk serverseitig (Abschnitt 2) | vor öffentlicher App / Netlify | 0 € | ca. 1 Tag Code |
| 3 | `zaehlerklar.de` sichern, DPMA-Recherche (liegt schon in [[Aufgaben]]) | jetzt | ca. 10 € / Jahr Domain | 30 Min. |
| 4 | Login statt gemeinsamer Zugangscode + Rate-Limit | vor Test mit Kollegen außerhalb des engsten Kreises | 0 € | ca. 0,5–1 Tag |
| 5 | NDA / Testvereinbarung für Tester, vom Anwalt prüfen lassen | vor Mittesten durch Dritte | ca. 0–300 € | 1 Std. |
| 6 | Nutzungsbedingungen (kein Auslesen/Teilen) + Haftungshinweis | vor Verkauf | ca. 300–1.000 € | 2–3 Std. |
| 7 | Marke „Zählerklar“ beim DPMA anmelden | nach Go | ca. 290 € + Recherche | 1 Std. |
| 8 | Patent / Gebrauchsmuster | **nicht empfohlen** | – | – |

Daraus entstehen neue Zeilen in [[Aufgaben]] (Abschnitt „Als Nächstes“). Gilt weiter: erst validieren, dann Infrastruktur ([[Ideen-System]]): Punkte 1 und 3 sind klein, 2/4 erst vor Veröffentlichung.
