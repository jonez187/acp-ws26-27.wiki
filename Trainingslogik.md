> **Status:** Entwurf vom 01.12.2026, noch nicht umgesetzt (US-09, US-08).
> **Heuristik, nicht wissenschaftlich validiert.** Die App ersetzt keine Trainerin, keinen Trainer und keine ärztliche Beratung.

## Grundprinzip

**Die Regel entscheidet, die KI erklärt.** Das Backend bestimmt die Empfehlung nach festen Regeln. Gleiche Daten führen immer zur gleichen Empfehlung. Die KI formuliert nur die Erklärung und kann die Empfehlung nicht ändern. Ohne KI erscheint ein fester Text pro Regel.

## Eingaben

| Quelle | Verwendet wird |
|---|---|
| Importierte Läufe | Datum, Laufzeit ohne Pausen, Puls, ohne Puls das Tempo |
| Profil | Ziel, Erfahrungsniveau, Lauftage pro Woche, maximale Herzfrequenz (optional) |
| Knöpfe auf „Heute“ | „Weniger Zeit“, „Fühl mich nicht gut“ |

Die Empfehlung gilt für heute. Wer heute schon gelaufen ist, bekommt die Empfehlung für morgen.

## Regeln

Die Regeln werden von oben nach unten geprüft, **die erste passende gewinnt**. „Tage davor“ zählt ab dem Tag vor der Empfehlung.

| # | Bedingung | Empfehlung | Warum |
|---|---|---|---|
| 1 | „Fühl mich nicht gut“ | Ruhetag | Das Befinden geht vor, auch bei zu wenig Daten. |
| 2 | weniger als 3 Läufe in den 14 Tagen davor | locker, 30–45 min (Einsteiger\*in 20–30 min), als „allgemeine Empfehlung“ gekennzeichnet | Zu wenig Daten für eine persönliche Empfehlung. |
| 3 | geplante Lauftage in den 6 Tagen davor erreicht | Ruhetag | Das eigene Pensum ist geschafft. |
| 4 | am Vortag hart oder lang gelaufen | locker und kurz | Nach einer belastenden Einheit folgt eine leichte. |
| 5 | Laufzeit der 7 Tage davor über 130 % des Wochenschnitts der 3 Wochen davor (ab 28 Tagen Daten) | locker und kurz | Der Umfang ist deutlich gestiegen. |
| 6 | Ziel Halbmarathon oder Marathon und kein langer Lauf in den 6 Tagen davor | lang | Ausdauer für das Ziel. |
| 7 | nicht Einsteiger\*in, in den 6 Tagen davor nichts Hartes und kein unklarer Lauf, längster Lauf der 28 Tage mindestens 40 min | hart, 40–45 min | Ein Reiz pro Woche, nur wenn die Daten klar dafür sprechen. |
| 8 | sonst | locker | Lockere Läufe sind die Grundlage. |

### Anpassung an den Tag

- **„Weniger Zeit“:** Aus jeder Lauf-Empfehlung (Regel 2 und 4–8) wird ein lockerer Lauf von 20–30 min.
- **„Fühl mich nicht gut“:** Es greift Regel 1. Beschwerden werden nicht gedeutet.
- Beides gilt nur für diesen Tag und lässt sich zurücknehmen.

## Arten von Einheiten

| Art | Dauer | Ablauf und Intensität |
|---|---|---|
| **Ruhetag** | – | kein Lauf |
| **Locker** | 90–110 % der üblichen Dauer | gleichmäßig, man kann sich dabei unterhalten |
| **Locker und kurz** | 60–75 % der üblichen Dauer, mindestens 20–25 min | wie locker |
| **Lang** | 90–105 % des Richtwerts, höchstens 150 min | gleichmäßig, man kann sich dabei unterhalten |
| **Hart** | 40–45 min | 10 min einlaufen, 5 × 3 min zügig mit 2 min Trabpause dazwischen, 10 min auslaufen |

- **Übliche Dauer** = Median der Laufzeiten der 28 Tage davor, begrenzt auf 25–75 min.
- **Richtwert** = längster Lauf der 28 Tage davor, mindestens 1,2 × Median, höchstens 150 min.
- **Rundung:** auf 5 min, beim langen Lauf die untere Grenze immer aufwärts. Die Spanne umfasst mindestens 5 min.
- **Tempovorgaben** gibt es im MVP nicht.

