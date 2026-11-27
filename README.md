<p align="center"><img src="icons/logo.svg" width="128" alt="Logo"></p>

# Autohändler · v0.6.3

Autohändler-Tycoon im Browser, optimiert fürs Handy. Kauf Gebrauchtwagen, verhandle, schraub, tune und verkauf mit Gewinn – und bau dein Unternehmen vom Hinterhof bis zum Showroom aus.

## Spielen
- **Online:** über GitHub Pages (siehe unten) – dann im Browser „Zum Home-Bildschirm“ wählen, damit es wie eine App startet.
- **Lokal:** `index.html` im Browser öffnen (Installation/Offline geht nur über https).

## Auf GitHub Pages veröffentlichen
1. Neues Repository anlegen und **alle Dateien aus diesem ZIP** hochladen (Ordnerstruktur beibehalten, `index.html` im Hauptordner).
2. Repository → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main`, Ordner `/ (root)` → **Save**.
3. Nach ca. 1 Minute läuft das Spiel unter `https://<dein-name>.github.io/<repo>/`.

**Update einspielen:** neue Dateien überschreiben. Der Offline-Cache lädt die neue Version automatisch (in `sw.js` steht die Versionsnummer).

## Inhalt
- **Fahrzeuge:** 55 echte Modelle mit Generation, Bauzeit, Motoren und Ausstattungslinien
- **Fotos:** Golf VII, Golf VII Variant, Polo VI Facelift – Lack (12 Farben), Felgen (Serie, Schwarz, Anthrazit, Diamantgedreht) und Innenraum umfärbbar
- **Einkauf:** Autobörse, Verhandlungs-Chat, Marktwert-Recherche, Unfallregister, Abholung
- **Werkstatt:** Durchchecken, Reparieren, Aufbereiten, TÜV, Folierung, Felgen, Tuning mit Minispielen und Prüfstand
- **Verkauf:** Inserate, Kundenchats, Reklamationen
- **Unternehmen:** Standorte, Marketing, Börse mit Dividenden, Immobilien mit Mietern, Bank
- **Personal & Wissen:** Mitarbeiter, Skills, Fachbereiche mit Kundenaufträgen (Werkstatt, Pflege, Kommission, Folierung & Lackierung, Tuning)

## Eigene Fotos
- Im Spiel bei jedem Auto „📷 Eigenes Foto“ (bleibt auf dem Gerät).
- Oder Datei `fotos/<modell-id>.jpg` neben `index.html` legen – die Modell-IDs stehen im Spiel unter Menü (⋯).

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Das komplette Spiel (Fotos eingebettet) |
| `manifest.webmanifest` | App-Installation (Name, Icons, Farben) |
| `sw.js` | Offline-Cache |
| `icons/` | Logo (SVG), Favicon, App-Icons 192/512, maskierbares Icon, Apple-Touch-Icon |
| `CHANGELOG.md` | Versionsverlauf |

## Hinweise
- Spielstand liegt im Browser (localStorage) – Browserdaten löschen = Spielstand weg.
- Fahrzeugnamen und technische Daten sind echte Angaben; Neupreise und Wertfaktoren sind Richtwerte fürs Spiel.
- Die eingebauten Fahrzeugfotos stammen aus vom Projektinhaber bereitgestellten Hersteller-Grafiken. Vor einer öffentlichen Veröffentlichung prüfen, ob sie gezeigt werden dürfen.
