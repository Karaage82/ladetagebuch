# Ladetagebuch

Kleine Web-App, um Ladevorgänge eines Elektroautos zu erfassen: Datum, Anbieter, Ladeart (AC/DC), geladene kWh, Gesamtkosten und optional den Kilometerstand. Die App berechnet daraus den Preis pro kWh, den Verbrauch pro 100 km, Monatsdiagramme, eine Auswertung pro Anbieter und ein Kreisdiagramm AC gegen DC.

Alle Daten bleiben **lokal auf dem Gerät** (Browser-Speicher). Es gibt keinen Server und keine Anmeldung.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App (HTML, CSS, JavaScript in einer Datei) |
| `manifest.webmanifest` | Name, Farben und Icons für die Installation auf dem Home-Bildschirm |
| `sw.js` | Offline-Funktion (Service Worker) |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | App-Icons |

## Veröffentlichen mit GitHub Pages

1. Auf github.com anmelden und ein neues Repository anlegen, zum Beispiel `ladetagebuch`. Bei einem kostenlosen Konto muss es **öffentlich** sein, sonst gibt es kein Pages.
2. Im Repository auf **Add file → Upload files** gehen und alle Dateien aus diesem Ordner hineinziehen (nicht den Ordner selbst, sondern die Dateien, `index.html` muss ganz oben im Repository liegen). Mit **Commit changes** bestätigen.
3. **Settings → Pages → Build and deployment**: Source auf **Deploy from a branch** stellen, Branch `main` und Ordner `/ (root)` wählen, speichern.
4. Nach ein paar Minuten steht oben auf der Pages-Seite der Link, meist `https://DEINNAME.github.io/ladetagebuch/`.

## Auf dem iPhone installieren

Link in **Safari** öffnen, auf Teilen tippen und **Zum Home-Bildschirm** wählen. Danach startet die App wie eine normale App, im Vollbild und auch ohne Internet.

## Daten sichern und übertragen

Unten in der App gibt es **Sicherung speichern** (JSON) und **Als CSV exportieren**. Mit **Sicherung laden** liest du eine JSON-Sicherung wieder ein, zum Beispiel auf einem neuen Gerät. Vorhandene Einträge werden dabei nicht überschrieben. Die Daten liegen nur im Browser des jeweiligen Geräts, mach also hin und wieder eine Sicherung.

## Neue Version hochladen

Geänderte Dateien im Repository ersetzen. Bei größeren Änderungen die Zahl in `CACHE` in `sw.js` erhöhen, damit die Offline-Kopie erneuert wird.

## Farbwelten

Oben rechts im Titelbild kannst du zwischen drei Farbwelten wählen (angelehnt an die Field-Notes-Hefte der National Parks): Glacier, Everglades und Hawai'i. Die Wahl wird auf dem Gerät gespeichert. Ohne Auswahl richtet sich die App nach hell oder dunkel in den iPhone-Einstellungen.

## Icon

Das Icon zeigt die Berglandschaft aus dem Titelbild mit dem Blitz in der Sonne (selbst gezeichnet, Farbwelt Glacier).
