# TRA 2030 Projektcockpit – öffentliche App, private lokale Daten (v1.2)

**Nur dieses ZIP darf in GitHub veröffentlicht werden.** Die separate Initialdaten-JSON oder persönliche Sicherungen niemals in ein öffentliches Repository hochladen. Das Paket enthält lediglich Programmcode, Gestaltung, generische TRA-2030-Beschriftungen und einen leeren Datensatz. GitHub Pages ist öffentlich. Keine Zugriffsbeschränkung durch einen geheimen Link.

## Bereitstellung
1. Kostenloses GitHub-Konto anlegen. Ein neues **öffentliches** Repository erstellen (z. B. `projektcockpit-app`).
2. ZIP lokal entpacken. Im Repository Add file → Upload files. Inhalt des ZIPs auf oberster Ebene hochladen (index.html muss im Hauptverzeichnis liegen). Commit changes. .nojekyll ist optional, falls die iPad-Dateiauswahl versteckte Dateien nicht zeigt.
3. Settings → Pages → Build and deployment: Deploy from a branch, Branch main, Folder /(root), Save. Die von GitHub angezeigte Pages-Adresse in Safari öffnen.
4. Die erste Seite enthält bewusst keine Projektdaten. „Datensatz laden“ → separat erhaltene Initialdaten-JSON wählen. Erst nach bestätigter Übernahme werden Daten angezeigt.
5. Safari: Teilen → Zum Home-Bildschirm. Web-App öffnen. Falls der installierte Kontext leer startet, JSON dort erneut laden. Offline im Flugmodus und Speichern nach Schließen testen. Die Website und installierte Web-App können getrennte Browserspeicher haben.

## Daten zwischen Geräten übertragen
- Oben „Datensatz sichern“: vollständige JSON mit aktueller Revision, Projektdaten, Änderungsprotokoll und Vergleichsbasis. Datei in Downloads/Dateien prüfen. Keine Bestätigung von ChatGPT-Änderungen.
- JSON auf das nächste Gerät übertragen (z. B. AirDrop, zugelassener Speicherort). Auf dem neuen Gerät dieselbe Web-App öffnen → „Datensatz laden“ → JSON auswählen. Vorschau prüfen. Falls bereits ein Datensatz existiert, wird vor vollständigem Ersetzen eine ausdrückliche Bestätigung verlangt; die App versucht eine zusätzliche Sicherung herunterzuladen und lokal vorzuhalten. Bei parallelen Ständen nicht ungeprüft ersetzen.
- Immer auf einem Gerät gleichzeitig arbeiten. Kein automatischer Geräteabgleich. Für ChatGPT den separaten feldweisen Abgleich nutzen. Vor Updates immer sichern.

## Sicherheit
Keine Projektdaten in GitHub hochladen. Das Programm verarbeitet die JSON im Browser. Keine Daten-API, keine Telemetrie, keine automatische Übertragung. Die lokale Browserablage und JSON sind nicht verschlüsselt durch die App. Daten können bei Löschen des Browserprofils verloren gehen. Zugriff auf GitHub-Konto mit MFA absichern. Änderungen am veröffentlichten Programmcode könnten Zugriff auf lokal geladene Daten ermöglichen; nur vertrauenswürdige Code-Updates veröffentlichen. Dienstliche IT-Freigaben beachten. Nicht in privatem oder gemeinsam genutztem Browserprofil für produktive Nutzung ohne Test.

## Update von 1.1 auf 1.2
1. Im bisherigen Cockpit vollständigen JSON-Datensatz sichern und Datei prüfen.
2. Entpackte Dateien dieses Pakets im bestehenden Repository (main, root) hochladen und committen. Keine Projektdaten.
3. GitHub Actions/Pages auf erfolgreichen Build prüfen. Alle Fenster/Tabs und die installierte App schließen, anschließend online erneut öffnen. Version 1.2 oben prüfen. Bei weiterhin 1.1 nochmals alle Clients schließen; nicht Browserdaten oder die App löschen. Die alte Version hat noch keinen Update-Hinweis. Ab 1.2 wird ein wartender Service Worker angezeigt; erst sichern, dann Update bestätigen.
4. Speichername und Schema 1 unverändert; vorhandene Datensätze bleiben kompatibel. Optionales Feld personal enthält Aufgaben und lokale Historie. Vollständige Sicherung enthält personal, offizieller ChatGPT-JSON-Export nicht. Keine persönlichen Aufgaben in den Master übernehmen. Bei leerem Start die zuvor gesicherte JSON laden.
5. Persönliche To-dos am Dashboard und in Meine Planung: anlegen, bearbeiten, abhaken, wichtig markieren, Priorität, Fälligkeit, Wiedervorlage, archivieren/reaktivieren. Heute, Kalenderwoche bis Sonntag, 7/14/30 Tage einschließlich heute; überfällige offene Ziele eingeschlossen; offizielle Aufgaben getrennt. Keine Push-Meldungen.
6. Nach Update Speicherung, Export/Import, Offline-Start und Aktualisierung prüfen.
