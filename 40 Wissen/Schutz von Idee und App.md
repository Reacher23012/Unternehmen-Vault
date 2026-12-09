---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
thema: schutz
stand: 2026-12-04
status: entwurf – Analyse, keine Rechtsberatung
---
# Schutz von Idee und App („Zählerklar“)

> **Keine Rechtsberatung.** Entstanden als Nachtschicht-Analyse aus allgemeinem Wissen, ohne Recherche im Netz. Alles mit ⚖️ ist **vom Anwalt zu prüfen**, Beträge und Gesetzesstände vor Gebrauch gegenprüfen. Zurück zu [[Zählerschrank-Check]], [[App & Technik]], [[Rechtliches]].

**Kurzfassung:** Die *Idee* ist nicht schützbar. Wirksam schützbar sind nur *Code* (automatisch), *Name* (Marke, ~290 €) und *Know-how* (nur wenn man es wirklich geheim hält). Das Regelwerk liegt heute im Browser-Bundle offen – das ist das größte technische Loch, aber **kein Grund, vor den Gesprächen zu bauen**. Den größten Hebel haben Verträge mit Testern und die Arbeitgeber-Frage. Am Ende schützt vor allem Tempo und Netzwerk.

## 1. Was ist in Deutschland schützbar?
| Gegenstand | Schutz? | Wie / Kosten | Einschätzung |
|---|---|---|---|
| **Idee** („Foto → Maßnahmenliste“) | **nein** | – | Jeder darf die Idee nachbauen. Kein Register, kein Vertrag hilft gegen Leute, die die Idee nie von dir gehört haben. |
| **Quellcode, Texte, Grafiken** | **ja, automatisch** (Urheberrecht, §§ 2, 69a UrhG) | 0 €, keine Anmeldung | Schützt vor 1:1-Kopie, **nicht** vor Nachbau mit eigenem Code. Beweis sichern: Git-Verlauf (Zeitstempel), Excel-Mappe als Ursprung. |
| **Name „Zählerklar“** | **ja, als Marke** (DPMA) | Recherche kostenlos (DPMAregister). Anmeldung online ca. **290 €** bis 3 Klassen (⚖️ Stand prüfen), Schutz 10 Jahre, verlängerbar. Klassen vermutlich 9 (Software), 42 (Online-Dienst), evtl. 41 (Schulung) | Schützt den **Namen**, nicht die Funktion. Wer zuerst anmeldet, hat Vorrang (Zeitrang) – wichtig, **bevor** Flyer, Instagram und Landingpage den Namen bekannt machen. Siehe [[ADR-0006 Produktname Zählerklar]]. |
| **Regelwerk R01–R26 als Know-how** | **bedingt** (Geschäftsgeheimnisgesetz) | 0 €, aber Pflicht zu „angemessenen Geheimhaltungsmaßnahmen“ | Nur geschützt, wenn es **nicht offenkundig** ist **und** du aktiv geheim hältst (§ 2 Nr. 1 GeschGehG). Ein Regelwerk, das jeder per Browser-Entwicklertool lesen kann, ist praktisch **nicht** geschützt. ⚖️ |
| **Einzelne Fakten** (TAB, VDE, Westnetz-Vorgaben) | **nein** – gehören Dritten bzw. sind öffentlich | – | Der Wert liegt in **Auswahl, Auslegung, Zusammenstellung**, nicht in den Fakten. Normtexte nie übernehmen, nur Fundstellen (steht schon so in [[ADR-0001 Zählerschrank-App als Validierungswerkzeug]]). |
| **Datenbank / Sammlung** (Regeln, später Fälle) | **möglich** (Datenbankherstellerrecht, §§ 87a ff. UrhG) | 0 € | Greift nur bei „wesentlicher Investition“. Unsicher, nicht darauf verlassen. ⚖️ |
| **Patent / Gebrauchsmuster** | **praktisch nein** | Patent: vierstellig und mehr, Jahre | Software „als solche“ ist ausgeschlossen (§ 1 Abs. 3 PatG), Gebrauchsmuster schließt Programme ebenfalls aus. Nur mit technischem Beitrag denkbar – hier nicht sinnvoll. **Nicht weiterverfolgen.** |

