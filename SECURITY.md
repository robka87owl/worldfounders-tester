# Sicherheitsrichtlinie / Security Policy

Worldfounders wird von **Robkas Playable Studio** (Robert Bremer, Bad Oeynhausen) entwickelt.
Diese Richtlinie beschreibt, wie Sicherheitslücken gemeldet und behandelt werden
(Verordnung (EU) 2024/2847, Cyber Resilience Act, Anhang I Teil II).

## Sicherheitslücke melden

Bitte **nicht** in öffentlichen Issues, im Discord oder in Foren melden.

- **Bevorzugt:** vertraulich über GitHub, im öffentlichen Repository der Testversion:
  <https://github.com/robka87owl/worldfounders-tester/security/advisories/new>
- **Per E-Mail:** info@robkas-playable.com, Betreff „Sicherheitslücke Worldfounders“

Hilfreich sind: betroffene Version (steht unten rechts im Spiel bzw. unter „Über das Spiel“), Betriebssystem,
Schritte zum Nachvollziehen und mögliche Auswirkungen. Deutsch oder Englisch.

## Was danach passiert

| Schritt | Ziel |
| --- | --- |
| Eingangsbestätigung | innerhalb von 3 Werktagen |
| Erste Bewertung (Schwere, betroffene Versionen) | innerhalb von 10 Werktagen |
| Behebung | so schnell wie möglich; kritische Lücken mit eigenem Update, sonst mit der nächsten Version |
| Veröffentlichung | nach dem Update, als Sicherheitshinweis im Repository der Testversion; auf Wunsch mit Namensnennung |

Aktiv ausgenutzte Lücken und schwere Sicherheitsvorfälle meldet das Studio wie vom Cyber Resilience Act verlangt
(Art. 14) an das zuständige CSIRT bzw. die ENISA-Meldeplattform.

Bitte gib uns Zeit für die Behebung, bevor du Details veröffentlichst (koordinierte Offenlegung, in der Regel 90 Tage).
Teste nur mit eigenen Installationen und Konten, greife nicht auf fremde Daten zu und störe keine Dienste
(z. B. robkas-playable.com).

## Unterstützte Versionen

| Version | Sicherheitsupdates |
| --- | --- |
| Neueste Testversion (Releases im Repository worldfounders-tester) | ja |
| Ältere Testversionen | nein, bitte aktualisieren (das Spiel bietet Updates selbst an) |

Der Unterstützungszeitraum der Verkaufsversion wird vor dem Verkaufsstart festgelegt und auf der Shop-Seite genannt.

## Wie Updates abgesichert sind

Jede Version wird mit `SHA256SUMS` und einer Signatur (`SHA256SUMS.sig`, ECDSA P-256) veröffentlicht.
Der eingebaute Updater installiert nur Dateien aus dem offiziellen Repository, deren Prüfsumme stimmt und deren Signatur
gültig ist. Zu jeder Version gibt es eine Softwarestückliste (`*-sbom.cdx.json`, CycloneDX).

---

**English:** Please report vulnerabilities privately via
<https://github.com/robka87owl/worldfounders-tester/security/advisories/new> or info@robkas-playable.com.
We acknowledge within 3 working days and assess within 10 working days. Only the latest test version receives fixes.
