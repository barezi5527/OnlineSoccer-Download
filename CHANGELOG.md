# Änderungsprotokoll

Alle nennenswerten Änderungen an **Online Soccer** für Android werden in diesem Dokument
festgehalten.

Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
die Versionierung folgt [Semantic Versioning](https://semver.org/lang/de/).

---

## [Unveröffentlicht]

Noch nichts. Die nächste Version wird hier vorbereitet.

---

## [1.2.6] – 2026-12-21

### Behoben

- **Zugabgabe Zusatz / Physio:** Bereits zum Physio gemeldete Spieler lassen sich wieder
  abwählen. Die geänderte Auswahl wird auch dann gespeichert, wenn kein Spieler mehr
  markiert ist.

---

## [1.2.5] – 2026-12-21

### Geändert

- **Update-Prüfung:** Die App prüft beim Start und auf Wunsch über „Jetzt prüfen“ im
  Updates-Posteingang auf ein neues Release.

### Behoben

- **Zugabgabe Zusatz / Physio:** Bereits zum Physio gemeldete Spieler bleiben dauerhaft
  markiert sichtbar (Status aus `zuzu.php`); beim Senden werden die Spielernamen genannt.
- **Trainer:** Nach dem Einstellen/Entlassen erscheint ein Prüfhinweis statt einer
  Fehlermeldung, obwohl die Aktion übernommen wurde.

---

## [1.2.4] – 2026-11-24

### Hinzugefügt

- **Verträge:** Sortierung nach Laufzeit, Name und Position in beiden Vertragsansichten.
- **Verträge verlängern:** Kleiner Positionspunkt vor dem Spielernamen in den Kaderfarben
  (TOR gelb, ABW grün, DMI blau, MIT hellblau, OMI pink, STU rot).

### Geändert

- **Nationale Bewerbe:** Tab-Reihenfolge `Spieltage | Ligatabelle | Landespokal`;
  „Spieltage" ist der Start-Tab.
- **Freundschaftsspiele:** Filter-Dropdown auf 300 dp begrenzt.

### Behoben

- **Demo-Sitzung:** wird nicht mehr als persönliche Anmeldung angezeigt.

---

## [1.2.3] – 2026-11-08

### Hinzugefügt

- Update Benachrichtigung über Briefumschlag, Download und Installation bewußt manuell belassen. 

- **Login-Seite:** Ein kurzer Infotext erklärt das Spiel; die aktuell öffentlich
  sichtbare Zahl der aktiven Manager wird angezeigt.

### Geändert

- Spielerkarten Details überarbeitet

- **Liga-Filter:** Die Auswahl von Liga, Land, Tabelle und Saison bleibt auch dann
  verfügbar, wenn noch keine Ligatabelle angezeigt wird.

### Behoben

- Parser- und Stabilitätskorrekturen für die Darstellung der Liga-Filter.

- Die unbegründete 700-Zeichen-Grenze pro Spielminute im Spielbericht wurde entfernt.
 
---

## [1.2.2] – 2026-10-25

### Hinzugefügt

- **Vereinswappen:** Ein zentraler Wappen-Loader mit Zwischenspeicher versorgt jetzt
  Ligatabelle, Vereinsseite, Landespokal und internationale Wettbewerbe. Fehlt ein
  Wappen, erscheinen die Initialen des Vereins.
- **Teamdetails:** Vereine lassen sich direkt aus dem Spieltag und dem Landespokal
  öffnen (Issues #17, #18, #19).
- **Spielbericht:** Das letzte Spiel auf der Spiele-Seite führt jetzt direkt zum
  Spielbericht.
- **Training:** Überarbeitetes Trainingsformular und Trainingskarten mit
  Positionsbadge statt Farbbalken.

### Geändert

- **Filter und Tabellen:** Filter-Dropdowns sind auf 200 dp begrenzt; der aktuelle
  Eintrag wird beim Öffnen automatisch sichtbar gemacht (Issue #20). Ligatabelle
  und Filterleiste sind kompakter.
- **ZAT und Spielbericht:** Das Spielfeld reicht wie auf der Website bis zur
  T-Zone (Issues #13, #16). Der ZAT-Kopfbereich ist kompakter und näher an den
  Untertabs.
- **OSC/OSE-Qualifikation:** Das Rückspiel-Ergebnis wird in Paarungsreihenfolge
  angezeigt (Issue #12).
- **Bewerbe:** Die Zurück-Geste funktioniert in den Unteransichten zuverlässig.

### Behoben

- **Trainingseinstellungen:** Die Chip-Leiste zeigt wieder das T-Präfix, und das
  Formular sendet stets alle Spielerzeilen (Issue #14).
- **Fremder Spielbericht:** Der Saisonplan eines fremden Teams öffnet jetzt den
  gewählten Bericht über die statische Bericht-URL statt über eine falsche
  Bericht-ID (Issue #15).
- **Spielbericht-Schaltfläche:** Die Schaltfläche ist mittig ausgerichtet.

### Entfernt

- **Lokale Stadionnamen:** Die eigene Anzeigename-Eingabe für Spielberichte wurde
  aus urheberrechtlichen und Wartungsgründen entfernt. Spielberichte zeigen wieder
  ausschließlich den Servernamen.

---

## [1.2.1] – 2026-10-08

### Hinzugefügt

- **Club-Ranking:** Lokale Vereinssuche mit Trefferzählung; Rangposition und Rankingwerte bleiben erhalten.
- **Internationale Qualifikation:** Hin- und Rückspiel werden gemeinsam angezeigt, einschließlich der Vorschau für ein noch ausstehendes Rückspiel. Der Siegerhinweis erscheint nur bei aktivierter Ergebnisanzeige.

### Geändert

- **Hauptnavigation:** Die Auswahl eines Hauptbereichs führt jetzt stets zu dessen Startansicht zurück.
- **OSC/OSE:** Das von der Website hervorgehobene weitergekommene Team wird in der Paarungskarte markiert.

### Behoben

- **Teamwechsel:** Kader- und ZAT-Ansichten zeigen nach dem Wechsel keine zwischengespeicherten Daten des vorherigen Teams mehr.

---

## [1.2.0] – 2026-10-06

### Hinzugefügt

- **Kader:** Verletzungen werden direkt bei den Spielern angezeigt.
- **Trainer:** Trainer lassen sich einstellen und feuern.
- **Jugendteam:** Vier überarbeitete Bereiche für Teamübersicht, Einzelwerte, Opt. Skill und Optionen.
- **A-Team-Berufung:** Position, Spielername und Vertragslaufzeit samt Kosten werden aktuell vom Server geladen und vor der Beförderung bestätigt.
- **Jugendhinweis:** Die Nachricht über einen bald ausscheidenden Jugendspieler erscheint als schließbare Dashboard-Kachel statt als Popup.

### Geändert

- **Internationale Bewerbe:** Der Bereich wurde vollständig überarbeitet.

### Behoben

- Jugendspieler-Berufung sendet nun auch das serverseitige Folgeformular mit gewählter Position, Name und Vertrag.

---

## [1.1.0] – 2026-10-02

### Hinzugefügt

- **Teamwechsel:** Über einen 1|2-Umschalter in der Kopfleiste lässt sich zwischen
  Haupt- und Zweitteam wechseln. Die Team-IDs werden automatisch aus `showteam.php`
  ermittelt, der Zustand wird je Team sauber zurückgesetzt, und ein Schreibschutz
  verhindert das Speichern bei offenen, unsynchronisierten Änderungen.

### Geändert

- **Lizenzwechsel MIT → GPL-3.0.** Diese Version ist die erste, die aus dem
  öffentlichen GPL-Quellcode gebaut wurde. App und Dokumentation stehen unter der
  GNU General Public License Version 3; die bis 27.09.2026 gültige MIT-Einordnung
  ist aufgehoben.
- Der Quellcode ist unter
  [barezi5527/OnlineSoccer](https://github.com/barezi5527/OnlineSoccer)
  öffentlich einsehbar und mitwirkbar.
- Die Download-Seite hat einen Abschnitt „Quellcode & Mitwirken" erhalten.

### Behoben

- Doppelter Titel auf der Teaminformations-Seite entfernt, ViewModel-Titel gekürzt
- Redundanter Teaminformationen-Button aus der Kopfleiste entfernt

### Geändert (Dokumentation)

- `AGENTS.md`: Die frühere Vorgabe, den Quellcode geheim zu halten, ist aufgehoben;
  Ton-Vorgabe auf Du-Ansprache vereinheitlicht.
- Der in README und SECURITY.md dokumentierte Signatur-Fingerprint war fehlerhaft
  transkribiert und wurde korrigiert. Die Signatur selbst ist unverändert zu 1.0.0.

---

## [1.0.0] – 2026-09-27

Erste öffentliche Version. Die App stellt das vollständige Online-Soccer-Spiel als nativen
Android-Client bereit.

### hinzugefügt

**Grundfunktionen**
- Anmeldung am Online-Soccer-Konto mit verschlüsselter Session-Speicherung
- Dashboard mit Kaderüberblick, nächstem Spieltag und Vertrags-/Jugendspieler-Hinweisen
- Spieltag (ZAT) mit Aufstellung, Einwechslungen inkl. Sonderplätzen, ZAT-Editor sowie
  Zuzu- und Zugabgabe
- Taktikbereich mit Formation, Positionszuweisung und Spielsystem-Editor
- Teambereich mit Teaminformationen, Spielerkarte, Vereins- und Mannschaftsseiten
  sowie Freundschaften
- Private Nachrichten mit Posteingang, Gesendet-Bereich und Trainer-PN direkt aus der
  Vereins- und Spielerkarte
- Server-Bereiche: Freie Teams, Zweitteams, Managerliste und Manager-Suche

**Spieltag-Auswertung**
- Spielbericht mit einheitlichem Spielverlauf und namentlicher Zuordnung aller Ereignisse
- Spielerstatistik mit **Elf-Noten (K1–K5)** aus einem gewichteten Bewertungsmodell
  (Tore, Vorlagen bis 4., Zweikampfquote und -Quantität, gemessene Kantenspiele)
- KI-Pressekonferenz mit getrennten Kommentaren von Heim- und Gasttrainer sowie
  Tor-Zwischenständen; das Endergebnis wird erst am Schluss genannt
- **Elf des Spieltags** für alle Ligen, mit Land-/Liga-Auswahl und Zwischenspeicherung je
  Saison und Spieltag
- **Statistiken**-Bereich mit Top-Teams, Topscorer, Topspieler, Fairplay, Spielersuche,
  Spielervergleich sowie Spiel- und Tabellenstatistiken – inklusive Filtern und fixierbaren
  Tabellen

**Wirtschaft & Transfers**
- Transfermarkt, Versteigerungsmarkt, „Auf den VM setzen", eigene Gebote, Leihe,
  Transferstatus und Übersicht der letzten Aktionen
- Spielerscout mit sechs Kategorien live aus der Spielersuche-Engine

**Stadion**
- Stadionausbau mit Kapazitätsanzeige, Schätz-Hinweis und plausiblerer Tribünenverteilung
- Stadionplan mit VIP-Streifen auf der Haupttribüne und vergrößertem Barrierefrei-Bereich
- Rasenmuster, Premium-Ausstattung und Saisonwechsel

**Oberfläche**
- Native Bottom-Navigation mit kontextabhängigen Unterbereichen
- Dark Mode inklusive eigener Farbpalette
- Drehschnellbomben-resistente Ansichten (`configChanges` für Orientation, Bildschirmgröße
  und Tastatur)
- Zwischenspeicher für das Dashboard mit 30-Sekunden-TTL und Anfrage-Zusammenführung, damit
  ein Ansichtswechsel nur einen einzigen Request auslöst

### geändert
- Spielersuche, Top-Spieler- und Fairplay-Tabellen auf eine gemeinsame Statistik-Oberfläche
  umgestellt
- Statistik-Tabellen: robuste fixierte Kopf- und Spaltenausrichtung auch bei mehr als zehn
  Zeilen, kompaktere Spaltenbreiten, einklappbare Filter
- Ligatabellen-Erkennung auf mehrere CSS-Klassen erweitert, Tabelle `kader1` wird priorisiert
- Vertragswarnung beim Anmelden, wenn ein Vertrag höchstens zwei ZAT Restlaufzeit hat
- Rückmeldung „Server nicht erreichbar" beim Anmeldeversuch
- Stadionname wird im Spielbericht als eigener Anzeigename geführt
- UTF-8-Dekodierung und Namens-Einfärbung im Spielverlauf vereinheitlicht
- Login-Oberfläche mit markanter Primärfarbe, Autofill für Zugangsdaten
- Bottom-Navigation: Tippen auf den aktiven Tab führt immer zur ersten Übersicht

### behoben
- ZAT-Aufstellung: Klick auf einen Spieler im Mannschaftskader öffnet die Spielerkarte
  an der richtigen Stelle
- Einwechslung: Position bzw. Sonderplatz ist nicht mehr Pflichtfeld, Zeile/Spalte wurden
  durch einen Sonderplatz auf Kartenposition oder als Torwart ersetzt
- ZAT-Report: vorausgewählter Spieltag ist der letzte ZAT, Saison- und ZAT-Filter über
  Dropdowns
- PM: Empfänger-Suche gegen veraltete Antworten abgesichert (Versionsschutz)
- Empfangsbestätigung: Der Briefumschlag-Badge wird zuverlässig aktualisiert
- Dashboard: Popup bei Verlust eines Jugendspielers
- Statistiken: fehlende Synchronisation der fixierten Spalte behoben

### sicherheit
- Umstellung auf einen eigenen Release-Keystore statt Debug-Signatur (RSA 2048)
- Verschlüsselte Token-Ablage über Android Keystore mit AES-256-GCM
- Klartext-Verkehr global deaktiviert (`usesCleartextTraffic="false"`)
- `allowBackup="false"` – keine Sicherung der App-Daten in Cloud-Backups
- Entfernung eines ungenutzten Serialization-Plugins
- `.gitignore` um lokale Arbeits- und Dokumentationsdateien erweitert, damit keine
  Zugangsdaten oder Keystores ins Repository gelangen

---

## Versionsschema

- **MAJOR** – inkompatible Änderung, die eine Neuinstallation oder Datenmigration erfordert
- **MINOR** – neue Funktionen, rückwärtskompatibel
- **PATCH** – Fehlerbehebungen, rückwärtskompatibel

---

## Links zu Releases

Die jeweils veröffentlichten Dateien stehen unter:
[**github.com/barezi5527/OnlineSoccer-Download/releases**](https://github.com/barezi5527/OnlineSoccer-Download/releases)

[Unveröffentlicht]: https://github.com/barezi5527/OnlineSoccer-Download/compare/v1.2.1...HEAD
[1.2.1]: https://github.com/barezi5527/OnlineSoccer-Download/releases/tag/v1.2.1
[1.2.0]: https://github.com/barezi5527/OnlineSoccer-Download/releases/tag/v1.2.0
[1.1.0]: https://github.com/barezi5527/OnlineSoccer-Download/releases/tag/v1.1.0
[1.0.0]: https://github.com/barezi5527/OnlineSoccer-Download/releases/tag/v1.0.0
