---
typ: session
datum: 2026-12-11
---
# Nachtschicht 11.12.2026

**Ziel:** Schutzkonzept „Idee und App vor Diebstahl schützen“ als Vault-Notiz erarbeiten (einzige Aufgabe ohne Zugangsdaten, Gespräche oder Deployment).

**Ergebnis:**
- Neue Notiz [[Schutz von Idee und App]]: Schutzmöglichkeiten in Deutschland, technischer Befund, Verträge, Arbeitgeber-Frage, Maßnahmenliste mit Kosten.
- **Befund im Code:** `web/src/regeln.json` wird über `regelwerk.ts` ins öffentliche Bundle gebaut, `bewerte()` läuft im Browser, die Edge Function wertet keine Regeln aus. Das Regelwerk ist damit nicht geheim. Lösungsskizze: serverseitige Auswertung.
- [[Aufgaben]]: 6 Folgeaufgaben unter „Als Nächstes“ angelegt, darunter die Code-Aufgabe „Regelwerk serverseitig“. Ursprungsaufgabe nicht abgehakt (erst nach Merge).
- [[Zählerschrank-Check]]: Stand ergänzt.
- Code-Repo nicht geändert (Vorgabe „nur Vault“), daher kein Code-PR. Vault-PR: siehe PR zum Zweig `nachtschicht/2026-12-11`.
- Annahmen: Ob ein Arbeitsverhältnis besteht, ist im Vault unbekannt; Gebühren/Paragrafen nicht gegen aktuelle Quellen geprüft (kein Zugriff), als „Stand prüfen“ bzw. 🔶 markiert.

**Offen (für dich):**
1. Notiz lesen, Annahmen korrigieren, PR mergen, dann die Ursprungsaufgabe abhaken.
2. **Wichtiger als alles hier:** Die „Jetzt“-Gespräche mit Kollegen (Frist war 09.10.) sind laut Vault weiter nicht eingetragen – [[Validierung & Go-No-Go]].
3. Arbeitsvertrag prüfen, Anwalts-Erstberatung vereinbaren.
4. Vor dem Mittesten: NDA, `APP_CODE` und API-Schlüssel setzen; die Code-Aufgabe „Regelwerk serverseitig“ kann eine spätere Nachtschicht umsetzen.
