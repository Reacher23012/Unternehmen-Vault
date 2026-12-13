---
typ: wissen
thema: schutz
projekt: "[[Zählerschrank-Check]]"
stand: 2026-12-13
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App (Zählerklar)

> **Wichtig:** Das ist eine Sachanalyse von Claude (Nachtschicht 13.12.2026), **keine Rechtsberatung**. Alles, was mit „vom Anwalt prüfen lassen“ markiert ist, ist unsicher oder hängt vom Einzelfall ab. Kosten und Gebühren sind Größenordnungen aus dem Gedächtnis und vor Entscheidungen zu prüfen.

## 0. Zusammenfassung (die ehrliche Kurzfassung)
1. **Sofort-Befund (kritisch):** Das GitHub-Repo `Reacher23012/Unternehmen-Vault` ist **öffentlich**. Darin liegen das komplette Regelwerk ([[Regelwerk R01–R26]]), die Excel `Anhänge/Entscheidungsbaum_Zaehlerschrank.xlsx`, Flyer, Strategie und die Impressums-Daten. Das ist ein größeres Leck als das App-Bundle. → Repo auf **Private** stellen (GitHub → Settings → Danger Zone → Change visibility). Danach gilt: Was einmal öffentlich war, kann kopiert oder von Archiven gespeichert sein; die Git-Historie wird durch Privatstellen nicht „zurückgeholt“. Außerdem prüfen, ob das Repo geforkt wurde (Insights → Forks). Das Code-Repo `zaehlerschrank-check` ist privat.
2. **Eine Idee ist rechtlich nicht schützbar.** Schützbar sind nur konkrete Ausdrucksformen (Code, Texte, Fotos), der Name (Marke) und echte Geheimnisse, die nachweislich geheim gehalten werden.
3. **Das Regelwerk liegt im Browser** (Bundle) – siehe Abschnitt 2. Für die jetzige Phase (Gespräche, ein paar Tester) ist das vertretbar, **vor einem öffentlichen Livegang oder Bezahlmodell nicht**.
4. **Der realistische Schutz ist Tempo, Netzwerk und Fall-Daten**, nicht ein Paragraf. Ein Kopierer müsste die Regeln ohnehin aus TAB und Netzbetreiber-Unterlagen ableiten, die öffentlich sind. Schwer zu kopieren: deine Praxiserfahrung, die Trefferquote an echten Fällen, das Vertrauen der Kollegen.
5. **Offene Frage Arbeitgeber** (Abschnitt 4) vor dem Livegang klären – das ist das größte rechtliche Risiko für das Projekt selbst.

