---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-14
status: analyse – keine Rechtsberatung, Rechtsfragen vom Anwalt prüfen lassen
---
# Schutz von Idee und App

Ziel: Zählerklar ([[Zählerschrank-Check]]) so aufstellen, dass Kopieren nicht mühelos ist. Ehrliche Vorbemerkung: **Es gibt keinen Schutz gegen Nachbauen, nur Hürden und Vorsprung.** Alles Rechtliche unten ist Orientierung aus allgemeinem Wissen (Stand der Analyse, nicht nachrecherchiert) und mit „→ Anwalt“ markiert, wo es zählt.

## 0. Sofort-Befund: Dieser Vault ist öffentlich
Am 14.12.2026 per GitHub-API geprüft: `Reacher23012/unternehmen-vault` ist **public** (der Code-Repo `zaehlerschrank-check` ist privat). Öffentlich lesbar sind damit u. a.:
- `10 Projekte/Zählerschrank-Check/Regelwerk R01–R26.md` (Regel-Tabelle) und `Anhänge/Entscheidungsbaum_Zaehlerschrank.xlsx` = **das komplette Regelwerk samt Formeln**, also genau das Know-how, das der Vorsprung-Score (5/5) trägt;
- Geschäftsmodell, Preisannahme, Go/No-Go-Kriterien, Marketingplan, Name, Namens- und Anschrifts-Hinweise (Impressum-Entwurf), Supabase-Projekt-Ref.
Das ist schwerwiegender als der Browser-Befund (Abschnitt 2), weil es ohne jede Hürde lesbar ist und von Suchmaschinen/KI-Crawlern erfasst werden kann. Auch ein späteres Privatstellen löscht Kopien nicht, die schon gezogen wurden; die Git-Historie ist aber mit dem Privatstellen ebenfalls weg vom Netz.
**Maßnahme 1 (heute, 0 €, 2 Minuten):** Repo auf *private* stellen (GitHub → Repo → Settings → Danger Zone → Change visibility). Die Nachtschicht und das Obsidian-Git-Plugin funktionieren mit privatem Repo weiter, sofern der Zugriff per Token/App besteht. Danach prüfen, ob in der Historie Dinge standen, die nicht öffentlich sein sollten (Schlüssel sind laut Regel nie im Vault, nur Kontext).

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Wie / Kosten (Größenordnung) | Wirkung hier |
|---|---|---|---|
| **Idee** („Foto → Regelwerk → Maßnahmen“) | **keiner.** Ideen sind frei. | – | Nicht schützbar. Wer die Idee hört, darf sie bauen. |
| **Code** | Urheberrecht, entsteht automatisch (§ 69a ff. UrhG) | 0 €; Nachweis: Git-Historie, Zeitstempel | Schützt vor 1:1-Kopie des Codes, **nicht** vor Neubau mit gleicher Funktion. |
| **Name / Logo** „Zählerklar“ | Marke (DPMA) | ca. 290 € Anmeldung (3 Klassen-Gebühr, 1 Klasse inkl.), 10 Jahre; Recherche vorher (Aufgabe liegt in „Jetzt“) | Schützt die Marke, nicht die Funktion. Wichtig gegen Trittbrettfahrer mit gleichem Namen. Markeninhaber = Privatperson oder später Firma → Anwalt/Steuerberater. |
| **Regelwerk R01–R26 als Know-how** | Geschäftsgeheimnisgesetz (GeschGehG): nur geschützt, wenn es **geheim ist, wirtschaftlichen Wert hat und „angemessene Geheimhaltungsmaßnahmen“ bestehen** (§ 2 Nr. 1 GeschGehG) | 0 € plus Maßnahmen (Abschnitte 2–4) | **Aktuell wohl nicht erfüllt**: Regelwerk liegt öffentlich im Vault (Abschnitt 0) und im Browser-Bundle (Abschnitt 2). Wer es nicht schützt, verliert den Rechtsschutz. → Anwalt, ob die jetzige Lage schon schadet. |
| **Regelinhalte selbst** | Teilweise nur Fundstellen aus TAB/BDEW/Westnetz (fremdes Material); der Wert liegt in der **Auswahl, Verknüpfung, Stufung** | – | Die Normen gehören den Herausgebern. Eigener Wert = Zusammenstellung. Keine Normtexte übernehmen (gilt bereits). |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist nicht patentierbar; ein technischer Beitrag möglich, hier unwahrscheinlich | Patent mehrere Tausend € mit Anwalt, Gebrauchsmuster ca. 40 € Amtsgebühr, aber Software als solche auch dort ausgeschlossen | **Nicht empfohlen.** Kosten/Nutzen schlecht, Veröffentlichung verrät die Idee. |
| **Datenbank (Fälle)** | Datenbankschutz (§ 87a UrhG) bei wesentlicher Investition | 0 € | Später relevant: echte Fälle mit tatsächlicher Entscheidung sind der härteste Vorsprung (Abschnitt 5). |

