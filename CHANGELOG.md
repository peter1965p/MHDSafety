# Changelog

Alle Versionen von MHD Safety. Der Abschnitt einer Version erscheint in der App als „Was ist neu“.

## [2.2.0] - 2026-12-03

- Abgleich jetzt auch unterwegs, verschlüsselt über das Internet
- Einladungen kommen per E-Mail an
- „Passwort vergessen“ funktioniert: Code aus der Mail in der App einfügen
- Neue Konten gibt es nur noch per Einladung

## [2.1.1] - 2026-11-24

- Repariert: Video-Rezepte zeigen jetzt Bild und Ton direkt in der App (vorher war das Video schwarz, nur der Ton lief)
- Dieses Update enthält auch alles aus 2.0 und 2.1: eigenes Konto statt Google, gemeinsamer Bestand für mehrere Personen, Video-Rezepte per Teilen aus YouTube und WhatsApp

## [2.1.0] - 2026-11-23

- Neu: Video-Rezepte. In YouTube oder WhatsApp auf „Teilen → MHD Safety“ tippen, und das Video landet als Rezept in der App – auch Shorts, Instagram und TikTok
- Das Video spielt direkt in der App (eingebetteter YouTube-Player), daneben „In YouTube öffnen“
- Stehen die Zutaten in der Videobeschreibung, übernimmt die App sie; sonst trägt man sie selbst ein und sie werden wie gewohnt mit dem Bestand abgeglichen
- Rezepte haben jetzt Notizen, Zutaten lassen sich nachträglich ergänzen
- Rezeptliste mit Vorschaubild, Videos mit ▶
- Alles gleicht über das gemeinsame Konto ab

## [2.0.0] - 2026-11-23

- Neu: eigenes Konto statt Google-Anmeldung. Registrieren mit E-Mail und Passwort, die Daten liegen auf einem eigenen Server in Deutschland statt bei Google (Firebase ist komplett raus, auch die Absturzberichte)
- Mehrere Personen, ein Bestand: Unter Einstellungen → Konto „Weitere Person hinzufügen“. Die Person bekommt einen Code, meldet sich mit eigener E-Mail und eigenem Passwort an und sieht dieselbe Liste. Die Liste der Anmeldungen steht darunter, einzelne lassen sich entfernen
- Jedes Konto sieht nur seine eigenen Daten, das prüft auch die Datenbank selbst
- Die App speichert alles zuerst auf dem Handy und gleicht im Hintergrund ab: funktioniert offline, zwei Handys auf demselben Konto bleiben gleich, der neueste Stand gewinnt, Gelöschtes verschwindet auch auf dem anderen Gerät
- Beim ersten Anmelden wird der bisherige Bestand vom Handy ins Konto übernommen
- Hinweis: Wer bisher mit Google angemeldet war, legt einmal ein neues Konto an. Die alte Google-Liste wird nicht übernommen

## [1.6.0] - 2026-11-09

- Neu: Preis-Hinweis beim Artikel 💶. Wer einen Artikel mit Barcode öffnet, sieht den zuletzt gemeldeten Preis („0,39 € bei Netto am 23.10.“) und den günstigsten aus dem letzten Jahr, Angebote sind markiert
- Die Preise stammen von Open Prices, gemeldet von der Open-Food-Facts-Community. Nur Euro-Preise aus Deutschland. Nicht jedes Produkt hat schon Einträge

## [1.5.0] - 2026-11-08

- Besser: Datum scannen liest jetzt auch Punktschrift (Tintenstrahl-Aufdruck) und blassen Druck. Die Kamera schaut genauer hin und bereitet das Bild im Rahmen auf, bevor sie liest
- Typische Lesefehler werden ausgeglichen, z. B. S statt 5, B statt 8, Komma statt Punkt oder Leerzeichen zwischen den Ziffern
- Die Kamera startet leicht gezoomt, so lässt sich das Handy weiter weg halten und stellt besser scharf. Tipp im Scanner: unscharf → aufs Bild tippen, blass oder spiegelnd → Licht an oder schräg halten

## [1.4.0] - 2026-11-08

