> **Status:** Version 3.7 vom 25.12.2026, umgesetzt mit US-09, US-16, US-08, US-17, US-15, US-26, US-27, US-28, US-29, US-30, US-32, US-33, US-34 und US-35.    

> **Heuristik, nicht wissenschaftlich validiert.** Die App ersetzt keine Trainerin, keinen Trainer und keine ärztliche Beratung.

## Grundprinzip

Der Coach lernt aus den importierten Läufen den eigenen Wochenrhythmus und empfiehlt danach die nächste Einheit. **Schutzregeln gehen immer vor.** Gleiche Daten führen immer zur gleichen Empfehlung. Die Begründung („Warum gerade das?“) nennt die Regel und die verwendeten Läufe. Was der Coach nur vorschlägt (Nachholen, eine harte Einheit statt locker, ein nicht idealer Wunsch), entscheidet die Person selbst.

## Eingaben

| Quelle | Verwendet wird |
|---|---|
| Importierte Läufe | Datum, Laufzeit ohne Pausen, Puls, Runden, ohne Puls das Tempo |
| Profil | Ziel, maximale Herzfrequenz (freiwillig), Geburtsjahr (freiwillig) |
| Knöpfe auf „Heute“ | „Passt“, „Weniger Zeit“, „Fühl mich nicht gut“ |
| Entscheidung in der App | Vorschläge annehmen oder ablehnen |
| Hinweis an den Coach (freiwillig, mit KI) | Wünsche und Angaben zum Tag als freier Text |

Lauftage und Erfahrungsniveau werden nicht abgefragt, sondern aus den Läufen abgeleitet. Die Empfehlung gilt für heute. Wer heute schon gelaufen ist, bekommt die für morgen.

## Regeln

Geprüft wird von oben nach unten, **die erste passende gewinnt**. „Tage davor“ zählt ab dem Tag vor der Empfehlung.

| # | Bedingung | Empfehlung |
|---|---|---|
| 1 | „Fühl mich nicht gut“ | Ruhetag |
| 2 | Wiedereinstieg: mehr als 21 Tage ohne Lauf, bis 21 Tage nach dem ersten Lauf danach | locker mit 2/3, dann 5/6, dann der vollen üblichen Dauer von vor der Pause (je Woche). Ruhetag, wenn am Vortag gelaufen wurde oder die Lauftage von vor der Pause erreicht sind |
| 3 | weniger als 3 Läufe in den 14 Tagen davor | locker, als „allgemein“ gekennzeichnet: 30–45 min, ohne Lauf ab 30 min in den letzten 28 Tagen 20–30 min |
| 4 | im Rhythmus ein freier Tag | Ruhetag. Nach mindestens 4 Tagen ohne Lauf stattdessen locker |
| 5 | ohne Rhythmus oder an wechselhaften Tagen: übliche Lauftage in den 6 Tagen davor erreicht | Ruhetag |
| 6 | am Vortag hart oder lang gelaufen *(Ausnahme: hart am Vortag und lang heute sind beide üblich)* | Ruhetag. Ein kurzer lockerer Lauf geht auf Wunsch, die Begründung sagt das dazu |
| 7 | Laufzeit der 7 Tage davor über 130 % der stärksten der 3 Wochen davor (ab 28 Tagen Daten) | locker und kurz |
| 8 | harte oder lange Einheit in den 3 Tagen davor vorgezogen | locker |
| 9 | Ziel Halbmarathon oder Marathon, kein langer Lauf im Rhythmus und in den 6 Tagen davor: an einem üblichen Lauftag, möglichst am Wochenende | lang |
| 10 | im Rhythmus ein harter, langer oder lockerer Tag | hart, lang oder locker. Statt hart locker, wenn es schon 2 harte Einheiten in den 6 Tagen davor gab |
| 11 | ohne Rhythmus: Ziel Halbmarathon oder Marathon, kein langer Lauf in den 6 Tagen davor | lang |
| 12 | ohne Rhythmus oder an wechselhaften Tagen: in den 6 Tagen davor nichts Hartes und kein unklarer Lauf, längster Lauf mindestens 40 min, 3 von 4 Wochen mit mindestens 2 Lauftagen, kein harter Tag im Rhythmus und am Folgetag nichts Hartes oder Langes | hart |
| 13 | sonst | locker |

