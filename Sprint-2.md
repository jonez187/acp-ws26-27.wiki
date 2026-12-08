| | |
|---|---|
| **Zeitraum** | 08.12.2026 – 22.12.2026 |
| **Geplanter Aufwand** | ca. 24,5 h |
| **Status** | in Planung |

## Sprintziel

Eine Läuferin bekommt auf Grundlage ihrer importierten Läufe eine nachvollziehbar begründete Empfehlung für die nächste Einheit, kann sie an ihren Tag anpassen und Feedback dazu geben.

## Sprint Planning

- **Grundlage:** Product Backlog, Erkenntnisse aus dem Review von Sprint 1 und die Auswertung der Interviews (T-09)
- **Konsequenzen aus den Interviews:** [nach T-09 ergänzen]

## User Stories und Aufgaben

Reihenfolge der Umsetzung von oben nach unten.

| ID | Story / Aufgabe | Priorität | Schätzung | Ist | Status |
|---|---|---|---|---|---|
| US-09 | Heute mit Empfehlung nach Regeln | Must | 5 h | [ ] | offen |
| US-08 | Empfehlung an den Tag anpassen | Must | 1,5 h | [ ] | offen |
| T-14 | KI-Anbieter auswählen | Must | 1 h | [ ] | offen |
| US-10 | KI-Erklärung mit Fallback | Must | 3 h | [ ] | offen |
| US-15 | Persönliche Auswahl durch die KI | Must | 2h | [ ] | offen |
| US-11 | Feedback | Must | 1,5 h | [ ] | offen |
| US-12 | Läufe und Daten löschen | Must | 1,5 h | [ ] | offen |
| T-15 | Nutzertests durchführen und auswerten | Must | 2 h | [ ] | offen |
| T-16 | Verbesserungen aus den Nutzertests | Must | 2 h | [ ] | offen |
| T-17 | Dokumentation | Must | 1 h | [ ] | offen |
| T-18 | Sprint Review mit Demo | – | 1 h | [ ] | offen |
| T-19 | Retrospektive | – | 0,5 h | [ ] | offen |
| US-14 | Fortschritt | Should | [0,5] | [ ] | offen |
| US-07 | Aktivität im Detail | Should | [0,5] | [ ] | offen |
| US-07 | Animationen für Rückmeldung | Should | [ 0,5] | [ ] | nur bei freier Zeit |


Akzeptanzkriterien stehen in den jeweiligen Issues, die Regeln auf der Seite [[Trainingslogik]].

## Abhängigkeiten

- US-08, US-10 und US-11 bauen auf US-09 auf.
- T-14 muss vor US-10 abgeschlossen sein.
- US-12 muss vor den Nutzertests fertig sein, weil dort Testpersonen eigene Daten importieren.

## Vor dem Start zu entscheiden

| Frage | Vorschlag | Entscheidung |
|---|---|---|
| Check-in 1–5 oder Knöpfe? | Knöpfe „Weniger Zeit“ und „Fühl mich nicht gut“ statt eines Check-ins vor jeder Empfehlung | [ ] |
| Regeln und Schwellenwerte | Entwurf auf der Seite [[Trainingslogik]], von einer erfahrenen Person prüfen lassen | [ ] |
| KI-Anbieter | Ergebnis von T-14, ohne Kosten | [ ] |

## Nicht in diesem Sprint

- Garmin-Sync: nach dem MVP, zusätzlich zum manuellen Upload
- Trainingsplan über mehrere Einheiten
- Tempovorgaben

## Änderungshistorie

| Datum | Änderung | Begründung |
|---|---|---|
| 01.12.2026 | Grobe Aufgabenliste durch User Stories und Aufgaben ersetzt | Konkretisierung vor dem Sprint Planning |
| 01.12.2026 | Erkennung harter Läufe aus US-06 in US-09 aufgenommen | Sie wird nur für die Empfehlung gebraucht. |
| 01.12.2026 | US-12 ergänzt | Testpersonen sollen ihre Daten löschen können. |

## Definition of Done

Es gilt die [[Definition of Done]]. Für diesen Sprint besonders:

- Jede Regel ist mit ihren Grenzfällen durch automatisierte Tests abgedeckt.
- Bei abgeschalteter KI bleibt die Anwendung voll nutzbar.
- An die KI gehen keine Dateien, Messpunkte, Orte oder Namen.
- Über einen Pull Request in `main` gemergt, Issue geschlossen.

