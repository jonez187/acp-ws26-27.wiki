25.11.2026 · Sprint 0 · Claude Code · T-01 Projektgerüst (Vite/React/TS, FastAPI, SQLAlchemy, pytest, README) · übernommen · Mensch entschied: TypeScript, SQLAlchemy, venv+pip   

29.11.2026 · Sprint 1 · Claude Code · US-01 Profil (API, Seite, Navigation, Tests) · [übernommen] · Mensch entschied: mit US-01 starten, Umsetzungsvorschlag freigegeben, [Abnahme erfolgt]   
 
29.11.2026 · Sprint 1 · Claude Code · Import-Liste erstellt und danach überarbeitet · Mensch entschied: kompakte Zeilen, nur Name/Datum/Distanz/Dauer, Ergebnis soll nicht dauerhaft stehen bleiben  

30.11.2026 · Sprint 1 · Claude Code · US-04/05/06 Dashboard (Berechnung, API, Seite, Tests); Regel aus US-06 an echten Läufen geprüft und verworfen · Mensch entschied: Einordnung locker/intensiv vorerst weglassen, US-04 und US-06 überarbeiten, Garmin später zusätzlich zum manuellen Upload  

30.11.2026 · Sprint 1 · Claude Code · Klickbarer Entwurf v2 · [übernommen/angepasst] · Mensch entschied: Neugestaltung gewünscht, Designrichtung an eigener App orientiert, Reiter neu    

01.12.2026 · Sprint 1 · Claude Code · US-13 Design, Navigation, Aktivitäten (Streckenform, Namen, Tests) · [übernommen] · Mensch entschied: Entwurf v2 nach Rückmeldungen freigegeben, Start und Coach zusammengelegt  

01.12.2026 · Sprint 1 · Claude Code · US-09 Empfehlung nach Regeln (Regeln, API, Seite „Heute“, Tests, Simulation) · [übernommen/angepasst] · Mensch entschied: Knöpfe statt Check-in, zuerst Regeln, KI-Auswahl (US-15) als Must  

02.12.2026 · Sprint 1 · Claude Code · US-08 Anpassung an den Tag (Regeln, API, Knöpfe, Tests) · [übernommen/angepasst] · Mensch entschied: Knöpfe statt Check-in, eigene Story US-17 für harte Einheiten  

02.12.2026 · Sprint 2 · Claude Code · US-17 harte Einheiten (Angebot, Stufen, Wechsel, gemerkte Intervalle, Tests, Simulation) · [übernommen/angepasst] · Mensch entschied: Angebot statt Vorschrift, Schwelle und VO2max im Wechsel, sanfter Einstieg bis 3×8, Vorlage 4×4, Regel 11 mit denselben Stufen  

07.12.2026 · Sprint 2 · Claude Code · Tests von 725 auf 467 Fälle reduziert, mit 437 eingebauten Fehlern vorher und nachher geprüft · [übernommen] · Mensch entschied: Tests reduzieren  

07.12.2026 · Sprint 2 · Claude Code · T-14 KI-Anbieter verglichen (Gemini, Groq, OpenRouter, Ollama; offizielle Quellen) · [übernommen/angepasst] · Mensch entschied: Anbieter  

08.12.2026 · Sprint 2 · Claude Code · US-15 Persönliche Auswahl durch die KI (erlaubte Einheiten, Prüfung, Einwilligung, Hinweisfeld, freier Tag auf Wunsch, neue Warum-Darstellung, Tests) und Wiki „KI im Coach“ · [übernommen/angepasst] · Mensch entschied: Textfeld aufklappbar, Spielraum mit Verstand, Text zusätzlich zu den Knöpfen, einmal einwilligen und Text nur für den Tag, Beta, kurzer Lauf am freien Tag  

09.12.2026 · Sprint 2 · Claude Code · US-07 Aktivität im Detail (eigene Seite, Strecke ohne Kartendienst, Verläufe Puls/Pace/Höhe/Kadenz, Splits und Intervalle, Höhenmeter und Ø Kadenz von der Uhr, Ergänzen beim erneuten Import, Umbenennen auf der Detailseite, Suche nach Name und Datum, Tests) · Mensch entschied: eigene Seite, Verläufe zum Umschalten, Kilometer und Runden, Suche nach Name und Datum, Umbenennen nur auf der Detailseite, Kadenz und Höhenmeter dazu, Werte der Uhr verwenden, echte Karte erst später und nur auf Wunsch (neues Issue erstellt)   