## 2. Technischer Befund: Das Regelwerk liegt beim Nutzer
**Befund (Code-Stand `master`, geprüft 04.12.2026):**
- `web/src/regelwerk.ts` importiert `regeln.json` (26 Regeln, ~14 KB: Name, Bedingung, Maßnahme, Fundstelle, Geltung, Status) und wertet **im Browser** aus (`bewerte()` in `main.ts`, auch live bei jeder Eingabe).
- Vite bündelt beides in das öffentliche JS-Bundle. Wer die App-Adresse kennt, kann das **komplette Regelwerk samt Logik** in den Entwicklertools lesen. Bundle ist nur minifiziert, nicht verschleiert; JSON steht im Klartext. Source Maps sind nicht aktiviert (`vite.config.ts` ohne `sourcemap`) – das hilft kaum.
- **Der Zugangscode schützt das nicht.** `APP_CODE` sichert nur die Edge Function (Fotoanalyse, Fälle). Die statische App samt Regelwerk ist für jeden abrufbar, sobald sie auf Netlify liegt.
- Dasselbe gilt für das Demo-Artifact (dort aber privat).

**Bewertung des Risikos (ehrlich):**
- *Wie schlimm?* Die einzelnen Regeln beruhen auf **öffentlichen Quellen** (TAB, VDE, Westnetz-Schulung) mit Fundstelle. Ein Nachbauer braucht kein Geheimnis, sondern Fachwissen und Zeit. Kopierbar wird vor allem die **Fleißarbeit** (26 Regeln, Grenzwerte, Formulierungen, Fundstellen) – ein Vorsprung von Wochen, nicht von Jahren.
- *Wer ist die realistische Gefahr?* Kein Konzern, sondern ein Kollege oder ein Software-Anbieter fürs Handwerk, der die App einmal öffnet. Vor dem ersten zahlenden Kunden ist das Risiko **gering**, danach steigt es mit Sichtbarkeit.
- *Rechtlich:* Ohne Geheimhaltungsmaßnahmen kein Geschäftsgeheimnisschutz (siehe oben). Rein technisch offen = rechtlich schwach.

**Lösungsskizze „Regelwerk serverseitig“:**
1. `regelwerk.ts` + `regeln.json` wandern in die Edge Function (`supabase/functions/api`, Deno; der Code ist reines TypeScript ohne Browser-Bezug und kann geteilt oder kopiert werden).
2. Neue Route `POST /bewerte`: Eingaben rein, **Ergebnis** (Ampel, ausgelöste Regeln mit Name, Maßnahme, Fundstelle, „vor Ort klären“, Messkonzept) raus. Die App bekommt **nur das Ergebnis**, nie die Regel*bedingungen*.
3. App ruft `/bewerte` beim Wechsel auf die Ergebnisseite auf. Die Live-Ampel (`live()`) entfällt oder wird entprellt (z. B. 600 ms) bzw. durch eine grobe Anzeige „n Angaben fehlen“ ersetzt.
4. Server schreibt `ergebnis_tool` und `regeln` selbst in den Fall – das macht die Trefferquote **manipulationssicher** (Nebennutzen).
5. Tests: `regelwerk.test.ts` bleibt als Test der Funktion, zusätzlich Test der Route (gleiche Excel-Beispielzeile).
6. Demo-/Offline-Modus ohne Backend: braucht entweder eine kleine, **abgespeckte** Demo-Auswertung oder entfällt.