## 2. Technischer Befund: Regelwerk im Browser-Bundle
**Geprüft im Code (Stand `master`, 14.12.2026):**
- `web/src/regelwerk.ts` importiert `./regeln.json` (14 KB: alle 26 Regeln mit Name, Bedingung, Maßnahme, Stufe, **Fundstelle**, Geltung, Status) und enthält die Auswertungslogik (`ausgeloesteRegeln`, `bewerte`).
- `web/src/main.ts` und `demo.ts` rufen `bewerte` **im Browser** auf. Vite bündelt beides in die ausgelieferten JS-Dateien. Die Edge Function (`supabase/functions/api/index.ts`) macht nur Fotoanalyse und Fall-Speicher, kein Regelwerk.
- Das Demo-Artifact (`build:demo`) enthält dasselbe Bündel in einer HTML-Datei (privat auf claude.ai, aber teilbar).
- Netlify-Header/CSP schützen vor XSS, **nicht** vor Lesen: Wer die Seite öffnen darf, bekommt das Bundle.

**Risiko-Bewertung:**
- **Wer kommt ran?** Jeder, der die App-Adresse kennt, sieht im Browser (DevTools → Quellen, `regeln.json` ist als Text im Bundle) das gesamte Regelwerk. Der **Zugangscode schützt nur die Edge-Function-Routen**, nicht das ausgelieferte JavaScript. Auch Kollegen mit Testzugang können alles lesen und kopieren.
- **Schaden:** hoch, weil das Regelwerk der Kern des Vorsprungs ist (Score „Vorsprung“ 5). Mittel bis niedrig, **solange** nur eine Handvoll Tester die Adresse hat; hoch, sobald die App öffentlich/ohne Login läuft (so ist es laut „Irgendwann“ geplant: *Login statt Zugangscode, bevor Kollegen testen*).
- **Rechtlich:** Ein im ausgelieferten Code offen liegendes Regelwerk spricht gegen „angemessene Geheimhaltungsmaßnahmen“ (→ Anwalt).
- **Einordnung:** Gegenüber Abschnitt 0 (öffentlicher Vault) ist es das kleinere Loch, aber das dauerhafte: Es besteht auch im Betrieb mit zahlenden Kunden.

**Lösungsskizze „Regelwerk serverseitig“:**
1. `regeln.json` + Auswertung wandern nach `supabase/functions/api/` (neue Route `POST /bewerte`; Eingaben: die ausgefüllten Felder aus `Eingaben`).
2. Die Funktion liefert nur das **Ergebnis**: Ampelstufe, ausgelöste Regeln mit Name/Maßnahme/Fundstelle, „Vor Ort klären“ (offen) und Hinweise. Der Browser bekommt **nur die Texte der ausgelösten Regeln**, nie die Bedingungen und nie die Regeln, die nicht greifen.
3. App ruft die Route auf. Ohne Backend keine Bewertung → die Offline-/Lokal-Variante verliert Funktion (Preis der Lösung; bei „Offline-Modus erst nach Go“ vertretbar). Das Demo-Artifact behält Beispielregeln (Auszug), nicht das echte Regelwerk.
4. Tests (`regelwerk.test.ts`, 13 Tests) laufen weiter gegen dieselbe Logik als gemeinsames Modul, das nur die Funktion bündelt (nicht die App). Edge Function darf `web/src/regelwerk.ts` nicht über Verzeichnisgrenzen importieren, wenn Supabase CLI das nicht mitnimmt; dann Datei nach `supabase/functions/_shared/` verschieben und aus `web` nur in Tests importieren.
5. Grenzen, ehrlich: Auch das schützt nicht gegen Abtasten per Dauerabfrage („Black-Box-Probing“): Wer 100 000 Kombinationen schickt, rekonstruiert die Logik. Gegenmittel: Login pro Nutzer, Rate-Limit, Abfragezähler, Nutzungsbedingungen (Abschnitt 3). Es hebt die Hürde von „F12 drücken“ auf „bewusster Angriff mit Spuren“.
6. Aufwand: etwa 1 Nachtschicht (Verschieben + Route + App-Umbau + Tests). Kosten: 0 € (Edge Function im Free Tier; Auswertung ist trivial gegenüber der KI-Analyse). Einspielen braucht deine Supabase-Zugangsdaten.

