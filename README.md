# ETS2 Save Manager

Bearbeitet Spielstände von Euro Truck Simulator 2 in einer Oberfläche. Geschrieben in Rust mit egui.

## Benutzen

Das Programm braucht keine Installation: ZIP entpacken und `ets2-save-manager.exe` starten. Die EXE ist nicht signiert.
Meldet sich Windows mit „Der Computer wurde durch Windows geschützt“, geht es über „Weitere Informationen“ und
„Trotzdem ausführen“ weiter. Wer das nicht möchte, baut das Programm aus dem beiliegenden Quellcode selbst.

1. ETS2 ganz beenden. Das Hauptmenü reicht nicht.
2. `ets2-save-manager.exe` starten. Das Programm findet Profile in „Dokumente“ und in der Steam-Cloud selbst.
3. Links einen Spielstand wählen, Werte ändern, „Änderungen speichern“ klicken (oder Strg+S).
4. ETS2 starten und genau diesen Spielstand laden.

Das laufende Spiel merkt sich bei Profilen aus der Steam-Cloud die alte Dateigröße und kann einen geänderten Spielstand
deshalb nicht lesen. Solange ETS2 läuft, ändert das Programm keine Spielstände und Mods.

Liegt das Profil in der Steam-Cloud und meldet Steam beim Start einen Konflikt, wähle die Dateien auf diesem PC.
Sonst holt Steam den alten Stand zurück.

## Sprache

Das Programm startet in der Anzeigesprache von Windows: Deutsch, Englisch, Französisch, Spanisch, Italienisch, Polnisch,
Niederländisch, Portugiesisch oder Türkisch. Bei jeder anderen Sprache ist es Englisch. Zahlen, Datum und Uhrzeit folgen
den Regionseinstellungen von Windows.

Unten links lässt sich eine andere Sprache fest einstellen. Die Wahl steht in `%APPDATA%\ETS2 Save Manager\settings.txt`.
Für einen einzelnen Start geht auch `--lang de` (`de`, `en`, `fr`, `es`, `it`, `pl`, `nl`, `pt`, `tr`).

## Oberfläche

Das Bild oben zeigt deinen LKW mit deinem Firmennamen. Das Licht richtet sich nach der Uhrzeit im Spielstand, die
Ortsschilder nennen Städte daraus. Sind in Windows die Animationseffekte ausgeschaltet, steht auch hier alles still.
Läuft ETS2, bleibt der LKW stehen.

## Was sich ändern lässt

| Reiter | Inhalt |
| --- | --- |
| Übersicht | Geld, Kredite, Hauptsitz, Level und Erfahrungspunkte für LKW und Bus getrennt, Fahrzeit, alles auf einmal reparieren, tanken, ausbauen |
| Fähigkeiten | LKW- und Bus-Fähigkeiten, jede ADR-Klasse einzeln |
| Fahrzeuge | LKW, Busse und Anhänger: Zustand, Tank, Kilometer, Kennzeichen |
| Garagen | kaufen, vergrößern, verkleinern, verkaufen |
| Fahrer | Fähigkeiten und Erfahrung der Angestellten |
| Karte | Landkarte zum Anklicken: Städte, LKW-Händler, Agenturen für Fahrer, Garagen, Firmen, Bushaltestellen, Aussichtspunkte |
| Statistik | Zähler des Profils |
| Mods | Reihenfolge ändern, Mods ein- und ausschalten, Mod-Paket installieren oder für andere erstellen |
| Online-Mods | Mods aus dem Internet installieren, aktualisieren und entfernen |
| Backups | anlegen, wiederherstellen, löschen |
| Experte | jedes Feld des Spielstands als Text, mit Suche |

Über „Spielstand“ oben rechts lassen sich Spielstände umbenennen, duplizieren und löschen.

## Karte

Rechts auswählen, was die Karte zeigen soll, dann links einen Ort anklicken. Gelb heißt freigeschaltet, ein zweiter Klick
sperrt wieder. „Alle freischalten“ gilt für die gewählte Zeile, „Die ganze Karte freischalten“ für alle zusammen.
Das Mausrad zoomt, Ziehen verschiebt die Karte, das Suchfeld springt zu einer Stadt.

- Änderbar sind nur Orte, die im Spielstand vorkommen. Fehlt eine Karten-DLC, fehlen auch ihre Städte.
- Mit jeder Agentur kommt ein Fahrer zum Einstellen dazu.
- Für 98 Bushaltestellen an Sehenswürdigkeiten ist keine Position bekannt. Sie stehen nicht auf der Karte, zählen aber mit
  und gehen mit „Alle freischalten“ auf.
- Die abgefahrenen Straßen („Karte erkundet“ in Prozent) ändert das Programm nicht.

## Mods sortieren

Der Reiter „Mods“ zeigt die Mods des gewählten Profils. Was oben steht, steht auch im Mod-Manager des Spiels oben.

- **Verschieben:** am Griff links an die neue Stelle ziehen oder die Pfeile rechts anklicken.
- **Ein- und ausschalten:** Häkchen setzen oder wegnehmen. Ausgeschaltete Mods stehen darunter, eingeschaltete kommen nach
  ganz oben.
- **Speichern:** „Reihenfolge speichern“ oder Strg+S. Vorher ändert sich nichts. „Zurücksetzen“ holt den Stand aus dem
  Profil zurück.

Bei manchen Workshop-Mods steht der Name nur bei Steam. Das Programm fragt dort ohne Anmeldung nach und schickt dafür die
Nummern dieser Mods. Ohne Internet steht die Nummer da.

## Online-Mods