**Grenzen dieser Lösung (nicht schönreden):**
- Auch serverseitig kann man das Regelwerk durch **systematisches Abfragen** nachbilden (endlicher Eingaberaum). Es hebt die Hürde von „Strg+U“ auf „gezielt viele Abfragen“. Dagegen: **Login** (ein Konto je Tester), **Rate-Limit** je Konto, Protokoll auffälliger Abfragen. Ohne Login ist serverseitig nur Kosmetik. Siehe [[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]] (Zugangscode „einfacher Schutz“).
- **Funkloch:** Die Ergebnisanzeige braucht dann Netz. Die Fotoanalyse braucht es ohnehin; nur das manuelle Ausfüllen ohne Foto ginge heute offline. Auf der Baustelle ein echter, aber kleiner Nachteil. Fall-Speicherung bleibt offlinefähig (Review 29.09.).
- Mehr Last/Kosten auf der Edge Function (Free Tier): vernachlässigbar, die Auswertung ist reine Logik.

**Empfehlung zum Zeitpunkt:** **Nicht vor den Gesprächen und nicht vor dem Go.** Während der Validierung ist die Gefahr gering; die Gespräche liefern die Daten, die über den Weg entscheiden (siehe [[Validierung & Go-No-Go]], Regel „erst verkaufen, dann bauen“ in [[Ideen-System]]). **Pflicht dagegen vor einem öffentlichen Launch mit Bezahlung** – und **gleichzeitig mit Login** (Aufgabe „Login statt Zugangscode“ dazu ziehen). Bis dahin die billigen Zwischenmaßnahmen in Abschnitt 6 (Nr. 5–6).

## 3. Verträge und Zugang
- **Tester-Vereinbarung (Mini-NDA):** Eine Seite für Kollegen/Tester vor dem Mittesten: Zugang nur persönlich, kein Weitergeben von Link/Code, keine Screenshots/Abschriften des Regelwerks, keine Nutzung für eigene Produkte, Vertraulichkeit der Inhalte, Laufzeit (z. B. 2–3 Jahre), ggf. Vertragsstrafe. **Realistisch:** Unter Kollegen im Handwerk ist ein formelles NDA ungewöhnlich und kann Vertrauen kosten. Als freundlicher Satz („Das ist ein Prototyp, bitte nicht weitergeben“) plus **schriftliche Bestätigung per WhatsApp/Mail** ist es besser als nichts – und belegt die „angemessene Geheimhaltungsmaßnahme“ nach GeschGehG. Vorlage vom Anwalt prüfen lassen ⚖️.
- **Nutzungsbedingungen** (Kopier-/Reverse-Engineering-Verbot, Haftungsausschluss „ersetzt keine Prüfung vor Ort“, Nutzung nur für eigene Aufträge): in die App und vor den ersten Login. Passt zu [[Rechtliches]]. ⚖️
- **Zugang nur mit Login:** ein Konto je Tester statt gemeinsamer `APP_CODE`; Konto kann gesperrt werden, wenn etwas durchsickert. Heute „Irgendwann“ in [[Aufgaben]] – sollte **vor dem Kollegen-Test** hoch (steht dort schon als Bedingung).
- **Fotos der Tester** enthalten Kundendaten (Wohnung, Zählernummer): Datenschutz-Hinweis und Auftragsverarbeitung (Supabase, Anthropic) sind eigene Punkte in [[Rechtliches]], nicht Teil dieser Notiz.

## 4. Arbeitgeber-Frage (offen, für Anwalt/Steuerberater)
> Ich weiß aus dem Vault **nicht**, ob und wo ein Anstellungsverhältnis besteht. Annahme: Die Idee ist neben/aus einer Tätigkeit im Elektrohandwerk entstanden. **Bitte Arbeitsvertrag lesen** (Nebentätigkeit, Wettbewerbsverbot, Geheimhaltung, Erfindungs-/Rechteklauseln).

