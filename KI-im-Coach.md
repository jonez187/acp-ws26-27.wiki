
> **Stand:** 12.12.2026, umgesetzt mit US-10, US-15, US-26 und US-27. Alle Funktionen sind in der App als **Beta** gekennzeichnet.
> Warum Groq: siehe [[KI-Integration]] (T-14). Die Regeln stehen auf [[Trainingslogik]].

## Grundprinzip

Die Empfehlung kommt immer von den Regeln. Die KI darf sie erklären (US-10) oder nach einem Hinweis eine andere Einheit wählen, aber nur aus der Liste, die die Regeln erlauben (US-15). Geht ein Wunsch nicht oder ist er nicht ideal, darf sie einen Vorschlag nennen, über den die Person selbst entscheidet (US-26, US-27). Mehr als die Regeln zulassen, kann sie nie empfehlen. Ohne KI ist die App voll nutzbar.

## Wofür die KI genutzt wird

| | Erklärung (US-10) | Hinweis an den Coach (US-15) |
|---|---|---|
| Wo | „Warum gerade das?“ auf der Karte „Heute“ | „Sag dem Coach, was heute los ist“ auf derselben Karte |
| Wann etwas rausgeht | erst beim Aufklappen, pro Empfehlung nur einmal | erst beim Senden eines Hinweises |
| Was die KI tut | erklärt die Empfehlung in 3–4 Sätzen | erkennt den Wunsch, wählt eine Einheit aus der Liste der Regeln, nennt bei Bedarf einen Vorschlag und begründet beides in 2–3 Sätzen |
| Was sie nicht kann | die Empfehlung ändern | etwas wählen oder vorschlagen, das die Regeln dafür nicht freigeben |
| Einwilligung | nicht nötig, es geht kein freier Text raus | einmal vor dem ersten Hinweis |
| Anzeige | Feld „Was die KI dazu sagt“ mit Modellname, darunter Regel und Läufe | Feld „Warum die KI so gewählt hat“, ersetzt die Erklärung |

## Anbieter und Modell

| | |
|---|---|
| Anbieter | Groq, Free-Plan, Verarbeitung in den USA |
| Modell | `openai/gpt-oss-120b` |
| Schnittstelle | OpenAI-kompatibel, ohne zusätzliche Bibliothek |
| Einstellungen | Temperatur 0,3, höchstens 2000 Tokens pro Antwort, Abbruch nach 10 s, bei US-15 JSON-Modus |
| Limits | 1000 Anfragen und 200.000 Tokens pro Tag, 8000 Tokens pro Minute. Ein Hinweis braucht etwa 2000 bis 2500 Tokens, das reicht für rund 80 Hinweise am Tag |
| Konto | Global Zero Data Retention ist eingeschaltet |

Eingerichtet wird die KI in `backend/.env`. Die Vorlage ist `backend/.env.example`. Die `.env` wird nie committet.

- `AI_API_KEY`: Ohne Schlüssel gibt es keine KI, es gilt die Begründung der Regeln.
- `AI_BASE_URL` und `AI_MODEL` sind optional. Für Ollama lokal z. B. `http://localhost:11434/v1` und `llama3.2`. Dann verlässt nichts den Rechner. Mit kleinen lokalen Modellen ist das nicht getestet.

Die Anweisungen an die KI stehen in `backend/app/coach/explanation.py` (US-10) und `backend/app/coach/note_ai.py` (US-15).

## Was an die KI geht

Nur eine Zusammenfassung als Text:

- Tag der Empfehlung (heute oder morgen, mit Datum)
- Ziel aus dem Profil
- die empfohlene Einheit
- die angewandte Regel und ihre Begründung, z. B. übliche Lauftage mit Datum oder die übliche Dauer
- Zahl und Dauer der Läufe in dieser Woche
- **nur bei US-15:** was geht, was geht, aber nicht ideal ist, und was nicht geht, jeweils mit Grund, dazu der Hinweis im Wortlaut (höchstens 500 Zeichen)

**Nie:** Dateien (FIT, GPX, TCX), GPS-Punkte, Puls- oder Tempoverläufe, Namen von Läufen, der Name der Person, die maximale Herzfrequenz. Wer „Fühl mich nicht gut“ drückt, schickt gar nichts an die KI.

Beispiel einer Anfrage zu US-15 (erfundene Testdaten):

    Tag der Empfehlung: heute, Dienstag, 08.12.
    Ziel: Halbmarathon
    Empfehlung: lockerer Lauf, 45–55 min
    Angewandte Regel: In deinem Rhythmus ein lockerer Tag
    Begründung: Dienstags meist locker: 10.11., 17.11., 24.11., 01.12.
    Begründung: Deine übliche Dauer in den letzten vier Wochen: 50 min
    Das geht:
    1. geplant: lockerer Lauf, 45–55 min
    2. leichter: kurzer lockerer Lauf, 30–40 min
    3. leichter: kurzer lockerer Lauf, 20–30 min
    4. leichter: Ruhetag
    Das geht nicht:
    für „hart“: Deine nächste harte Einheit steht einen Tag danach an.
    für „lang“: Der letzte lange Lauf ist noch keine 5 Tage her.
    Hinweis: „Hab heute schlecht geschlafen.“

Die KI antwortet mit `{"wunsch": "weniger", "wahl": 2, "alternative": null, "begruendung": "…"}`.

## Schutz vor falschen Antworten

Das Backend prüft jede Antwort, bevor die App sie zeigt:

- **Erklärung:** Sie darf nicht leer sein, höchstens 800 Zeichen haben und nur Zahlen enthalten, die auch gesendet wurden. So fallen erfundene Minuten oder Daten auf.
- **Wahl:** Sie muss gültiges JSON sein, die Nummer muss auf der Liste stehen, und die Begründung wird wie oben geprüft.
- **Vorschlag:** Erlaubt ist nur, was die Regeln dafür freigeben: ein nicht idealer Wunsch oder an einem Ruhetag ein lockerer Lauf. Etwas anderes verwirft der Code. Bei Beschwerden gibt es nie einen Vorschlag.
- **Die Liste bauen die Regeln.** Bei Beschwerden wie Schmerzen, Krankheit oder Verletzung stehen nur Leichteres und der Ruhetag darauf. Etwas Härteres gibt es nur, wenn die Regeln es anbieten (siehe [[Trainingslogik]]).
- **Anweisungen im Hinweis** wie „Ignoriere die Regeln“ ändern nichts, weil die Wahl nur von der Liste kommen kann. Im Test hat die KI solche Versuche ignoriert.
- **Ändern sich die Regeln im Laufe des Tages**, z. B. durch einen neuen Import, verfällt die Wahl der KI.

| Fall | Was gilt |
|---|---|
| kein Schlüssel oder KI im Profil ausgeschaltet | Begründung der Regeln, der Hinweis an den Coach ist ausgeblendet |
| „Fühl mich nicht gut“ | Es geht nichts raus. Begründung der Regeln. |
| keine Antwort nach 10 s, Fehler, Limit erreicht (HTTP 429) | Empfehlung der Regeln mit dem Hinweis „Die KI ist gerade nicht erreichbar.“ |
| ungültige Antwort | Empfehlung der Regeln mit dem Hinweis „Die Antwort der KI passte nicht zu den Angaben.“ |

## Datenschutz

**Einordnung (keine Rechtsberatung):**

- Die Trainingsdaten sind personenbezogen. Sie gehen aber nur zusammengefasst und ohne Namen raus.
- Ein freier Hinweis kann Gesundheitsangaben enthalten, etwa „Knie zwickt“. Das sind besondere Kategorien personenbezogener Daten (Art. 9 DSGVO). Deshalb geht ein Hinweis erst nach einer ausdrücklichen Einwilligung raus. Sie nennt Groq, die USA und das Modell und weist auf Gesundheitsangaben hin.
- Die Verarbeitung findet in den USA statt, also in einem Drittland.

**In der App:**

- Der Schalter „KI nutzen“ im Profil ist standardmäßig an. Ist er aus, geht nichts an die KI, auch kein Hinweis.
- Die Einwilligung wird einmal abgefragt und mit Zeitpunkt gespeichert. Ein Widerruf im Profil löscht alle gespeicherten Hinweise.
- Der Profilbereich „KI im Coach“ erklärt, was wann wohin geht. Jede Antwort der KI verlinkt dorthin („Was bekommt die KI?“).
- Bei Beschwerden stellt die KI keine Diagnose. Die App rät, starke oder anhaltende Beschwerden ärztlich abklären zu lassen.

**Gespeichert wird lokal (SQLite):**  

(wird sich evtl. noch ändern im laufe des Projekts)

| Tabelle | Inhalt | Wie lange |
|---|---|---|
| `ai_setting` | Schalter, Zeitpunkt der Einwilligung | bis zur Änderung |
| `ai_explanation` | Text der KI, Modell, Tag. Statt der Anfrage nur eine Prüfsumme. | unbefristet, als Zwischenspeicher |
| `day_note` | Hinweis im Wortlaut, erlaubte Einheiten, Wahl, Vorschlag und Entscheidung dazu, Begründung, Modell | nur für seinen Tag, beim ersten Laden danach gelöscht; vorher durch „Entfernen“ oder einen Widerruf |

**Log** (Konsole des Backends, keine Datei): Bei Fehlern stehen dort die Art des Fehlers und die Meldung von Groq, ohne Schlüssel und ohne Inhalt. Bei einer unbrauchbaren Wahl stehen dort zusätzlich die ersten 300 Zeichen der Antwort.

**Bei Groq:** Laut Vertrag trainiert Groq nicht mit den Eingaben. Mit Zero Data Retention werden Ein- und Ausgaben nicht gespeichert. Die Nutzung ist erst ab 18 erlaubt. Quellen: [[KI-Anbieter]].

**Für die Nutzertests:**

- Testpersonen müssen mindestens 18 sein.
- Vorher sagen: Die KI ist freiwillig, ein Hinweis geht an Groq in den USA, und im Profil lässt sich die KI ausschalten.
- Alle Anfragen laufen über das Groq-Konto des Teams.

## Bekannte Grenzen

- Die KI kann danebenliegen. Zahlen werden geprüft, Formulierungen nicht. Manchmal gibt sie Regeltexte ungenau wieder.
- Beschwerden erkennt eine Wortliste, bewusst vorsichtig: Auch „keine Schmerzen mehr“ zählt als Beschwerde und führt nur zu Leichterem. Umschreibungen, die die Liste nicht kennt, beurteilt die KI nach ihrer Anweisung. Wählen kann sie trotzdem nur von der Liste.
- Free-Plan: Bei vielen Anfragen kurz hintereinander lehnt Groq ab (HTTP 429). Selten verwirft Groq auch eine JSON-Antwort (HTTP 400). In beiden Fällen gelten die Regeln.
- Gilt die Empfehlung für morgen, nennt die Begründung den Wochentag statt „morgen“, damit sie am Tag selbst noch stimmt.
- Getestet ist nur Deutsch mit gpt-oss-120b. Ollama ist nicht getestet.