## 1. Was ist in Deutschland überhaupt schützbar?
| Gegenstand | Schutz? | Was das konkret heißt |
|---|---|---|
| **Die Idee** („Foto rein, Einordnung raus“) | **nein** | Ideen sind frei. Jeder darf eine ähnliche App bauen. |
| **Quellcode, App, Texte, Fotos, Flyer-Gestaltung** | ja, **Urheberrecht** (automatisch, §§ 69a ff. UrhG für Software; sonst §§ 2 ff.) | Verbietet das **Kopieren** deines Codes und deiner Texte, nicht das Nachbauen mit eigenem Code. Kein Eintrag nötig. Beweis: Git-Historie, Zeitstempel. Nur wirksam, wenn du Urheber bist oder die Rechte hast (→ Abschnitt 4). |
| **Name „Zählerklar“** | ja, als **Marke** (DPMA) | Schutz erst mit Eintragung (oder durch Benutzung mit Verkehrsgeltung, schwer). Wortmarke, Klassen 9 und 42 (laut [[ADR-0006 Produktname Zählerklar]]). Anmeldung online grob 290 € für bis zu 3 Klassen, Schutz 10 Jahre, verlängerbar (**Gebühr prüfen**). Vor Anmeldung Recherche im DPMAregister und auf Namensähnlichkeit (Widerspruchsrisiko). „Klar“-Namen sind beschreibend schwach, eine Anmeldung kann an der Unterscheidungskraft scheitern oder nur eng schützen (**Anwalt/Markenrecherche**). |
| **Regelwerk und Know-how** | nur als **Geschäftsgeheimnis** (GeschGehG) | Voraussetzungen nach § 2 Nr. 1 GeschGehG: nicht allgemein bekannt, wirtschaftlicher Wert **und „angemessene Geheimhaltungsmaßnahmen“**. Ohne diese Maßnahmen gibt es **keinen** Schutz. Reverse Engineering eines rechtmäßig erworbenen Produkts ist grundsätzlich erlaubt (§ 3 GeschGehG), sofern nicht vertraglich ausgeschlossen. |
| **Datensammlung Regelwerk** | möglicherweise **Datenbankschutz** (§§ 87a ff. UrhG) | Setzt wesentliche Investition in die Zusammenstellung voraus; Reichweite hier unklar (**Anwalt**). Schützt nicht die Inhalte der TAB, die ohnehin fremd sind. |
| **Patent / Gebrauchsmuster** | praktisch **nein** | Software „als solche“ ist nicht patentierbar (§ 1 Abs. 3 PatG), ein Entscheidungsbaum auf Basis von Normvorgaben erst recht nicht. Anmelde- und Anwaltskosten im vierstelligen Bereich, kein Nutzen. **Nicht verfolgen.** |
| **Normen und TAB-Texte** | gehören anderen | Fundstellen ja, Normtexte kopieren nein (steht schon in [[ADR-0001 Zählerschrank-App als Validierungswerkzeug]]). Das gilt auch für Westnetz-Schulungsfolien: nur Verweis, kein Abdruck. |

**Wichtige Einordnung zum Regelwerk:** Große Teile der Regeln R01–R26 geben öffentliche Vorgaben wieder (BDEW-Musterwortlaut TAB 2023, Westnetz-Schulung, DIN/VDE). Der **Inhalt** ist damit nicht geheim; schutzwürdig ist höchstens die **Auswahl, Verknüpfung und Aufbereitung** (Entscheidungslogik, Formulierungen der Maßnahmen, „Vor Ort klären“). Ein Geheimnis im Rechtssinn ist das eher schwach. Das heißt nicht, dass es wertlos ist – es heißt, dass du dich nicht auf den Rechtsschutz verlassen solltest.

## 2. Technischer Befund: Regelwerk liegt im Browser
Geprüft im Code-Repo `zaehlerschrank-check` (Stand `master` vom 13.12.2026):

- `web/src/regeln.json` (ca. 14 KB: ID, Name, Bedingung, Maßnahme, Fundstelle, Geltung, Status je Regel) wird in `web/src/regelwerk.ts` per `import` eingebunden.
- `regelwerk.ts` enthält die **gesamte Auswertungslogik** (`ausgeloesteRegeln`, `bewerte`), und `web/src/main.ts` ruft sie **im Browser** auf (`bewerte(fall.eingaben)`).
- Die Edge Function (`supabase/functions/api/index.ts`) bekommt nur Fotoanalyse und Fall-Speicher (`/analyse`, `/faelle`, `/warteliste`). Das Regelwerk ist dort **nicht** enthalten.
- Folge: `vite build` bündelt Logik **und** alle Regeltexte in die ausgelieferten JS-Dateien. Wer die App-Adresse kennt, kann sie in den Browser-Entwicklertools lesen, **ohne Zugangscode**, denn `APP_CODE` schützt nur das Backend, nicht die statischen Dateien auf Netlify.
- Dasselbe gilt für das Demo-Artifact (`npm run build:demo`, enthält `bewerte`) und für den lokalen Modus ohne Backend.

**Risikobewertung:**
| Szenario | Wahrscheinlichkeit | Schaden | Einschätzung |
|---|---|---|---|
| Kollege/Tester kopiert die Regeln für eigenen Gebrauch | mittel | gering | Nicht verhinderbar, auch nicht serverseitig (er sieht ja die Ergebnisse). Vertrag + Vertrauen. |
| Wettbewerber baut es mit deinen Regeln nach | niedrig im Moment | mittel | Würde ohnehin nur die Regeln gewinnen, nicht Trefferdaten, Netzwerk, Foto-Pipeline. |
| Regelwerk als Geheimnis vor Gericht **nicht schützbar**, weil es offen ausgeliefert wurde | hoch, sobald online ohne Login | hoch | Hier liegt der eigentliche rechtliche Schaden: „angemessene Geheimhaltungsmaßnahmen“ fehlen. |
| Fehlerhafte Regeln werden kopiert, Haftung fällt auf dich zurück | niedrig | hoch | Disclaimer + Version/Stand in der Ausgabe. |

