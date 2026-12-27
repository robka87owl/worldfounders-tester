# Worldfounders · Komplett-Test von A bis Z

*English version: [TESTPLAN_EN.md](TESTPLAN_EN.md)*

Dieser Leitfaden führt dich einmal durch das ganze Spiel: von der Installation über die erste Landung, Wirtschaft,
Forschung, Politik, Diplomatie und Krieg bis zum Partie-Ende 1950, zum Mehrspieler und zur Deinstallation. Du musst
nicht alles an einem Tag schaffen. Hak ab, was du erledigt hast, und mach dort weiter, wo du aufgehört hast.

<!-- Pflege: bei jeder neuen Spielversion prüfen (Liste „Neue Version“ in docs/architektur.md, Abschnitt 9, im Spiel-Repo). -->
Stand: **Version 0.13** (Krisenzeiten).

## So meldest du

- **Sofort mit F8**, sobald dir etwas auffällt: Fehler, Absturz, unklare Bedienung, unpassende Werte, Grafikfehler,
  Übersetzungsfehler, aber auch Lob und Ideen. Eine Meldung pro Sache ist besser als eine lange Sammelmeldung.
  Wie F8 funktioniert, steht im [README](README.md#feedback-geben).
- Bei Fehlern immer: *Was hast du gemacht? Was ist passiert? Was hättest du erwartet?* Wenn es wieder passiert,
  schreib dazu, wie man es auslöst.
- **Am Ende** füllst du einmal den [Testbericht](https://github.com/robka87owl/worldfounders-tester/issues/new?template=testbericht.yml)
  aus: dein Gesamteindruck je Bereich. Ohne GitHub-Konto geht das auch per Mail an ptest@robkas-playable.com
  oder im Discord in #bugs-und-feedback.
- Nichts ist zu klein. „Ich wusste nicht, wo ich klicken soll“ ist genauso wertvoll wie ein Absturz.

## Zeitbedarf

| Teil | Etappen | Dauer (ungefähr) |
|---|---|---|
| Erste Runde | A bis F | 1 bis 2 Stunden |
| Spielsysteme | G bis M | 3 bis 5 Stunden |
| Lange Partie bis 1950 | N | mehrere Abende |
| Mehrspieler (zu zweit) | O | 1 Stunde |
| Sonderfälle, Update, Abschluss | P bis S | 1 Stunde |

Notier dir vorher kurz dein System (Windows oder Linux, Grafikkarte, Bildschirmauflösung) und die Version, die unten
rechts im Spiel steht. Das brauchst du für den Testbericht.

---

## A · Installation und erster Start

- [ ] Neueste Testversion über den [Download-Link](https://github.com/robka87owl/worldfounders-tester/releases/latest) laden und installieren (Windows: Setup, Linux: `install.sh`).
- [ ] Spiel über das Startmenü bzw. das Anwendungsmenü starten.
- [ ] Startbildschirme, Nutzungsbedingungen und die Frage zur Spielerzählung durchgehen.

Achte auf: Warnungen, die dich verunsichern, Texte, die abgeschnitten sind, lange schwarze Bildschirme, Start, der
länger als eine Minute dauert.

## B · Hauptmenü und Einstellungen

- [ ] Jeden Knopf im Hauptmenü einmal öffnen: Neues Spiel, Spiel laden, Mehrspieler, Einstellungen, Über das Spiel,
      Mitwirkende, Was ist neu.
- [ ] Einstellungen: Auflösung, Fenster/Vollbild, Lautstärke von Musik, Klängen und Umgebung, Anzeige-Optionen
      („Leben auf der Karte“), Spiel-Optionen (Rückblick alle zehn Jahre).
- [ ] Sprache auf Englisch (oder deine Sprache) stellen, neu starten, kurz umsehen, wieder zurückstellen.
- [ ] Über das Spiel › Nach Updates suchen.

Achte auf: Einstellungen, die nach einem Neustart nicht mehr stimmen, Texte, die nicht übersetzt oder zu lang sind.

## C · Neues Spiel und Welt

- [ ] Seed eingeben, „Zufall“ und „Ansehen“ ausprobieren, alle drei Weltgrößen ansehen.
- [ ] Startbedingungen lesen (Schwierigkeit, Besiedlungstempo, Seuchen, Krisenzeiten, Kriegslust, Partie-Ende, NPC-Staaten).
      Für die erste Partie: **Normal**, **Mittel**, Partie-Ende **1950**, 3 bis 4 NPC-Staaten.
- [ ] „Partie beginnen“ und den Ladebildschirm beobachten.

Achte auf: Ist klar, was jede Option bewirkt? Wie lange dauert die Welterzeugung? Bleibt der Balken hängen?

## D · Landung

- [ ] Staat und erste Siedlung benennen, Wappen gestalten.
- [ ] Einen Landeplatz selbst wählen (oder mit Enter den Vorschlag nehmen).

Achte auf: Weißt du ohne Hilfe, was zu tun ist? Ist ein Landeplatz unerwartet gesperrt?

## E · Karte und Steuerung

- [ ] Globus drehen und zoomen (Maus, Mausrad, Q/E) bis in die Kartenansicht, Übergang Globus ↔ Karte.
- [ ] Kartenmodi 1 bis 4, Tag und Nacht mit **L**, Bildschirmfoto mit **F10**.
- [ ] Tempo mit **+/−** und Pause mit der **Leertaste**, auch Tempo 4 eine Weile laufen lassen.
- [ ] Regionen, Siedlungen und fremde Staaten anklicken und die Infofelder lesen.
- [ ] Nah heranzoomen: Ortsbilder, Straßen, Tiere, Fuhrwerke und Schiffe ansehen.

Achte auf: Ruckeln (besonders bei Tempo 4), Symbole, die sich überlagern, Klicks, die das Falsche treffen.

## F · Die ersten Jahre

- [ ] Ohne viel einzugreifen 10 bis 20 Spieljahre laufen lassen: Wie wächst die Kolonie, wohin ziehen Siedler?
- [ ] Siedler lenken, wohin sie ziehen sollen.
- [ ] Kopfleiste lesen (Einwohner, Schatzkammer, Versorgung, Forschung …) und die Tooltips ansehen.
- [ ] Ereignisfenster öffnen (Schriftrolle in der Kopfleiste oder **N**) und Meldungen lesen.

Achte auf: Verstehst du, warum etwas passiert? Gibt es Phasen, in denen du nichts zu tun hast oder dich langweilst?
Verhungert die Kolonie, ohne dass du es kommen siehst?

## G · Wirtschaft (Fenster „Wirtschaft“)

- [ ] Haushalt und Steuern ansehen und einmal verändern.
- [ ] Lager und automatischen Handel ansehen, einen Engpass absichtlich entstehen lassen.
- [ ] Gebäude bauen, einen Statthalter einsetzen, ausbauen.
- [ ] Wege anlegen und ausbauen, wenn möglich eine Brücke oder Fähre.
- [ ] Den Handelsbericht lesen. Verborgene Vorkommen finden.

Achte auf: Lohnt sich, was du baust? Sind die Zahlen nachvollziehbar? Schulden, die außer Kontrolle geraten?

## H · Forschung (Fenster „Forschung“)

- [ ] Den Forschungsbaum durchsehen, ein Ziel wählen, Tooltips der Wirkungen lesen.
- [ ] Den Wechsel in die Manufakturzeit, Dampfzeit und (gegen 1920) Elektrizitätszeit erleben.
- [ ] Schalter „Gewonnene früherer Epochen ausblenden“ ausprobieren.

Achte auf: Geht es zu schnell oder zu langsam? Merkt man im Spiel, was eine Erkenntnis bringt?

## I · Staat und Gesellschaft (Fenster „Staat“)

- [ ] Bevölkerung und Statistik, Stände und ihre Forderungen ansehen, eine Forderung erfüllen und eine ablehnen.
- [ ] Gesetze ändern, eine Verfassung annehmen, sobald es geht.
- [ ] Gliedstaaten einteilen, Verwaltungsgrenze beobachten.
- [ ] Gesundheit und Seuchen: Was passiert bei einer Seuche, was hilft?
- [ ] Lagen beantworten (Reiter „Lagen & Vorhaben“), ein Staatsvorhaben wählen, Wettläufe verfolgen.
- [ ] Im Reiter „Regierung“ Staatsoberhaupt und Minister ansehen, einen Minister entlassen.
- [ ] Mehrere Nachfolgen erleben, auch in einer Monarchie das zweite Kind wählen und in einer Republik wählen lassen.
- [ ] Im Reiter „Krisen“ nachsehen, wie gut du gerüstet bist, und etwas für die Vorsorge tun.
- [ ] Eine Krisenzeit erleben (frühestens um 1715 bis 1740): Vorboten lesen, einen Krisenkurs wählen, die Bilanz am Ende ansehen.

Achte auf: Sind die Folgen einer Antwort klar? Ist eine Antwort immer die beste? Kommen Lagen zu oft oder zu selten?
Merkst du, wer gerade regiert? Ist eine Krise spürbar, aber zu überstehen, und zahlt sich Vorsorge aus?

## J · Diplomatie (Fenster „Diplomatie“)

- [ ] Kontakt zu anderen Staaten bekommen, Beziehungen ansehen.
- [ ] Auf Anfragen der NPC-Staaten antworten.
- [ ] Ein Handelsabkommen oder einen anderen Vertrag schließen, einem Staatenbund beitreten oder einen gründen.

Achte auf: Handeln die NPC-Staaten nachvollziehbar? Wirst du mit Anfragen überhäuft?

## K · Heer und Krieg (Fenster „Heer“)

- [ ] Wehrverfassung festlegen, ein Heer aufstellen.
- [ ] Mit der **rechten Maustaste** ein Ziel geben (eigene Region halten, feindliche besetzen).
- [ ] Einen Krieg erklären oder einen erklärt bekommen, Regionen besetzen, Frieden verhandeln.
- [ ] Am offenen Meer eine Werft bauen (oder den Statthalter bauen lassen) und die Flottenpolitik umstellen.
- [ ] Eine Flotte anklicken und mit der **rechten Maustaste** aufs Meer schicken, danach zurück in den Hafen.
- [ ] Im Krieg die Häfen des Gegners sperren oder ein Heer über das Meer schicken.
- [ ] Rangliste ansehen.

Achte auf: Ist klar, wer gewinnt und warum? Kann ein Krieg endlos laufen? Sind die Friedensbedingungen fair?

## L · Ruhm (Fenster „Ruhm“)

- [ ] Einen Großbau beginnen und das Rennen gegen die anderen Staaten verfolgen.
- [ ] Ein Naturwunder entdecken.
- [ ] Chronik, Verlauf und Erfolge ansehen, den Rückblick nach einem Jahrzehnt lesen.
- [ ] Eine Lage-Antwort mit Nachspiel wählen und abwarten, ob die Ereigniskette kommt.

Achte auf: Macht das Lust auf mehr? Ist ein Großbau zu teuer oder zu billig?

## M · Speichern und Laden

- [ ] Mit **F5** schnellspeichern, mit **F9** laden.
- [ ] Über das Spielmenü (Esc) unter eigenem Namen speichern, zum Hauptmenü, wieder laden.
- [ ] Spiel ganz beenden, neu starten, „Weiterspielen“ nehmen.

Achte auf: Fehlt nach dem Laden etwas (Heere, Lagen, Bauten, Einstellungen)? Dauert Speichern spürbar lange?

## N · Lange Partie bis 1950

- [ ] Eine Partie mit Partie-Ende 1950 bis zum Ende spielen, gern über mehrere Abende.
- [ ] Unterwegs ab und zu auf Tempo 4 schalten.
- [ ] Am Ende den Endstand und die Punkte ansehen.

Achte auf: Ruckeln oder steigender Speicherbedarf in späten Jahren, Phasen ohne Ziel, ein Staat, der alle anderen
überrollt, ein Ende, das sich nicht wie ein Ende anfühlt. Schreib dazu, in welchem Jahr dir etwas auffiel.

## O · Mehrspieler (zu zweit oder mehr)

- [ ] Einer hostet eine neue Partie (Hauptmenü › Mehrspieler), der andere tritt mit Adresse und Kennwort bei.
      Im selben Netz geht es sofort, über das Internet braucht der Gastgeber eine Portweiterleitung (UDP 24650)
      oder ein virtuelles LAN-Programm.
- [ ] Mitspieler landet mit eigenem Staat oder übernimmt einen Staat ohne Spieler.
- [ ] Chat (Enter), um eine Pause bitten (Leertaste), Vertrag oder Handel zwischen euch beiden.
- [ ] Verbindung absichtlich trennen (Spiel des Mitspielers schließen), mit demselben Namen wieder beitreten.
- [ ] Eine gespeicherte Partie hosten, eine laufende Einzelspielerpartie über „Mitspieler einladen“ öffnen.

Achte auf: Weichen die Partien bei euch voneinander ab? Hängt das Spiel? Verständliche Fehlermeldung, wenn die
Verbindung nicht klappt?

## P · Sonderfälle

- [ ] Fenstergröße ändern, zwischen Fenster und Vollbild wechseln, Alt+Tab.
- [ ] Kleine Auflösung (z. B. 1280×720) und, falls vorhanden, Breitbild.
- [ ] Eine Partie mit Schwierigkeit **Schwer**, Kriegslust **Kriegerisch** und 6 NPC-Staaten.
- [ ] Eine Partie mit **Großer** Welt und eine ohne NPC-Staaten.
- [ ] Eine Partie komplett in einer anderen Sprache spielen.

## Q · Update

- [ ] Wenn während deines Tests eine neue Version erscheint: Update-Angebot annehmen und prüfen, ob Einstellungen
      erhalten bleiben und dein Spielstand lädt (falls „Was ist neu“ nichts anderes sagt).

## R · Deinstallation

- [ ] Optional: Spiel deinstallieren und prüfen, dass deine Spielstände erhalten bleiben (Ordner im
      [README](README.md#wo-liegen-meine-dateien)), dann neu installieren.

## S · Abschluss

- [ ] Den [Testbericht](https://github.com/robka87owl/worldfounders-tester/issues/new?template=testbericht.yml) ausfüllen.
- [ ] Die drei Dinge nennen, die dir am besten gefallen haben, und die drei, die dich am meisten gestört haben.

**Danke!** Jeder komplette Durchgang hilft enorm.
