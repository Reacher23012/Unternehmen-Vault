---
typ: session
datum: 2026-12-08
projekt: "[[Zählerschrank-Check]]"
---
# 2026-12-08 Nachtschicht

## Ziel
Schutzkonzept „Idee und App vor Diebstahl schützen“ als Wissensnotiz schreiben (nur Vault, kein Code geändert).

## Ergebnis
- Neue Notiz [[Schutz von Idee und App]]: Schutzmöglichkeiten in Deutschland, technischer Befund, Verträge, Arbeitgeber-Frage, Schutz durch Tempo, priorisierte Maßnahmenliste.
- **Befund:** `web/src/regeln.json` und die Auswertelogik `web/src/regelwerk.ts` stehen im ausgelieferten App-Bundle, das ganze Regelwerk R01–R26 ist im Browser lesbar. Lösungsskizze: Auswertung per `POST /bewerte` in die Edge Function.
- Drei neue Aufgaben unter „Als Nächstes“ in [[Aufgaben]] (Arbeitgeber-Frage, Code „Regelwerk serverseitig“, NDA/Nutzungsbedingungen-Entwurf).
- Vault-PR: https://github.com/Reacher23012/Unternehmen-Vault/pull/64

Annahmen: Ob ein Arbeitsverhältnis besteht, ist aus dem Vault nicht ersichtlich, daher als bedingte offene Frage behandelt. Kostenangaben (z. B. DPMA ca. 290 €) sind Richtwerte aus meinem Wissen und vor Nutzung zu prüfen. Keine Rechtsberatung.

## Offen
1. Notiz lesen, Ungenaues korrigieren; unsichere Punkte (⚖️) bei einer Erstberatung abklären.
2. Arbeitsvertrag auf Nebentätigkeit, Erfindungen, Wettbewerb prüfen.
3. Entscheiden, ob „Regelwerk serverseitig“ vor der Weitergabe an die 4 Tester oder erst vor der Veröffentlichung gebaut wird (Empfehlung: NDA reicht für die Tester, Umbau vor Netlify-Livegang). Das ist eine Code-Aufgabe, die eine spätere Nachtschicht übernehmen kann.
4. Vorrang bleibt: Gespräche mit Kollegen ([[Validierung & Go-No-Go]]).
