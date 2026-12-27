# Worldfounders · Testversion

> [!WARNING]
> **Dies ist eine Testversion, nicht das fertige Spiel.**
> Worldfounders befindet sich mitten in der Entwicklung. Die Testversion ist unfertig, kann Fehler und
> Abstürze enthalten, Inhalte fehlen oder ändern sich noch, und **Spielstände können bei Updates
> unbrauchbar werden oder verloren gehen**. Sie dient ausschließlich zum Testen und für dein Feedback
> und entspricht nicht dem späteren Spiel.
>
> Diese Testversion entspricht nicht der Verordnung (EU) 2024/2847 (Cyber Resilience Act) und wird nur
> befristet zu Testzwecken bereitgestellt.

**Worldfounders** ist eine Aufbau- und Staatensimulation auf einem 3D-Globus von *Robkas Playable Studio*.
Ab dem Jahr 1650 landen deine Pioniere auf einer unbekannten, unbewohnten Welt, nur mit dem, was ihre
Schiffe tragen. Du erkundest das Land, besiedelst Region um Region, baust Siedlungen zu Städten aus,
forschst und formst aus der Kolonie einen eigenen Staat, neben anderen Siedlerstaaten, mit denen du
handelst und verhandelst.

Hier gibt es die **Testversion für Spieletester**. Das Spiel ist in einem frühen Entwicklungsstand:
Fehler, fehlende Inhalte und unausgewogene Werte sind normal, und genau dafür brauchen wir deine
Rückmeldung. Dieses Repository enthält nur die Installationsdateien, keinen Quellcode.

<!-- Pflege: bei jeder neuen Spielversion prüfen (Liste „Neue Version“ in docs/architektur.md, Abschnitt 9, im Spiel-Repo). -->
## Was drin ist