- Neu: „Gekocht“-Knopf 🔥 im Rezept. Er zieht die verbrauchten Mengen vom Bestand ab, bald Ablaufendes zuerst. Was aufgebraucht ist, verschwindet aus der Liste
- Vorher zeigt die App, was sie ändern will („Hackfleisch: 500 g → 200 g“), jede Zeile lässt sich abwählen. Zutaten ohne genaue Menge sind nur ein Vorschlag, bei „etwas“ oder „evtl.“ nicht vorausgewählt
- Danach gibt es „Rückgängig“
- Behoben: Die Update-Suche meldete bei einer GitHub-Störung „Keine Internetverbindung“ oder brach mit Fehler 503 ab. Jetzt versucht sie es bis zu dreimal, sagt ehrlich „GitHub ist gerade gestört“ und findet das Update notfalls direkt über die Release-Seite

## [1.3.0] - 2026-11-08

- Neu: Menge pro Eintrag (g, ml oder Stück). Beim Barcode-Scan kommt die Packungsgröße automatisch von Open Food Facts, auch bei Mehrfachpackungen wie „4 x 125 g“
- Beim Bearbeiten steht „Noch da“, mit Knopf „Hälfte verbraucht“
- Rezepte vergleichen jetzt auch Mengen: „zu wenig: 200 ml da, 100 ml fehlen“ ⚠️. Rezepte, bei denen etwas fehlt oder zu wenig da ist, rutschen nach unten
- Die Liste zeigt die Menge neben dem Datum

## [1.2.0] - 2026-11-08

- Neu: Rezepte 🍳 (oben in der Liste). „Was koche ich?“ schlägt Zutaten aus eurem Bestand vor, bald Ablaufendes ist schon ausgewählt, und sucht damit Rezepte im Netz
- Rezept gefunden? Im Browser „Teilen“ → MHD Safety, oder den Link einfügen. Die App liest die Zutaten und zeigt, was da ist (✅), was zum Grundvorrat gehört (🧂) und was fehlt (❌)
- Gespeicherte Rezepte stehen passend zum Bestand sortiert: zuerst, wofür alles da ist, dann was am meisten bald Ablaufendes verbraucht
- Mit Anmeldung teilt ihr auch die Rezepte

## [1.1.0] - 2026-11-07

- Neu: Abgelaufene Einträge werden automatisch gelöscht, standardmäßig 7 Tage nach dem Alarm. In den Einstellungen von 0 (am Tag danach) bis 30 Tage einstellbar
- Die tägliche Erinnerung erwähnt dadurch längst Abgelaufenes nicht mehr endlos
- Neu: Gemeinsame Liste für die Familie. In den Einstellungen mit Google anmelden, dann sehen alle freigeschalteten Konten dieselben Lebensmittel, auch offline
- Abstürze werden automatisch gemeldet, damit Fehler schneller behoben werden

## [1.0.3] - 2026-11-07

- Behoben: Die App stürzte ab, sobald man den Barcode- oder Datums-Scanner öffnete

## [1.0.2] - 2026-11-07

- Eingabe von Hand steht jetzt im Vordergrund: Name und Datum direkt eintippen, das Datum auch kurz als „0911“ oder „9.11.“
- Barcode- und Datums-Scanner sind nur noch kleine Symbole im Feld, für bei Bedarf
- Neues App-Icon: der Pingu aus dem Hintergrundbild 🐧

## [1.0.1] - 2026-11-07

- Neu: eigenes „Selbst verbrauchen bis“ zusätzlich zum Packungsdatum, z. B. für offene Packungen. Es darf vor dem MHD liegen (MHD 09.11., selbst bis 08.11. → Alarm am 08.11.)
- Die Liste zeigt das eigene Datum neben dem Packungsdatum

## [1.0.0] - 2026-11-07

Erste Version 🎉

- Lebensmittel erfassen, nach Supermarkt-Kategorien oder Datum sortiert
- Barcode scannen: Name und Kategorie kommen automatisch von Open Food Facts
- Datum von der Packung per Kamera ablesen
- „Mindestens haltbar bis“ mit einstellbarem Puffer (Standard 3 Tage), „Zu verbrauchen bis“ ohne Puffer
- Tägliche Erinnerung mit Vorwarnung
- Dark Mode
- Automatische Updates über GitHub
