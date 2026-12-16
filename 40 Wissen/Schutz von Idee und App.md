---
typ: wissen
thema: schutz
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-16
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App („Zählerklar“)

> **Wichtig:** Das ist eine Analyse aus allgemeinem Wissen, **keine Rechtsberatung**. Alles, was mit „⚖ Anwalt prüfen“ markiert ist, ist unsicher oder hängt vom Einzelfall ab. Stand der Rechtslage und aller Kostenangaben vor Verwendung prüfen.

**Kurzfazit:** Eine *Idee* ist nicht schützbar. Geschützt werden können nur konkrete Ausdrucksformen (Code, Texte, Name) und Geheimnisse, die man aktiv geheim hält. Das größte konkrete Problem ist technisch: Das komplette Regelwerk R01–R26 liegt im ausgelieferten App-Bundle und wäre für jeden lesbar, sobald die App öffentlich ist. Das lässt sich mit überschaubarem Aufwand beheben. Danach ist der realistische Schutz **Tempo, Netzwerk und echte Falldaten**, nicht Recht.

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Was es bringt | Kosten / Aufwand | Einschätzung |
|---|---|---|---|---|
| **Idee / Geschäftskonzept** („Foto → Regelwerk → Maßnahmenliste“) | **keiner** | – | – | Ideen sind frei. Wer es nachbaut, handelt legal. |
| **Quellcode, UI, Texte, Grafiken** | Urheberrecht (§ 69a ff. UrhG), entsteht automatisch | Verbietet 1:1-Kopieren/Übernehmen des Codes, nicht das Nachprogrammieren der Funktion | 0 €; Beweis sichern (Git-Verlauf mit Zeitstempeln, private Repos) | Hilft nur gegen Abschreiber, nicht gegen Nachbauer. |
| **Name „Zählerklar“ / Logo** | Marke (DPMA), alternativ Schutz durch Benutzung/Unternehmenskennzeichen | Verbietet Verwechslungsnamen, sichert den Namen als Wert | DPMA-Online-Anmeldung grob **ca. 290 €** (bis 3 Klassen, Klassen 9 + 42 + ggf. 35), Recherche zuerst; Anwalt optional | Sinnvoll **erst nach** Go (Name ist noch nicht gesichert, siehe [[ADR-0006 Produktname Zählerklar]]). Vorher Recherche (Aufgabe steht bereits). ⚖ Gebühren aktuell prüfen. |
| **Regelwerk / Know-how** (26 Regeln, Bedingungen, Maßnahmen, Fundstellen) | Geschäftsgeheimnis (GeschGehG) | Schutz nur, wenn es (a) nicht allgemein bekannt ist, (b) wirtschaftlichen Wert hat **und** (c) durch **angemessene Geheimhaltungsmaßnahmen** geschützt wird (§ 2 Nr. 1 GeschGehG) | Maßnahmen kosten wenig, müssen aber real sein | **Heute nicht erfüllt**, sobald das Bundle öffentlich ist (siehe Abschnitt 2). Außerdem teils „bekannt“: Die Regeln stützen sich auf öffentliche TAB/BDEW-Texte. Schützenswert ist eher die **Aufbereitung und Verknüpfung**. ⚖ Anwalt prüfen. |
| **Datenbank / Falldaten** | Datenbankherstellerrecht (§ 87a UrhG) bei wesentlicher Investition, sonst Geheimnis | Schutz gegen Absaugen großer Teile | später relevant | Erst relevant, wenn echte Fälle vorliegen (0 heute). |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist nicht patentfähig (§ 1 Abs. 3 PatG); nur mit technischem Beitrag. Gebrauchsmuster: Verfahren ausgeschlossen. | – | Patent: schnell vierstellig bis fünfstellig (Anwalt, Anmeldung, Jahresgebühren) | **Nicht empfehlenswert.** Aufwand und Kosten stehen in keinem Verhältnis zu einer unbelegten Idee. ⚖ nur falls Anwalt ausnahmsweise Chancen sieht. |

## 2. Technischer Befund: Regelwerk liegt im Bundle
**Geprüft im Code-Ordner (16.12.2026):**
- `web/src/regeln.json` (ca. 14 KB) enthält je Regel `id`, `name`, `bedingung`, `massnahme`, `stufe`, `fundstelle`, `geltung`, `status`.
- `web/src/regelwerk.ts` importiert die Datei direkt (`import regelnJson from "./regeln.json"`) **und** enthält die gesamte Auslöse-Logik (`ausgeloesteRegeln`, `schlimmsterFall`, `bewerte`, `messkonzept`) als TypeScript. Beides wird von Vite in das JavaScript-Bundle der Web-App gebaut.
- Die Bewertung läuft im Browser (`web/src/main.ts` ruft `bewerte(...)` lokal auf). Die Edge Function `api` bekommt nur Fotos und liefert Erkennungsfelder zurück, sie kennt das Regelwerk nicht.
- Dasselbe Regelwerk steckt auch im Demo-Build (`npm run build:demo`).

