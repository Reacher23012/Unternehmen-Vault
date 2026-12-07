---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-07
status: analyse – keine Rechtsberatung, Punkte mit ⚖️ vom Anwalt prüfen lassen
---
# Schutz von Idee und App

Analyse der Nachtschicht vom 07.12.2026. **Keine Rechtsberatung.** Alles mit ⚖️ ist unsicher und gehört vor einer Entscheidung zu einem Anwalt (IT-/Markenrecht bzw. Arbeitsrecht). Bezug: [[Zählerschrank-Check]], [[App & Technik]], [[Rechtliches]], [[Mein Vorteil]].

**Kurzfassung:** Eine *Idee* ist nicht schützbar. Schützbar sind Code (automatisch), Name (Marke, kostet Geld) und Geheimnisse (nur bei aktiver Geheimhaltung). Das größte reale Risiko ist technisch: Das Regelwerk liegt bei jedem Nutzer im Browser. Der wirksamste Schutz ist Tempo und Vertrauen bei den Kollegen, nicht Papier.

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz | Was es praktisch bringt | Kosten/Aufwand |
|---|---|---|---|
| **Idee** („Foto → Regelwerk → Maßnahmenliste“) | keiner | jeder darf die Idee nachbauen | – |
| **Code** (App, Edge Function) | Urheberrecht, entsteht automatisch (§ 69a UrhG) | schützt vor *Kopieren* des Codes, nicht vor Nachbau mit eigenem Code | 0 € |
| **Regelwerk / Texte** (`regeln.json`, R01–R26) | als Sammlung/Text evtl. urheberrechtlich (Datenbankwerk, Sprachwerk) ⚖️; vor allem aber **Know-how** | Schutz nach Geschäftsgeheimnisgesetz (GeschGehG) nur, wenn „angemessene Geheimhaltungsmaßnahmen“ vorliegen (§ 2 Nr. 1 GeschGehG) | Aufwand für Maßnahmen, siehe 2 und 3 |
| **Name „Zählerklar“** | Marke beim DPMA; ohne Eintragung nur schwacher Schutz als Benutzungsmarke/Werktitel ⚖️ | Klagbarkeit gegen Nachahmer des Namens | DPMA-Anmeldung ca. 290 € für bis zu 3 Klassen (online, Stand: aus dem Gedächtnis, **vor Anmeldung auf dpma.de prüfen**) + Recherche, anwaltliche Prüfung optional |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist nicht patentierbar (§ 1 Abs. 3 PatG); ein „technischer Beitrag“ ist hier nicht erkennbar | praktisch kein Weg; teuer, öffentlich | nicht empfohlen |
| **Fundstellen/Normen** | Normtexte (DIN, VDE) sind urheberrechtlich geschützt | nicht Schutz, sondern **Pflicht**: nur Fundstellen, keine Normtexte übernehmen (steht schon in [[Rechtliches]]) | – |

Wichtig: Die **Fachaussage** (z. B. „bei Bauart X ist nachrüsten nötig“) ist eine Tatsache aus öffentlichen TAB-Texten. Geschützt ist höchstens die *Auswahl, Ordnung und Formulierung* sowie das nicht öffentliche Zusammenstellen. Ein Konkurrent kann sich dasselbe aus den TAB selbst erarbeiten. Der Vorsprung ist Arbeit und Zeit, kein Recht.

## 2. Technischer Befund: Das Regelwerk liegt im Browser
**Befund (im Code geprüft):**
- `web/src/regelwerk.ts` importiert `regeln.json` (262 Zeilen, 26 Regeln mit Bedingung, Maßnahme, Stufe, Fundstelle, Geltung, Status) und enthält die komplette Auswertungslogik (`ausgeloesteRegeln`, `bewerte`, `messkonzept`).
- Beides wird mit Vite ins App-Bundle gebaut und an **jeden** ausgeliefert, der die App-Adresse öffnet. Auch `x-app-code` schützt nur die Edge-Function-Routen (`/analyse`, `/faelle`), **nicht** die statischen Dateien (`web/dist`). Die App-Auslieferung selbst ist öffentlich, sobald sie bei Netlify liegt.
- Heißt: Wer die Seite öffnet, kann `regeln.json` und die Logik in den Browser-Entwicklertools lesen und kopieren, ohne Login. Minifizierung ändert daran nichts.