Der Reiter „Online-Mods“ zeigt die Mods aus <https://github.com/h7sd/ets2-mods>. Ein Klick auf „Installieren“ legt die
Datei an die richtige Stelle:

- **Plugins** kommen ins Spiel, nach `bin\win_x64\plugins`. ETS2 fragt beim nächsten Start nach den SDK-Funktionen.
- **Mods** kommen in den Mod-Ordner. Eingeschaltet werden sie danach im Reiter „Mods“.
- **Von einer anderen Seite** heißt: Der Knopf öffnet nur die Seite im Browser.

Vor dem Einbau prüft das Programm jede Datei mit ihrer Prüfsumme. Ersetzte und entfernte Dateien liegen unter Backups. Wie
ein Mod in die Liste kommt, steht in der Anleitung des Projekts.

## Mods für den Konvoi

Im Konvoi müssen alle dieselben Mods in derselben Reihenfolge haben. Dafür gibt es `Mod-Paket.zip`.

**Paket erstellen** (eine Person aus der Gruppe):

1. Im Mod-Manager des Spiels die Mods so einstellen, wie alle sie haben sollen, und ETS2 beenden.
2. Im Reiter „Mods“ auf „Paket aus diesem Profil erstellen“ klicken. `Mod-Paket.zip` liegt danach neben dem Programm.
3. Die Datei an die anderen weitergeben.

**Paket benutzen** (alle anderen):

1. `Mod-Paket.zip` neben `ets2-save-manager.exe` legen. Nicht entpacken.
2. Links das richtige Profil wählen. Auf einem frischen PC muss es in ETS2 erst angelegt und einmal gespeichert sein.
3. Im Reiter „Mods“ unter „Mod-Paket“ auf „Installieren und sortieren“ klicken.

Mods aus dem Steam-Workshop stecken nicht im Paket, die lädt Steam. Fehlt einer, steht daneben „In Steam abonnieren“.
Danach noch einmal auf „Installieren und sortieren“ klicken. Die Reihenfolge ändert sich erst, wenn alle Mods da sind.

Das Profil bekommt genau die Mods aus dem Paket. Andere Mods gehen aus, bleiben aber auf dem PC. Ersetzte Mod-Dateien und
die alte `profile.sii` liegen unter Backups.

## Updates

Beim Start sucht das Programm nach einer neuen Version, lädt sie im Hintergrund und tauscht sich selbst aus. Oben rechts
steht dann „Update starten“, sonst gilt die neue Version ab dem nächsten Start. Klappt das Laden nicht, steht dort
„Update laden“ oder „Nach Update suchen“.

Die Updates kommen von <https://github.com/h7sd/ets2-save-manager>. Ohne Internet läuft das Programm ganz normal weiter.

Neue Version veröffentlichen:

1. Die Zahl bei `version` in `Cargo.toml` erhöhen und das Programm bauen.
2. `ETS2-Save-Manager-portable.zip` mit EXE, `Cargo.toml`, Quellcode und dieser Anleitung neu packen.
3. Die ZIP im Release `tool` ersetzen:

```powershell
gh release upload tool ETS2-Save-Manager-portable.zip --clobber --repo h7sd/ets2-save-manager
```

Liegt in einem Release `mods` eine `Mod-Paket.zip`, nimmt der Reiter „Mods“ diese und lädt nur die Dateien, die fehlen.
Sonst gilt die Datei neben dem Programm.

Die Adresse steht in `src/update.rs` bei `SOURCE`. Statt eines GitHub-Projekts geht auch eine HTTPS-Adresse, unter der
beide ZIP-Dateien liegen. Ist sie leer, sucht das Programm keine Updates. Die Adresse der Online-Mods steht in
`src/online.rs`.

Mods von anderen darf man meist nicht ohne Erlaubnis öffentlich hochladen. Dann das Mod-Paket lieber privat weitergeben und
neben das Programm legen.

## Höchstes Level

Level gehen bis 78.966, für LKW und Bus getrennt. Mit sehr viel mehr Punkten zeigt ETS2 Level 0. Steht in einem
Spielstand ein zu hoher Wert, meldet die Übersicht das und senkt ihn auf Klick.

## Sicherheit

- Vor jedem Speichern, Löschen und Wiederherstellen entsteht ein Backup in `Dokumente\ETS2 Save Manager\Backups`.
- Nach dem Schreiben liest das Programm die neue Datei zur Kontrolle ein und ersetzt erst dann die alte.
- Hat das Spiel den Spielstand inzwischen selbst neu geschrieben, fragt das Programm nach.
- `profile.sii` ändert nur der Reiter „Mods“, und darin nur die Mod-Liste. Vorher entsteht eine Kopie unter Backups.
- Im Reiter „Experte“ gibt es keine Prüfung, ob ein Wert im Spiel sinnvoll ist.

Gespeichert wird im Textformat, das ETS2 ebenfalls laden kann. Beim nächsten Speichern im Spiel wird daraus wieder das
verschlüsselte Format.

## Selbst bauen

```powershell
cargo build --release
```

Die fertige Datei liegt danach in `target\release`. Meldet Windows „Pfad nicht gefunden“, ist der Projektpfad zu lang.
Dann den Ordner an eine kürzere Stelle legen, etwa `C:\dev\ets2-save-manager`.

Andere Ordner angeben:

```powershell
.\ets2-save-manager.exe --profiles "D:\ETS2\profiles" --backups "D:\ETS2\backups"
```

## Tests

```powershell
cargo test --release
```

`tests/real_saves.rs` prüft zusätzlich echte Spielstände, wenn `ETS2_TEST_PROFILES` auf eine **Kopie** des
Profilordners zeigt. Der Test überschreibt die Dateien dort.