Stand der Testversion: **Prototyp 13 „Krisenzeiten“ (Version 0.13)**. Die Versionsnummer jeder Testversion steht beim
[Release](https://github.com/robka87owl/worldfounders-tester/releases/latest), was neu ist, zeigt das Spiel nach jedem
Update unter **„Was ist neu“** (auch im Hauptmenü).

- **Welt:** ein Sternsystem aus einem Seed, eine unbesiedelte Heimatwelt in drei Größen, Wetter und Jahreszeiten,
  Katastrophen, Tag und Nacht. Nah herangezoomt wird der Globus zur Karte.
- **Siedeln:** Landung mit 100 Siedlern, kein Mutterland. Die Bevölkerung wächst mit echter Alterspyramide,
  Siedler ziehen von selbst los, du lenkst nur, wohin. Um wachsende Orte entstehen Umland und Dörfer.
- **Wirtschaft:** Güterketten bis zu Stahl und Maschinen, Bauten mit Statthalter, Wegenetz von Pfaden bis zur
  Eisenbahn, Brücken, Fähren und Schiffe, Staatsfinanzen mit Unterhalt.
- **Forschung und Epochen:** 128 Erkenntnisse in fünf Feldern, darunter Kriegswesen; Pionierzeit, Manufakturzeit,
  Dampfzeit und Elektrizitätszeit.
- **Politik und Gesellschaft:** Bevölkerungsgruppen mit Forderungen, Gesetze, Verfassungen, Gliedstaaten,
  Gesundheit und Seuchen.
- **Staatsspitze:** Staatsoberhäupter mit Porträt, Eigenschaften und Lebenszeit, drei Minister, Nachfolge durch Wahl,
  Erbfolge oder deine Entscheidung, Ahnengalerie mit Beinamen. Auch die Nachbarstaaten haben ein Gesicht.
- **Andere Staaten:** bis zu sechs Siedlerstaaten, Verträge (bei kühler Beziehung gegen eine Gegenleistung), Handel,
  Staatenbünde.
- **Heer und Krieg:** Soldaten aus der Bevölkerung, Wehrverfassung, Krieg mit Kriegszielen, Besetzung, Frieden;
  Punktestand und wählbares Partie-Ende.
- **Seefahrt und Flotten:** Werften bauen Handels- und Kriegsschiffe nach deiner Flottenpolitik; Flotten halten Seegebiete,
  sperren feindliche Häfen, schlagen Seeschlachten und decken Landungen auf anderen Kontinenten.
- **Krisenzeiten:** Alle paar Jahrzehnte trifft eine Krise die ganze Welt (Kleine Eiszeit, Große Seuche,
  Weltwirtschaftskrise). Sie kündigt sich an; Vorräte, Heilkunde, Rücklagen und dein Krisenkurs entscheiden, wie hart
  es wird. Bei „Neues Spiel“ abschaltbar oder verschärfbar.
- **Entscheidungen:** Lagen wie Seuche, Hungersnot, Flüchtlinge oder Tributforderung mit drei Antworten, die alle
  etwas kosten; Staatsvorhaben für 25 Jahre, Wettläufe gegen die anderen Staaten und eine Verwaltungsgrenze für
  große Reiche.
- **Ruhm:** Großbauten, die es auf der Welt nur einmal gibt, Naturwunder zum Entdecken, Ereignisketten, eine Chronik
  deines Landes, Rückblick alle zehn Jahre und Erfolge.
- **Einstieg und Übersicht:** ein Ratgeber für die ersten 20 Spieljahre, ein Lexikon mit über 200 Begriffen (F1),
  eine Warnleiste bei Hunger, Geldnot, Unruhen oder Seuchen, Tooltips, die erklären, woher eine Zahl kommt, und neue
  Kartenmodi für Bevölkerung, Wohlstand, Stimmung, Handel und Wetter.
- **Mehrspieler ohne Server:** bis zu acht Menschen im LAN oder per Direktverbindung, NPC-Staaten bleiben dabei.
- **12 Sprachen** (außer Deutsch und Englisch als Community-Übersetzung), Musik und Klänge von Kowalski Special.

> Teile gern den Link zu dieser Seite, aber keine eigenen Kopien der Installationsdateien. Bilder, Videos und Streams sind willkommen. Bitte sag dazu, dass es eine Testversion ist. Details: [Creator-Richtlinie](https://robkas-playable.com/creator-richtlinie/)

## Download

**[➜ Neueste Testversion herunterladen](https://github.com/robka87owl/worldfounders-tester/releases/latest)**

Unter *Assets* findest du:

| Datei | System |
|---|---|
| `Worldfounders-<version>-setup.exe` | Windows 10/11 (64 Bit) |
| `Worldfounders-<version>-linux.tar.gz` | Linux (64 Bit) |

## Installation

### Windows

1. `Worldfounders-<version>-setup.exe` herunterladen und starten.
2. Das Setup ist noch nicht signiert. Falls Windows SmartScreen warnt: **„Weitere Informationen“ → „Trotzdem ausführen“**.
3. Das Spiel wird für deinen Benutzer installiert, Administratorrechte sind nicht nötig
   (Ordner `%LOCALAPPDATA%\Programs\Worldfounders Testversion`).
4. Start über das Startmenü oder die Desktop-Verknüpfung **„Worldfounders Testversion“**.

Deinstallieren: *Einstellungen → Apps → Worldfounders Testversion* oder im Startmenü
„Worldfounders Testversion entfernen“. Deine Spielstände bleiben dabei erhalten.

### Linux

```sh
tar xzf Worldfounders-<version>-linux.tar.gz
cd Worldfounders-Testversion-<version>
./install.sh
```

Danach steht **„Worldfounders Testversion“** im Anwendungsmenü. Ohne Installation geht auch
`./Worldfounders.x86_64`. Entfernen: `~/.local/share/worldfounders-testversion/install.sh --remove`.

### Systemvoraussetzungen

- 64-Bit-Windows 10/11 oder ein aktuelles 64-Bit-Linux
- Grafikkarte mit **Vulkan**-Unterstützung (die meisten Karten ab etwa 2016) und aktuellem Treiber
- 8 GB Arbeitsspeicher empfohlen, ca. 400 MB Speicherplatz
- Keine weitere Software nötig (.NET und die Engine sind enthalten)

## Updates

Beim Start prüft die Testversion, ob es hier eine neuere Version gibt. Dabei fragt das Spiel nur die öffentliche
Versionsliste dieses Repositories bei GitHub ab und sendet keine Daten über dich oder dein Spiel; GitHub sieht dabei
wie bei jedem Seitenaufruf deine IP-Adresse. Die automatische Prüfung lässt sich unter
*Hauptmenü → Über das Spiel* abschalten.

Vor der Installation prüft das Spiel, dass das Setup aus diesem Repository stammt und seine Prüfsumme stimmt
(`SHA256SUMS`, signiert mit `SHA256SUMS.sig`). Passt etwas nicht, wird nichts installiert.

- **Windows:** „Jetzt installieren“ lädt das Setup, beendet das Spiel, aktualisiert es und startet es neu.
- **Linux:** Der Dialog öffnet die Download-Seite, das neue Paket installierst du wieder mit `./install.sh`.
- Mit „Diese Version überspringen“ wirst du erst bei der nächsten Version wieder gefragt.
  Von Hand prüfen: *Hauptmenü → Über das Spiel → Nach Updates suchen*.

Deine Spielstände bleiben bei Updates erhalten. Spielstände älterer Testversionen können nach größeren
Änderungen allerdings unbrauchbar werden.

## Feedback geben

Drück im Spiel jederzeit **F8** (oder *Feedback geben* im Menü):

1. Art auswählen (Fehler, Balancing, Bedienung, Grafik, Idee, Lob, Sonstiges) und beschreiben, was dir aufgefallen ist.
   Bei Fehlern hilft: *Was hast du gemacht? Was ist passiert? Was hättest du erwartet?*
2. **„Auf GitHub melden“**: Das Spiel speichert ein Feedback-Paket (ZIP mit Bildschirmfoto, Spielstand und
   Protokollen, jeweils abwählbar) und öffnet im Browser ein **vorausgefülltes Issue** hier im Repository:
   Titel, Beschreibung, Version, Partie und Systemdaten sind schon eingetragen. Daneben öffnet sich der Ordner
   mit der ZIP-Datei.
3. **Zieh die ZIP-Datei in das Feld „Beschreibung“** und klick auf **„Create“**. Fertig!

Dafür brauchst du ein (kostenloses) GitHub-Konto. **Issues sind öffentlich**: Schreib keine persönlichen Daten
hinein. Das Spiel entfernt deinen Benutzernamen und Benutzerordner aus den Protokollen im Paket.

Ohne GitHub-Konto: **„Nur speichern“** legt nur das ZIP-Paket an. Häng es im Discord in **#bugs-und-feedback** an
oder schick es an ptest@robkas-playable.com. Du kannst ein Issue auch ohne Spiel über
[Neues Issue](https://github.com/robka87owl/worldfounders-tester/issues/new/choose) anlegen.

Es wird **nichts automatisch versendet**. Ist das Spiel abgestürzt, fragt es dich beim nächsten Start,
ob du dazu Feedback geben möchtest.

**Was passiert mit deiner Meldung?** Neue Issues werden zweimal am Tag gesichtet: Du bekommst einen kurzen
Kommentar, dass sie angeschaut wird, und sie landet in der
[Arbeitsliste](https://github.com/robka87owl/worldfounders-tester/issues/11). Dort siehst du, ob sie auf Freigabe
wartet, bearbeitet wird oder in einer Testversion behoben ist. Ist sie behoben, wird das Issue mit der Version
geschlossen; tritt der Fehler noch auf, antworte einfach im Issue.

## Komplett-Test von A bis Z

Du willst das ganze Spiel einmal gründlich durchtesten? Der Leitfaden **[TESTPLAN.md](TESTPLAN.md)**
([English](TESTPLAN_EN.md)) führt dich in Etappen von der Installation bis zum Partie-Ende 1950 und zum Mehrspieler,
mit Häkchen zum Abhaken und Hinweisen, worauf du achten sollst. Am Ende füllst du einmal den
[Testbericht](https://github.com/robka87owl/worldfounders-tester/issues/new?template=testbericht.yml) aus.

## Community auf Discord

Auf dem offiziellen Discord-Server erfährst du als Erste von neuen Testversionen (#changelog), kannst Fehler
melden (#bugs-und-feedback) und Ideen einbringen (#vorschläge): **https://discord.gg/cDWyt3rHGZ**

Download-Links gibt es nur hier auf GitHub. Schickt dir jemand per Discord-DM einen „Patch“ oder eine Datei,
öffne sie nicht und melde es.

## Wo liegen meine Dateien?

| | Windows | Linux |
|---|---|---|
| Ordner | `%APPDATA%\Godot\app_userdata\Worldfounders` | `~/.local/share/godot/app_userdata/Worldfounders` |
| `saves/` | Spielstände | |
| `feedback/` | deine Feedback-Pakete | |
| `logs/` | Protokolle (`godot.log`) und Absturzberichte | |
| `screenshots/` | Bildschirmfotos (Druck / F10) | |

## Steuerung

| Taste | Funktion |
|---|---|
| Linke Maustaste | auswählen |
| Rechte Maustaste | ausgewähltem Heer ein Ziel geben (eigene Region halten, feindliche besetzen), ausgewählter Flotte ein Seegebiet (Rechtsklick auf Land: zurück in den Hafen) |
| Maus ziehen · Mausrad · Q/E | Globus drehen · zoomen |
| Leertaste | Pause (im Mehrspieler: um eine Pause bitten) |
| + / − | Spieltempo |
| 1–9 | Kartenmodus (Gelände, Provinzen, Höhe, Temperatur, Bevölkerung, Wohlstand, Stimmung, Handel, Wetter) |
| F1 | Lexikon |
| F5 / F9 | Schnellspeichern / -laden |
| **F8** | **Feedback** |
| L | Tag und Nacht an/aus |
| Druck / F10 | Bildschirmfoto |
| Enter | im Mehrspieler: Chatnachricht senden |
| Esc | Menü |

## Datenschutz

- **Update-Prüfung:** Anfrage an GitHub beim Start (siehe oben), abschaltbar.
- **Spielerzählung:** Nur wenn du beim ersten Start zustimmst, meldet das Spiel höchstens einmal am Tag
  „eine Testversion ist aktiv“ an robkas-playable.com, ohne Kennung, ohne IP-Speicherung. Änderbar unter *Über das Spiel*.
- **Feedback (F8):** Das Feedback-Paket bleibt auf deinem PC, bis du es selbst schickst. Benutzername und Pfade
  werden in den Protokollen unkenntlich gemacht.
- Sonst überträgt das Spiel nichts. Details: [Datenschutzerklärung](https://robkas-playable.com/datenschutz/).

## Sicherheit

- Sicherheitslücken bitte **vertraulich** melden: [Sicherheitslücke melden](https://github.com/robka87owl/worldfounders-tester/security/advisories/new)
  oder per E-Mail an info@robkas-playable.com. Ablauf und Zusagen: [SECURITY.md](SECURITY.md).
- Jede Version enthält `SHA256SUMS` (Prüfsummen), `SHA256SUMS.sig` (Signatur) und eine Softwarestückliste
  (`*-sbom.cdx.json`). Prüfsumme selbst vergleichen:
  - Windows (PowerShell): `Get-FileHash .\Worldfounders-<version>-setup.exe -Algorithm SHA256`
  - Linux: `sha256sum -c SHA256SUMS --ignore-missing`
- Lade die Testversion nur von dieser Seite. Links oder Dateien aus Kommentaren, Issues oder Direktnachrichten
  sind nicht von uns, auch wenn sie so aussehen.

## Bekannte Einschränkungen

- Früher Prototyp: Mehrspieler über das Internet ohne Portweiterleitung (Steam-Lobby), der
  Zusammenschluss mehrerer Staaten zu einem Bundesstaat, Epochen nach der Elektrizitätszeit und die Raumfahrt fehlen noch.
- Mehrspieler ist eine erste Fassung: Über das Internet braucht der Gastgeber eine Portweiterleitung (UDP 24650)
  oder ein virtuelles LAN-Programm; alle brauchen dieselbe Spielversion.
- Balancing ist ein erster Wurf und ändert sich mit fast jeder Version.
- Spielstände älterer Versionen lassen sich nach größeren Änderungen oft nicht mehr laden (steht dann unter „Was ist neu“).
- Außer Deutsch und Englisch sind die Sprachen maschinell vorübersetzt.
- Kein Steam, keine Cloud-Spielstände (Erfolge gibt es bisher nur im Spiel selbst).
- Setup und Programm sind nicht signiert (SmartScreen-Warnung unter Windows).
- Kein macOS.

## Hinweis zur Entwicklung

Bei der Entwicklung von Worldfounders kommen KI-gestützte Werkzeuge zum Einsatz.

*AI-assisted tools are used in the development of Worldfounders.*

Danke fürs Testen und viel Spaß beim Gründen!

*© 2026 Robkas Playable Studio · Worldfounders ist ein Arbeitstitel. Erstellt mit der [Godot Engine](https://godotengine.org) (MIT-Lizenz).*
