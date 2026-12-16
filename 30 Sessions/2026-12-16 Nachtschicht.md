---
typ: session
datum: 2026-12-16
projekt: "[[Zählerschrank-Check]]"
---
# 2026-12-16 Nachtschicht

## Ziel
Schutzkonzept „Idee und App vor Diebstahl schützen“ als Wissensnotiz schreiben (nur Vault, kein Code geändert).

## Ergebnis
- Neue Notiz [[Schutz von Idee und App]]: Schutzmöglichkeiten in Deutschland, technischer Befund, Verträge, Arbeitgeber-Frage, priorisierte Maßnahmenliste. PR: https://github.com/Reacher23012/Unternehmen-Vault/pull/71.
- **Befund:** `web/src/regeln.json` und die komplette Logik in `web/src/regelwerk.ts` landen im App-Bundle; die Auswertung läuft im Browser. Bei öffentlicher Auslieferung läge das ganze Regelwerk offen. Lösung skizziert: Auswertung in die Edge Function (`POST /bewerte`).
- In [[Aufgaben]] vier neue Zeilen unter „Als Nächstes“ (u. a. „Code: Regelwerk serverseitig“ als eigene Zeile für eine spätere Nachtschicht).
- Kein Code-Repo-PR: Die Aufgabe war reine Vault-Arbeit, der Code wurde nicht verändert.
- Annahmen: Kostenangaben (Marke ca. 290 €, Erstberatung) sind Richtwerte aus allgemeinem Wissen und müssen geprüft werden; Rechtliches ist als „Anwalt prüfen“ markiert.

## Offen
1. Beide GitHub-Repos auf „privat“ prüfen (10 Minuten).
2. Notiz lesen, v. a. Abschnitt 4 (Arbeitgeber-Frage) und die Sammelliste „Fragen für den Anwalt“; Erstberatung planen.
3. Vor Kollegen-Test mit Fremd-Zugang: Regelwerk serverseitig + Login pro Person (siehe [[Aufgaben]]).
4. Weiter Vorrang: Gespräche mit Kollegen. Die Frist 09.10. in „Jetzt“ ist verstrichen; Stand der Gespräche bitte in [[Validierung & Go-No-Go]] nachtragen. Die Nachtschicht kann das nicht erledigen.
