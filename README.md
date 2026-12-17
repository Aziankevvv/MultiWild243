# Luna 243 für CC:Tweaked 1.89

Luna 243 ist ein englischsprachiger Spielautomat für Minecraft mit fünf Walzen, einem animierten Jahrmarkt und 243 Gewinnwegen. Die Spielgrafik, die Walzenstreifen und die Auszahlungstabelle sind eigens für Luna 243 erstellt. Alle Beträge sind virtuelle Dollar deiner Spielbank.

## Installation

Entpacke das ZIP auf dem PC. Sichere vorhandene Startprogramme, Einstellungen und Daten vor dem Austausch. Beende angefangene Runden und kläre offene Buchungen vor einem Programmwechsel.

| Computer | Dateien aus dem ZIP ins Hauptverzeichnis |
| --- | --- |
| Spielautomat | `luna.lua` und die danebenliegende `startup.lua` |
| Vorhandener Ranglistencomputer | `Leaderboard/leaderboard.lua` und `Leaderboard/startup.lua`, beide direkt nach `/` |
| Bankserver 6829 | Keine Änderung |

Starte auf beiden Computern einmal **ohne eingelegte Diskette** mit `reboot` oder führe `startup` aus. Die Startprogramme schalten den Disketten-Autostart auf dem jeweiligen Computer dauerhaft aus. So kann beim nächsten Booten die eingelegte Karte das Spiel nicht durch ein eigenes Startprogramm ersetzen. Zum Rückbau lässt sich die Einstellung mit `set shell.allow_disk_startup true` wieder einschalten.

### Spielcomputer

| Seite | Anschluss |
| --- | --- |
| Oben, `top` | Ein zusammenhängender Advanced Monitor, **6 Blöcke breit und 4 hoch** |
| Links, `left` | Wireless Modem für Bank und Rangliste |
| Rechts, `right` | Wired Modem mit Networking Cable zu Disk Drive und Speaker |

Aktiviere die Kabelmodems an Laufwerk und Speaker per Rechtsklick. Das Terminal zeigt die erkannten Gerätenamen. Bei mehreren Geräten trage die Namen oben in `luna.lua` in `cfg.drive` und `cfg.speaker` ein, etwa `drive="drive_0"`. Ohne Speaker bleibt das Spiel bedienbar. Öffne Rednet am Spielcomputer nur links.

Der Monitor verwendet bei Textgröße 0,5 insgesamt 121 × 52 Zeichen. Die 2 × 3 Grafikzeichen ermöglichen **242 × 156 Bildpunkte** mit 16 Palettenfarben und bis zu zwei Farben je Zeichen. Das Spiel benötigt weder externe Bilder noch HTTP. Für die Töne verwendet es `playNote`.

### Leaderboard

Das Spiel verwendet dein bestehendes Leaderboard. Behalte `/leaderboard_data`, Sicherungen und gegebenenfalls die bisherigen Werte für `monitor` und `trustedComputers`. Bei aktiver Freigabeliste füge die ID des Spielcomputers hinzu. Die Größe des Ranglistenmonitors bleibt wie bisher 5 × 3. Der Spielcomputer kann zusätzlich beide Wertungen auf seinem 6 × 4 Monitor anzeigen.

Der Client ist integriert. Optional kannst du in `cfg.leaderboard` die ID des Ranglistencomputers eintragen. Der Standardwert `nil` sendet per Broadcast. Die Bank-ID 6829 ist unabhängig davon.

**Leaderboard** auf der Startseite und **Info → Ranks** im Spiel öffnen die Rangliste. **Casino** zeigt die Gesamtwertung, **Luna 243** nur die Ergebnisse dieses Spiels. **Prev** und **Next** blättern jeweils fünf Einträge weiter. Tippe auf den aktuellen Reiter, um die Daten erneut abzurufen.

Ein bezahlter Dreh zählt einschließlich aller zugehörigen Freispiele und Leiterstufen als eine Runde. Die Rangliste berechnet den Nettogewinn aus Auszahlung abzüglich Einsatz. Die Protokolle sind `casino_leaderboard_v1` und `casino_leaderboard_query_v1`. Meldungen ohne Bestätigung bleiben in `/leaderboard_outbox` und werden erneut gesendet. Die Rangliste erkennt doppelte Meldungen anhand der Ereignis-ID. Bei einem Ausfall zwischen Bankbestätigung und Speicherung der Meldung kann ein Eintrag fehlen.

## Bedienung

