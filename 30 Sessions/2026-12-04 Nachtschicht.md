---
typ: session
datum: 2026-12-04
branch: nachtschicht/2026-12-04
---
# 2026-12-04 – Nachtschicht

## Ziel
Schutzkonzept „Idee und App vor Diebstahl schützen“ für [[Zählerschrank-Check]] als Notiz anlegen (nur Vault, kein Code geändert).

## Ergebnis
- Neue Notiz [[Schutz von Idee und App]]: Schutzmöglichkeiten in Deutschland (Idee, Code, Marke, Know-how, Patent), technischer Befund zum Regelwerk, Verträge, Arbeitgeber-Frage, Schutz durch Tempo, priorisierte Maßnahmenliste mit Kosten.
- **Technischer Befund bestätigt:** `web/src/regeln.json` und `regelwerk.ts` werden ins öffentliche App-Bundle gebaut. Der Zugangscode schützt nur das Backend, nicht das Regelwerk. Lösungsskizze: Auswertung in die Edge Function (`POST /bewerte`), nur mit Login sinnvoll.
- Vier neue Zeilen in [[Aufgaben]] unter „Als Nächstes“ (Arbeitsvertrag/Anwalt, Tester-Vereinbarung, Marke, Code „Regelwerk serverseitig“). Die Code-Aufgabe ist mit ⏸ markiert: Sie hat Vorrang erst **nach Go** (Regel „erst verkaufen, dann bauen“ im [[Ideen-System]]).
- Kein Code geändert, daher kein PR im Code-Repo. Vault-PR: https://github.com/Reacher23012/Unternehmen-Vault/pull/60

**Annahmen:** Rechtsstand, Gebühren (Marke ~290 €, Erstberatung max. 190 € netto) stammen aus allgemeinem Wissen ohne Netzrecherche und sind als „⚖️ prüfen“ markiert. Ob ein Anstellungsverhältnis besteht, ist im Vault nicht belegt – die Notiz geht davon aus und stellt die Fragen offen.

## Erkenntnisse
- Das Regelwerk beruht auf öffentlichen Quellen; der Vorsprung liegt in Aufbereitung, Aktualität und echten Falldaten, nicht in Geheimhaltung.
- Serverseitige Auswertung ohne Login ist nur Kosmetik (systematisches Abfragen).

## Offen
- **Wichtigster Schritt bleibt:** die Gespräche mit Kollegen auswerten bzw. führen (Stand im Vault: 4 Gespräche am 04.10., Ergebnisse nicht eingetragen) → [[Validierung & Go-No-Go]]. Die Aufgaben in [[Aufgaben]] stammen vom 04.10.; falls inzwischen vieles erledigt ist: abhaken und Stand nachführen.
- Arbeitsvertrag lesen, ggf. Erstberatung Fachanwalt (Fragen in [[Schutz von Idee und App]]).
- DPMAregister-Recherche zu „Zählerklar“ (kostenlos), Anmeldung nach Prüfung.
- Tester-Vereinbarung vor dem Mittesten verschicken lassen.
- PR prüfen und mergen, dann `git pull` im Vault; erst danach die Aufgabe abhaken.
