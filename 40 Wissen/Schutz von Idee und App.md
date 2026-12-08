---
typ: wissen
projekt: "[[Zählerschrank-Check]]"
erstellt: 2026-12-08
status: entwurf – keine Rechtsberatung, offene Punkte vom Anwalt prüfen lassen
---
# Schutz von Idee und App („Zählerklar“)

> **Analyse, keine Rechtsberatung.** Alles mit ⚖️ ist unsicher und gehört vor einer Entscheidung zu einem Anwalt (Fachanwalt für IT-/Urheberrecht bzw. Arbeitsrecht). Kosten sind Richtwerte, Stand nach meinem Wissen, vor Nutzung prüfen.

**Kurzfassung:** Die *Idee* ist nicht schützbar. Code, Name und – mit Mühe – das Regelwerk lassen sich schützen. Das Regelwerk liegt aber heute **unverschlüsselt im Browser jedes Nutzers** (siehe Abschnitt 2). Der realistische Schutz ist Tempo, Netzwerk und echte Falldaten. Die teuren Schutzrechte (Patent) lohnen sich jetzt nicht. Billig und sinnvoll: Name sichern, NDA/Nutzungsbedingungen, Regelwerk serverseitig, und die Arbeitgeber-Frage klären.

## 1. Was ist in Deutschland überhaupt schützbar?
| Gegenstand | Schutz | Was es bringt | Kosten / Aufwand | Einschätzung |
|---|---|---|---|---|
| **Idee** („Foto → Zählerschrank-Einordnung“) | keiner. Ideen und Konzepte sind frei | – | – | Wer sie hört, darf sie bauen. Deshalb nicht öffentlich ausbreiten, was nicht nötig ist |
| **Code** | Urheberrecht für Computerprogramme (§§ 69a ff. UrhG), entsteht automatisch | Verbietet Kopieren/Abwandeln *meines* Codes, nicht die Idee oder Funktionsweise | 0 € | Gut gegen 1:1-Klau, wirkungslos gegen Nachbau mit eigenem Code |
| **Name „Zählerklar“** | Marke (DPMA) oder Werktitel; Prüfung → [[ADR-0006 Produktname Zählerklar]] | Verbietet verwechslungsfähige Namen anderer | DPMA online ca. 290 € für bis zu 3 Klassen, Schutz 10 Jahre, verlängerbar; Recherche vorab nötig, ⚖️ Anwalt optional | **Wichtigstes billiges Schutzrecht.** Erst nach Namensprüfung (DENIC, DPMA-Recherche) anmelden. „Zähler…“ ist beschreibend, Schutzfähigkeit ⚖️ prüfen |
| **Regelwerk R01–R26 (Know-how)** | Geschäftsgeheimnisgesetz (GeschGehG) | Schutz nur, wenn es **geheim ist, wirtschaftlichen Wert hat und „angemessenen Geheimhaltungsmaßnahmen“ unterliegt** (§ 2 Nr. 1) | NDA, technische Maßnahmen, Zugriffsregeln | Aktuell schwach: Es liegt offen im ausgelieferten App-Bundle (Abschnitt 2), zudem stammt es aus öffentlichen Quellen (TAB, BDEW-Musterwortlaut, Westnetz-Schulung). Schutzwürdig ist die *Aufbereitung und Verknüpfung*, nicht die Normen ⚖️ |
| **Regelwerk/Datensammlung als Datenbank** | Datenbankschutz (§§ 87a ff. UrhG) | Schutz vor Entnahme wesentlicher Teile | – | Setzt wesentliche Investition voraus; bei 26 Regeln fraglich ⚖️ |
| **Falldaten (Fotos, Entscheidungen)** | faktischer Schutz, ggf. GeschGehG; Datenschutz (DSGVO) gilt für Personenbezug | Das eigentliche, schwer kopierbare Gut über Zeit | Speicherung ohnehin vorhanden | Wertvoll, aber nur wenn es *echte* Fälle gibt (aktuell 0, siehe [[Validierung & Go-No-Go]]). Fotos ohne Adresse/Namen/Zählernummer halten, sonst DSGVO-Last |
| **Patent / Gebrauchsmuster** | Software „als solche“ ist ausgeschlossen (§ 1 Abs. 3 PatG, § 1 Abs. 3 GebrMG); nur bei technischem Effekt | – | Patent mehrere tausend € mit Anwalt, Jahre | **Nicht empfohlen.** Regelbasierte Auswertung von Bauteilen ist eher „Geschäftsmethode/Wissensverarbeitung“; Aufwand und Neuheitsschaden durch Veröffentlichung stehen in keinem Verhältnis ⚖️ |
| **Logo / Design** | Urheberrecht, ggf. Geschmacksmuster (eingetragenes Design) | Schutz des Aussehens | Design ab ca. 70 € | später, nach Name und Marke |