Danach gelten die Anpassung an den Tag, Vorschläge und Wünsche an den Coach (siehe unten).

## Anpassung an den Tag

- **„Fühl mich nicht gut“:** Ruhetag (Regel 1), auch bei zu wenig Daten. Solange das gilt, wird nichts zum Nachholen vorgeschlagen. Beschwerden werden nicht gedeutet.
- **„Weniger Zeit“:** lockerer Lauf von 20–30 min, nie länger als geplant. Das gilt auch für eine nachgeholte Einheit. An Ruhetagen fehlt der Knopf.
- **„Passt“:** ändert nichts und wird für das Feedback gespeichert.
- Alle drei gelten nur für ihren Tag und lassen sich zurücknehmen. „Warum?“ nennt die Anpassung und was geplant war.  

## Vorschau auf die Woche

Unter „Diese Woche“ zeigt die App für die restlichen Tage der Woche die voraussichtliche Einheit: locker, lang, hart oder Pause, ohne Minuten.

- Berechnet wird sie mit denselben Regeln wie die Empfehlung. Die App geht die Tage nacheinander durch und nimmt an, dass jeder Tag wie empfohlen gelaufen wird.
- Die Empfehlung für heute zählt so, wie sie gerade gilt, also mit „Weniger Zeit“, einem übernommenen Vorschlag oder einem Hinweis an den Coach. Die folgenden Tage ändern sich mit.
- Läuft jemand wie angenommen, ist die Empfehlung am nächsten Tag dieselbe wie in der Vorschau. Geprüft mit einer Simulation über 16 Wochen und 44 Lauftypen, auch 6 Tage im Voraus.
- Keine Vorschau bei zu wenig Daten,
- Die KI wird dafür nicht gefragt.  
- Antippen eines Tages zeigt die Einheit genauer, etwa welche Intervalle und ungefähr wie lange.


## Rhythmus

- **Gewohnheit entsteht,** wenn an 2 der letzten 3 gleichen Wochentage dieselbe Art gelaufen wurde.
- **Sie bleibt,** solange es 3 der letzten 8 sind. Sonst würde der Rhythmus mit jedem Ausfall schrumpfen.
- **Wechselhaft** ist ein Tag, an dem mal so und mal so gelaufen wurde, oder an dem zuletzt erstmals gelaufen wurde.
- **Ein Rhythmus ist erkannt** bei mindestens 2 festen Tagen, auf die mindestens zwei Drittel der Läufe der letzten 3 Wochen fallen.  
- **„Warum gerade das?“** nennt die letzten 4 Läufe, die eine Gewohnheit zeigen, nicht alle aus 8 Wochen.  

## Ausgefallene Einheiten

Fehlt eine harte oder lange Einheit, schlägt der Coach bis zu 2 Tage danach vor, sie nachzuholen. Die Person entscheidet: **nachholen oder weglassen**, beides lässt sich zurücknehmen. Ohne Entscheidung bleibt die normale Empfehlung.

Kein Vorschlag, wenn am nächsten Tag etwas Hartes oder Langes ansteht, am Vortag hart oder lang gelaufen wurde, der Umfang deutlich gestiegen ist, die Einheit vorgezogen wurde oder „Fühl mich nicht gut“ gilt.

## Harte Einheiten als Angebot

Wer nur locker läuft, bekommt harte Einheiten **angeboten**, nicht vorgeschrieben. Annehmen oder ablehnen geht mit einem Klick.

- **Für wen:** mindestens 3 Lauftage pro Woche, 3 von 4 regelmäßige Wochen, längster Lauf mindestens 40 min, kein harter Tag im Rhythmus.
- **Wann:** an einem üblichen lockeren Tag, nicht direkt neben einem harten oder langen Tag. Bei Ziel 10 km, Halbmarathon oder Marathon jede Woche, bei „fitter werden“ alle zwei Wochen.
- **Wechsel:** Schwelle und VO2max im Wechsel, beginnend mit Schwelle.
- **Stufen:** eine höher, wenn die vorige Einheit dieser Art gelaufen wurde. Eine zurück nach mehr als zwei Wochen ohne harte Einheit.

