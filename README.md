# Nachbar Tracker 🌿

Eine minimalistische PWA zum Erfassen von Zeitmustern — funktioniert komplett offline, ohne Server, ohne Cloud.

## Features

- **Ein-Tap Erfassung** – Uhrzeit wird sofort gespeichert
- **Muster-Ansicht** – Zeigt alle Ereignisse pro Tag als Timeline
- **Statistiken** – Total, heute, häufigste Stunde
- **100% lokal** – Daten bleiben im `localStorage` des Geräts
- **Offline-fähig** – Service Worker cacht die App
- **Installierbar** – Funktioniert als PWA auf iOS & Android

## Auf GitHub Pages deployen

1. Neues GitHub Repo erstellen (z.B. `nachbar-tracker`)
2. Diese Dateien pushen:
   ```
   index.html
   manifest.json
   sw.js
   icon-192.png
   icon-512.png
   ```
3. Im Repo: **Settings → Pages → Source: main branch / root**
4. Nach ~1 Minute erreichbar unter `https://DEIN-USERNAME.github.io/nachbar-tracker/`

## Auf iPhone installieren

1. App-URL in **Safari** öffnen (kein Chrome/Firefox!)
2. Teilen-Button (□↑) antippen
3. **„Zum Home-Bildschirm"** wählen
4. Fertig – die App erscheint wie eine native App

## Daten exportieren

Die Daten liegen in `localStorage` unter dem Key `nachbar_events_v1`.  
Im Browser-DevTools (Safari → Entwickler → Web-Inspektor) kann man sie bei Bedarf als JSON rauskopieren.

## Dateiübersicht

| Datei | Funktion |
|---|---|
| `index.html` | Gesamte App (HTML + CSS + JS) |
| `manifest.json` | PWA-Metadaten für den Browser |
| `sw.js` | Service Worker für Offline-Support |
| `icon-*.png` | App-Icons |
