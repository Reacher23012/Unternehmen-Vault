---
typ: wissen
thema: schutz
projekt: "[[Zählerschrank-Check]]"
erstellt: 2026-12-15
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App („Zählerklar“)

> **Wichtig:** Das ist eine Analyse zur Orientierung, **keine Rechtsberatung**. Alles, was mit „vom Anwalt prüfen lassen“ markiert ist, ist unsicher oder hängt von Verträgen ab, die ich nicht kenne. Kosten sind grobe Größenordnungen (Stand meines Wissens, bitte aktuell prüfen).

**Kurzfazit:** Die *Idee* ist nicht schützbar. Schützbar sind Code, Name und mit Einschränkung das Regelwerk als Geschäftsgeheimnis. **Das größte konkrete Risiko ist technisch:** Das gesamte Regelwerk liegt heute im Browser des Nutzers (siehe 2). Das ist mit überschaubarem Aufwand behebbar. Die wichtigste offene Frage ist der Arbeitgeber (siehe 4). Den besten Schutz liefert Tempo (siehe 5).

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz? | Wie | Kosten / Aufwand |
|---|---|---|---|
| **Idee** („Foto vom Zählerschrank → Einordnung“) | **Nein.** Ideen sind frei. | – | – |
| **Code** (App, Edge Function, Landingpage) | **Ja, automatisch** als Computerprogramm (Urheberrecht, §§ 69a ff. UrhG). Schützt vor Kopieren des Codes, nicht vor einer eigenen Neuimplementierung der Idee. | Keine Anmeldung. Nachweis: Git-Historie, Datum, ggf. Urheberrechtsvermerk. | 0 € |
| **Name „Zählerklar“** | **Ja, als Marke** (DPMA), wenn unterscheidungskräftig und nicht schon vergeben. „Klar“ ist beschreibend-nah, Erfolg der Anmeldung ist unsicher. | Recherche im DPMAregister, Anmeldung Klassen 9 und 42 (laut [[ADR-0006 Produktname Zählerklar]] ohnehin offen). | DPMA-Gebühr ca. 290 € für bis zu 3 Klassen (elektronisch, Größenordnung), plus ggf. Anwalt für Recherche/Widerspruchsrisiko |
| **Regelwerk R01–R26** (Auswahl, Logik, Formulierung der Maßnahmen) | **Als Geschäftsgeheimnis** nach dem Geschäftsgeheimnisgesetz (GeschGehG), **nur wenn** es geheim ist, wirtschaftlichen Wert hat **und** „angemessene Geheimhaltungsmaßnahmen“ getroffen wurden (§ 2 Nr. 1 GeschGehG). Wer es offen ausliefert, verliert diesen Schutz. Die zugrunde liegenden Normen/TAB-Inhalte selbst gehören dem Netzbetreiber/Normgeber bzw. sind öffentlich. Geschützt wäre nur meine **Auswahl, Verdichtung und Verknüpfung**. | Technische Maßnahmen (Regelwerk nicht ausliefern), vertragliche Maßnahmen (NDA, Nutzungsbedingungen), Dokumentation, dass das so gewollt ist. | 0 € bis wenige Stunden Aufwand |
| **Datensammlung** (Fälle, Fotos, Trefferquoten) | Kein eigenes Schutzrecht im Normalfall, aber **Geschäftsgeheimnis** möglich; Datenbankherstellerrecht (§§ 87a ff. UrhG) nur bei wesentlicher Investition, Einordnung unsicher. | Zugriff nur mit Login, Rechte im Vertrag. | – |
| **Patent / Gebrauchsmuster** | **Praktisch nein.** Software „als solche“ ist nicht patentfähig; nur technische Lösungen mit technischem Beitrag. Die Kernidee (Bilderkennung + feste Regeln auf Normtexte) ist kaum als technischer Beitrag darstellbar, Kosten hoch (Patent mehrere Tausend €, Prüfverfahren Jahre). **Nicht empfohlen.** | Nur falls ein Anwalt ausnahmsweise eine technische Neuheit sieht. | hoch, ohne realistischen Nutzen |

**Vom Anwalt prüfen lassen:** Ob „Zählerklar“ als Marke eintragungsfähig ist (Beschreibungsnähe), und ob Teile des Regelwerks mit Texten aus TAB/VDE urheberrechtliche Fragen aufwerfen (ADR-0001 sagt: nur Fundstellen, keine Normtexte).