**Lösungsskizze „Regelauswertung serverseitig“** (Edge Function `POST /bewerte`):
1. `regelwerk.ts`, `regeln.json` und die Typen aus `modell.ts` nach `supabase/functions/api/` übernehmen (oder per Import-Map teilen, damit Tests weiter dieselbe Logik prüfen).
2. Neue Route `/bewerte`: nimmt `Eingaben`, antwortet mit `Ergebnis`, den **ausgelösten** Regeln (Name, Maßnahme, Fundstelle), „Vor Ort klären“-Liste und Hinweisen. **Nicht** den ganzen Regelkatalog.
3. App-Client (`api.ts`) ruft `/bewerte`; `regelwerk.ts` und `regeln.json` fliegen aus dem Web-Bundle. Lokaler Modus: nur noch ein kleines Demo-Regelset oder gar keine Auswertung.
4. Zugriff nur mit Zugangscode, später Login; **Rate-Limit** pro Nutzer (sonst lässt sich der Katalog durch systematisches Abfragen mit vielen Eingaben nachbauen: Black-Box-Auslesen).
5. Tests von `web/src/regelwerk.test.ts` gegen die Funktion laufen lassen, die Excel-Referenzzeile bleibt der Abnahmetest.
6. Folgen: kein Offline-Betrieb mehr (der ist ohnehin „erst nach Go“, siehe [[App & Technik]]), eine zusätzliche Netzanfrage, die Funktion muss neu eingespielt werden (Handarbeit, braucht Supabase-Zugang).
- **Grenzen:** Auch serverseitig ist das Regelwerk **nicht** unauslesbar – die Ausgabe zeigt die Maßnahmen selbst. Es hebt die Hürde von „öffnen und kopieren“ auf „systematisch abfragen“ und liefert den Nachweis „angemessener Maßnahmen“ für § 2 GeschGehG. Mehr geht nicht.

**Reihenfolge (nach [[Ideen-System]], Regel 1: erst verkaufen, dann bauen):** Die Umstellung **nicht vor die Gespräche ziehen**. Sie wird erst nötig, wenn die App für fremde Nutzer öffentlich erreichbar ist. Bis dahin reichen Zugangscode + NDA für die wenigen Tester.

## 3. Verträge und organisatorische Maßnahmen
| Maßnahme | Zweck | Anmerkung |
|---|---|---|
| **Geheimhaltungsvereinbarung (NDA)** für Tester und Kollegen, die das Regelwerk oder die App sehen | Voraussetzung für „angemessene Maßnahmen“, Abschreckung | Einseitige 1-Seiten-Vereinbarung reicht für den Anfang; **Vorlage vom Anwalt prüfen lassen**. Hürde im Handwerk: Ein NDA vor dem ersten Gespräch schreckt ab. Vorschlag: Gespräche ohne NDA, Zugang zur App nur mit NDA oder Testbedingungen. |
| **Nutzungsbedingungen / AGB** mit Verbot von Kopieren, Weitergabe von Zugangsdaten, Reverse Engineering, automatisiertem Auslesen | Vertragliche Grundlage für Sperre und Unterlassung | Reverse-Engineering-Verbot wirkt nur vertraglich (§ 3 GeschGehG). Bei B2B leichter wirksam als bei Verbrauchern. **Anwalt/Generator prüfen lassen.** |
| **Login statt gemeinsamer Zugangscode** | Wer hat was gesehen? Einzelne Zugänge sperrbar | Steht bereits „Irgendwann“: *Login statt Zugangscode, bevor Kollegen testen* – das gehört **vor** den Test mit mehreren Personen. |
| **Zugriff nur mit Login auf Regeln** (siehe Abschnitt 2) | s. o. | |
| **Kennzeichnung** „vertraulich“, Version und Stand im Regelwerk | Beweisbarkeit | Footer in der App, Hinweis im Impressum. |
| **Kein Regelwerk im öffentlichen Repo/Archiv** | Basis des Geheimnisschutzes | Siehe Abschnitt 0, Punkt 1. |
| **Beweis der Urheberschaft sichern** | Zeitstempel | Private Git-Historie genügt; zusätzlich Excel-Version mit Datum ablegen. |
| **Datenschutz** für Fotos von Zählerschränken | Datenschutzrecht, nicht Schutz vor Kopie | Siehe [[Rechtliches]]; Fotos ohne Adresse/Namen. |

