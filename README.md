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
| `screenshots/` | Bildschirmfotos (F12) | |

## Steuerung

| Taste | Funktion |
|---|---|
| Linke Maustaste | auswählen |
| Maus ziehen · Mausrad · Q/E | Globus drehen · zoomen |
| Leertaste | Pause |
| + / − | Spieltempo |
| 1–4 | Kartenmodus (Gelände, Provinzen, Höhe, Temperatur) |
| F5 / F9 | Schnellspeichern / -laden |
| **F8** | **Feedback** |
| F12 | Bildschirmfoto |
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

- Früher Prototyp („Politik und Gesellschaft“, ab Version 0.4): Konflikte und Kriege, Multiplayer, der Zusammenschluss mehrerer Staaten und Epochen nach der Manufakturzeit fehlen noch.
- Balancing ist ein erster Wurf, z. B. wächst die Bevölkerung über Jahrzehnte sehr stark.
- Nur auf Deutsch, noch ohne Musik und Ton.
- Kein Steam, keine Erfolge, keine Cloud-Spielstände.
- Setup und Programm sind nicht signiert (SmartScreen-Warnung unter Windows).
- Kein macOS.

## Hinweis zur Entwicklung

Bei der Entwicklung von Worldfounders kommen KI-gestützte Werkzeuge zum Einsatz.

*AI-assisted tools are used in the development of Worldfounders.*

Danke fürs Testen und viel Spaß beim Gründen!

*© 2026 Robkas Playable Studio · Worldfounders ist ein Arbeitstitel. Erstellt mit der [Godot Engine](https://godotengine.org) (MIT-Lizenz).*
