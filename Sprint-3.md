| | |
|---|---|
| **Zeitraum** | [23.12.2026 – 05.01.2027] |
| **Geplanter Aufwand** | ca. 16 h, davon 6 h Could |
| **Status** | geplant |

## Sprintziel

Läufe kommen ohne einzelnen Upload aus Garmin Connect in den Coach. Die Läuferin sieht an Pulszonen und Bestleistungen, wie ihr Training wirkt, und die Erkenntnisse aus den Nutzertests sind eingearbeitet.

## Sprint Planning

- **Grundlage:** Product Backlog, Review und Retrospektive von Sprint 2, Ergebnisse der Nutzertests (T-15)
- **Konsequenzen aus den Nutzertests:** [nach T-15 ergänzen]

## User Stories und Aufgaben

Reihenfolge der Umsetzung von oben nach unten.

| ID | Story / Aufgabe | Priorität | Schätzung | Ist | Status |
|---|---|---|---|---|---|
| T-20 | Garmin-Zugang prüfen | Must | 1 h | [ ] | offen |
| US-20 | Läufe aus Garmin Connect abrufen | Must | 3 h | [ ] | offen |
| T-21 | Restpunkte aus den Nutzertests | Must | 1,5 h | [ ] | offen |
| US-22 | Pulszonen | Should | 2 h | [ ] | offen |
| T-22 | Dokumentation | Must | 1 h | [ ] | offen |
| T-23 | Sprint Review mit Demo | – | 1 h | [ ] | offen |
| T-24 | Retrospektive | – | 0,5 h | [ ] | offen |
| US-23 | Bestleistungen | Could | 1,5 h | [ ] | nur bei freier Zeit |
| US-21 | Auf einen Wettkampf hin trainieren | Could | 3 h | [ ] | nur bei freier Zeit |
| US-19 | Strecke auf einer echten Karte | Could | 1,5 h | [ ] | falls nicht in Sprint 2 |

Akzeptanzkriterien stehen in den jeweiligen Issues, die Regeln auf der Seite [[Trainingslogik]].

## Abhängigkeiten

- T-20 muss vor US-20 abgeschlossen sein. Fällt T-20 negativ aus, entfällt US-20, und die Zeit geht an US-22 und US-23.
- US-20 baut auf US-12 auf, weil gelöschte Läufe durch den Abruf nicht zurückkommen dürfen.
- US-22 und US-23 rechnen mit den Messpunkten aus US-07.
- US-21 erweitert die Regeln aus US-09, US-16 und US-17.
- US-19 baut auf der Detailseite aus US-07 auf.

## Vor dem Start zu entscheiden

| Frage | Vorschlag | Entscheidung |
|---|---|---|
| Garmin: wann abrufen? | Nur auf Knopfdruck, kein automatischer Abruf | [ ] |
| Gelöschte Läufe beim Abruf | Nur die Startzeit gelöschter Läufe merken, das Kriterium in US-12 und die Datenschutzseite anpassen | [ ] |
| Pulszonen | Fünf Zonen in Prozent des maximalen Pulses, wie bei Garmin | [ ] |
| Regeln für den Wettkampf | Tapering und Erholung mit Quellen auf [[Trainingslogik]] festlegen, bevor US-21 beginnt | [ ] |
| Karte (US-19) | Neue Abhängigkeit (z. B. Leaflet) nur nach Teamentscheid | [ ] |

## Nicht in diesem Sprint

- Strava-Anbindung: Die API-Bedingungen verbieten KI-Training mit den Daten, und ob sie an eine KI gehen dürfen, ist ungeklärt.
- Gesundheitsdaten aus Garmin Connect (Schlaf, HRV, Zyklus)
- Einheiten oder Strecken auf die Uhr schicken: nur mit Business-Zugang von Garmin
- Trainingsplan über mehrere Wochen, außer der Vorbereitung auf einen Wettkampf in US-21

## Änderungshistorie

| Datum | Änderung | Begründung |
|---|---|---|
| 09.12.2026 | Seite angelegt | Planung von Sprint 3 |
| 09.12.2026 | #25 „Garmin Sync API“ durch T-20 und US-20 ersetzt | Garmin bietet einen persönlichen API-Zugang, offene Punkte werden vorher geprüft. |
| 09.12.2026 | US-19 als Could übernommen | Nur, falls sie in Sprint 2 keinen Platz findet. |

## Definition of Done

Es gilt die [[Definition of Done]]. Für diesen Sprint besonders:

- Der Garmin-Schlüssel erscheint nie in Logs, API-Antworten oder im Repository.
- Ohne Garmin-Schlüssel und ohne Internet bleibt die Anwendung voll nutzbar.
- An die KI gehen weiterhin keine Dateien, Messpunkte, Orte oder Namen.
- Zonen, Bestzeiten und Wettkampfregeln sind mit ihren Grenzfällen durch automatisierte Tests abgedeckt.
- Über einen Pull Request in `main` gemergt, Issue geschlossen.