| Stufe | Schwelle | VO2max |
|---|---|---|
| 1 | 3 × 5 min, 2 min Pause | 4 × 2 min, 2 min Pause |
| 2 | 3 × 6 min, 2 min Pause | 4 × 3 min, 3 min Pause |
| 3 | 3 × 8 min, 2 min Pause | 4 × 4 min, 3 min Pause |

Eigene Intervalle auf der höchsten Stufe bleiben erhalten, solange die Einheit höchstens 75 min dauert.

## Wünsche an den Coach

Wer dem Coach schreibt, was heute los ist, bekommt eine Antwort der KI (siehe [[KI-im-Coach]]). Ob ein Wunsch geht, legen **die Regeln** fest, nicht die KI. Es gibt drei Stufen:

| Stufe | Was passiert |
|---|---|
| **Passt** | Der Wunsch wird direkt zur Empfehlung. |
| **Geht, aber nicht ideal** | Es bleibt beim Geplanten. Die KI nennt, was dagegen spricht. Der Wunsch steht als Vorschlag darunter und lässt sich übernehmen oder verwerfen. |
| **Geht nicht** | Es bleibt beim Geplanten. Die KI nennt den Grund. An einem Ruhetag wird ein kurzer lockerer Lauf vorgeschlagen, wenn er passt. |

| Wunsch | Passt | Geht, aber nicht ideal | Geht nicht |
|---|---|---|---|
| **Laufen am freien Tag** (kurz und locker) | auch direkt nach einem harten oder langen Tag | – | 6 Tage in Folge gelaufen; mehr Lauftage als in jeder der 3 Wochen davor; ohne festen Rhythmus schon die üblichen Lauftage erreicht |
| **Harte Einheit** | sonst; steht die nächste harte Einheit im Rhythmus in den nächsten 2 Tagen an, wird sie vorgezogen | zweite harte Einheit in 7 Tagen und damit mehr als ein Drittel der Läufe hart (nicht beim Vorziehen); statt des langen Laufs, wenn er dann in der Woche fehlt | in den 2 Tagen davor hart oder unklar; am Vortag lang; schon 2 harte in den 6 Tagen davor; am nächsten Tag der lange Lauf; längster Lauf unter 40 min; statt des langen Laufs bei Ziel Halbmarathon oder Marathon; als zusätzlicher Lauf, wenn auch ein kurzer nicht geht |
| **Langen Lauf vorziehen** | der lange Tag kommt in den nächsten 2 Tagen | statt einer harten Einheit, die dann ausfällt | am Vortag hart oder unklar; letzter langer Lauf weniger als 5 Tage her; langer Tag erst später oder keiner im Rhythmus |

- **Nichts Anstrengendes** gibt es beim Wiedereinstieg, bei zu wenig Daten, nach deutlich mehr Umfang (Regel 7), nach „Weniger Zeit“ und bei Beschwerden im Hinweis.
- **Den langen Lauf vorzuziehen** geht auch nach 6 Lauftagen in Folge. Er kommt nicht dazu, sondern tauscht den Tag.
- Entscheidungen gelten nur für ihren Tag. Ändert sich die Empfehlung, etwa durch einen neuen Lauf, verfällt der Vorschlag.  
- **Eine harte Einheit vorzuziehen** kommt nicht dazu, sondern ersetzt die nächste aus dem Rhythmus. An deren Tag ist danach Ruhetag (einen Tag später) oder ein lockerer Lauf (zwei Tage später), wie beim langen Lauf. „Mit morgen tauschen“ zählt als Wunsch nach der Einheit von morgen. Den Lauf von heute auf einen späteren Tag verschieben kann der Coach nicht, er entscheidet nur über den Tag selbst. Dann bleibt es beim Geplanten. Fällt eine harte oder lange Einheit aus, schlägt der Coach ohnehin vor, sie nachzuholen (siehe „Ausgefallene Einheiten“).  

## Eigene Planung  

Der Coach schlägt für die nächsten 7 Tage etwas vor. Auf der Seite „Deine nächsten 7 Tage“ lassen sich Einheiten auf andere Tage legen, tauschen oder ändern (Pause, locker, hart, lang). Der Coach prüft jede Änderung und nennt den Grund mit den betroffenen Tagen, wenn etwas nicht oder nicht ideal passt. Hinweise lassen sich wegklicken, sie ändern nichts an der Planung. Die KI ist daran nicht beteiligt.