## Einordnung der Läufe

**Hart**
- Mit Puls: mindestens 15 % der Zeit über 90 % der maximalen Herzfrequenz. Diese kommt aus dem Profil, sonst gilt der höchste gemessene Wert.
- Ohne Puls: Die schnellsten 2 Minuten sind mindestens 10 % schneller als die Median-Pace der 28 Tage bis zu diesem Lauf.

**Lang:** mindestens 90 % des Richtwerts.

**Unklar:** Die Daten reichen für die Einordnung „hart“ nicht aus, z. B. kein Puls und weniger als 3 Läufe in 28 Tagen. Im Zweifel empfiehlt die App nichts Hartes.

## Beispiel (erfundene Daten)

Profil: Halbmarathon, Fortgeschritten, 4 Lauftage. Empfehlung für Donnerstag. In den 28 Tagen davor: übliche Dauer 45 min, längster Lauf 70 min. Letzte Läufe: Samstag 70 min (lang), Dienstag 45 min locker, Mittwoch 43 min Intervalle (hart).

1. Befinden gut → Regel 1 greift nicht.
2. Genug Läufe → Regel 2 greift nicht.
3. 3 von 4 Lauftagen in den 6 Tagen davor → Regel 3 greift nicht.
4. Gestern hart → **Regel 4: locker und kurz, 25–35 min**

Begründung in der App: „Gestern waren Intervalle dran. Heute reicht ein kurzer, lockerer Lauf.“

## Rolle der KI

- **Bekommt:** Empfehlung, Regel, Begründungsfakten und zusammengefasste Kennzahlen, Ziel und Niveau.
- **Bekommt nie:** Dateien, Messpunkte, Orte, Namen.
- **Liefert:** eine Erklärung in 3–4 Sätzen, als „KI-generiert“ gekennzeichnet.
- **Prüfung:** Enthält der Text Zahlen, die nicht übergeben wurden, erscheint der feste Text der Regel. Das gilt auch bei Fehlern, ohne Schlüssel oder nach 10 Sekunden.

Mögliche Weiterentwicklung (nicht entschieden): Die KI wählt innerhalb der von den Regeln erlaubten Einheiten aus und berücksichtigt dabei einen freien Text.

## Wie der Entwurf entstanden ist

Die Regeln wurden vor der Umsetzung an 10 echten Läufen einer Person und an 8 erfundenen Läufer\*innen über je 26 Wochen simuliert, jeweils mit und ohne ausgelassene Einheiten.

| Gefundenes Problem | Änderung |
|---|---|
| Die Ø-Pace erkannte Intervalle nicht zuverlässig (Trabpausen senken den Schnitt). | Einordnung über die Zeit mit hohem Puls |
| Lockere Läufe von 80–100 % des Medians wurden immer kürzer (40 → 22 min). | 90–110 % |
| Wer immer 45 min läuft, bekam nie eine harte Einheit. | Mindestens 40 statt 50 min beim längsten Lauf, harte Einheit 40–45 min |
| „Diese Woche kein langer Lauf“ traf jeden Montag zu. | „in den 6 Tagen davor“ |
| Bei zu wenig Daten wurde trotz schlechtem Befinden ein Lauf empfohlen. | Befinden steht an erster Stelle |

## Grenzen

- Die Schwelle für harte Läufe beruht auf wenigen Läufen einer einzigen Person.
- Die Einordnung ohne Puls wurde noch nicht erprobt.
- Ohne Angabe der maximalen Herzfrequenz werden Läufe von Personen, die nie hart laufen, zu oft als hart eingestuft. Die Empfehlung wird dadurch vorsichtiger.
- Nach einer Pause kann Regel 5 mehrere Tage hintereinander greifen, weil der Vergleichswert niedrig ist.
- Wer nur 2 Lauftage hat, macht einen großen Teil des Umfangs im langen Lauf. Dieser wuchs in der Simulation bei Einsteiger\*innen in 26 Wochen von rund 35 auf 95 min.
- Die Simulation zeigt, ob sich die Regeln stabil verhalten, nicht, ob die Empfehlungen sportlich gut sind.

## Änderungshistorie

| Datum | Änderung | Begründung |
|---|---|---|
| 01.12.2026 | Erste Fassung | Vorbereitung von US-09 |