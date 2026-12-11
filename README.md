# Scrapline – Releases

Installer für **Scrapline**, ein postapokalyptisches Koop-Survival-Spiel für Windows (in Entwicklung).
Dieses Repository enthält nur die Installer und das Update-Manifest, keinen Quellcode.

- **Neu ab 0.6.1:** Scrapline läuft über den **Aurora Launcher** (Installieren, Updates, Starten, Patch Notes).
  Er liest `launcher.json` und `patch_notes.json`; die Spieldateien liegen gzip-gepackt unter `game/<version>/`.
- Letzter Inno-Installer (alter Weg): [`Scrapline-0.6.0-Setup.exe`](Scrapline-0.6.0-Setup.exe)
- `latest.json` liest der Updater im Spiel (Hauptmenü → „Update verfügbar“).
- Eine neue Version über eine alte installieren behält Spielstände und Einstellungen (`%APPDATA%\Scrapline`).
- Der Installer ist nicht signiert; Windows SmartScreen kann warnen („Weitere Informationen“ → „Trotzdem ausführen“).