1. Lege eine registrierte Bankdiskette ein. Gib die fünfstellige PIN am Monitor oder auf der Tastatur ein. **<** löscht die letzte Ziffer, **OK** bestätigt.
2. Wähle mit **− / +** den Gesamteinsatz. Die Stufen sind 9, 18, 45, 90, 180, 450 und 900 $. Alle Gewinnwege sind immer aktiv.
3. **Start** blinkt hell- und dunkelgrün. Ein Tipp startet einen Dreh nach Bestätigung der Bank. **Auto** startet sofort wiederholte bezahlte Drehungen und sammelt Gewinne automatisch ein. **Stop** verhindert weitere bezahlte Drehungen. Ein angeforderter Dreh und verdiente Freispiele laufen zu Ende. Auto endet auch bei zu geringem Guthaben, Bankfehler oder Kartenentnahme.
4. Bei einem normalen Gewinn blinken **Ladder** und **Collect** abwechselnd. **Collect** schreibt den Betrag gut. Das Öffnen der Leiter allein ändert den Gewinn nicht. Das Lautsprechersymbol schaltet die Töne ein und aus.
5. Entnimm die Diskette am Laufwerk, um dich abzumelden. Solange eine freigeschaltete Karte steckt, kann am Monitor weitergespielt werden. Offene Gewinne und Freispiele lassen sich nach erneuter Anmeldung mit derselben Karte am selben Automaten fortsetzen.

## Gewinnwege und Freispiele

Auf jeder Walze sind drei Felder sichtbar. **3 × 3 × 3 × 3 × 3 = 243** mögliche Verläufe. Unter **Info → Ways** kannst du durch alle 243 Wege blättern oder auf jeder Walze eine Reihe antippen. Die Auswahl dient der Erklärung und verändert den Einsatz nicht.

- Ab der ersten Walze zählen mindestens drei passende Symbole auf direkt aufeinanderfolgenden Walzen. Oben, Mitte und unten sind gleichwertig. Je Weg zählt nur die längste gültige Kombination. Nicht mehr beteiligte Walzen vervielfachen den Treffer nicht.
- Zwei Kirschen auf der ersten, eine auf der zweiten und zwei auf der dritten Walze ergeben vier Wege, wenn die vierte Walze keine Kirsche und kein Wild enthält. Die Gewinne werden addiert. Die goldenen Rahmen zeigen den aktuellen Weg, türkis markiert ersetzende Wilds. Bei mehreren Treffern wechselt die Anzeige automatisch. Ein Tipp auf die Walzen zeigt den nächsten Treffer.
- Ein **Wild** erscheint auf Walze 2, 3 oder 4 und ersetzt jedes reguläre Symbol. Je nach Anzahl der beteiligten Wilds zahlt der betreffende Weg das 2-, 4- oder 8-Fache. Wilds ersetzen keine Sterne.
- Drei, vier oder fünf **Sterne** an beliebigen Positionen zahlen einmalig und starten zehn automatische Freispiele. Weitere drei oder mehr Sterne bringen erneut zehn Freispiele. Der Einsatz bleibt unverändert, es wird nichts abgebucht. Der gesamte Gewinn einschließlich Auslöser wird am Ende automatisch gutgeschrieben. Es gibt keine Leiter für diese Runde.

### Auszahlung bei 9 $ Einsatz

| Symbol | 3 Treffer | 4 Treffer | 5 Treffer |
| --- | ---: | ---: | ---: |
| Moon | 18 $ | 50 $ | 180 $ |
| Bell | 10 $ | 32 $ | 90 $ |
| Melon | 6 $ | 16 $ | 45 $ |
| Grapes, Plum | 4 $ | 10 $ | 26 $ |
| Orange, Lemon | 2 $ | 6 $ | 14 $ |
| Cherry | 1 $ | 4 $ | 9 $ |
| Star, einmal pro Dreh | 9 $ | 45 $ | 180 $ |

**Info → Payouts** rechnet die Grundwerte für den aktuellen Einsatz um. Bei 18 $ Einsatz zahlen zwei Monde und ein Wild auf den ersten drei Walzen bei Ende der Kombination auf Walze drei insgesamt 72 $ für diesen Weg. Der Einsatz ist bei der Anzeige noch nicht abgezogen.

### Leiter

Gold markiert den offenen Betrag. Die Pfeile und der hohe und tiefe Ton wechseln zwischen der nächsten Verdopplung und der roten Verluststufe bei **$0**. Die Animation hat keinen Einfluss auf das Ergebnis. Erst **Risk** entscheidet mit jeweils 50 % Wahrscheinlichkeit über Verdopplung oder Verlust des offenen Gewinns. Der Automat speichert die Entscheidung vor der Animation. Nach fünf erfolgreichen Schritten schreibt er das 32-Fache automatisch gut. Dazwischen kannst du jederzeit mit **Collect** aufhören.

