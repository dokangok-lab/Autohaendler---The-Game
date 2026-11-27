<p align="center"><img src="logo.svg" width="128" alt="Logo"></p>

# Autohändler · v0.12.2

Autohändler-Tycoon im Browser, optimiert fürs Handy. Kauf Gebrauchtwagen, verhandle, schraub, tune und verkauf mit Gewinn – und bau dein Unternehmen vom Hinterhof bis zum Showroom aus.

## Spielen
- **Online:** über GitHub Pages (siehe unten) – dann im Browser „Zum Home-Bildschirm“ wählen, damit es wie eine App startet.
- **Lokal:** `index.html` im Browser öffnen (Installation/Offline geht nur über https).

## Auf GitHub Pages veröffentlichen
1. Neues Repository anlegen und **alle Dateien aus diesem ZIP** in den Hauptordner hochladen – es gibt keine Unterordner, das geht also auch vom Handy (GitHub → Add file → Upload files, alle Dateien markieren).
2. Repository → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main`, Ordner `/ (root)` → **Save**.
3. Nach ca. 1 Minute läuft das Spiel unter `https://<dein-name>.github.io/<repo>/`.

**Update einspielen:** neue Dateien überschreiben. Der Offline-Cache lädt die neue Version automatisch (in `sw.js` steht die Versionsnummer).

## Inhalt
- **Fahrzeuge:** 55 echte Modelle mit Generation, Bauzeit, Motoren und Ausstattungslinien
- **Fotos (14):** VW Polo IV, Polo V, Polo VI (+ Facelift), Golf VII, Golf VII Variant, Bora, Arteon, Tiguan Allspace, Tiguan III, Amarok, Caddy III, Caddy IV (Kombi + Kastenwagen), Caddy Cargo V – Lack, Felgen und Innenraum umfärbbar; übrige Modelle mit neutralem Symbol
- **Fuhrpark:** bis zu 2 Privatwagen, Autotransport-Anhänger, Führerschein B96/BE, Tempo-100-Zulassung, Kilometer, Inspektion, Pannen
- **Einkauf:** drei Marktplätze – fahrzeugbörse.de (gemischt), mobilkauf.de (Händler, teurer, ehrlicher), eBuy (privat, günstig, riskanter) – und das Auktionsportal Worldwide Cars (Abo, Unfall- und Versicherungsfahrzeuge aus ganz Europa) und darkweb.de (illegal, spottbillig, Beschlagnahme-Risiko) – mit Verhandlungs-Chat, Marktwert-Recherche, Unfallregister, Abholung
- **Werkstatt:** Durchchecken, Reparieren, Aufbereiten, TÜV, Folierung, Felgen, Tuning mit Minispielen und Prüfstand
- **Verkauf:** Inserate, Kundenchats, Reklamationen
- **Unternehmen:** Standorte, Marketing, Börse mit Dividenden, Immobilien mit Mietern
- **Banken:** vier fiktive Banken (z. B. Sparbank deiner Stadt), kleiner Startrahmen, Bonität wächst mit sauberer Zahlung
- **Personal & Wissen:** Mitarbeiter, Skills, Fachbereiche mit Kundenaufträgen (Werkstatt, Pflege, Kommission, Folierung & Lackierung, Tuning)

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Das komplette Spiel (Fotos eingebettet) |
| `manifest.webmanifest` | App-Installation (Name, Icons, Farben) |
| `sw.js` | Offline-Cache |
| `vw-….webp` / `vw-…_m.png` | Fahrzeugfotos und Masken für Lack/Felgen/Innenraum |
| `logo.svg`, `favicon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Logo und App-Icons |
| `CHANGELOG.md` | Versionsverlauf |

## Hinweise
- Spielstand liegt im Browser (localStorage) – Browserdaten löschen = Spielstand weg.
- Fahrzeugnamen und technische Daten sind echte Angaben; Neupreise und Wertfaktoren sind Richtwerte fürs Spiel.
- Die eingebauten Fahrzeugfotos stammen aus vom Projektinhaber bereitgestellten Hersteller-Grafiken. Vor einer öffentlichen Veröffentlichung prüfen, ob sie gezeigt werden dürfen.

## App-Icon auf dem iPhone
Wurde das Spiel schon vorher zum Home-Bildschirm hinzugefügt, merkt sich iOS das alte Icon: Icon vom Home-Bildschirm löschen, Seite in Safari neu laden und erneut „Zum Home-Bildschirm“ wählen.