**Wichtig:** Ein Anwalt für das Gesamtpaket kostet Geld, das vor der Validierung nicht eingeplant ist. Reihenfolge deshalb nach Nutzen/Kosten (Abschnitt 6).

## 2. Technischer Befund: das Regelwerk liegt im Browser
Geprüft im Code (`zaehlerschrank-check`):
- `web/src/regeln.json` (ca. 14 KB: Regel-ID, Name, **Bedingung, Maßnahme, Stufe, Fundstelle, Geltung, Status**) wird in `web/src/regelwerk.ts` per `import` gebaut.
- `web/src/regelwerk.ts` enthält die **Auswertelogik** (`ausgeloesteRegeln`, `bewerte`); `main.ts` ruft sie direkt im Browser auf.
- Beides landet im JavaScript-Bundle (`vite build`), das **jeder Besucher der App herunterladen kann**. Das gilt für jede ausgelieferte Version, auch für den Demo-Build (`build:demo`, Artifact).
- Die Edge Function (`supabase/functions/api/index.ts`) macht nur Fotoanalyse, Fälle und Warteliste – das Regelwerk selbst wertet sie nicht aus.
- Der Zugangscode (`APP_CODE`) schützt nur die Backend-Routen, **nicht** die ausgelieferte Webseite. Wer die App-URL kennt, bekommt das Bundle auch ohne Code.

**Bewertung:**
| Risiko | Einschätzung |
|---|---|
| Kopie des Regelwerks durch Tester/Kollegen/Konkurrenten | **hoch möglich, trivial** (Browser-Entwicklertools, „Quelltext“ ansehen, nichts Besonderes nötig) |
| Schaden | mittel: Die Normen selbst sind öffentlich, der Wert liegt in Aufbereitung + Fundstellen + Entscheidungslogik. Kopierbar ist das aber komplett |
| Rechtlicher Schutz dadurch | **geschwächt:** Wer ein Geheimnis ungeschützt ausliefert, hat kaum „angemessene Geheimhaltungsmaßnahmen“ getroffen; zudem erlaubt § 3 GeschGehG grundsätzlich das Beobachten/Untersuchen öffentlich zugänglicher Produkte (Reverse Engineering), **sofern keine vertragliche Beschränkung besteht** ⚖️ |
| Minderung durch Obfuskation (Minify) | kaum, nur Zeitgewinn |

**Lösungsskizze: Regelauswertung serverseitig** (eigene Code-Aufgabe, siehe Abschnitt 6):
1. Neue Route `POST /bewerte` in der Edge Function: Eingaben (Schrank-Felder + Vorhaben) rein, **Ergebnis** raus (Ampel, ausgelöste Maßnahmen mit Fundstelle, „Vor Ort klären“, Hinweise, Messkonzept).
2. `regelwerk.ts` und `regeln.json` ziehen in den Server (z. B. `supabase/functions/_shared/`, Deno kann TypeScript direkt importieren). Die App bekommt nur noch Typen und die Ergebnisstruktur.
3. Die vorhandenen Tests (`regelwerk.test.ts`, 13 Tests) laufen weiter, weil die Logik als Modul bestehen bleibt – nur der Importpfad ändert sich; zusätzlich ein Test gegen die Route.
4. Abgleich Build: Im `dist/` darf `regeln.json` nicht mehr vorkommen (einfacher Prüfschritt: `grep` nach einer typischen Regelformulierung im Build).

