---
typ: session
datum: 2026-12-05
---
# 2026-12-05 Nachtschicht

**Ziel:** Schutzkonzept „Idee und App vor Diebstahl schützen“ für [[Zählerschrank-Check]] als Wissensnotiz erstellen (nur Vault, kein Code geändert).

**Ergebnis:** [[Schutz von Idee und App]] mit den 6 geforderten Teilen. Kernaussagen:
- Idee nicht schützbar; Code (Urheberrecht) und Name (DPMA-Marke) schon; Regelwerk als Geschäftsgeheimnis nur schwach und nur mit gelebten Geheimhaltungsmaßnahmen; Patent nicht verfolgen.
- **Technischer Befund bestätigt:** `web/src/regeln.json` wird über `web/src/regelwerk.ts` ins Bundle gebaut, das Regelwerk liegt im Klartext beim Nutzer. Lösung skizziert: Auswertung in die Edge Function.
- Arbeitgeber-Frage als offene Frage für den Anwalt markiert.
- In [[Aufgaben]] vier neue Zeilen unter „Als Nächstes“ angelegt (u. a. Code-Aufgabe „Regelwerk serverseitig“ für eine spätere Nachtschicht).
- Code-PR: keiner (Aufgabe war ausdrücklich nur Vault).

**Annahmen:** Nutzer ist angestellt (Vertrag unbekannt); Gebührenangaben aus dem Gedächtnis, nicht online geprüft; Sichtbarkeit des Code-Repos nicht geprüft.

**Offen (für dich):**
1. Arbeitsvertrag lesen, Erstberatung zur Arbeitgeber-Frage.
2. NDA für die Tester vorbereiten, **bevor** der Zugangscode weitergegeben wird.
3. Prüfen, ob das Code-Repo privat ist.
4. Weiter mit Vorrang: die 5 Gespräche ([[Validierung & Go-No-Go]]). Hinweis: Alle „Jetzt“-Punkte bleiben Infrastruktur/Termine; der Schutz-Teil sollte die Gespräche nicht verdrängen.