| Frage | Was ich dazu weiß | Status |
|---|---|---|
| **Wem gehört der Code?** | Programme, die ein Arbeitnehmer **in Wahrnehmung seiner Aufgaben oder nach Anweisung** des Arbeitgebers schafft, darf grundsätzlich der Arbeitgeber nutzen (§ 69b UrhG). Entsteht der Code **privat, in der Freizeit, mit eigenen Mitteln, ohne Bezug zur Arbeitsaufgabe**, spricht viel für dich – wenn du **kein Entwickler** bist, dürfte Software nicht zu den Aufgaben gehören. | ⚖️ prüfen |
| **Wem gehört das Fachwissen/Regelwerk?** | Wissen aus der Berufspraxis ist grundsätzlich dein „Erfahrungswissen“. Heikel: **Betriebsinterne Unterlagen** (Preise, Kundenfälle, interne Checklisten, Schulungsunterlagen des Arbeitgebers) – nicht verwenden. Die Excel-Quellen sind laut Notizen öffentliche Netzbetreiber-Unterlagen (Westnetz-Schulung 09/2025). Prüfen, ob die Schulung **öffentlich** oder nur für Teilnehmer/mit Nutzungsbeschränkung war. | ⚖️ prüfen |
| **Arbeitnehmererfindung (ArbEG)?** | Gilt nur für **patent-/gebrauchsmusterfähige** Erfindungen. Bei reiner Software kaum relevant (siehe Abschnitt 1). | geringes Risiko |
| **Nebentätigkeit / Anzeigepflicht?** | Viele Verträge verlangen Anzeige oder Genehmigung einer **Nebentätigkeit mit Erwerbsabsicht**. Hier ist sie absehbar (App-Abo). Zustimmung **vor** dem ersten Euro einholen. | Vertrag prüfen |
| **Wettbewerbsverbot?** | Während der Anstellung darf man dem Arbeitgeber **keinen Wettbewerb** machen. Kunden des Arbeitgebers sind Elektrobetriebe/Netzbetreiber? Eine App für **andere Elektrobetriebe** ist eher kein Wettbewerb zum Betrieb, kann aber je nach Vertrag/Branche so gewertet werden. Besonders heikel, wenn der Arbeitgeber selbst Zählerschränke bewertet/anbietet oder der Betrieb im Westnetz-Gebiet **Kunden** davon hat. | ⚖️ prüfen |
| **Wo entsteht die Arbeit?** | Entwicklung und Tests **nicht** mit Geräten, Zeit oder Kundendaten des Arbeitgebers. Fotos echter Schränke nur aus **eigenen** Aufträgen bzw. mit Einwilligung, ohne Adresse/Namen/Zählernummer. | beachten |

**Vorschlag:** Erstberatung beim Fachanwalt für Arbeitsrecht (für Verbraucher ist die Erstberatung gesetzlich auf max. **190 € netto** gedeckelt, § 34 RVG – ⚖️ Stand prüfen) mit dieser Tabelle und dem Arbeitsvertrag. Danach ggf. **schriftliche Freigabe** des Arbeitgebers für die Nebentätigkeit. Steuerberater: Gewerbeanmeldung/Kleinunternehmerregelung, Umsatzsteuer – gehört zum Start, nicht zum Schutz.

## 5. Realistischer Schutz: Tempo, Netzwerk, Daten
Rechtlich lässt sich wenig absichern. Was tatsächlich trägt (passt zu [[Mein Vorteil]]):
- **Vorsprung bei der Pflege:** Normen und TAB ändern sich (z. B. neue Westnetz-TAB nach BDEW-Musterwortlaut 2026). Wer das Regelwerk **aktuell und belegt** hält, ist dem Nachbau immer voraus. Kopieren geht, Aktuell-Halten kostet laufend Fachzeit.
- **Netzwerk:** Direktansprache bei Kollegen, Innung, Handwerkskammer ([[Direktansprache]]). Vertrauen im Handwerk lässt sich nicht herunterladen.
- **Daten aus echten Fällen:** Fotos + tatsächliche Entscheidungen verbessern Trefferquote und Fotoerkennung. Die Fall-Datenbank ist **der** Graben, den ein Nachbau nicht hat. Deshalb Fälle sauber erfassen (Einwilligung der Tester, keine Kundendaten) – 20 reale Schränke sind wertvoller als jede Geheimhaltung.
- **Verknüpfung mit Service:** Schulung, Checkliste, Rückfragen beim Netzbetreiber – schwerer kopierbar als eine Regelliste.
- **Name und Auftritt früh besetzen:** Domain, Marke, Handle (siehe Maßnahmenliste).
- **Ehrlich:** Wer die App einmal gesehen hat, kann sie nachbauen. Die Frage ist nicht „Wie verhindere ich Kopien?“, sondern „Bin ich dann schon der Bekannte, Aktuelle, mit den Daten?“. Das ist ein Grund mehr, **zuerst die Gespräche** zu führen.

