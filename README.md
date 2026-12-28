# Training Tracker

Eine kleine installierbare Trainings-Tracker-PWA mit Flieder-Akzentfarbe.

## Funktionen
- Tagesnavigation und Monatskalender mit Markierung gespeicherter Trainingstage
- Oberkörper-, Unterkörper- und Ganzkörper-Split
- Übungen hinzufügen, umbenennen und löschen
- Sätze individuell protokollieren: Gewicht, Wiederholungen und erledigt
- Trainingsnotizen
- Wochenübersicht, Trainingsverteilung und letzte Einträge
- Lokale Speicherung im Browser und Offline-Cache

## Auf GitHub Pages veröffentlichen
1. Erstelle auf GitHub ein neues Repository, z. B. `training-tracker`.
2. Lade alle Dateien aus diesem Ordner in das Repository-Root hoch (`index.html`, `style.css`, `app.js`, `manifest.json`, `sw.js`, `icon.svg`).
3. Öffne **Settings → Pages**.
4. Bei **Build and deployment** `Deploy from a branch` wählen, Branch `main`, Ordner `/ (root)`, dann **Save**.
5. Warte, bis GitHub Pages die Website veröffentlicht hat. Die URL sieht etwa so aus: `https://DEIN-NUTZERNAME.github.io/training-tracker/`.

## Auf dem iPhone installieren
1. Öffne die veröffentlichte GitHub-Pages-Adresse in **Safari** (nicht im eingebauten Browser einer App).
2. Tippe auf **Teilen** → **Zum Home-Bildschirm**.
3. Aktiviere bei Bedarf **Als Web-App öffnen** und tippe auf **Hinzufügen**.

## Datenhinweis
Trainingsdaten werden per `localStorage` auf dem jeweiligen Gerät und im jeweiligen Browserprofil gespeichert. Sie werden nicht automatisch mit anderen Geräten synchronisiert. Browserdaten nicht löschen, wenn du deine Einträge behalten möchtest. Für Gerätewechsel oder Backup ist später ein Export-/Import-Feature sinnvoll.