**Bewertung:**
- *Eintrittswahrscheinlichkeit:* gering bis mittel. Heute gibt es keine Nutzer; ein Dritter müsste die Adresse kennen und sich dafür interessieren.
- *Schaden:* mittel. Der Kern des Vorsprungs (Rubrik „Vorsprung 5“ im Score) wäre in Minuten kopierbar. Der Rechtsschutz wäre schwach, weil ohne Geheimhaltungsmaßnahmen kein „Geschäftsgeheimnis“ im Sinne des GeschGehG vorliegt ⚖️.
- Gleichzeitig: Die Regeln beruhen auf öffentlichen TAB/BDEW-Texten. Der Schaden ist also begrenzt auf „jemand spart sich Wochen Arbeit“.

**Lösungsskizze „Regelwerk serverseitig“:**
1. `regelwerk.ts` + `regeln.json` aus `web/` in die Edge Function (`supabase/functions/api/`) verlegen (oder ein gemeinsames Modul, das nur dort gebaut wird).
2. Neue Route `POST /api/bewerte`: Eingaben → Antwort mit Ergebnis (Ampel), ausgelöste Regeln als *Text der Maßnahme + Fundstelle*, „Vor Ort klären“, Messkonzept. Es wird **nur** das ausgelöste Ergebnis geliefert, nie die Gesamtliste mit Bedingungen.
3. App ruft `/bewerte` statt `bewerte()` lokal; Zugang weiter nur mit Code (später Login). Im Browser bleibt nur Darstellung, Eingabeformular, CSV-Export.
4. Folgen: Offline-Betrieb entfällt für die Bewertung (Funkloch auf der Baustelle: Eingaben lokal puffern, Bewertung nachholen – das Muster „Nachsenden“ gibt es schon). Tests bleiben (Tests laufen gegen das Modul). Demo-Build (`build:demo`) braucht Beispielergebnisse statt Regelwerk.
5. Restrisiko: Wer Zugang hat, kann mit systematischen Eingaben das Regelwerk **auslesen** (Black-Box-Abfrage). Das ist aufwendig und mit Rate-Limit pro Zugang (aktuell *kein* Rate-Limit, siehe [[App & Technik]]) und Protokollierung deutlich erschwert. Völlig verhindern lässt es sich nicht ⚖️.

**Aufwand:** ca. 0,5–1 Tag Code. **Nicht vor der Validierung vorziehen**, siehe Priorisierung unten.

## 3. Verträge und Zugang
- **NDA für Tester/Kollegen:** Kurze Geheimhaltungsvereinbarung (1 Seite) vor Zugang zur App oder zum Regelwerk. Sie ist ein Baustein der „angemessenen Geheimhaltungsmaßnahmen“. Muster (z. B. von IHK/Handwerkskammer oder Anwalt) ⚖️ prüfen lassen. **Abwägung:** Bei den 4 Test-Kollegen im Bekanntenkreis kann ein NDA Misstrauen erzeugen; sinnvoll ist eine leichte Variante („Zugangscode ist persönlich, nicht weitergeben, nichts kopieren“) als Teil der Nutzungsbedingungen.
- **Nutzungsbedingungen / AGB:** kein Kopieren, kein Auslesen, kein Reverse Engineering, kein Weitergeben des Zugangscodes, Haftungshinweis („ersetzt keine Prüfung durch den Errichter“). Gehört zusammen mit Datenschutzhinweis in die App. ⚖️ AGB-Recht im B2B ist heikel (§§ 305 ff. BGB gelten auch gegenüber Unternehmern) – prüfen lassen.
- **Zugang nur mit Login:** Ein gemeinsamer `APP_CODE` für alle ist schwach (Weitergabe, keine Zuordnung, kein Entzug einzelner). Besser: persönlicher Login (Supabase Auth) – steht schon unter „Irgendwann“. Wird mit dem Schritt „Regelwerk serverseitig“ wichtiger.
- **Geheimhaltung intern dokumentieren:** Wer hat wann Zugang bekommen? Eine einfache Liste reicht und zählt als Maßnahme.
- Der Vault enthält das Regelwerk in [[Regelwerk R01–R26]]: Repo `unternehmen-vault` auf GitHub **privat** lassen (prüfen, nicht angenommen) und keine Zugangsdaten hineinlegen.

