# Kochbuch

Persönliches Kochbuch für die Profiküche als installierbare Web-App (PWA), gebaut für Android (Google Pixel 10).

- Suche nach gespeicherten Gerichten (Name, Zutaten, Posten)
- Posten: Gardemanger, Saucier, Entremetier, Pâtissier, Sonstiges (mehrere pro Rezept)
- Zutaten mit Mengen, automatisch nach Portionen hochgerechnet
- Fotos (werden auf 1600 px verkleinert)
- Rezept aus Foto ausfüllen (Google Gemini, eigener API-Schlüssel in den Einstellungen)
- Automatische Rechtschreibprüfung nach dem Speichern über die LanguageTool-API, mit Rückgängig
- Alle Daten bleiben auf dem Gerät (IndexedDB), Sicherung als JSON-Datei exportieren und importieren
- Funktioniert offline (Service Worker)

Keine Abhängigkeiten, kein Build: einfach die Dateien statisch ausliefern (z. B. GitHub Pages).
Bei Änderungen an den Dateien `VERSION` in `sw.js` erhöhen, damit installierte Apps das Update laden.