**Grenzen der Lösung (ehrlich):**
- Wer mit Zugangscode Hunderte Probeanfragen schickt, kann das Regelwerk **durch Ausprobieren rekonstruieren** (Black-Box-Abfrage). Das erschwert, verhindert es nicht. Gegenmittel: Login statt gemeinsamem Code, Rate-Limit je Nutzer, Nutzungsbedingungen gegen systematisches Auslesen (Abschnitt 3).
- **Fundstellen sind Teil des Nutzens:** Der Nutzer sieht pro Ergebnis die ausgelösten Regeln. Ein einzelner Fall verrät nur diese, nicht das ganze Regelwerk. Nicht mehr ausliefern als nötig, z. B. die Bedingungsformulierung nicht zurückgeben, nur Maßnahme und Fundstelle.
- Nebenwirkung: **Ergebnis braucht Verbindung.** Der Funkloch-Schutz aus dem Review (Fälle lokal gespeichert, später nachgesendet) betrifft heute nur das Speichern; die Bewertung wäre nach der Umstellung online-pflichtig. Für Baustellen mit schlechtem Empfang abwägen (Offline-Modus ist ohnehin „erst nach Go“ in [[App & Technik]]).
- Zusatzkosten: je Bewertung ein Funktionsaufruf, im Free Tier unkritisch; Latenz minimal.
- **Zeitpunkt:** Vor Weitergabe an fremde Tester ist die Umstellung wünschenswert, aber kein Muss, solange die App nicht öffentlich liegt (Netlify noch nicht eingerichtet) und die Tester unter NDA stehen. **Spätestens vor dem Öffentlichstellen der App.**

## 3. Verträge und Zugang
| Baustein | Inhalt | Kosten/Aufwand |
|---|---|---|
| **NDA für Tester/Kollegen** | Zweck begrenzt (nur Testen), keine Weitergabe von Zugang, Screenshots, Regelwerk; **keine Vervielfältigung/Reverse Engineering**; Rückgabe/Löschung; Vertragsstrafe optional; Laufzeit (z. B. 3–5 Jahre); Ausnahme für öffentlich bekannte Normen. Einseitig, 1–2 Seiten | Vorlage lässt sich selbst entwerfen, **Endfassung vom Anwalt ⚖️**; sinnvoll vor der ersten Weitergabe an Tester (4 warten laut [[Aufgaben]]) |
| **Nutzungsbedingungen (AGB der App)** | Nutzungsrecht nur zur eigenen Berufsausübung; **kein Auslesen, Kopieren, Reverse Engineering**, keine Weitergabe von Zugang, kein automatisiertes Abfragen; Haftungsbegrenzung (Ersteinschätzung, Prüfung durch Elektrofachkraft nötig); Kündigung/Sperre bei Verstoß | Entwurf möglich, **Prüfung vom Anwalt ⚖️** (AGB-Recht, B2B). Gehört zu [[Rechtliches]] |
| **Zugang nur mit Login** | Pro Nutzer ein Konto (Supabase Auth), Zugang sperrbar, Nutzung nachvollziehbar; statt gemeinsamem `APP_CODE`. Hängt mit „Login statt Zugangscode“ in „Irgendwann“ zusammen, siehe [[ADR-0004 Backend Supabase Frankfurt, Hosting Netlify]] | Code-Aufwand mittel (etwa 1–2 Tage); Ziel: *vor* Weitergabe an viele |
| **Zugangsdaten/Secrets** | `APP_CODE` ≥ 20 Zeichen, nie im Vault oder in Chats | 0 € |
| **Mitwirkende/Freelancer** | Falls später jemand mitentwickelt: Nutzungsrechtsübertragung und Geheimhaltung schriftlich | bei Bedarf ⚖️ |