## 2. Technischer Befund: Das Regelwerk liegt im Browser
**Befund (Code geprüft am 15.12.2026):**
- `web/src/regeln.json` (ca. 14 KB: Regelname, **Bedingung, Maßnahme, Stufe, Fundstelle, Geltung, Status** für alle 26 Regeln) wird von `web/src/regelwerk.ts` importiert.
- Die Auswertung (`bewerte`, `ausgeloesteRegeln`, `ergebnisAus`, `messkonzept`) läuft **vollständig im Browser** und wird von `web/src/main.ts` aufgerufen. Die Edge Function (`supabase/functions/api`) macht nur Fotoanalyse und Fall-Speicher.
- Folge: Jeder, der die App öffnet, bekommt das **komplette Regelwerk samt Logik und Fundstellen** als JavaScript-Bundle. Auch minifiziert lässt es sich in Minuten lesen und kopieren (Browser-Entwicklertools). Die Logik ist 1:1 aus der Excel-Datei abgeleitet und im Bundle gut lesbar.

**Risiko-Bewertung:**
| Aspekt | Einschätzung |
|---|---|
| Wahrscheinlichkeit, dass jemand kopiert | **Heute gering** (kleines Nischenprodukt, Nutzer sind Kollegen), **steigt mit Erfolg**. |
| Schaden bei Kopie | **Mittel bis hoch:** Das Regelwerk ist der eigene „Vorsprung“ laut [[Ideen-System]] (Score 5/5 beim Vorsprung). Ohne Regelwerk bleiben Name, Netzwerk und Daten. |
| Rechtliche Folge | Wer das Regelwerk ungeschützt in ein öffentliches Bundle legt, hat es schwer, später „angemessene Geheimhaltungsmaßnahmen“ nachzuweisen (§ 2 GeschGehG). Reverse Engineering ist nach § 3 GeschGehG grundsätzlich **erlaubt**, wenn das Produkt öffentlich verfügbar ist, **es sei denn, ein Vertrag verbietet es**. → Nutzungsbedingungen wichtig (siehe 3). Details **vom Anwalt prüfen lassen**. |
| Ausnahme | Das **Demo-Artifact** (privat auf claude.ai) enthält das Regelwerk ebenfalls, ist aber nicht öffentlich. Beim Weitergeben des Links beachten. |
| Zusätzlicher Punkt | Das Vault-Dokument [[Regelwerk R01–R26]] enthält ebenfalls das Regelwerk. Der Vault ist privat, **nie** in ein öffentliches Repository legen. |

**Lösungsskizze: Regelauswertung serverseitig**
1. Neue Route `POST /bewerte` in der Edge Function: Eingaben (die `Eingaben`-Struktur aus `modell.ts`) rein, `Bewertung` raus (Ampel, ausgelöste Regeln mit Name/Maßnahme/Fundstelle, „Vor Ort klären“, Messkonzept).
2. `regelwerk.ts` und `regeln.json` ziehen in `supabase/functions/api/` um (oder werden dort importiert). Das Frontend enthält danach **keine** Regeltexte und keine Bedingungen mehr.
3. Zugang nur mit Login/Zugangscode (siehe ADR-0004: Zugangscode vorerst, **Login vor Kollegen-Test**).
4. Frontend zeigt nur das Ergebnis. Die App bekommt je ausgelöster Regel nur das, was angezeigt werden muss: Name der Maßnahme, Stufe, Fundstelle – **nicht** die Bedingungsformel und nicht alle 26 Regeln.
5. Tests: `regelwerk.test.ts` bleibt die Referenz (13 Tests), läuft gegen dasselbe Modul serverseitig (Deno/Node-kompatibel prüfen). Ein Test stellt sicher, dass das Frontend-Bundle `regeln.json` nicht mehr enthält.
6. Offline-Modus wird dadurch schwieriger (siehe offene Punkte in [[App & Technik]]: „Offline erst nach Go“ – passt).

**Grenzen:** Auch serverseitig kann jemand mit Zugang viele Fälle durchspielen und die Logik **aus den Ergebnissen rekonstruieren** („Black-Box-Abtasten“). Gegenmaßnahmen: Login pro Person, Rate-Limit, Protokoll der Abfragen, Nutzungsbedingungen. Vollständig verhindern lässt es sich nicht. Das ist akzeptabel, weil Aufwand und Nutzen für Nachahmer dann deutlich schlechter sind als beim Auslesen eines Bundles.

**Aufwand:** ca. 0,5–1 Tag Code, kein neues Geld. **Reihenfolge:** Erst nach den Gesprächen (Vorrang laut [[2026-10-02 Ideen-Check]]) und vor einem öffentlichen Livegang oder Kollegen-Test mit Login. Ehrlich: Vor dem ersten Go ist das Risiko klein, vor dem öffentlichen Hosting ist es Pflicht.

