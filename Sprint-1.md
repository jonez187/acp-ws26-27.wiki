| | |
|---|---|
| **Zeitraum** | 24.11.2026 – 08.12.2026 |
| **Geplanter Aufwand** | 10,5 h (ohne das nachträglich ergänzte US-13) |
| **Board** | [Link] |
| **Status** | läuft |

## Sprintziel

Eine Läuferin kann ihr Profil anlegen, Laufaktivitäten als FIT-Dateien importieren und ihre Trainingsdaten in einer einfachen Übersicht betrachten.

## Sprint Planning

- **Grundlage:** Product Backlog aus Sprint 0. Die Auswertung der Interviews (T-09) war beim Start noch nicht abgeschlossen. Ihre Ergebnisse fließen in die Planung von Sprint 2 ein.
- **Änderungen während des Sprints:** siehe Änderungshistorie

## User Stories und Aufgaben

| ID | Story / Aufgabe | Priorität | Schätzung | Ist | Status |
|---|---|---|---|---|---|
| US-01 | Profil anlegen und ändern | Must | 1 h | [ ] | gemergt |
| US-02 | Laufdateien hochladen (FIT, GPX, TCX) | Must | 2 h | [ ] | gemergt |
| US-03 | Importergebnis verstehen (Status pro Datei) | Must | 1 h | [ ] | gemergt |
| US-04 | Kennzahlen auf einen Blick | Must | 2 h | [ ] | gemergt |
| US-06 | Laufliste | Must | 2 h | [ ] | gemergt |
| US-05 | Wochenumfang als Diagramm | Should | 1 h | [ ] | gemergt |
| US-13 | Neue Navigation und Aktivitäten (ergänzt) | Should | nicht geschätzt | [ ] | umgesetzt, Pull Request offen |
| T-12 | Sprint Review mit Demo | – | 1 h | [ ] | offen |
| T-13 | Retrospektive | – | 0,5 h | [ ] | offen |

Akzeptanzkriterien stehen in den jeweiligen Issues.

## Änderungshistorie

| Datum | Änderung | Begründung |
|---|---|---|
| 30.11.2026 | US-02/US-03: zusätzlich GPX und TCX, auch als ZIP oder GZ | Nicht alle Uhren und Apps exportieren FIT-Dateien. |
| 30.11.2026 | US-04 überarbeitet: laufende Woche im Vergleich zum Schnitt der letzten 4 Wochen | In der ersten Fassung wäre die laufende Woche ausgeblendet gewesen. |
| 30.11.2026 | US-06: Einordnung locker/intensiv nach US-09 (Sprint 2) verschoben. US-06 ist damit keine Voraussetzung für die Regel-Engine mehr. | Die geplante Regel über die Ø-Pace erkannte bei eigenen Testdaten Intervalle nicht zuverlässig. Für die Anzeige allein wird der Typ nicht gebraucht. |
| 30.11.2026 | US-13 ergänzt | Das erste Design wirkte im Team leblos. Ein klickbarer Entwurf wurde gezeigt und positiv aufgenommen, siehe [[Feedback und Auswertung]]. |
| 30.11.2026 | Laufliste aus US-06 in die Seite „Aktivitäten“ (US-13) übernommen, nach Wochen gruppiert | Teil der neuen Navigation |

## Definition of Done

Es gilt die [[Definition of Done]]. Für diesen Sprint besonders:

- Läuft lokal mit den Testdaten aus Sprint 0.
- Backend-Logik hat mindestens einen automatisierten Test.
- Über einen Pull Request in `main` gemergt, Issue geschlossen.
- Bei Bedarf README bzw. Wiki aktualisiert.