## 4. Arbeitgeber-Frage ⚖️ (offen, für Anwalt/Steuerberater)
Wenn die Idee **im Rahmen einer Anstellung im Elektrohandwerk** entstanden ist, kann der Arbeitgeber Ansprüche behaupten. Ich kann den Arbeitsvertrag nicht sehen und beurteile das nicht abschließend. Zu klären:
1. **Arbeitsvertrag / Betriebsvereinbarung lesen:** Nebentätigkeitsklausel? Anzeige- oder Genehmigungspflicht? Klausel zu „Arbeitsergebnissen“ und Rechten daran?
2. **Wettbewerbsverbot:** Während des Arbeitsverhältnisses gilt ein Wettbewerbsverbot (für Handlungsgehilfen § 60 HGB, sinngemäß allgemein aus der Treuepflicht) ⚖️. Bietet das Produkt Leistungen an, die der Arbeitgeber auch anbietet (Zählerschrank-Beurteilung für Kunden)? Dann ist die Nebentätigkeit heikel, auch wenn die App nur Werkzeug für *andere* Betriebe ist.
3. **Arbeitnehmererfindung:** Das ArbnErfG betrifft patent-/gebrauchsmusterfähige Erfindungen, bei Software meist nicht einschlägig. Urheberrecht an Software, die ein Arbeitnehmer *in Erfüllung seiner Pflichten* schafft, geht nach § 69b UrhG an den Arbeitgeber. Entscheidend: War die Entwicklung Teil der Arbeitsaufgabe oder auf Anweisung? Wurden Arbeitszeit, Geräte, Firmenwissen (interne Unterlagen, Kundenfälle, Netzbetreiber-Schulungen mit Vertraulichkeit) genutzt? ⚖️
4. **Quellen des Regelwerks:** Stammen Inhalte aus nicht öffentlichen Firmenunterlagen oder Schulungen (z. B. „Westnetz-Schulung Bewertung von Zählerplätzen“, siehe Fundstellen)? Dann klären, ob Weitergabe/Nutzung erlaubt ist.
5. **Fotos von Kundenanlagen:** nur mit Einwilligung bzw. anonymisiert, nicht aus dem Betrieb des Arbeitgebers mitnehmen.
6. Praktischer Weg: **Offen mit dem Arbeitgeber sprechen oder schriftlich freigeben lassen**, bevor Umsatz entsteht. Die erste Anwaltsberatung (Arbeitsrecht, oft 1 h Erstberatung; Preis nach Vereinbarung/Gebührenordnung, Verbraucher ca. bis 190 € netto bei Erstberatung ⚖️) ist günstiger als ein späterer Streit. Steuerberater: Gewerbeanmeldung, Kleinunternehmerregel – eigenes Thema.

*Offene Frage an den Nutzer:* Bin ich angestellt? Seit wann ist die Idee und wo wurde sie entwickelt? Siehe auch [[Mein Vorteil]] (Zeit, Rahmen leer).