**Wie geprüft wird:** Immer alle 7 Tage zusammen, unter der Annahme, dass jeder Tag so gelaufen wird. Es gibt drei Stufen:

| Stufe | Wann |
|---|---|
| **Passt** | Keine Grenze ist verletzt. |
| **Nicht ideal** | Eine zusätzliche harte Einheit macht mehr als ein Drittel der Läufe hart, der Umfang steigt deutlich, oder danach fällt eine übliche Einheit aus. Es wird trotzdem übernommen. |
| **Geht nicht** | Es gelten dieselben Grenzen wie bei Wünschen, zum Beispiel für den Abstand zwischen harten und langen Tagen. Es wird nicht übernommen. Wenn möglich, bietet der Coach an, eine zweite Einheit um bis zu 2 Tage mitzuverschieben. |

**Umfang:** Verglichen werden die Minuten der 7 Tage mit der stärksten der letzten drei Wochen. Bis 30 % mehr passt, bis 50 % mehr ist nicht ideal, darüber geht es nicht. Was der Coach selbst vorschlägt, ist nie zu viel. Es ist egal, an welchem Tag ein zusätzlicher Lauf liegt.

**Die 7 Tage danach** werden mit geprüft. Fällt dort eine übliche harte oder lange Einheit aus, nennt der Coach den Tag und bietet, wenn möglich, einen Ersatztag an. Beispiel: Die harte Einheit kommt auf Freitag, dann fällt der lange Lauf am Samstag aus. Der Coach schlägt den Sonntag vor. Liegt die gleiche Einheit höchstens 3 Tage vor ihrem üblichen Tag, gilt sie als vorgezogen und nicht als ausgefallen.

**Der Rhythmus bleibt:** Ein verschobener Lauf zählt für Rhythmus und Umfang an seinem ursprünglichen Tag, für die Erholung an dem Tag, an dem er gelaufen wurde. Wird dieselbe Einheit drei Wochen hintereinander auf denselben Wochentag gelegt, ist das der neue Rhythmus.

**Am Tag selbst:**
- Die geplante Einheit ist die Empfehlung. „Warum gerade das?“ nennt die eigene Planung.
- Wie die Einheit genau aussieht, etwa die Dauer oder die Intervalle, bestimmt weiter der Coach.
- Passt sie wegen neuer Läufe nicht mehr, gilt die normale Empfehlung, und die Karte nennt den Grund.
- „Weniger Zeit“, „Fühl mich nicht gut“ und Hinweise an den Coach gehen vor.
- Nach verschobenen oder gestrichenen Einheiten fragt der Coach nicht, ob sie nachgeholt werden sollen.

## Arten von Einheiten

| Art | Dauer | Ablauf |
|---|---|---|
| **Ruhetag** | – | kein Lauf |
| **Locker** | 90–110 % der üblichen Dauer | gleichmäßig, man kann sich unterhalten |
| **Locker und kurz** | 60–75 % der üblichen Dauer, mindestens 20–25 min | wie locker |
| **Lang** | vom letzten langen Lauf bis 5 min mehr, mindestens ab der Grenze für „lang“, höchstens 150 min | gleichmäßig, man kann sich unterhalten |
| **Hart** | Intervalle plus je 10 min Ein- und Auslaufen | nach Stufe, siehe oben |

- **Steigerung, langer Lauf:** 5 min mehr als der letzte, höchstens das 2,5-Fache der üblichen Dauer. Ein Ausreißer nach oben, etwa ein Wettkampf, zählt höchstens 5 min mehr als der mittlere der letzten 3.
- **Steigerung, lockere Läufe:** nur bei Ziel Halbmarathon und Marathon. 5 min länger, wenn die übliche Dauer in den 21 Tagen davor nicht schon so viel gewachsen ist, höchstens bis 70 min übliche Dauer.
- **Übliche Dauer:** Median der letzten 28 Tage ohne harte Läufe, ohne Läufe am Tag nach einem harten und ohne den längsten einer Woche, wenn er heraussticht. Für die Empfehlung begrenzt auf 20–75 min.
- **Übliche Lauftage:** stärkste der letzten 4 Wochen (in der jüngsten zählen die 6 Tage davor), 2 bis 6.
- **Der erste lange Lauf** dauert 100–110 % der Grenze für „lang“.
- **Rundung** auf 5 min, beim langen Lauf die untere Grenze aufwärts. Tempovorgaben gibt es nicht.