## 4. Arbeitgeber-Frage (offen, vom Anwalt oder Steuerberater klären)
**Wichtig:** Hier ist vieles unsicher, und der Ausgang hängt vom Arbeitsvertrag ab. Ich kenne weder Vertrag noch Tarif noch Umfang der Tätigkeit.

Offene Fragen, die ein **Fachanwalt für Arbeitsrecht** beantworten sollte:
1. **Wem gehört das Regelwerk?** Ist es Wissen, das im Rahmen der Anstellung erworben wurde (Betriebsinterna, Kalkulationen, Schulungsunterlagen des Arbeitgebers, Formulare)? Einzelne Quellen im Regelwerk sind Schulungsunterlagen (Westnetz-Schulung 09/2025): Wer hat sie erhalten, unter welchen Bedingungen?
2. **Arbeitnehmererfindung (ArbnErfG):** Gilt für patent-/gebrauchsmusterfähige Erfindungen. Bei Software „als solcher“ in der Regel nicht einschlägig, aber **Urheberrecht an Software, die ein Arbeitnehmer in Erfüllung seiner Pflichten schafft, steht dem Arbeitgeber zu** (§ 69b UrhG). Entscheidend: Gehört es zu den Aufgaben im Arbeitsverhältnis, wenn du als Elektriker eine Software baust? Eher nein – **aber nicht ohne Prüfung annehmen.**
3. **Nebentätigkeit:** Muss die Selbstständigkeit angezeigt oder genehmigt werden? Viele Arbeitsverträge verlangen Anzeige/Zustimmung.
4. **Wettbewerbsverbot:** Während des Arbeitsverhältnisses gilt ein Wettbewerbsverbot (§ 60 HGB analog für Arbeitnehmer; Wirkung abhängig vom Vertrag). Ist eine App für Elektrobetriebe im Westnetz-Gebiet **Wettbewerb zum Arbeitgeber**, zum Beispiel wenn der Arbeitgeber selbst Zählerschränke und Wallboxen anbietet?
5. **Verschwiegenheitspflichten:** Nutzt du Informationen aus dem Betrieb (Kundenanlagen, Preise, Fotos aus Aufträgen)? **Fotos echter Schränke nur aus eigenen Aufträgen oder mit Einwilligung des Anlageninhabers und des Arbeitgebers.**
6. **Nutzung von Arbeitszeit, Geräten, Firmenfotos** für das Projekt: sauber trennen, nichts davon verwenden.
- **Konkrete Schritte:** (a) Arbeitsvertrag, Tarif und Betriebsvereinbarungen durchsehen; Stichwörter: Nebentätigkeit, Wettbewerb, Diensterfindung, Verschwiegenheit, Arbeitsergebnisse. (b) Kurzberatung bei Fachanwalt (oft pauschal 1 Stunde; Kosten vorab erfragen). (c) Falls das Ergebnis unklar ist: schriftliche Freigabe des Arbeitgebers einholen (bei gutem Verhältnis) oder Gründungs-Timing überdenken.
- Ob du aktuell angestellt bist, steht nicht im Vault. Falls du selbstständig bist, entfällt der Abschnitt weitgehend; Stand dann trotzdem in [[Mein Vorteil]] festhalten.

