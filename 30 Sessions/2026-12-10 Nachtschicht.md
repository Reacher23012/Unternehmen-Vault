---
typ: session
datum: 2026-12-10
---
# Nachtschicht 2026-12-10

**Ziel:** Schutzkonzept „Idee und App vor Diebstahl schützen“ für [[Zählerschrank-Check]] als Wissensnotiz erarbeiten (nur Vault, kein Code geändert).

**Ergebnis:** [[Schutz von Idee und App]] geschrieben. PR: https://github.com/Reacher23012/Unternehmen-Vault/pull/65
- Schützbar sind Code (Urheberrecht), Name (Marke) und mit Einschränkungen das Regelwerk als Know-how; die Idee selbst nicht.
- **Technischer Befund:** `regeln.json` und `regelwerk.ts` stecken im öffentlichen Bundle, der Zugangscode schützt nur die API. Lösung skizziert (serverseitige Auswertung, Route `/bewerte`), als Code-Aufgabe in [[Aufgaben]] angelegt, damit eine spätere Nachtschicht sie umsetzen kann.
- Vier neue Zeilen unter „Als Nächstes“: Regelwerk serverseitig, Arbeitsvertrag prüfen, NDA/Nutzungsbedingungen, Login + Rate-Limit.
- Annahmen: Gebühren und Paragrafen stammen aus dem Modellgedächtnis und sind als „prüfen / ⚖ Anwalt“ markiert. Die Aufgabe in „Jetzt“ ist noch nicht abgehakt (erst nach Merge).

**Offen (für dich):**
1. PR prüfen und mergen, dann Aufgabe abhaken.
2. **Arbeitsvertrag lesen** (Nebentätigkeit/Wettbewerb) und klären, ob eine Freigabe nötig ist; Erstberatung beim Anwalt.
3. Weiter Vorrang: die gemessenen Gespräche ([[Validierung & Go-No-Go]]); Code-Absicherung erst vor dem Livegang.
4. Nicht erledigt, weil Zugangsdaten/Gespräche nötig: Anthropic-Schlüssel + `APP_CODE`, Netlify, Domain, E-Mail, WhatsApp/Gruppen-Posts.