## Einordnung der Läufe  

**Einheiten:** Läufe am selben Tag mit höchstens 30 Minuten Pause dazwischen zählen für den Coach als eine Einheit, etwa getrennt aufgezeichnetes Ein- und Auslaufen. Jede Aufzeichnung wird zuerst für sich eingeordnet. Die Einheit ist hart, wenn eine davon hart ist, und dauert so lange wie alle zusammen, ohne die Pausen. Ob sie lang ist, richtet sich nach dieser Dauer. Läufe mit mehr Pause dazwischen, etwa morgens und abends, bleiben getrennt. Auch „Aktivitäten“ und „Fortschritt“ zählen und zeigen eine Einheit als einen Lauf. Die einzelnen Aufzeichnungen lassen sich dort aufklappen, und jede behält ihre Detailseite mit Links zu den anderen Teilen der Einheit.  

**Hart**, wenn eines davon zutrifft:
1. **Intervalle in den Runden:** mindestens 2 ähnlich lange schnelle Abschnitte mit ähnlich langen, im Mittel mindestens 20 % langsameren Pausen.
2. **Puls:** mindestens 15 % der Zeit über der Mitte von Zone 4. Bei geschätzten Zonen sind das 86 % der maximalen Herzfrequenz. Der Puls muss für mindestens die Hälfte der Zeit vorliegen.
3. **Tempo, nur wenn der Puls nichts aussagt:** Die Pace der schnellsten 2 Minuten ist mindestens 18 % schneller als die Median-Pace der 28 Tage bis zu diesem Lauf (mindestens 3 Läufe).

**Warum die Mitte von Zone 4?** Auch lockere Läufe kommen oft an den Anfang von Zone 4, etwa am Berg oder bei Hitze. In einer Simulation mit erfundenen Personen galten 20 % der lockeren Läufe als hart, wenn die ganze Zone 4 zählte, ab der Mitte nur 2 %.

**Wenn die Zonen nur geschätzt sind:** Ohne eingetragene maximale Herzfrequenz, eigene Zonen oder Zonen von Garmin kann die Schätzung weit danebenliegen. Dann zählt auch der eigene übliche Puls:
- Üblich ist der mittlere Puls der ruhigeren Hälfte der Läufe aus den letzten 56 Tagen (mindestens 4 Läufe ab 15 Minuten).
- Anstrengend ist es ab 12 % über diesem Wert.
- Die Grenze für hart ist das Mittel aus diesem Wert und der Mitte der geschätzten Zone 4. Lassen sich keine Zonen schätzen, gilt nur der eigene Wert.

**Schwelle oder VO2max:** Hat ein Lauf Intervalle, entscheidet der Puls in der zweiten Hälfte der letzten zwei schnellen Abschnitte: Zone 4 ist Schwelle, Zone 5 ist VO2max. Am Anfang eines Abschnitts hinkt der Puls hinterher und sagt noch wenig aus. Die Länge entscheidet (ab 5 Minuten Schwelle, darunter VO2max), wenn
- die Abschnitte kürzer als 3 Minuten sind,
- der Puls fehlt oder nicht über Zone 3 kommt,
- die Zonen nur geschätzt sind.  

**Hart gelaufen oder hart trainiert?** Wer schon beim lockeren Laufen einen hohen Puls hat, etwa am Anfang, strengt sich an, trainiert aber nicht gezielt hart. Der Coach unterscheidet deshalb:
- Für die **Erholung** zählt jeder harte Lauf. Am Tag danach ist erst einmal Pause.
- Als **Gewohnheit** für harte Einheiten zählt ein harter Lauf nur, wenn er sich von den eigenen Läufen abhebt: Er hat erkannte Intervalle, oder der Puls liegt mindestens 15 % der Zeit wenigstens 10 % über dem üblichen. So zählen auch harte Dauerläufe. Ohne Puls entscheidet das Tempo wie bisher.
- Waren mehr als die Hälfte der Läufe in vier Wochen hart, ohne sich abzuheben, steht bei „Warum gerade das?“: „Dein Puls ist bei den meisten Läufen hoch. Lauf langsamer oder mach Gehpausen.“

