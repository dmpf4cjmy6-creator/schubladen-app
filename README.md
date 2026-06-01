# 📦 Schubladen-Manager

PWA für Servicefahrzeug-Schubladen mit kDrive Sync.

## Features
- Schubladen + Artikel (Name, Menge, Notiz) verwalten
- QR-Code pro Schublade generieren & drucken
- Automatische Synchronisation mit Infomaniak kDrive
- Zugangsdaten bleiben **lokal** im Browser – kein Server
- Funktioniert offline (Service Worker)
- Installierbar als iOS/Android App (PWA)

## 🚀 Auf GitHub Pages deployen (5 Minuten)

### 1. Repository erstellen
1. GitHub öffnen → **New repository**
2. Name: `schubladen-app` (oder beliebig)
3. Sichtbarkeit: **Public** (für GitHub Pages kostenlos)
4. → **Create repository**

### 2. Dateien hochladen
Alle Dateien in diesen Ordner direkt auf GitHub hochladen:
- `index.html`
- `manifest.json`
- `sw.js`
- `icons/` Ordner (oder Icons weglassen, App funktioniert trotzdem)

### 3. GitHub Pages aktivieren
1. Repository → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / Ordner: `/ (root)`
4. → **Save**

Nach ~1 Minute ist die App erreichbar unter:
```
https://dmpf4cjmy6-creator.github.io/schubladen-app/
```

### 4. App auf iPhone installieren
1. URL in **Safari** öffnen
2. Teilen-Symbol → **Zum Home-Bildschirm**
3. Fertig – startet als native App!

## ☁️ kDrive einrichten

1. [manager.infomaniak.com](https://manager.infomaniak.com) → Profil → Sicherheit → App-Passwörter → **Neues erstellen**
2. kDrive-ID findest du in der URL bei [kdrive.infomaniak.com](https://kdrive.infomaniak.com): `.../drive/**123456**/...`
3. In der App: Tab **Einstellungen** → Daten eingeben → **Verbinden**

Die App speichert automatisch eine Datei `schubladen.json` in deinem kDrive-Hauptverzeichnis.

## Datenschutz & Sicherheit
- Zugangsdaten werden **nur lokal** im Browser gespeichert (localStorage)
- Kein eigener Server, keine Datenbank
- Jeder Benutzer verbindet sich mit **seinem eigenen** kDrive
- GitHub hostet nur die App-Dateien (HTML/JS/CSS) – keine Nutzerdaten

## Icons erstellen (optional)
Erstelle zwei quadratische PNG-Bilder und lege sie in einen `icons/`-Ordner:
- `icons/icon-192.png` (192×192 px)
- `icons/icon-512.png` (512×512 px)
