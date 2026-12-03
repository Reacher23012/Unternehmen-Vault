---
typ: session
datum: 2026-12-03
---
# 2026-12-03 Nachtschicht

**Ziel:** Schutzkonzept „Idee und App vor Diebstahl schützen“ als Wissensnotiz schreiben (nur Vault, kein Code geändert).

**Ergebnis:** [[Schutz von Idee und App]] angelegt: schützbare Gegenstände in Deutschland, Rechtsstand mit ⚖️-Markierung, Verträge, Arbeitgeber-Frage, Schutz durch Tempo, priorisierte Maßnahmenliste. Technischer Befund im Code geprüft: `regeln.json` und `ausgeloesteRegeln` liegen im Browser-Bundle, die Edge Function wertet keine Regeln aus. Ungefährlich, solange die App nicht öffentlich liegt, danach hohes Kopierrisiko. Daraus 6 Aufgaben unter „Als Nächstes“ in [[Aufgaben]], darunter die Code-Aufgabe „Regelwerk serverseitig“ als eigene Zeile. Pull Request: https://github.com/Reacher23012/Unternehmen-Vault/pull/59. Code-Repo unverändert, kein Code-PR.

**Annahmen:** Gebühren (DPMA ca. 290 €, Anwalts-Erstberatung 100–300 €) und Paragrafen sind aus dem Gedächtnis, nicht recherchiert → vor Entscheidung prüfen. Die Analyse nimmt an, dass der Nutzer angestellt ist (laut Aufgabentext); falls nicht, entfällt Abschnitt 4 weitgehend.

**Offen (für dich):**
1. Arbeitsvertrag lesen und Anwaltstermin zur Arbeitgeber-Frage vereinbaren, bevor Kollegen testen.
2. Gebaute App bis zur serverseitigen Auswertung nicht öffentlich hosten und keine Bundle-Dateien weitergeben.
3. Kurz-NDA für die Tester entwerfen.
4. Wichtiger als Schutz bleibt die Validierung: Gespräche mit Kollegen → [[Validierung & Go-No-Go]].
5. Neue Code-Aufgaben können von einer späteren Nachtschicht übernommen werden.

Zurück zu [[Zählerschrank-Check]].
