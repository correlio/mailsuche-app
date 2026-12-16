# MailSuche

MailSuche ist eine Suche für Apple Mail, die in der Menüleiste sitzt. Du drückst ⌥ Leertaste, tippst, und die Treffer erscheinen beim Schreiben, mit Vorschau. Ein Druck auf ↵ öffnet die Mail in Apple Mail.

![Suchfenster von MailSuche](docs/suchfenster.png)

Die Suche läuft über einen eigenen Index auf deinem Mac. Bei 35.000 Mails braucht eine Suche meist wenige Millisekunden. Die App versteht einfache Angaben wie „rechnungen von lexware“ oder „angebot letzte woche“ und zeigt, wie sie die Eingabe gelesen hat. Über die Kontoauswahl lässt sich die Suche auf ein Postfach beschränken.

## Herunterladen

Die aktuelle Version liegt unter [Releases](https://github.com/correlio/mailsuche-app/releases/latest). Lade die Datei `MailSuche-<Version>.dmg`.

Voraussetzungen: ein Mac mit Apple-Chip, macOS 27 oder neuer und Apple Mail mit mindestens einem eingerichteten Konto. Die App ist mit Developer ID signiert und von Apple notarisiert. Sie kostet nichts.

## Installieren

1. DMG öffnen und MailSuche nach „Programme“ ziehen.
2. MailSuche starten. Das Symbol erscheint oben in der Menüleiste.
3. Ein Dialog bittet um den Festplattenvollzugriff. Ohne ihn kann keine App die Daten von Apple Mail lesen. Der Dialog öffnet die passende Stelle in den Systemeinstellungen und schließt sich, sobald der Zugriff da ist.

Danach baut MailSuche den Index auf. Bei rund 35.000 Mails dauert das etwa eine halbe Minute; Treffer erscheinen schon währenddessen.

## Updates

MailSuche fragt einmal am Tag bei GitHub nach, ob es eine neue Version gibt, und meldet sie dann. Installiert wird nichts automatisch: Du lädst die neue DMG und ziehst die App wie beim ersten Mal nach „Programme“. Index und Einstellungen bleiben erhalten. Die Abfrage lässt sich in den Einstellungen unter „Allgemein“ abschalten.

## Datenschutz

Deine Mails und der Index verlassen den Mac nicht. MailSuche liest die Daten von Apple Mail nur und verändert, verschiebt oder löscht nichts.

Der Index liegt unter `~/Library/Application Support/MailSuche`. Er enthält Betreff, Absender, Empfänger, Anhangnamen und den Text der Mails in gekürzter Form. Die Dateien sind nur für deinen Benutzer lesbar und von Time Machine ausgeschlossen. In den Einstellungen lässt sich der Index löschen und neu aufbauen.

Die einzige Netzverbindung ist die tägliche Update-Abfrage bei GitHub. Dabei sieht GitHub deine IP-Adresse und die Versionsnummer der App.

## Hilfe und Fehler melden

Im Menü von MailSuche findest du „Hilfe & Feedback“.

- **Fehler melden** öffnet hier ein [Formular](https://github.com/correlio/mailsuche-app/issues/new/choose). Die Diagnose liegt dann in der Zwischenablage und kann ins Formular eingefügt werden. Sie enthält Versionen, Zähler und Statusmeldungen, aber keine Mailinhalte, Betreffs oder Adressen.
- **Wunsch äußern** öffnet das Formular für Vorschläge.
- **Per Mail schreiben** öffnet eine Mail an app-support@correl.io. Das ist der Weg ohne GitHub-Konto und für alles, was nicht öffentlich sein soll.

Issues hier sind öffentlich sichtbar.

## Bekannte Grenzen

- Updates installieren sich nicht selbst.
- Bei sehr breiten Suchen, etwa nach einem einzelnen Buchstaben, bewertet die App nur die neuesten 5.000 Treffer.
- „Antworten“ öffnet die Mail in Apple Mail; die Antwort schreibst du dort.
- „Beim Anmelden starten“ funktioniert nur, wenn die App in „Programme“ liegt.

## Rechtliches

MailSuche ist kostenlos. Es gelten die [Nutzungsbedingungen](NUTZUNGSBEDINGUNGEN.md). Bitte gib die App nicht weiter, sondern verweise auf diese Seite. Der Quellcode ist derzeit nicht öffentlich.

[Impressum](https://correl.io/impressum) · [Datenschutz](https://correl.io/datenschutz)

© correlio gmbh & co. kg
