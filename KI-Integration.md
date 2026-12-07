# KI-Anbieter (T-14)

Alle Angaben stammen von den offiziellen Seiten der Anbieter, abgerufen am 07.12.2026.

## Was die KI bekommt
- **US-10:** die Empfehlung der Regeln und ihre Begründung, also Zahlen und Sätze. Rohdaten oder FIT-Dateien gehen nie hinaus.
- **US-15:** dazu der freie Text der Nutzer\*in. Darin können Angaben zur Gesundheit stehen, etwa „Knie zwickt“.

Deshalb zählt vor allem der Datenschutz. Die Limits sind zweitrangig, denn pro Person fällt etwa ein Aufruf am Tag an.

## Vergleich

| | Gemini (kostenlos) | Groq (Free-Plan) | OpenRouter (`:free`-Modelle) | Ollama (lokal) |
|---|---|---|---|---|
| Kosten | 0 € | 0 € | 0 €; mehr als 50 Anfragen am Tag erst nach dem Kauf von 10 Credits | 0 € |
| Limits | nur in AI Studio sichtbar [G2] | Tabelle für den Free-Plan nicht lesbar; im Developer-Plan für gpt-oss: 30 pro Minute, 1000 pro Tag [Q1] | 20 pro Minute, 50 pro Tag [O1] | keine, nur die Hardware begrenzt |
| Training mit unseren Eingaben | Für den kostenlosen Dienst grundsätzlich ja, auch Menschen lesen mit. Im EWR gelten aber die Datenregeln des bezahlten Dienstes [G1]. | nein, vertraglich ausgeschlossen [Q2] | OpenRouter selbst nein. Anbieter freier Modelle teils ja. Lässt sich abschalten, dann bleiben weniger freie Modelle übrig [O2, O3]. | Die Eingaben verlassen den Rechner nicht [L1]. |
| Speicherung | keine Angabe gefunden | Standardmäßig keine. Logs bis zu 30 Tage, Zero Data Retention (ZDR) für alle Konten [Q3]. | keine Prompts, nur Metadaten [O2] | nur lokal |
| Ort der Verarbeitung | keine Angabe gefunden | USA [Q3] | weltweit; nur EU erst ab dem Business-Plan [O3] | eigener Rechner |
| Deutsch | keine Angabe gefunden | Modelle „mehrsprachig“, Deutsch nicht ausdrücklich genannt [Q4] | je nach Modell | llama3.2 unterstützt Deutsch offiziell; gemma3 über 140 Sprachen, qwen3 über 100 [L3] |
| Bedingungen | Ab 18, nur für Entwickler\*innen, nicht für Endverbraucher\*innen. **Apps für Nutzer\*innen im EWR nur mit dem bezahlten Dienst** [G1]. | ab 18, nicht für Endverbraucher\*innen [Q2] | nicht geprüft | keine |
| Aufwand | Konto und API-Schlüssel | Konto und API-Schlüssel, OpenAI-kompatible Schnittstelle | Konto und API-Schlüssel, OpenAI-kompatibel | Installation auf jedem Rechner, auf dem die App läuft; OpenAI-kompatibel [L2]. Unser Laptop (8 GB RAM, ohne eigene Grafikkarte) schafft nur kleine Modelle bis etwa 4B (2–3,4 GB). |

## Bewertung
- **Gemini scheidet aus.** In den Nutzertests stellen wir die App Personen in Deutschland zur Verfügung. Das ist laut den Bedingungen nur mit dem bezahlten Dienst erlaubt.
- **OpenRouter:** 50 Anfragen am Tag würden reichen. Bei freien Modellen ist aber nicht sicher, dass der Anbieter nicht mit den Daten trainiert. Schaltet man das ab, ist unklar, welche Modelle übrig bleiben. Das ist unsicherer als Groq und hat keinen Vorteil.
- **Groq** schließt Training vertraglich aus, die Speicherung lässt sich ganz abschalten. Nachteile: Die Verarbeitung läuft in den USA, und die Nutzung ist erst ab 18 erlaubt.
- **Ollama** bietet den besten Datenschutz. Auf unseren Rechnern laufen aber nur kleine Modelle, und wie gut sie auf Deutsch begründen, ist noch nicht geprüft.

## Entscheidung
**Vorschlag: Groq**, Modell `openai/gpt-oss-120b` oder `openai/gpt-oss-20b`. Beide sind als „Production“ geführt. Welches wir nehmen, entscheidet ein kurzer Test auf Deutsch.

- Adresse, Modell und Schlüssel stehen in `.env`, nicht im Repo. Groq und Ollama nutzen dieselbe OpenAI-kompatible Schnittstelle, daher lässt sich Ollama ohne Codeänderung einsetzen.
- Ohne KI, bei einem Fehler oder einer ungültigen Antwort gilt die Empfehlung der Regeln (US-10).
- An die KI gehen nur die Zusammenfassung und der freie Text, nie Rohdaten.
- Im Groq-Konto Zero Data Retention einschalten (Data Controls).
- Die Einwilligung in US-15 nennt Groq und die USA. Testpersonen müssen mindestens 18 sein.

## Test (07.12.2026, ausgedachte Daten, je 3 Empfehlungen)
- Freigeschaltet im Free-Plan: gpt-oss-120b, gpt-oss-20b, qwen3.8-27b (kein Llama).
- Limits laut API: 1000 Anfragen pro Tag, 8000 Tokens pro Minute. Eine Erklärung braucht 150–530 Tokens.
- Antwortzeit: 0,4–1,1 s.
- gpt-oss-120b: gutes Deutsch, einmal „am kommenden Mittwoch“ statt heute.
- gpt-oss-20b: holpriger, erfindet einmal eine Begründung.
- qwen3.8-27b: natürlichstes Deutsch, aber nur Preview.
- Entscheidung: Groq mit gpt-oss-120b, Modell über `.env` austauschbar. Global ZDR ist eingeschaltet.

## Quellen (abgerufen am 07.12.2026)
- [G1] https://ai.google.dev/gemini-api/terms (leitet weiter auf aistudio.google.com/docs/terms), gültig ab 23.03.2026
- [G2] https://ai.google.dev/gemini-api/docs/rate-limits
- [Q1] https://console.groq.com/docs/rate-limits
- [Q2] https://console.groq.com/docs/legal/services-agreement, Abschnitte 2 und 4.2, Stand 22.06.2026
- [Q3] https://console.groq.com/docs/your-data
- [Q4] https://console.groq.com/docs/models
- [O1] https://openrouter.ai/docs/api-reference/limits
- [O2] https://openrouter.ai/docs/guides/privacy/data-collection
- [O3] https://openrouter.ai/docs/features/privacy-and-logging
- [L1] https://docs.ollama.com/faq
- [L2] https://docs.ollama.com/openai
- [L3] https://ollama.com/library/llama3.2, https://ollama.com/library/gemma3, https://ollama.com/library/qwen3