**Bewertung des Risikos:**
- **Hoch, sobald die App öffentlich bei Netlify liegt:** Jeder, der die URL kennt, kann das Bundle laden (Browser-Entwicklertools genügen) und bekommt alle Regeln, Bedingungen, Maßnahmen und Fundstellen **lesbar und maschinenlesbar**. Der Zugangscode (`APP_CODE`) schützt nur die Backend-Funktionen, nicht die Auslieferung des Bundles.
- Wer das Regelwerk so abgreift, hat die Kernarbeit (Übersetzung der TAB-Texte in Entscheidungslogik) fertig. Ein Geschäftsgeheimnis liegt dann praktisch nicht mehr vor, weil „angemessene Geheimhaltungsmaßnahmen“ fehlen (⚖ Anwalt prüfen).
- **Relativierung (ehrlich):** Die Fundstellen und Inhalte sind aus öffentlichen Dokumenten abgeleitet. Ein Konkurrent könnte die Regeln mit Fachwissen auch selbst erarbeiten. Das Risiko ist also „Zeitvorsprung geht verloren“, nicht „Weltuntergang“. Vor dem Kollegen-Test (vertrauenswürdiger Kreis) ist das Risiko niedrig, vor einem öffentlichen Start nicht.
- Auch Quellen im Repo sind betroffen: Ist `zaehlerschrank-check` bei GitHub **öffentlich**, liegt alles ohnehin offen. **Prüfen, dass beide Repositories privat sind.**

**Lösungsskizze: Regelauswertung serverseitig**
1. Neue Route `POST /bewerte` in der Edge Function `api` (hinter Login, siehe Abschnitt 3). Eingabe: die `Eingaben` aus `web/src/modell.ts`. Ausgabe: `Bewertung` (Ergebnis, ausgelöste Regeln mit Maßnahme + Fundstelle, „Vor Ort klären“, Messkonzept).
2. `regelwerk.ts` und `regeln.json` wandern nach `supabase/functions/api/` (oder ein geteiltes Modul, das nur die Funktion importiert). Das Web-Bundle enthält nur noch Typen und die Anzeige.
3. Die App sendet Eingaben, bekommt **nur das Ergebnis**, nicht die Regeltabelle. Regeln, die nicht greifen, verlässt der Server nie.
4. Tests (`regelwerk.test.ts`, 13 Tests) laufen gegen das verschobene Modul weiter (Deno bzw. Node-kompatibel halten).
5. Offline-Fall: Die App speichert Fälle bei Funkloch lokal. Bewertung braucht dann Netz; der Fall wird als „zu bewerten“ gespeichert und beim Nachsenden bewertet. Das ist eine Produktentscheidung.
6. Demo: Ein separater Demo-Build mit **nur Beispieldaten** (festes Ergebnis) statt echtem Regelwerk.

**Grenzen dieser Lösung (ehrlich):**
- Wer einen Zugang hat (Tester, Kunde), kann mit systematischen Eingaben das Regelwerk **nach und nach auslesen** („Black-Box-Extraktion“, 26 Regeln mit je wenigen Bedingungen: machbar). Gegenmittel sind Login pro Person, Rate-Limit, Protokoll, Nutzungsbedingungen – kein technischer Vollschutz.
- Pro Fall sieht der Nutzer ohnehin die greifenden Regeln samt Fundstelle. Das ist Produktzweck.
- Mehr Backend = mehr Aufwand und Kosten (Supabase-Zeitlimit 150 s ist hier kein Thema, die Auswertung dauert Millisekunden).