## 3. Verträge und Zugang
| Maßnahme | Zweck | Hinweis |
|---|---|---|
| **NDA / Geheimhaltungsvereinbarung** für Tester und Kollegen, die die App oder das Regelwerk sehen | Belegt „angemessene Geheimhaltungsmaßnahmen“ (§ 2 GeschGehG), Vertragsstrafe-Option | Einseitiges, kurzes NDA (1 Seite). Vorlage **vom Anwalt prüfen lassen**, nicht aus dem Internet unbesehen übernehmen. Gespräche über das **Problem** brauchen kein NDA, nur das Zeigen der **Regeln** (sonst bremst es die Gespräche). |
| **Nutzungsbedingungen / AGB** | Kein Kopieren, kein Auslesen, kein Reverse Engineering, keine Weitergabe von Zugangsdaten, Nutzung nur als Hilfsmittel (Haftungsrahmen: Errichterverantwortung bleibt beim Elektriker) | Reverse-Engineering-Verbot ist wirksam nur als Vertrag zwischen den Parteien. **Vom Anwalt prüfen lassen**, insbesondere Haftungsklauseln gegenüber Unternehmern. |
| **Zugang nur mit Login** | Wer nicht eingeloggt ist, sieht nichts; jede Nutzung ist einer Person zuordenbar | Entspricht der Aufgabe „Login statt Zugangscode“ (steht unter „Irgendwann“, wird durch diese Notiz wichtiger). |
| **Kein Regelwerk im öffentlichen Marketing** | Instagram-Rätsel und Flyer zeigen Beispiele, nicht die Systematik | Beim Gegenlesen der [[Instagram-Posts 1–10]] mitprüfen: Wie viel vom Regelwerk steht schon in öffentlichen Posts? Was dort steht, ist **nicht mehr geheim**. |
| **Urheberrechtsvermerk und Lizenz im Code** | Klarstellen: „Alle Rechte vorbehalten“ | Repository privat lassen (GitHub: bleibt privat). Kein Open-Source-Zufallsfund. |

## 4. Offene Frage: Wem gehört die Idee (Arbeitgeber)?
**Das ist keine Rechtsberatung und hängt vom konkreten Arbeitsvertrag ab.** Ich kenne weder Vertrag noch Tarifbindung. Die Fragen, die geklärt werden müssen:

1. **Arbeitnehmererfindungsgesetz (ArbnErfG):** Gilt für patent-/gebrauchsmusterfähige Erfindungen, **nicht** für Urheberrecht an Software. Da Patente hier ohnehin kaum infrage kommen, ist das vermutlich nachrangig. Prüfen lassen.
2. **Urheberrecht an Software (§ 69b UrhG):** Wird Software von einem Arbeitnehmer **in Wahrnehmung seiner Aufgaben oder nach Weisung des Arbeitgebers** geschaffen, stehen die wirtschaftlichen Rechte grundsätzlich dem Arbeitgeber zu. Entscheidend ist, ob die App **Teil der Arbeitsaufgabe** ist. Als Elektriker/Monteur, der in der Freizeit eine App baut, wohl eher nicht – **vom Anwalt prüfen lassen**, besonders wenn der Arbeitgeber im Handwerk bzw. der Branche ist oder Arbeitsmittel (Zeit, Rechner, Fotos aus Kundenaufträgen, Firmenwissen) genutzt wurden.
3. **Nebentätigkeit:** Muss die selbstständige Tätigkeit dem Arbeitgeber **angezeigt oder genehmigt** werden? Viele Arbeitsverträge verlangen das, gerade bei Konkurrenzbezug.
4. **Wettbewerbsverbot:** Während des laufenden Arbeitsverhältnisses darf man dem Arbeitgeber keinen Wettbewerb machen. **Konkurriert eine Software für Elektrobetriebe mit dem Arbeitgeber?** Meist nicht direkt (Software statt Elektroarbeit), aber **Kunden** der App sind Betriebe wie der Arbeitgeber. Bewertung hängt vom Vertrag ab.
5. **Betriebsgeheimnisse:** Wurden Preise, Kundenlisten, Fotos von Kundenanlagen oder interne Arbeitsanweisungen genutzt? Dann **nicht** verwenden. Fotos echter Schränke immer ohne Adresse, Namen, Zählernummer (steht schon in [[Aufgaben]]).
6. **Fachwissen vs. Geheimnis:** Allgemeines Fachwissen aus Beruf und Ausbildung darf man grundsätzlich nutzen. Nachvertragliche Wettbewerbsverbote brauchen Karenzentschädigung.