## 3. Verträge und Zugang
- **Geheimhaltung (NDA) für Tester/Kollegen:** Kurze Einwilligung mit Zählerklar-Zugang, in der Sprache der Kollegen: nur zur Erprobung, nicht weitergeben/kopieren, keine Screenshots der Regelliste an Dritte. Wirkt vor allem als **Nachweis „angemessener Maßnahme“** nach GeschGehG und als Signal. Vorlage vom Anwalt gegenlesen lassen (z. B. 1 Seite, einmalig 100–300 €; Preis ist Schätzung). Bis dahin: mündlich/WhatsApp-Hinweis, am besten schriftlich bestätigen lassen.
- **Nutzungsbedingungen (AGB light):** Verbot von Kopieren, Reverse Engineering, automatisiertem Abfragen und Weitergabe des Zugangs; Haftungsausschluss „ersetzt keine Prüfung vor Ort“ (Impressum-Text existiert). → Anwalt, besonders Haftung und B2B-Klauseln.
- **Zugang nur mit Login:** statt eines gemeinsamen `APP_CODE` pro Nutzer ein Konto (Supabase Auth, E-Mail-Link). Gründe: einzelne Zugänge sperrbar, Weitergabe nachvollziehbar, Rate-Limit pro Nutzer. Steht schon in „Irgendwann“ und wird durch dieses Konzept zur Voraussetzung vor jedem Test mit fremden Kollegen.
- **Datenschutz-Nebenwirkung:** Login verarbeitet E-Mail-Adressen → [[Rechtliches]] anpassen.

## 4. Offene Frage: Arbeitgeber (→ Anwalt/Steuerberater, keine Antwort hier)
Falls das Regelwerk/die App im Rahmen einer Anstellung im Elektrohandwerk entsteht oder dort Wissen/Zeit/Material einfließt, ist **unklar**, wem was gehört. Zu klären:
1. **Arbeitsvertrag:** Nebentätigkeitsklausel (Anzeige-/Genehmigungspflicht), Wettbewerbsverbot (Zählerschrank-Check richtet sich an Elektrobetriebe, also eventuell an den Arbeitgeber selbst oder Mitbewerber).
2. **Arbeitnehmererfindung:** Das ArbnErfG gilt für Erfindungen (patent-/gebrauchsmusterfähig), bei Software als solcher meist nicht; Diensterfindung/freie Erfindung trotzdem klären lassen.
3. **Urheberrecht an Software (§ 69b UrhG):** Programme, die ein Arbeitnehmer **in Wahrnehmung seiner Aufgaben oder nach Anweisung** schafft, stehen dem Arbeitgeber zu. Bei privater Entwicklung in der Freizeit ohne Bezug zur Aufgabe grundsätzlich nicht, die Grenze ist im Einzelfall streitig.
4. **Betriebs- und Geschäftsgeheimnisse des Arbeitgebers:** Kundenfälle, interne Auslegung der TAB, Fotos aus Aufträgen dürfen nicht ohne Erlaubnis einfließen (Fotos echter Schränke aus Kundenanlagen: auch Datenschutz).
5. **Dokumentation:** Entstehung mit Datum, Zeit (nicht in Arbeitszeit), eigene Geräte, Quellen (nur öffentliche Normen/TAB) festhalten; das nutzt später beiden Seiten.
Ob Arbeitsverhältnis besteht, steht **nicht im Vault**. Annahme dieser Notiz: kann sein. Wenn du selbstständig bist: Punkt entfällt, die Wettbewerbsfragen aus Punkt 1 gelten nicht.

