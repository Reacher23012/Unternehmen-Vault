---
typ: session
datum: 2026-11-29
---
# 2026-11-29 Nachtschicht

**Ziel:** Das Schutzkonzept „Idee und App vor Diebstahl schützen“ für [[Zählerschrank-Check]] als Wissensnotiz schreiben und daraus Aufgaben ableiten (nur Vault, kein Code geändert).

**Ergebnis:**
- Neue Notiz [[Schutz von Idee und App]]: was in Deutschland schützbar ist (Idee nein, Code/Name ja, Regelwerk nur als Geschäftsgeheimnis mit Maßnahmen), technischer Befund, Verträge, Arbeitgeber-Frage, Schutz durch Tempo, priorisierte Maßnahmen, Fragenliste für den Anwalt.
- **Befund:** `web/src/regeln.json` wird über `regelwerk.ts` ins App-Bundle gebaut; bei öffentlichem Hosting läge das ganze Regelwerk offen. Lösung skizziert: Auswertung in die Edge Function.
- Fünf neue Aufgaben unter „Als Nächstes“ in [[Aufgaben]], darunter die Code-Aufgabe „Regelwerk serverseitig“ für eine spätere Nachtschicht. Projektnotiz [[Zählerschrank-Check]] ergänzt.
- PR: https://github.com/Reacher23012/Unternehmen-Vault/pull/56
- Kein Code-PR, weil die Aufgabe bewusst nur den Vault betraf.
- Annahme: ob du angestellt oder selbstständig bist, steht nirgends im Vault; die Notiz behandelt beide Fälle als offen.

**Offen:**
1. Arbeitsvertrag lesen (1 h) und Ergebnis in die Notiz eintragen; das ist der Punkt, der die ganze Richtung kippen könnte.
2. Notiz gegenlesen, besonders Abschnitt 1 und 4. Rechtsaussagen sind nicht geprüft.
3. Die Aufgabe „Regelwerk serverseitig“ vor dem Netlify-Livegang einplanen. Abwägung Offline/Funkloch nach den Gesprächen entscheiden.
4. Weiter mit Vorrang: die Gespräche mit Kollegen ([[Gesprächsleitfaden]]). Schutz ersetzt keine Validierung.
5. PR mergen, danach `git pull`, dann in [[Aufgaben]] abhaken.