## 5. Realistischer Schutz: Tempo und Beziehung
Ehrlich: Rechtlich ist wenig zu holen. Was tatsächlich schützt:
- **Vorsprung in der Zeit:** Erste Nutzer, bevor jemand nachbaut. Je früher die Gespräche und Tests laufen, desto besser. → [[Validierung & Go-No-Go]]
- **Netzwerk und Vertrauen:** Direktansprache bei Kollegen, Innung, Kammer ([[ADR-0005 Direktansprache vor Instagram]]). Das kopiert ein Konkurrent nicht.
- **Daten aus echten Fällen:** Die gespeicherten Fälle samt „tatsächlicher Entscheidung“ ergeben nach 20+ Fällen eine Trefferquote und ein Wissen über typische Schränke. Dieser Datensatz ist der eigentliche Burggraben, nicht das Regelwerk. → [[ADR-0001 Zählerschrank-App als Validierungswerkzeug]]
- **Pflege des Regelwerks:** Neue TAB-Fassungen (Westnetz, BDEW 2026) schneller einarbeiten als andere. Ein kopiertes Regelwerk veraltet.
- **Marke und Domain:** Name früh sichern (DENIC, Handle), damit niemand den Namen besetzt.

## 6. Priorisierte Maßnahmenliste
Reihenfolge nach Nutzen pro Aufwand und **ohne Vorzug vor der Validierung** (CLAUDE.md: erst verkaufen, dann bauen). Die Gespräche und das Mittesten haben Vorrang.

| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | Arbeitsvertrag lesen, Arbeitgeber-Frage klären (Abschnitt 4) | 0 € – Erstberatung ca. 100–200 € ⚖️ | 1–2 h + Termin | **vor dem ersten Umsatz**, sinnvoll vor breiterem Testbetrieb |
| 2 | Zugangscode persönlich vergeben, Liste führen, `APP_CODE` ≥ 20 Zeichen | 0 € | 15 Min. | beim Mittesten |
| 3 | Einfache Nutzungsbedingungen/Testvereinbarung in der App (nicht kopieren, Code nicht weitergeben) | 0 € Entwurf, Prüfung ⚖️ | 2 h + Prüfung | vor Mittesten mit mehr als den 4 bekannten Testern |
| 4 | Vault-Repo und Code-Repo auf **privat** prüfen | 0 € | 5 Min. | sofort |
| 5 | `zaehlerklar.de` per DENIC + DPMA-Recherche | Domain ca. 10 €/Jahr; DPMA-Gebühr s. o. | 1 h | steht schon in „Jetzt“ |
| 6 | Regelwerk serverseitig (Abschnitt 2) | 0 € (nur Zeit) | 0,5–1 Tag | nach Go oder sobald Zugang für fremde Tester offen wird |
| 7 | Rate-Limit + Login (persönliche Konten) | 0 € | 1 Tag | mit 6 |
| 8 | Marke Zählerklar anmelden | ca. 290 € + ggf. Anwalt | 1–2 h | nach Go, wenn Umsatz in Sicht |
| 9 | NDA-Muster für Wertvolles (nur wenn Dritte *Quellcode oder vollständiges Regelwerk* sehen, z. B. Entwickler, Partner) | 0 € Muster / Anwalt | 1 h | bei Bedarf |

Nicht empfohlen: Patent, Gebrauchsmuster, NDA für jeden Interessenten (wirkt abschreckend, bringt wenig).

## Offene Fragen (⚖️ vom Anwalt prüfen lassen)
- Bin ich angestellt, und was steht zu Nebentätigkeit, Wettbewerb und Arbeitsergebnissen im Vertrag?
- Ist das Regelwerk als Datenbankwerk/Sammlung geschützt oder nur als Geschäftsgeheimnis? Reichen die geplanten Maßnahmen für „angemessen“?
- Rechtssichere Nutzungsbedingungen gegenüber Betrieben (B2B-AGB).
- Markenrecherche zu „Zählerklar“ (Verwechslungsgefahr).
- Haftung bei fehlerhafter Einordnung (Hinweis „ersetzt keine Prüfung durch den Errichter“ ausreichend?).