**Was ich als Nächstes empfehle (ohne es selbst zu entscheiden):**
- Arbeitsvertrag und ggf. Tarifvertrag heraussuchen und auf: Nebentätigkeit, Wettbewerb, Diensterfindungen/Rechteübertragung, Verschwiegenheit lesen.
- **Anwalt für Arbeitsrecht / IT-Recht**, Erstberatung (grob 100–250 €, Größenordnung) mit genau diesen Fragen. Alternativ Rechtsberatung der Gewerkschaft/Innung, falls Mitglied.
- Bis zur Klärung: nichts an Kunden verkaufen, kein Impressum mit Arbeitgeberbezug, App und Marketing nicht als Arbeitgeberprodukt auftreten lassen. Gespräche mit Kollegen sind unkritisch, solange sie keine Betriebsgeheimnisse berühren (Einschätzung, ebenfalls **prüfen lassen**).

## 5. Realistischer Schutz: Tempo, Netzwerk, Daten
Schutzrechte halten Nachahmer nicht auf, sie geben nur Handhabe danach. Realistisch bleibt der Vorsprung:
- **Zeit:** Wer die App 6–12 Monate früher mit echten Kunden hat, hat Fälle, Feedback und Reputation, die ein Nachbauer nicht kopieren kann.
- **Netzwerk:** Direktansprache ([[ADR-0005 Direktansprache vor Instagram]]), Innung, Großhändler. Das ist der eigentliche Vorsprung ([[Mein Vorteil]]).
- **Daten aus echten Fällen:** Trefferquote, Erkennungsrate der Fotos, Korrekturen der Elektriker (die Tabelle `faelle`). Das ist ein Schatz, den ein Nachbauer nicht hat. Daten sauber und mit Einwilligung sammeln.
- **Aktualität:** Das Regelwerk lebt von Pflege (neue TAB, Westnetz-Änderungen, offene Regeln R07, R09, R11, R19). Ein statisch kopierter Stand veraltet. Wer pflegt, bleibt vorn.
- **Marke und Vertrauen:** Ein bekannter Name und Referenzen aus dem Handwerk sind schwer kopierbar.

Gegenpunkt zur Ehrlichkeit: **Der größte Risikofaktor für das Projekt ist nicht Diebstahl, sondern dass niemand zahlt.** Schutzmaßnahmen dürfen die Validierung nicht verdrängen ([[Validierung & Go-No-Go]]).

## 6. Priorisierte Maßnahmenliste
| Prio | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | **Arbeitgeber-Frage klären:** Vertrag lesen, Anwalt-Erstberatung (siehe 4) | ca. 100–250 € | 1–2 Std. + Termin | **vor dem ersten Verkauf / Livegang**; Lesen des Vertrags sofort |
| 2 | **Kein Regelwerk in öffentlichen Posts und Flyern**; Posts darauf prüfen | 0 € | 30 Min. | beim Gegenlesen der Instagram-Posts |
| 3 | **Regelauswertung serverseitig** (Code-Aufgabe, siehe Aufgaben) | 0 € | 0,5–1 Tag | vor öffentlichem Hosting / Kollegen-Test |
| 4 | **Login statt Zugangscode** (pro Person) | 0 € | 1 Tag | vor Kollegen-Test (ADR-0004) |
| 5 | **Nutzungsbedingungen** (Kopier-/Reverse-Engineering-Verbot, Haftungsrahmen) vom Anwalt prüfen lassen | ca. 200–500 € (mit Impressum/Datenschutz bündeln) | 2 Std. + Anwalt | zusammen mit [[Rechtliches]] |
| 6 | **NDA-Vorlage** (1 Seite) für Tester, die das Regelwerk sehen | im Paket mit 5 | 1 Std. | vor Mittesten durch Kollegen |
| 7 | **Marke „Zählerklar“:** DENIC, DPMA-Recherche, ggf. Anmeldung (Klassen 9, 42) | ca. 290 € + ggf. Recherche | 2 Std. | nach Go, vor Druck/Livegang (ADR-0006) |
| 8 | **Git-Historie und Entwürfe sichern** (Nachweis der Urheberschaft; Repo privat) | 0 € | 10 Min. | laufend |
| 9 | Patent / Gebrauchsmuster | – | – | **nicht verfolgen** |

## Quellen und Grenzen
- Gesetze, die ich nenne: UrhG §§ 69a ff., 69b; GeschGehG §§ 2, 3; MarkenG; ArbnErfG. Paragrafen und Gebühren **aus dem Gedächtnis**, bitte vor Entscheidungen aktuell prüfen oder prüfen lassen.
- Nicht geprüft: Arbeitsvertrag, Tarifvertrag, bestehende Marken, tatsächlicher Inhalt des Bundles nach `npm run build` (der Befund beruht auf Import-Struktur im Quellcode: `regelwerk.ts` importiert `regeln.json` statisch).