Diese Läufe zählen auch für die übliche Dauer und die Grenze für lange Läufe. Bisher konnte der erste lange Lauf 140 Minuten lang werden, wenn alle Läufe davor hart waren.

**Maximale Herzfrequenz**, in dieser Reihenfolge:
1. Der Wert aus dem Profil, selbst eingetragen oder von Garmin übernommen.
2. Mit Geburtsjahr der höhere von zwei Werten: 208 − 0,7 × Alter und der höchste mindestens 10 Sekunden gehaltene Puls aus den Läufen. Der wahre Wert liegt nie unter dem gemessenen, bei lockeren Läufen aber oft weit darüber.
3. Ohne Geburtsjahr nur der höchste gehaltene Puls aus den Läufen, und nur, wenn er mindestens 20 % über dem üblichen Puls liegt. Sonst entscheidet der eigene übliche Puls, und ohne Puls das Tempo.    

**Lang:** ab dem 1,2-Fachen des oberen Viertels dieser Läufe, mindestens aber 15 Minuten mehr (bei kurzen Läufen unter 40 Minuten entsprechend weniger, z. B. 7,5 Minuten bei 20). Höchstens 140 Minuten, ein Lauf ab 140 Minuten ist immer lang. Das obere Viertel statt des Medians, damit kurze Erholungsläufe die Grenze nicht drücken.

**Unklar:** Die Daten reichen nicht aus. Im Rhythmus zählt der Lauf als locker.  

### Pulszonen (US-22)

Die App teilt den Puls in fünf Zonen: Sehr locker, Locker, Zügig, Schwelle, Maximal. Festgelegt sind sie durch die Obergrenzen der Zonen 1 bis 4, Zone 5 reicht bis zum maximalen Puls.

**Woher die Zonen kommen**, in dieser Reihenfolge:
1. Selbst im Profil unter „Puls & Zonen“ eingetragen.
2. Von Garmin übernommen. Das passiert nur auf Knopfdruck im Profil, nie beim Abruf der Läufe. Die App liest die Zonen und den maximalen Puls aus der FIT-Datei des neuesten Laufs, denn dort stehen die Zonen, die auf der Uhr eingestellt sind.
3. Geschätzt aus der maximalen Herzfrequenz (siehe „Einordnung der Läufe“): Zone 1 bis 60 %, Zone 2 bis 75 %, Zone 3 bis 82 %, Zone 4 bis 90 %. Im Profil steht, ob die Schätzung aus der eingetragenen Herzfrequenz, dem Alter oder den Läufen kommt.  

Das Alter und die Formel „220 minus Alter“ nutzt die App nicht. Die Formel liegt bei einzelnen Personen oft mehr als 10 Schläge daneben.

**Wo sie zu sehen sind**
- Detailseite: Zeit pro Zone. Die Pulskurve lässt sich nach Zonen färben.
- Ein lockerer Lauf mit mindestens 20 % der Zeit in Zone 4 oder 5 bekommt einen Hinweis.
- Fortschritt: Verteilung der Zeit auf die Zonen pro Woche.
- Die Zeit pro Zone wird aus den gespeicherten Pulswerten berechnet, auch für alte Läufe. Sie gilt immer mit den aktuellen Zonen.

## Beispiel (erfundene Daten)

Üblich: Dienstag locker, Mittwoch 4 × 4 min, Samstag lang (75 min). Am Mittwoch fällt der Lauf aus.

- **Donnerstag:** Ruhetag, dazu der Vorschlag, die Intervalle nachzuholen. Wer annimmt und dann „Weniger Zeit“ drückt, bekommt 20–30 min locker.
- **Freitag:** Ruhetag ohne Vorschlag, denn am Samstag kommt der lange Lauf.
- **Samstag:** langer Lauf, 75–80 min. Mit „Fühl mich nicht gut“ wird daraus ein Ruhetag, und am Sonntag kommt der Vorschlag, ihn nachzuholen.