## 3. Verträge und Zugang
- **Geheimhaltung (NDA) für Tester/Kollegen:** Kurze, einseitige Vereinbarung („Ich nutze die Testversion nur für eigene Prüfungen und gebe Zugangsdaten, Inhalte und Regelwerk nicht weiter“). Vorlage vom Anwalt oder Handwerkskammer, **nicht** selbst zusammenbasteln für den Ernstfall. ⚖ Anwalt prüfen. Für den lockeren Kollegen-Test reicht eine schriftliche Bestätigung per WhatsApp als Anfang, schützt aber kaum. Achtung: Ein NDA hilft nur gegen Unterschreibende.
- **Nutzungsbedingungen (AGB light) für die App:** kein Kopieren, kein Reverse Engineering/Auslesen, kein automatisiertes Abfragen, kein Teilen von Zugängen; Haftungshinweis „ersetzt keine Prüfung vor Ort“. Gehört zusammen mit Datenschutzhinweis in die App ([[Rechtliches]]). ⚖ Anwalt prüfen (AGB-Recht ist streng).
- **Zugang nur mit Login:** Heute ein gemeinsamer `APP_CODE` für alle. Ein geleakter Code ist nicht einem Nutzer zuzuordnen und nicht einzeln sperrbar. Besser: Supabase Auth, ein Konto je Tester, Sperren möglich, Nutzung protokolliert. In „Irgendwann“ steht „Login statt Zugangscode, bevor Kollegen testen“ – **aus Schutzsicht ist das Voraussetzung für den Kollegen-Test**, nicht Irgendwann.
- **Repositories privat halten**, Zugriffe minimal, keine Schlüssel im Repo (gilt schon).

## 4. Arbeitgeber-Frage (offen, ⚖ Anwalt / Steuerberater)
**Vorab:** Ich kenne weder Arbeitsvertrag noch Betrieb. Alles Folgende sind **Fragen, keine Antworten**.
- **Gehört die Idee/das Regelwerk dem Arbeitgeber?** Bei Computerprogrammen, die ein Arbeitnehmer *in Wahrnehmung seiner Aufgaben oder nach Weisung* schafft, stehen die Nutzungsrechte grundsätzlich dem Arbeitgeber zu (§ 69b UrhG). Zählt die App dazu, wenn sie in der Freizeit entsteht, aber auf Fachwissen aus der Arbeit beruht? Hängt am Arbeitsvertrag und Einzelfall.
- **Arbeitnehmererfindung (ArbnErfG):** Gilt nur für patent- oder gebrauchsmusterfähige Erfindungen. Bei Software meist nicht einschlägig, aber „Erfahrungserfindungen“ aus dem Betrieb haben eigene Regeln. Eher nachrangig.
- **Nebentätigkeit:** Muss sie dem Arbeitgeber angezeigt oder von ihm genehmigt werden (Arbeitsvertrag, Tarifvertrag)? Gilt eine Pflicht auch bei einer Nebentätigkeit, die nur Einnahmen bringen soll?
- **Wettbewerbsverbot:** Während des laufenden Arbeitsverhältnisses darf man dem Arbeitgeber grundsätzlich keine Konkurrenz machen (Treuepflicht, bei kaufmännischen Angestellten § 60 HGB). Ist eine App, die Elektrobetrieben Zählerschrank-Einschätzungen verkauft, Konkurrenz zum Arbeitgeber oder dessen Kunden? Jeder Kollege-Betrieb in der Region könnte der Konkurrent des Arbeitgebers sein.
- **Betriebsgeheimnisse:** Stammen Regeln, Fotos, Schulungsunterlagen (z. B. Westnetz-Schulung 09/2025 als Fundstelle) oder Erfahrungsfälle aus dem Betrieb? Dürfen Fotos echter Schränke aus Kundenaufträgen genutzt werden (Kundendaten, Datenschutz, Arbeitgeber-Eigentum an Arbeitsergebnissen)? Siehe auch Aufgabe „Eigene Fotos ohne Adresse, Namen, Zählernummer“.
- **Impressum:** Der Entwurf nennt die Person und Anschrift; falls ein Bezug zum Betrieb des Arbeitgebers entsteht (Berufsbezeichnung, Handwerksrolle), kommen Pflichten und Konfliktpotenzial hinzu → [[Rechtliches]].

**Empfehlung:** *Einmalige Erstberatung (Fachanwalt Arbeitsrecht/IT-Recht, ggf. günstig über Erstberatung oder Verbands-/Gewerkschaftsrechtsschutz) vor dem ersten bezahlten Kunden.* Fragenliste = dieser Abschnitt. Dazu Arbeitsvertrag und Betriebsvereinbarungen mitbringen. **Bis dahin:** Keine Betriebsunterlagen oder Kundenfotos in Regelwerk/App, nur Eigenes und Öffentliches mit Fundstelle. Das ist auch fachlich sauberer (keine Normtexte übernehmen, siehe [[ADR-0001 Zählerschrank-App als Validierungswerkzeug]]).
- Steuerberater: Kleingewerbe/Gewerbeanmeldung, Umsatzsteuer, Wann gilt die Nebentätigkeit als gewerblich? (nicht Teil dieser Notiz).