## 5. Realistischer Schutz: Tempo und Daten
Gegen einen Nachbau mit KI in wenigen Tagen hilft kein Paragraf. Was bleibt:
- **Tempo:** erste zahlende Kunden vor dem Nachahmer ([[Ideen-System]]: erst verkaufen). Das Regelwerk veraltet auch: TAB 2026 ist raus, Pflege ist ein laufender Vorteil, den Kopierer nicht haben.
- **Netzwerk:** Direktansprache bei Kollegen, Innung, HWK ([[Direktansprache]]); Vertrauen im Handwerk ist schwer kopierbar.
- **Daten aus echten Fällen:** die gespeicherte „tatsächliche Entscheidung“ je Fall ist die einzige Quelle für Trefferquote und Regelkorrektur. Wer sie nicht hat, kann nur das veröffentlichte Regelwerk nachbauen. Das ist der stärkste Burggraben (→ [[Mein Vorteil]]).
- **Qualität/Aktualität:** Fundstellen, Nachführung bei TAB-Änderung, Rückfragen beim Netzbetreiber.
- **Marke:** ein bekannter Name zieht Kunden, die auf eine Kopie nicht wechseln.
- **Nicht tun:** Regeln „verstecken“ durch Verschleiern (Minify/Obfuscation), das hält niemanden auf; und keine Geheimniskrämerei gegenüber Testern, die Bedingung für die Validierung sind.

## 6. Priorisierte Maßnahmenliste
| # | Maßnahme | Aufwand | Kosten | Wirkung | Wer |
|---|---|---|---|---|---|
| 1 | **Vault-Repo auf privat stellen**; prüfen, was darin stand | 5 Min | 0 € | sehr hoch, sofort | du |
| 2 | **Regelwerk-Excel und R01–R26 aus der Git-Historie bewerten**: war öffentlich, Kopien möglich; Kopien nicht rückholbar. Anwalt fragen, ob das die Geheimnisqualität berührt | 15 Min Frage | 0–150 € | Klarheit | du, Anwalt |
| 3 | **Regelwerk serverseitig** (Edge Function liefert nur Ergebnis + Fundstelle) | 1 Nachtschicht + Einspielen | 0 € | hoch | Nachtschicht, du (Deploy) |
| 4 | **Login statt Zugangscode** vor Tests mit Fremden | 1–2 Nachtschichten | 0 € | hoch | Nachtschicht, du |
| 5 | **Tester-Geheimhaltung + Nutzungsbedingungen** (Vorlage, Anwalt prüft) | 1–2 Std | ca. 100–400 € (Schätzung) | mittel, Nachweis | du, Anwalt |
| 6 | **Arbeitgeber-Frage** klären lassen | 1 Termin | ca. 0–300 € (Erstberatung, Schätzung) | Risikovermeidung | Anwalt/Steuerberater |
| 7 | **Marke Zählerklar** nach Recherche anmelden | 1 Std | ca. 290 € (Gebühr, prüfen) | mittel | du |
| 8 | **Rate-Limit** auf API-Routen | 1 Nachtschicht | 0 € | mittel | Nachtschicht |
| 9 | Fall-Datenbank aufbauen (20 reale Schränke), Fundstellen pflegen | laufend | – | langfristig am stärksten | du |
Nicht empfohlen: Patent/Gebrauchsmuster, Obfuscation als „Schutz“.

**Reihenfolge-Hinweis (Mitgründer-Sicht):** Die 5 Gespräche (bis 09.10.) haben weiter Vorrang vor der Technik. Maßnahme 1–2 sind aber keine Technik-Spielerei, sondern 5 Minuten; Maßnahme 3–4 erst, bevor jemand außerhalb deines Kreises Zugang bekommt. Wenn der Plan „Checkliste/Schulung statt App“ greift (Fallback), entfällt 3–4, der Schutz des Regelwerks als Papier/PDF ist dann ein anderer (Wasserzeichen, Weitergabeverbot).

## Offene Punkte → Anwalt (gesammelt)
- Verlust des Geheimnisschutzes durch öffentlichen Vault und Bundle?
- Arbeitgeberfrage (Abschnitt 4)
- Wortlaut NDA und Nutzungsbedingungen, Haftungsklauseln B2B
- Markeninhaber (Person oder Firma), Markenrecherche-Ergebnis