## 4. Arbeitgeber-Frage (offen, vor Weitergabe klären)
> Wem gehört die Idee und der Code, wenn ich im Rahmen einer Anstellung im Elektrohandwerk darauf gekommen bin und das Fachwissen daraus stammt? **Ich kenne den Arbeitsvertrag nicht und weiß nicht, ob ein Angestelltenverhältnis besteht** (aus dem Vault nicht ersichtlich: der Profilbogen [[Mein Vorteil]] nennt „Elektrohandwerk“, aber keinen Arbeitgeber). Alles Folgende gilt nur, falls es einen gibt.

Punkte zum Klären – **alle ⚖️ Anwalt (Arbeitsrecht) bzw. Arbeitsvertrag lesen**:
1. **Software von Arbeitnehmern (§ 69b UrhG):** Programme, die ein Arbeitnehmer *in Wahrnehmung seiner Aufgaben oder nach Weisung des Arbeitgebers* schreibt, nutzt grundsätzlich der Arbeitgeber. Bei einem Elektriker als Monteur gehört Programmieren nicht zu den Aufgaben, die Gefahr ist daher eher gering – bei Mischtätigkeit (Arbeitsvorbereitung, Aufmaß, Digitalisierung im Betrieb) höher.
2. **Arbeitnehmererfindung (ArbnErfG):** gilt für patent- oder gebrauchsmusterfähige Erfindungen (bei Software meist nicht), unterscheidet Diensterfindung/freie Erfindung mit Meldepflicht. Wahrscheinlich wenig relevant, aber im Vertrag nachsehen.
3. **Nebentätigkeit:** Viele Verträge verlangen Anzeige oder Genehmigung einer Nebentätigkeit. Ohne Genehmigung kann das ein Abmahnungsgrund sein, auch wenn die Tätigkeit selbst erlaubt wäre.
4. **Wettbewerbsverbot:** Während des Arbeitsverhältnisses darf man dem Arbeitgeber in dessen Geschäftsfeld keine Konkurrenz machen (für Angestellte allgemein, für Handlungsgehilfen § 60 HGB). Ein Werkzeug *für* Elektrobetriebe ist kein direkter Wettbewerb, kann aber bei Betrieben des Arbeitgebers oder bei Kundenabwerbung kritisch werden.
5. **Betriebsgeheimnisse/Kundendaten des Arbeitgebers:** Fotos von Kundenschränken aus dem Dienst, Unterlagen und Preise des Arbeitgebers **nicht** für das Produkt nutzen. Auch Fotos von Baustellen nur mit Genehmigung/anonymisiert. Das Regelwerk aus öffentlichen Quellen (TAB, Schulung) ist unproblematischer.
6. **Zeit und Arbeitsmittel:** Entwicklung außerhalb der Arbeitszeit, ohne Firmen-Laptop, -Handy, -Netz – sauber trennen und dokumentieren (Datum, Zeit in Commits ist vorhanden).

**Maßnahmen:** Arbeitsvertrag und Tarif/Betriebsvereinbarung auf Nebentätigkeit, Erfindungen, Wettbewerb lesen; im Zweifel kurze Erstberatung (Rechtsanwalt Arbeitsrecht/ Gewerkschaft/Innung, oft günstig bis kostenlos für Mitglieder), eventuell schriftliche Freigabe des Arbeitgebers einholen. Das kann zeitgleich zu den Kollegengesprächen laufen, aber **vor** erster Zahlung/Verkauf erledigt sein.