## 5. Realistischer Schutz: Tempo statt Paragrafen
Ehrlich: Gegen einen fähigen Nachbauer schützt kein Papier. Was wirklich trägt:
1. **Vorsprung:** Erste Kunden und erste Falldaten, bevor jemand kopiert. Das sind heute 0 Gespräche und 0 Fälle. Jede Woche Validierung ist mehr wert als jede Marke → [[Validierung & Go-No-Go]], [[Mein Vorteil]].
2. **Netzwerk:** Beziehungen zu Kollegen, Großhändler, Innung (Direktansprache nach [[ADR-0005 Direktansprache vor Instagram]]). Ein Konkurrent braucht Jahre, dieses Vertrauen aufzubauen.
3. **Daten aus echten Fällen:** Je Fall (Fotos, KI-Erkennung, tatsächliche Entscheidung) wächst eine Trefferquoten-Datenbank, die kein Abschreiber hat. Dafür gilt: Daten gehören nur dem Projekt (Einwilligung der Nutzer, Datenschutzhinweis), siehe [[Rechtliches]].
4. **Pflege:** Das Regelwerk veraltet (neue TAB, Westnetz-Änderungen). Wer aktuell bleibt, gewinnt – Kopien altern.
5. **Weitere Netzbetreiber:** Die Regel-Sammlung je Netzbetreiber ist Aufbauarbeit und wächst mit dem Projekt.

## 6. Maßnahmenliste (priorisiert)
| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | Beide Repos auf **privat** prüfen, Zugriffe prüfen | 0 € | 10 Min. | sofort |
| 2 | **Keine öffentliche App-Auslieferung** bevor Regelwerk serverseitig läuft (App erst Netlify, wenn Punkt 4 und 5 stehen; Landingpage darf vorher online) | 0 € | – | Regel |
| 3 | Gespräche mit Kollegen führen (ohne Regelwerk-Details herauszugeben) | 0 € | je Gespräch 30–60 Min. | jetzt |
| 4 | **Code: Regelwerk serverseitig** (Abschnitt 2) | 0 € (Nachtschicht) | ca. 0,5–1 Tag | vor Kollegen-Test mit Fremd-Zugang |
| 5 | **Login pro Person** (Supabase Auth) statt gemeinsamem `APP_CODE`, Sperren, Rate-Limit | 0 € (Free Tier) | ca. 1–2 Tage | vor Kollegen-Test |
| 6 | Mini-NDA + Nutzungsbedingungen für Tester | ca. 0–300 € (Vorlage/Anwalt) | Anwaltsentwurf 1–3 Std. | vor Kollegen-Test |
| 7 | **Arbeitgeber-Erstberatung** (Abschnitt 4) | grob 100–250 € Erstberatung (⚖ prüfen) | 1 Termin | vor erstem bezahlten Kunden, besser vorher |
| 8 | Name: Domain (DENIC), DPMA-Recherche, Handle | ca. 5–20 €/Jahr Domain, Recherche gratis | 1 Std. | vor Druck (Aufgabe steht schon) |
| 9 | Marke anmelden | ca. 290 € (⚖ prüfen) | 1 Std. | erst nach Go |
| 10 | Falldaten-Einwilligung + Datenschutzhinweis in der App | siehe [[Rechtliches]] | 0,5 Tag | vor Kollegen-Test |
| – | Patent / Gebrauchsmuster | vierstellig+ | – | **nicht empfohlen** |

**Reihenfolge-Hinweis (Mitgründer-Blick):** Das alles ist Infrastruktur/Schutz. Laut [[Ideen-System]] ("erst verkaufen, dann bauen") darf es die Gespräche nicht verdrängen. Punkte 4–6 werden **erst** relevant, wenn Fremde die App mit Zugang testen. Bis dahin genügt Punkt 1, 2 und 3.

## Offene Fragen für den Anwalt (Sammelliste)
1. § 69b UrhG / Arbeitsvertrag: Gehört mir die App und das Regelwerk? (Abschnitt 4)
2. Nebentätigkeit und Wettbewerb: Darf ich im Elektrohandwerk angestellt sein und Betriebe der Region mit einer App bedienen?
3. Reichen Mini-NDA + Nutzungsbedingungen + Login als „angemessene Geheimhaltungsmaßnahmen“ nach GeschGehG?
4. Sind Regeln, die auf öffentlichen TAB-/BDEW-Texten beruhen, überhaupt als Geschäftsgeheimnis schützbar (Aufbereitung vs. Inhalt)?
5. Fotos aus Betriebsaufträgen: nutzbar oder nicht?
6. Haftungsausschluss für die Ersteinschätzung (Errichterverantwortung) in den Nutzungsbedingungen: wirksam formuliert?

Quellen im Projekt: [[App & Technik]], [[Rechtliches]], [[Zählerschrank-Check]].
