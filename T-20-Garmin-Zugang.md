# T-20: Garmin-Zugang prüfen

| | |
|---|---|
| **Stand** | 11.12.2026 |
| **Ergebnis** | Machbar für die lokale App mit persönlichem Schlüssel. US-20 kommt in Sprint 3 vor den Konten. |

## Zusammenfassung

Garmin bietet seit Oktober 2026 einen persönlichen API-Schlüssel an, kostenlos und ohne Antrag. Damit lassen sich die eigenen Aktivitäten als FIT-Datei abrufen, die unser Import schon verarbeiten kann. Der Schlüssel ist nur für die eigene Nutzung gedacht. Für Apps, die mehrere Nutzer*innen bedienen, gibt es den Business-Zugang „Starter“.

## Antworten

| Frage | Antwort |
|---|---|
| Zugang | In Garmin Connect im Web: Seite „Personal API Key“ → Schlüssel erstellen, Bedingungen annehmen, Laufzeit wählen. Kein Antrag, keine Prüfung. |
| Kosten | Keine. |
| Wem gehört der Schlüssel? | Einem Garmin-Konto. Er zeigt nur die eigenen Daten, darf nur selbst genutzt und nicht weitergegeben werden. Es gibt immer nur einen Schlüssel gleichzeitig. |
| Laufzeit | 30, 90 oder 180 Tage oder 1 Jahr. Garmin erinnert etwa eine Woche vorher per Mail. Der Schlüssel wird nur einmal angezeigt und lässt sich jederzeit löschen. |
| Anmeldung an der API | Der Schlüssel wird gegen einen Zugangs-Token getauscht, der 24 h gilt. Danach holt man einen neuen. |
| Daten | Liste der Aktivitäten, Zusammenfassungen, Splits, Aktivitäten als FIT-Datei. Außerdem Gesundheitsdaten, die wir nicht nutzen. Nur lesen, keine Benachrichtigung bei neuen Läufen. |
| GPX/TCX | Nicht über die API. FIT reicht uns. |
| Grenzen | Keine Zahlen veröffentlicht. Garmin darf Anfragen jederzeit bremsen. Wir rufen deshalb nur auf Knopfdruck und nur neue Läufe ab. |
| Erlaubte Nutzung | Für Programme, die man für die eigene Nutzung entwickelt oder betreibt. Nicht für Apps mit mehreren Nutzer*innen, dafür gibt es den Starter-Zugang (kostenlos, mit Antrag, öffentlicher Website und Datenschutzerklärung). |

## Entscheidung

- **US-20 kommt vor US-24 (Konten) und US-25 (online).** Garmin funktioniert in der lokalen App sauber und im Rahmen der Bedingungen.
- **Speichern des Schlüssels:** nur in der `.env` (`GARMIN_API_KEY`), wie beim KI-Schlüssel.
  - nie in API-Antworten, Logs oder im Repository
  - der Zugangs-Token nur im Speicher, nicht in der Datenbank
  - Läuft der Schlüssel ab oder wird er abgelehnt, zeigt die App einen Hinweis, und der Datei-Import funktioniert weiter.
- **Online (falls US-25 kommt):** Garmin nur für die Konten des Teams, jeweils mit eigenem Schlüssel. Testpersonen nutzen den Datei-Import. Für mehr bräuchte es den Starter-Zugang oder eine Freigabe von Garmin.

## Offen, vor US-20 mit einem echten Schlüssel zu prüfen 

1. Endpunkte für die Liste der Aktivitäten und den Download der FIT-Datei (Garmins API-Dokumentation)
2. Sind Puls, GPS, Höhe und Kadenz in der FIT-Datei aus der API vollständig? Es heißt, Garmin entferne eigene Felder wie VO2max.
3. Wie weit reicht die Liste zurück, z. B. für einen ersten Abruf der letzten 3 Monate?
4. Lässt sich der Schlüssel auf Aktivitäten beschränken, oder öffnet er immer auch Gesundheitsdaten?

## Quellen

- [Garmin Connect Developer Program – Overview](https://developer.garmin.com/gc-developer-program/overview/)
- [the5krunner: Garmin Personal API Key 2026](https://the5krunner.com/2026/10/22/garmin-personal-api/)
- [Apps for Strava: Garmin's Personal API Key](https://appsforstrava.com/blog/garmin-connect-developer-program-personal-api-key)
- [Paincave: Garmin's API Shake-Up](https://www.paincave.io/blog/garmin-api-changes-training-data-2026)

## Änderungshistorie

| Datum | Änderung | Begründung |
|---|---|---|
| 11.12.2026 | Seite angelegt, US-20 vor US-24 und US-25 | Der persönliche Schlüssel ist nur für die eigene Nutzung gedacht und passt zur lokalen App. |