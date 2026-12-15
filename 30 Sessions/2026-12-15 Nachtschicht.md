---
typ: session
datum: 2026-12-15
projekt: "[[Zählerschrank-Check]]"
---
# 2026-12-15 Nachtschicht

**Ziel:** Aufgabe „Schutzkonzept – Idee und App vor Diebstahl schützen“ aus [[Aufgaben]] umsetzen (nur Vault, kein Code geändert).

## Ergebnis
- Neue Notiz [[Schutz von Idee und App]] mit: Schutzmöglichkeiten in Deutschland, technischem Befund, Verträgen, Arbeitgeber-Frage, Schutz durch Tempo, priorisierter Maßnahmenliste.
- **Befund:** Das gesamte Regelwerk (`regeln.json` + Logik in `regelwerk.ts`) wird im Browser ausgewertet und liegt damit im App-Bundle. Lösung skizziert: Auswertung in die Edge Function (`POST /bewerte`).
- Vier neue Zeilen unter „Als Nächstes“ in [[Aufgaben]], darunter die Code-Aufgabe „Regelwerk serverseitig“ für eine spätere Nachtschicht.
- PR: https://github.com/Reacher23012/Unternehmen-Vault/pull/70
- Annahmen: Der Befund beruht auf den Quellcode-Importen, ein Build wurde dafür nicht untersucht. Paragrafen und Gebühren stammen aus dem Gedächtnis und sind als „prüfen“ markiert. Die erste „Jetzt“-Aufgabe (Gespräche) braucht echte Gespräche und blieb unangetastet.

## Offen
1. PR prüfen und mergen, dann hier `git pull`; danach die Aufgabe in [[Aufgaben]] abhaken.
2. **Arbeitsvertrag lesen** (Nebentätigkeit, Wettbewerb, Rechte an Software) und Anwalt-Erstberatung buchen – vor dem ersten Verkauf.
3. Weiter Vorrang: die 5 Gespräche mit Kollegen ([[Gesprächsleitfaden]]); Schutzmaßnahmen dürfen die Validierung nicht verdrängen.
4. Entscheiden, ob die Code-Aufgabe „Regelwerk serverseitig“ als nächste Nachtschicht laufen soll (sie steht in „Als Nächstes“).