## 5. Realistischer Schutz: Tempo, Netzwerk, Daten
Der stärkste Schutz ist hier nicht rechtlich:
- **Vorsprung:** Fachwissen + fertiges Regelwerk + lauffähiger Prototyp. Ein Nachbauer braucht Fachwissen *und* Entwickler. Das ist ein echter Graben, wenn man ihn nutzt (siehe Score „Vorsprung 5“ in [[Zählerschrank-Check]]). Er hält nur, solange man schneller liefert.
- **Netzwerk:** Direktansprache, Innung, Kollegen ([[Direktansprache]]). Vertrauen gegenüber Handwerkern ist schwer zu kopieren.
- **Falldaten:** Jeder echte Fall mit „tatsächlicher Entscheidung“ verbessert Trefferquote und Fotoerkennung. **Der Graben entsteht erst mit Nutzung** (heute 0 Fälle).
- **Aktualität:** Netzbetreiber-Regeln ändern sich (neue Westnetz-TAB, BDEW 2026). Wer pflegt, hat die bessere Version; ein kopierter Stand veraltet.
- **Marke und Gesicht:** Name, Gesicht der Gründerperson im Handwerk, Empfehlung.
- **Nicht** in Panik geraten: Wenn niemand zahlt, ist ein geschützter Code wertlos. Schutzmaßnahmen dürfen die Validierung nicht verdrängen. Das passt zur Regel „Erst verkaufen, dann bauen“ in [[Ideen-System]] und zur Mahnung im [[2026-10-02 Ideen-Check]].

## 6. Priorisierte Maßnahmenliste
| Prio | Maßnahme | Kosten | Aufwand | Wann |
|---|---|---|---|---|
| 1 | **Arbeitgeber-Frage klären** (Vertrag lesen, ggf. Erstberatung/Freigabe) | 0–200 € | 1–2 h lesen, evtl. 1 Termin | jetzt, vor erster Zahlung |
| 2 | **Namen sichern:** `zaehlerklar.de` (DENIC), DPMA-Recherche, Handle; danach Markenanmeldung | Domain ~1–10 €/Jahr, Marke ~290 € | 1–2 h, dann Anmeldung | kurz vor Öffentlichkeit (Instagram/Flyer) |
| 3 | **NDA-Entwurf für die 4 Tester** | 0 € Entwurf, Prüfung ⚖️ | 1–2 h | vor der ersten Weitergabe des Zugangs |
| 4 | **Zugang eng halten** bis zum Login: langer `APP_CODE`, App nicht öffentlich verlinken, nur an NDA-Tester | 0 € | 15 min | mit Secrets-Einrichtung |
| 5 | **Regelwerk serverseitig** (Code, siehe Abschnitt 2) | 0 € | 1–2 Tage | vor Öffentlichkeit bzw. Weitergabe an fremde Tester |
| 6 | **Login statt Zugangscode + Rate-Limit** | 0 € (Supabase Auth Free Tier) | 1–2 Tage | vor Kollegen-Test im größeren Kreis |
| 7 | **Nutzungsbedingungen** (Reverse-Engineering-Verbot, Haftung, Zugang) | Anwaltsprüfung ⚖️, grob 200–800 € | Entwurf 2–3 h | vor erstem zahlenden Kunden, zusammen mit [[Rechtliches]] |
| 8 | **Urheberrecht dokumentieren:** Copyright-Vermerk, Commit-Historie, Datum (Git) | 0 € | 15 min | sofort/nebenbei |
| 9 | Marke erweitern (Logo), Design | ab ~70 € | – | nach Go |
| – | Patent | 5-stellig mit Anwalt | – | **nicht verfolgen** |

## Unsicher / offen für Anwalt
- Schutzfähigkeit „Zählerklar“ als Marke (beschreibender Anklang) und Kollisionen.
- Ob das Regelwerk überhaupt als Geschäftsgeheimnis zählt, wenn es aus öffentlichen Normen und Schulungsunterlagen abgeleitet ist, und wie weit § 3 GeschGehG (Reverse Engineering) bei einer Web-App mit AGB trägt.
- Arbeitgeber-Fragen (Abschnitt 4).
- Wirksamkeit von Vertragsstrafen im NDA/AGB (B2B, AGB-Kontrolle).
- Falls Fotos echter Kundenanlagen gespeichert werden: Datenschutz (Einwilligung, Personenbezug) → [[Rechtliches]].
