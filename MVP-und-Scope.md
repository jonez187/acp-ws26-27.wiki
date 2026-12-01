Der erste Prototyp konzentriert sich auf das Lauftraining, den manuellen FIT-Dateiimport und eine Kombination aus regelbasierter Trainingslogik und KI-gestützter Analyse und Erklärung.  

## 1. KI als Trainingsanalyst
**Im MVP**  
Die KI erhält berechnete Trainingskennzahlen und erklärt dem Sportler seine Entwicklung.

Beispiel: „Dein Laufumfang ist in den vergangenen drei Wochen kontinuierlich gestiegen. Deine intensive Belastung konzentriert sich hauptsächlich auf zwei Trainingstage.“

## 2. KI als Trainingsberater
**Im MVP**  
Eine regelbasierte Komponente bestimmt den möglichen Trainingsvorschlag. Die KI formuliert und erläutert ihn anhand der individuellen Situation.

Beispiel: „Für morgen bietet sich ein lockerer Lauf an. Du hast bereits zwei intensive Einheiten absolviert.“

## 3. KI als adaptiver Trainingsplaner
**Spätere Erweiterung**  
Die KI berücksichtigt langfristig die Abweichungen zwischen Planung und Realität und hilft, den Trainingsplan anzupassen.

Beispiel: Eine ausgefallene Intervalleinheit wird nicht einfach auf den nächsten Tag verschoben, sondern die verbleibende Woche wird neu bewertet.

---

## Must-have
 
| # | Funktion | Umfang im MVP | Sprint |
|---|---|---|---|
| 1 | **Nutzerprofil** | Ziel (10 km / HM / M / fitter werden), Erfahrungsniveau, Lauftage pro Woche | 1 |
| 2 | **FIT-Import** | Mehrere Dateien; nur Laufaktivitäten; Duplikate erkennen; Status pro Datei; verständliche Fehlermeldungen | 1 |
| 3 | **Dashboard** | Mehrere Kennzahlen, Wochenumfang als Diagramm, Laufliste mit Typ *locker/intensiv* | 1 |
| 4 | **Check-in** | Erholungsgefühl, Skala 1–5, vor jeder Empfehlung | 2 |
| 5 | **Regelbasierte Empfehlung** | Vier Typen: Erholung, locker, lang, intensiv – mit Dauer und Intensität | 2 |
| 6 | **Erklärung** | „Warum?“-Box aus dem Backend + KI-Zusammenfassung; Fallback-Text bei KI-Ausfall | 2 |
| 7 | **Feedback** | Hilfreich / nicht hilfreich + optionaler Text; wird gespeichert und ausgewertet | 2 |
 
## Should-have (nur bei freier Zeit)
 
- Verfügbare Zeit pro Einheit berücksichtigen *(erster Kandidat)*
- Empfehlungen anhand des Feedbacks anpassen
- Vergleich mehrerer Trainingswochen
- Erweiterte Diagramme und Statistiken

## Bewusst nicht Teil des MVP
 
| Ausgeschlossen | Grund |
|---|---|
| Garmin-/Strava-API, automatische Synchronisierung | Aufwand für Anbindung und Authentifizierung; manueller Upload reicht erstmal für die Hypothese |
| Vollständiger adaptiver Trainingsplan | Weit über 40 h; eine einzelne nächste Einheit reicht, um den Mehrwert zu testen |
| Radfahren, Schwimmen, Triathlon | Fokus auf die Zielgruppe Läufer*innen |
| Wettkampfzeitprognosen | Scheingenauigkeit, kein Kernbedarf |
| Medizinische Einschätzungen, Verletzungsprognosen | Nicht verantwortbar, rechtlich heikel |
| Eigenes ML-Modell | Keine Trainingsdaten, kein Zeitbudget |
| Social Features | Kein Bezug zur Kernhypothese |
| Login / Mehrbenutzerbetrieb *(vorgeschlagen)* | Eine lokale Person genügt für Demo und Nutzertests |
 
## Entscheidungsstatus
 
| Status | Punkte |
|---|---|
| **Entschieden** | Kernablauf, Must-/Should-/Nicht-Scope (ursprüngliche Planung), Trennung Regeln ↔ KI, austauschbarer KI-Service mit Fallback, nur manueller FIT-Upload, keine API-Kosten, keine Rohdaten an die KI |
| **Vorgeschlagen** | Check-in von Should- zu Must-have hochstufen · Analyse, Empfehlung und Feedback auf einer Seite · Einzelnutzer ohne Login · Typ *locker/intensiv* relativ zum eigenen Schnitt bestimmen |
| **Offen** | Schwellenwerte der Regeln · KI-Anbieter · finaler Tech-Stack · Teamgröße und Stundenbudget pro Person |
 
## Erfolgskriterien
 
- 3 Testpersonen durchlaufen den kompletten Ablauf mit eigenen FIT-Dateien ohne Hilfe.
- Jede Empfehlung lässt sich über die „Warum?“-Box auf eine Regel zurückführen.
- Bei abgeschalteter KI bleibt die Anwendung voll nutzbar.
- Es liegt auswertbares Nutzerfeedback für Review und Abschlussbericht vor.