## Rolle der KI

Die KI erklärt die Empfehlung (US-10) und geht auf Hinweise ein (US-15, US-26, US-27). Sie wählt nur aus dem, was die Regeln erlauben, und der Code prüft das. Ohne KI oder bei ungültiger Antwort gilt die Empfehlung der Regeln. Einzelheiten stehen auf [[KI-im-Coach]]. 

## Wie die Regeln entstanden sind

**Version 1** wurde an 10 Läufen einer Person und an erfundenen Läufer\*innen simuliert. Nach der ersten Nutzung mit 16 Läufen zeigte der Rückblick Schwächen, daraus entstand **Version 2**:

| Beobachtung | Änderung |
|---|---|
| Schwellentraining (Intervalle mit 6 und 8 min) galt als locker. | 85 statt 90 % der maximalen HF, dazu Erkennung über Runden |
| Lange Läufe von 74 und 77 min galten als locker, weil einer mit 92 min der Maßstab war. | Vergleich mit der üblichen Dauer |
| Nach einer Pause empfahl der Coach zwei Wochen lang fast täglich „kurz“. | Vergleich mit der stärksten Woche statt mit dem Schnitt |
| Der Wochentag spielte keine Rolle. | Rhythmus lernen |
| Alle bekamen dieselben Intervalle. | Struktur aus den eigenen Runden |

Version 2 wurde an 6 erfundenen Läufer\*innen über 26 Wochen mit 0, 25 und 40 % ausgefallenen Einheiten simuliert:

| Gefundenes Problem | Änderung |
|---|---|
| Bei 25 % Ausfall schrumpfte das Training von 180 auf 67 min pro Woche. | längeres Gedächtnis für Gewohnheiten (3 von 8) |
| Lockere Läufe wurden langsam kürzer. | Der längste der Woche zählt nur dann nicht mit, wenn er heraussticht. |
| Kurze harte Läufe galten als lang. | eigene Grenze für harte Läufe |
| Wer nie hart läuft, hätte fast nur „harte“ Läufe gehabt. | Der gemessene Höchstwert gilt nur mit deutlichem Abstand zum üblichen Puls. |
| Nach einem einzelnen Lauf an einem freien Tag galt dieser Tag in der Woche darauf als Lauftag. | Bei den üblichen Lauftagen zählt der gleiche Wochentag der Vorwoche nicht. |

**Wünsche an den Coach** wurden mit 11 erfundenen Lauftypen über 16 Wochen simuliert, die ständig hart, lang oder an jedem freien Tag laufen wollen:

| Geprüft oder gefunden | Ergebnis |
|---|---|
| höchstens 2 harte Einheiten in 7 Tagen, nie an zwei Tagen hintereinander | in keinem Fall verletzt, weder bei Empfehlungen noch bei Vorschlägen |
| Kurze Läufe auch nach harten und langen Tagen führten zu über 50 Lauftagen am Stück. | Auf Wunsch gibt es nie den siebten Lauftag in Folge. |

## Grenzen

- Die Schwellenwerte sind an den Läufen einer Person mit sehr regelmäßigem Training entwickelt. Dass sie dort passen, ist kein unabhängiger Beleg.
- Was man gewohnt ist, ist nicht automatisch gutes Training.
- Der Coach braucht etwa zwei Wochen, um einen Rhythmus zu erkennen. Bis dahin ist er eher zu vorsichtig.
- Wer den Wochentag wechselt, bekommt einige Wochen lang beide Tage empfohlen.
- Intervalle werden nur erkannt, wenn die Uhr sie als Runden speichert. GPX-Dateien enthalten keine Runden.
- Wer jeden nicht idealen Wunsch übernimmt, kann dauerhaft zwei harte Einheiten pro Woche laufen, auch bei nur 3 oder 4 Läufen. Der Coach weist jedes Mal darauf hin, hält aber nicht auf.
- Die Grenzen für Wünsche (z. B. ein Drittel harte Läufe, 2 Tage Abstand) sind eigene Festlegungen und nicht durch Studien belegt.
- Fehlt ein Lauf im Import, hält der Coach die Einheit für ausgefallen.
- Wer 40 % der Einheiten auslässt, dessen Empfehlungen werden mit der Zeit kleiner.  
- Die Altersformel liegt bei einzelnen Personen oft um 10 Schläge daneben. Der eigene übliche Puls gleicht das nur zum Teil aus: Bei einer simulierten Person mit einem Maximum 17 Schläge unter der Formel übersieht der Coach noch 44 % der harten Läufe ohne erkennbare Intervalle (vorher alle). Wer seine maximale Herzfrequenz kennt, trägt sie besser ein oder übernimmt die Zonen von Garmin.
- Wer fast immer zügig läuft, hat auch einen hohen üblichen Puls. Sind die Zonen nur geschätzt, übersieht der Coach bei solchen Personen in der Simulation mehr harte Läufe als vorher (25 statt 13 % mit Geburtsjahr).
- 15 % der Zeit, die Mitte von Zone 4 und 12 % über dem üblichen Puls sind eigene Festlegungen. Eine allgemein anerkannte Grenze, ab der ein Lauf hart ist, haben wir nicht gefunden.