## 5. Realistischer Schutz durch Tempo
Rechtsschutz ist hier schwach, deshalb zählt der Vorsprung:
- **Netzwerk und Vertrauen:** 5 bis 15 Gespräche, persönliche Kontakte, WhatsApp-Gruppen ([[Direktansprache]]). Kopieren kann man Code, keine Beziehungen.
- **Echte Fälle:** Jeder erfasste Fall samt „tatsächlicher Entscheidung“ verbessert Regeln und Trefferquote; das ist der Datenschatz (dafür Einwilligung und Datenschutz klären).
- **Regelpflege:** Die TAB ändert sich (Westnetz nach BDEW 2026 beobachten, siehe Aufgabe). Wer aktuell bleibt, gewinnt gegen eine einmalig kopierte Fassung.
- **Marke und Domain früh sichern**, damit niemand deinen Namen besetzt (ADR-0006).
- **Nicht zu früh zu viel bauen:** Je weniger Wert im öffentlichen Bundle liegt, desto weniger kann abfließen. Die App kann vor dem Livegang auf Ergebnis + Fundstelle schrumpfen.
- **Offenheit als Strategie:** Ein Teil des Wissens (z. B. Checkliste, Instagram-Rätsel) wird ohnehin öffentlich beworben ([[Instagram]]). Entscheide bewusst, was du zeigst und was bezahlt wird (→ [[Geldmodelle für KI-Ideen]]).

## 6. Priorisierte Maßnahmenliste
| # | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | **Vault-Repo auf Private stellen**, Forks prüfen, prüfen ob Excel/Flyer/Strategie woanders öffentlich liegen | 0 € | 5 Min. | **heute** |
| 2 | Arbeitsvertrag durchsehen (Nebentätigkeit, Wettbewerb, Diensterfindung, Verschwiegenheit) | 0 € | 1 Std. | vor Livegang |
| 3 | Kurzberatung Fachanwalt Arbeitsrecht + IT/Marken (eine Sitzung, Fragenliste aus Abschnitt 4) | grob 150–400 € (**erfragen**) | 2 Std. | vor Livegang / vor Geld |
| 4 | Zugang nur mit Login, Testbedingungen mit Verbot von Kopieren/Reverse Engineering | 0 € (Supabase Auth) bis Anwaltsprüfung | mittel (Code) + Text | vor Test mit mehreren Kollegen |
| 5 | NDA-Vorlage für Tester (1 Seite, anwaltlich prüfen lassen) | 0–150 € | 1 Std. | vor App-Test |
| 6 | **Regelauswertung serverseitig** (Abschnitt 2) | 0 € Geld, Zeit | mittel (Code, ca. 1 Tag) | vor öffentlichem Livegang |
| 7 | Rate-Limit für Zugangscode und Auswertung | 0 € | klein bis mittel | mit Nr. 6 |
| 8 | Markenrecherche DPMA, dann Wortmarke anmelden | grob 290 € + ggf. Recherche (**prüfen**) | 1–2 Std. | nach Go (Validierung) |
| 9 | Datenschutz für Fotos und AV-Verträge (Supabase, Anthropic) | 0–300 € | mittel | vor Betrieb mit Kollegen ([[Rechtliches]]) |
| 10 | Patent/Gebrauchsmuster | – | – | **nicht verfolgen** |

## Offene Fragen (vom Anwalt prüfen lassen)
- Arbeitgeber-Fragen aus Abschnitt 4 (insbesondere § 69b UrhG, Nebentätigkeit, Wettbewerb).
- Ob Datenbankschutz für das Regelwerk greift und wie weit.
- Ob der öffentliche Stand des Vaults (Zeitraum unbekannt, Verlauf per `git log` einsehbar) den Geheimnisschutz für bereits veröffentlichte Inhalte unwiederbringlich beeinträchtigt.
- Markenfähigkeit von „Zählerklar“ (Unterscheidungskraft, Ähnlichkeiten).
- Wirksamkeit der Nutzungsbedingungen gegen Reverse Engineering im B2B-Fall.

Siehe auch [[Zählerschrank-Check]], [[Rechtliches]], [[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]], [[Regelwerk R01–R26]].