09.12.2026 · Sprint 2 · Claude Code · US-11 Feedback einmal pro Tag unter der Empfehlung (Tabelle, Endpunkt, Ja/Nein mit optionalem Text, Tests) · [angepasst] · Mensch entschied: einmal pro Tag statt pro Empfehlung, unter der Karte statt darin, kein Ändern nach dem Senden, kein CSV-Export, Hinweistext nicht speichern  

11.12.2026 · Sprint 2 · Claude Code · US-12 Löschen (Lauf auf der Detailseite, alle Daten im Profil, Rückfrage, secure_delete, Tests mit Prüfung der Datenbankdatei) · [übernommen] · Mensch entschied: Löschen nach Rückfrage, gelöschte Läufe wieder importierbar  

13.12.2026 · Sprint 2 · Claude Code · US-14 Fortschritt (Endpunkt, Höhenmeter pro Lauf, Wochenkarte mit Läufen pro Tag und Tooltip, Verlauf in km mit Achse und Monaten, Zurück zu Fortschritt, altes Dashboard entfernt) und Fehler „lang“ nach nur harten Läufen behoben · [angepasst] · Mensch entschied: nur km im Verlauf, keine Kalenderwochen, Monate an der x-Achse, Klick auf Lauf öffnet ihn, Regel für lange Läufe muss auch bei unregelmäßigem Laufen stimmen  

15.12.2026 · Sprint 2 (aus Sprint 3 vorgezogen) · Claude Code · US-20 Garmin-Abruf (Schlüssel im Profil, verschlüsselt mit cryptography, Ablaufanzeige und Erneuern, Abruf auf der Import-Seite mit Ergebnis wie beim Datei-Import, Tests mit nachgebautem Garmin) · [übernommen] · Mensch entschied: Schlüssel im Profil statt .env, verschlüsselt speichern, cryptography freigegeben, Ablauf anzeigen, Trennen ohne Papierkorb  

15.12.2026 · Sprint 2 · Claude Code · US-26 Alternative übernehmen (optionale Alternative in der Antwort der KI, Prüfung im Code nur locker/kurz und nie bei Beschwerden, Endpunkt zum Übernehmen, Anzeige unter dem Hinweis mit Fokus auf die neue Empfehlung, Tests mit nachgebauter KI) · [übernommen]    

16.12.2026 · Sprint 2 · Claude Code · US-28: Vorschau der kommenden Tage mit Details und Ruhetag nach harten oder langen Tagen mit Claude Code umgesetzt (Berechnung aus denselben Regeln, Anzeige, Tests). [übernommen].  Mit Simulation über 16 Wochen und im Browser mit einer Kopie der eigenen Daten geprüft.  

16.12.2026 · Sprint 2 · Claude Code · US-29: Wahl der Art der Intervalle mit Claude Code umgesetzt (Regeln, Anweisung an die KI, Tests). Mit Simulation über 16 Wochen und echten KI-Antworten mit erfundenen Daten geprüft [übernommen] · als folge dessen Pulszonen Issue angepasst   

16.12.2026 · Sprint 2 · Claude Code · US-30: Dokumentation und README aktualisiert [Struktur angepasst, gekürzt und übernommen]

17.12.2026 · Sprint 2 · Claude Code · US-32: Läufe kurz nacheinander als eine Einheit mit Claude Code umgesetzt (Einordnung, Anzeige in Heute, Aktivitäten und Fortschritt, Tests). Mit Simulation über 16 Wochen, den eigenen Läufen und im Browser geprüft.  

22.12.2026 · Sprint 3 · Claude Code · US-22: Pulszonen mit Claude Code umgesetzt (Schätzung, Übernahme von Garmin, Anzeige auf Detailseite und in Fortschritt, neue Gliederung des Profils, Tests). Mit den eigenen FIT-Dateien und im Browser mit einer Kopie der eigenen Daten geprüft.  

23.12.2026 · Sprint 3 · Claude Code · US-34: Läufe nach Pulszonen einordnen und hartes Training von hohem Puls beim lockeren Laufen unterscheiden, mit Claude Code umgesetzt (Recherche, Regeln, Tests). Mit Simulationen, den eigenen Läufen und im Browser geprüft.  

25.12.2026 · Sprint 3 · Claude Code · US-33: Planung der nächsten 7 Tage mit Claude Code umgesetzt (Entwürfe, Regeln, Planungsseite, Tests). Mit Simulationen über 16 Wochen, im Browser mit einer Kopie der eigenen Daten und mit echten KI-Antworten zu erfundenen Daten geprüft.