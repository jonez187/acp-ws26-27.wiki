# T-20: Garmin-Zugang prüfen

| | |
|---|---|
| **Stand** | 11.12.2026 |
| **Ergebnis** | Machbar für die lokale App mit persönlichem Schlüssel. US-20 kommt in Sprint 3 vor den Konten (US-24) und dem Online-Stellen (US-25). |

## Zusammenfassung

Garmin bietet seit Oktober 2026 einen persönlichen API-Schlüssel an, kostenlos und ohne Antrag. Damit lassen sich die eigenen Aktivitäten als Datei abrufen, die unser Import verarbeiten kann. Der Schlüssel ist nur für die eigene Nutzung gedacht. Für Apps, die mehrere Nutzer*innen bedienen, gibt es den Business-Zugang „Starter“.

## Antworten

| Frage | Antwort |
|---|---|
| Zugang | In Garmin Connect im Web: Seite „Personal API Key“ → Schlüssel erstellen, Bedingungen annehmen, Laufzeit wählen. Kein Antrag, keine Prüfung. |
| Kosten | Keine. |
| Wem gehört der Schlüssel? | Einem Garmin-Konto. Er zeigt nur die eigenen Daten, darf nur selbst genutzt und nicht weitergegeben werden. Es gibt immer nur einen Schlüssel gleichzeitig. |
| Laufzeit | 30, 90 oder 180 Tage oder 1 Jahr. Garmin erinnert etwa eine Woche vorher per Mail. Der Schlüssel wird nur einmal angezeigt und lässt sich jederzeit löschen. |
| Anmeldung an der API | `POST https://personal.connectapi.garmin.com/personalapitoken-service/personal-api/personal-api-key/token` mit dem Header `Authorization: ApiKey <Schlüssel>`. Zurück kommt ein Zugangs-Token, der 24 h gilt oder bis der Schlüssel abläuft. Danach holt man einen neuen. |
| Liste der Aktivitäten | `GET /activitylist-service/activities/search/activities` mit `start`, `limit`, `startDate`, `endDate`, `activityType`. |
| Datei einer Aktivität | `GET /download-service/files/activity/{id}`. Liefert ein ZIP, vermutlich mit der FIT-Datei. |
| Weitere Daten | Gesundheitsdaten wie Schlaf, HRV oder Zyklus. Nutzen wir nicht. Nur lesen, keine Benachrichtigung bei neuen Läufen. |
| GPX/TCX | Nicht über die API. FIT reicht uns. |
| Grenzen | Keine Zahlen veröffentlicht. Garmin darf Anfragen jederzeit bremsen. Wir rufen deshalb nur auf Knopfdruck und nur neue Läufe ab. |
| Erlaubte Nutzung | Für einzelne Garmin-Nutzer*innen. Laut Garmin „nicht für kommerzielle Anwendungen gedacht, die mehrere Endnutzer*innen bedienen“. Dafür gibt es den Starter-Zugang (kostenlos, mit Antrag, öffentlicher Website und Datenschutzerklärung). |

## Entscheidungen

- **US-20 kommt vor US-24 (Konten) und US-25 (online).** Garmin funktioniert in der lokalen App sauber und im Rahmen der Bedingungen.
- **Schlüssel im Profil eintragen, verschlüsselt speichern:**
  - Im Profil gibt es den Bereich „Garmin Connect“. Der Schlüssel wird beim Verbinden bei Garmin geprüft und danach nie wieder angezeigt, auch nicht über die API.
  - In der Datenbank liegt er nur verschlüsselt (Bibliothek `cryptography`, vom Team freigegeben).
  - Der Schlüssel zum Entschlüsseln liegt nie in der Datenbank: lokal in `backend/data/secret.key`, das die App beim ersten Verbinden anlegt, online in der Umgebungsvariable `RUNNING_COACH_SECRET`. Eine kopierte Datenbankdatei verrät so keinen Schlüssel.
  - Der Zugangs-Token wird nur im Speicher gehalten.
  - „Trennen“ und „Alle Daten löschen“ entfernen den Schlüssel.
  - Grenze: Wer den ganzen Rechner kontrolliert, kommt auch an den Schlüssel. Das gilt für jede lokale App.
- **Online (falls US-25 kommt):** Garmin nur für die Konten des Teams, jeweils mit eigenem Schlüssel. Testpersonen nutzen den Datei-Import. Für mehr bräuchte es den Starter-Zugang oder eine Freigabe von Garmin.

## Offen, mit einem echten Schlüssel zu prüfen

1. Klappt die Anmeldung wie dokumentiert?
2. Welche Felder liefert die Liste der Aktivitäten (ID, Startzeit, Sportart)?
3. Enthält das ZIP die FIT-Datei, und sind Puls, GPS, Höhe und Kadenz vollständig? Es heißt, Garmin entferne eigene Felder wie VO2max.
4. Wie weit reicht die Liste zurück?
5. Lässt sich der Schlüssel auf Aktivitäten beschränken, oder öffnet er immer auch Gesundheitsdaten?

## Quellen

- [Garmin: Personal API](https://developer.garmin.com/gc-developer-program/personal/personal-api/)
- [Garmin: Personal API FAQ](https://developer.garmin.com/gc-developer-program/personal/personal-faq/)
- [Garmin: Python-Client für die Personal API](https://github.com/garmin/connect-personal-api-python)
- [Garmin Connect Developer Program – Overview](https://developer.garmin.com/gc-developer-program/overview/)
- [the5krunner: Garmin Personal API Key 2026](https://the5krunner.com/2026/10/22/garmin-personal-api/)
- [Apps for Strava: Garmin's Personal API Key](https://appsforstrava.com/blog/garmin-connect-developer-program-personal-api-key)
- [Paincave: Garmin's API Shake-Up](https://www.paincave.io/blog/garmin-api-changes-training-data-2026)

## Änderungshistorie

| Datum | Änderung | Begründung |
|---|---|---|
| 11.12.2026 | Seite angelegt, US-20 vor US-24 und US-25 | Der persönliche Schlüssel ist nur für die eigene Nutzung gedacht und passt zur lokalen App. |
| 11.12.2026 | Schlüssel im Profil statt in der `.env`, verschlüsselt gespeichert; Endpunkte aus Garmins Doku ergänzt | Bequemer beim Ablauf des Schlüssels, eine kopierte Datenbank verrät ihn nicht. |