## Änderungshistorie

| Datum | Änderung | Begründung |
|---|---|---|
| 01.12.2026 | Erste Fassung | Vorbereitung von US-09 |
| 01.12.2026 | Untergrenze der üblichen Dauer 20 statt 25 min | Bei sehr kurzen Läufen war der lange Lauf kürzer als der lockere. |
| 01.12.2026 | Version 2 (US-16) | Rückmeldung aus der ersten Nutzung und Rückblick auf eigene Läufe |
| 02.12.2026 | Version 2.1: Anpassung an den Tag (US-08), US-17 geplant | Knöpfe statt Check-in; harte Einheiten sollen auch ohne Gewohnheit angeboten werden |
| 07.12.2026 | Harte Einheiten als Angebot, Wechsel und Stufen (US-17) | Wer nur locker läuft, wird kaum schneller. |
| 11.12.2026 | Wiedereinstieg, Steigerung, Obergrenze für harte Einheiten, Wünsche an den Coach | Simulation mit verschiedenen Lauftypen |
| 12.12.2026 | Version 3: Wünsche in drei Stufen (US-26, US-27) | Ein Wunsch soll nicht nur gehen oder nicht gehen, sondern begründet abgewogen werden. |  
| 14.12.2026 | Version 3.1: Ruhetag nach harten und langen Tagen, Vorschau auf die Woche (US-28) | Nach einer anstrengenden Einheit soll erst einmal Pause sein, ein kurzer Lauf bleibt auf Wunsch möglich. Wer immer genau wie empfohlen läuft, läuft dadurch einen Tag pro Woche weniger. |  
| 15.12.2026 | Version 3.2: harte Einheit vorziehen | Wer an einem harten Tag keine Zeit hat, soll die Einheit vorher laufen können, statt einen Grund dagegen zu bekommen. |  
| 16.12.2026 | Version 3.4: Läufe kurz nacheinander als eine Einheit (US-32) | Getrennt aufgezeichnetes Ein- und Auslaufen zählte als eigene lockere Läufe. Bei jeder harten Einheit so aufgezeichnet, sank die übliche Dauer in der Simulation im Mittel um 15 Minuten. |  
| 19.12.2026 | US-22: Pulszonen aus Profil, Garmin oder geschätzt. Anzeige auf der Detailseite und in Fortschritt. Die Trainingslogik ist unverändert. |  
| 23.12.2026 | Version 3.5: maximale Herzfrequenz mit Geburtsjahr schätzen (US-35) | Wer nur locker läuft, erreicht sein Maximum nie. Die Schätzung war dann zu niedrig, und lockere Läufe zählten als hart. |  
| 23.12.2026 | Version 3.6: Läufe nach Pulszonen einordnen (US-34) | Der Coach nutzt jetzt die eigenen Zonen statt fester 85 %. Sind sie nur geschätzt, zählt auch der eigene übliche Puls, damit weniger lockere Läufe als hart gelten. |  
| 25.12.2026 | Version 3.7: Eigene Planung (US-33) | Die nächsten 7 Tage lassen sich umstellen, der Coach prüft mit. Bisher ging das nur am Tag selbst. Wer in einer Woche anders laufen will, behält so seinen Rhythmus und sieht vorher, was dadurch ausfällt. |