## Admin und Bank

**Strg+T** öffnet die verdeckte Passwortabfrage am Computer. Bestätige mit Enter. Tab oder 30 Sekunden Wartezeit brechen die Abfrage ab. Kurzes Strg+R verlangt das Adminpasswort, sofern das Tastaturereignis an Lua weitergeleitet wird. Die Programme speichern einen Prüfwert für das vereinbarte Passwort. Das Passwort schützt den regulären Ausstieg, nicht den Zugriff auf Dateien oder Blöcke.

[Strg+T wird als Ereignis an Lua übergeben](https://tweaked.cc/event/terminate.html). **Langes Strg+R** startet den Computer direkt in der Mod neu. [Die Tastenkombinationen sind in der ComputerCraft-Bedienung beschrieben](https://www.minecraft-guides.com/mod/cc-tweaked/). Über `startup.lua` startet wieder das geschützte Programm und der Spielcomputer verlangt erneut die Bank-PIN.

Die Bank verwendet das Protokoll `banking`, die ATM-Kennung `casino_1`, die Disketten-ID als Konto und die Befehle `bal`, `wit` und `dep`. Die PIN wird vom vorhandenen Bankprotokoll unverschlüsselt übertragen. Verwende nur eine separate Spiel-PIN. In der Rangliste und im lokalen Journal `/.luna243` steht keine PIN. Das Spiel schreibt nichts auf die Diskette.

Bei fehlender Antwort wartet das Spiel nach acht Sekunden gesperrt weiter auf eine verspätete Bestätigung. Das Bankprotokoll hat keine eindeutigen Buchungsnummern. Der Automat wiederholt eine unklare Abbuchung oder Gutschrift deshalb nicht. Prüfe bei anhaltender Störung zuerst die Verbindung und das Bankprotokoll.

1. Beende das Programm als Admin. Zeige den lokalen Vorgang mit `luna check 123` an. Ersetze 123 durch die Disketten-ID. `wit` bedeutet Einsatz, `dep` Auszahlung.
2. Nur bei eindeutigem Nachweis im Bankprotokoll bestätigst du das Ergebnis mit `luna check 123 booked` oder `luna check 123 declined`. Diese Befehle ändern ausschließlich den lokalen Stand. Bei einer offenen Buchung mit unklarem Ausgang keine Entscheidung raten.
3. Starte `startup` und melde dieselbe Diskette erneut an. Bewahre das Journal und die Outbox auf.

## Grundlagen und Tests

Die Beschreibung von [Novoline](https://www.novoline.de/de/slots/multi-wild-243) erläutert Gewinnwege und Wild-Faktoren. [LOTTO Baden-Württemberg](https://www.lotto-bw.de/automatenspiele/spielanleitung/multi-wild-243) beschreibt die Standardvariante ohne separate Freispiele. Die Sternenrunde ist eine Ergänzung für dieses Projekt. Die Leiter, Bankanbindung, Anmeldung und Adminsteuerung basieren auf dem vorhandenen Nilgold-Projekt. Die Rangliste ist eine Erweiterung des Projekts Leaderboard.

Getestet mit der Cobalt-Laufzeit und `textutils` aus CC:Tweaked 1.89.2 für Minecraft 1.12.2 mit simulierten Peripheriegeräten und Bankantworten. Eine Live-Verbindung zum Minecraft-Server wurde nicht hergestellt.

Im Quellprojekt baut `node src/build.cjs` die beiden Programme. Lege für die Tests den Ordner `.check` an und setze das Adminpasswort in der lokalen Umgebungsvariable `LUNA_TEST_PASSWORD`. Mit Java 17 oder neuer und dem lokalen Mod-JAR sind die Tests reproduzierbar.

```text
java -cp "<Pfad zum CC-Tweaked-JAR>" tests/CobaltCheck.java tests/check.lua .check/frames.txt
java -cp "<Pfad zum CC-Tweaked-JAR>" tests/CobaltCheck.java tests/startup.lua
node tests/preview.cjs
```

Die Vorschau entsteht aus den tatsächlich per `blit` ausgegebenen Monitorzeichen. Für die Vorschau sind bestimmte Gewinnfälle fest vorgegeben. Im ausgelieferten Spiel werden die Walzen und Leiterergebnisse zufällig gezogen.