## 6. Maßnahmenliste (priorisiert)
| # | Maßnahme | Kosten | Aufwand | Wann | Wirkung |
|---|---|---|---|---|---|
| 1 | **Arbeitsvertrag lesen**, Fragen aus Abschnitt 4 notieren; ggf. Erstberatung Fachanwalt; Nebentätigkeit anzeigen | 0 € bzw. bis ~190 € netto ⚖️ | 2–3 h + Termin | **vor dem ersten Euro**, besser vor dem öffentlichen Auftritt | hoch (Eigentum/Kündigungsrisiko) |
| 2 | **Marke prüfen:** DPMAregister-Recherche zu „Zählerklar“ (kostenlos), Klassen 9/42 wählen | 0 € | 1 h | **jetzt** (steht in [[Aufgaben]] schon bei DENIC/DPMA) | hoch, billig |
| 3 | **Marke anmelden** (Wortmarke, online) | ca. 290 € ⚖️ | 1 h | nach positiver Recherche, **vor Flyer/Instagram/Landingpage live** | mittel–hoch |
| 4 | **Tester-Vereinbarung** (Mini-NDA + „bitte nicht weitergeben“ per Nachricht bestätigen lassen) | 0 € + ggf. Anwaltsprüfung | 1–2 h | **vor dem Mittesten** | mittel |
| 5 | **Zwischenschutz Hosting:** App-Adresse nicht öffentlich bewerben, unauffällige URL, `noindex` (Meta/Header), Source Maps aus lassen, Zugangscode ≥ 20 Zeichen | 0 € | 1 h Code | beim ersten Netlify-Deploy | gering–mittel (Kosmetik) |
| 6 | **Nutzungsbedingungen** in der App (kein Kopieren/Reverse Engineering, Haftung) | 0 € + ggf. Prüfung | 2 h | vor Betrieb mit Kollegen, zusammen mit [[Rechtliches]] | mittel |
| 7 | **Login statt Zugangscode** (Konto je Tester, sperrbar) | Supabase Free Tier | Code | vor Kollegen-Test / Go | hoch (Voraussetzung für 8) |
| 8 | **Regelwerk serverseitig** (`POST /bewerte`) + Rate-Limit je Konto | 0 € | Code, 1 Tag | **nach Go**, vor öffentlichem Launch mit Zahlung | mittel–hoch, nur mit 7 |
| 9 | **Entstehung belegen:** Git-Verlauf nicht umschreiben, Excel-Mappe und Vault-Notizen mit Datum aufbewahren | 0 € | – | laufend | gering, aber billig |
| 10 | Patent/Gebrauchsmuster | – | – | **nicht verfolgen** | – |

## Offene Fragen (Anwalt/Steuerberater)
- [ ] ⚖️ Arbeitsvertrag: Nebentätigkeit, Wettbewerbsverbot, Geheimhaltung, Rechte an Arbeitsergebnissen
- [ ] ⚖️ Westnetz-Schulung (09/2025) und weitere Quellen: Nutzungsbedingungen, darf das Regelwerk darauf aufbauen?
- [ ] ⚖️ Tester-Vereinbarung und Nutzungsbedingungen: Vorlage prüfen
- [ ] ⚖️ Geschäftsgeheimnisschutz des Regelwerks: Was zählt als „angemessene Maßnahme“ bei Testern?
- [ ] Steuerberater: Gewerbeanmeldung, Kleinunternehmerregelung
