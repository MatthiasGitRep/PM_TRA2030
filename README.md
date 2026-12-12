# TRA 2030 Projektcockpit – öffentliche App, private lokale Daten (v1.3)

**Nur dieses ZIP darf in GitHub veröffentlicht werden.** Die separate Initialdaten-JSON und persönliche Sicherungen niemals in ein öffentliches Repository hochladen. GitHub Pages ist öffentlich. Dieses Paket enthält Programmcode, Gestaltung, generische TRA-2030-Beschriftungen und einen leeren Startdatensatz. Die Google-Drive-Anbindung ist freiwillig; ohne Einrichtung arbeitet die App wie bisher lokal.

## Update von 1.2 auf 1.3
1. In der installierten App den vollständigen Datensatz als JSON sichern und die heruntergeladene Datei in Dateien prüfen. Die Softwareversion und Datenrevision sind verschiedene Dinge.
2. ZIP entpacken; alle enthaltenen Anwendungsdateien auf oberster Ebene des bestehenden GitHub-Repositorys (main, root) hochladen, einschließlich der neuen `drive.js`. Commit changes. `.nojekyll` optional, wenn auf iPad unsichtbar.
3. GitHub Actions/Pages auf erfolgreichen Build prüfen. App online öffnen; falls „Update verfügbar“ erscheint, nach JSON-Sicherung bestätigen. Sonst alle Cockpit-Fenster schließen, App erneut öffnen und Version 1.3 prüfen. Keine Deinstallation / kein Löschen der Browserdaten ohne geprüfte Sicherung. Alte Service Worker können die vorherige Version zeigen.
4. Dieselbe URL, derselbe lokale Speicherschlüssel `tra2030-cockpit-v1-1-local`, Schema 1; bestehende Daten bleiben kompatibel. Falls leer, den gesicherten JSON-Datensatz laden. Offline-Start und Speicherung nach Schließen prüfen.

## Einmalige Google-Einrichtung
Google verlangt ein OAuth-Web-Client-ID aus einem eigenen Google-Cloud-Projekt. Die App verwendet Google Identity Services (Tokenmodell, kein Backend). Es gibt keinen eingebauten OAuth-Client und keine gespeicherten Passwörter/Secrets. Die Client-ID ist eine öffentliche Kennung, nicht das Client-Secret.

1. https://console.cloud.google.com/ öffnen, mit dem vorgesehenen Google-Konto anmelden, neues Projekt z. B. `TRA2030 Cockpit` anlegen.
2. APIs & Services → Library → Google Drive API → Enable. Keine anderen APIs erforderlich.
3. Google Auth Platform → Get started / Branding. Name und Supportkontakt setzen. Audience: für reine Eigennutzung ggf. Personal, sofern angeboten und geeignet (dauerhaft an Erstellerkonto gebunden); sonst External/Testing für den Test, eigenes Konto als Test user hinzufügen. Keine öffentliche Freigabe. Data Access: nur `https://www.googleapis.com/auth/drive.file` (Dateien, die diese App erstellt oder ausdrücklich freigegeben bekommt). Kein Zugriff auf das gesamte Drive.
4. Clients → Create client → Web application → Name z. B. TRA2030 PWA. Authorized JavaScript origins: **nur** der HTTPS-Origin der GitHub-Pages-Seite, ohne Repo-Pfad, ohne abschließenden Schrägstrich, z. B. `https://matthiasgitrep.github.io`. Bei GIS-Popup keine Redirect-URI erforderlich. Client-ID kopieren, nicht das Client-Secret.
5. In der installierten Cockpit-App `Google Drive` öffnen, Client-ID eingeben, speichern. Sobald Google-Anmeldung bereit ist, `Mit Google verbinden` tippen. Google-Konto und beschränkte Dateiberechtigung bestätigen. Popup bei Bedarf erlauben. Falls OAuth in der Home-Screen-PWA nicht funktioniert, zunächst im regulären Safari-Browser testen. Achtung: separate lokale Speicher; vollständigen JSON-Datensatz nur in den gewünschten Kontext importieren. Manuelle JSON-Sicherung bleibt jederzeit verfügbar.
6. Kontoanzeige prüfen. `In Google Drive sichern` erzeugt nach ausdrücklicher Bestätigung einen Ordner `TRA2030_Cockpit_Datensaetze` in Meine Ablage und eine erste vollständige JSON-Sicherung. Kein Ordner wird öffentlich geteilt. Prüfe dennoch die tatsächlichen Freigaben im Drive. Die App kann unter drive.file nicht frei alle bestehenden Ordner durchsuchen; der markierte Ordner wird von der App selbst erstellt. Er kann bei Bedarf in einen geeigneten privaten Ordner verschoben werden, nicht kopiert.
7. Zweites Gerät: gleiche Cockpit-URL öffnen, gleiche OAuth-Client-ID speichern, mit demselben Konto anmelden, `Aus Google Drive laden`. Vorschau prüfen und bestätigen. Kein erneuter Import der Initialdaten nötig. Bei vorhandenem lokalen Stand zuvor sichern.
8. Der Zugriffstoken liegt nur im Arbeitsspeicher, verfällt und kann eine erneute Anmeldung erfordern. Client-ID und letzter bestätigter Cloud-Bezug werden separat lokal gespeichert. Beim Trennen wird der Sitzungstoken verworfen. Dauerhafte Berechtigungswiderrufe im Google-Konto vornehmen. Bei einem anderen Cloud-Projekt/Client kann die alte Drive-Historie unzugänglich sein.

## Arbeitsweise
- Lokal bearbeiten, vor Gerätewechsel auf dem bisherigen Gerät `In Google Drive sichern`; auf dem Zielgerät `Aus Google Drive laden`.
- `Stand prüfen` aktualisiert den Status; kein automatischer Hintergrundabgleich, keine automatische Zusammenführung. Status entspricht letzter Prüfung, nicht garantierter Echtzeit. Warnungen auf der Kopfzeile beachten.
- Jede Sicherung ist eine neue vollständige JSON-Datei. Der gemeinsame Stand wird anhand der Vorgängerbeziehungen bestimmt. Keine Dateien werden durch die App überschrieben oder gelöscht. Jede Cloud-Datei trägt Hash und Datenrevision; beim Laden wird die Prüfsumme geprüft. Nicht manuell umbenennen/bearbeiten/kopieren/löschen, insbesondere keine Vorgänger entfernen; fehlende Historie führt zu Sperre.
- Bei abweichendem oder unbekanntem Stand ist normales Speichern gesperrt. Alle relevanten Versionen als JSON sichern, prüfen und dann ggf. bewusst den geladenen lokalen Stand als neuen Cloud-Stand festlegen. Andere Zweige bleiben historisch erhalten; keine feldweise Zusammenführung. Race beim gleichzeitigen Upload kann zwei Zweige erzeugen. Das wird nach dem Upload bzw. der nächsten Prüfung erkannt; kein atomarer Mehrbenutzer-Lock.
- Cloud-Laden ersetzt einen vorhandenen lokalen Stand nur nach Bestätigung und speichert zusätzlich einen Vor-Import-Stand. Bei Konflikten vorab auch eine externe JSON sichern. Lokale Datenrevision bleibt beim Cloud-Laden unverändert.
- Manuelles `Datensatz sichern` / `Datensatz laden` bleibt möglich. ChatGPT-Abgleich bleibt getrennt; persönliche Planung wird weiterhin nicht in den offiziellen ChatGPT-JSON-Export übernommen.
- Meine Planung / To-dos: anlegen, bearbeiten, abhaken, wieder öffnen, wichtig markieren, Priorität, Fälligkeit, Wiedervorlage, archivieren, Tages-/Wochen-/7/14/30-Tage-Ansicht. Keine Push-Benachrichtigungen.

## Sicherheitsgrenzen und Praxistest
Google Drive ist zusätzlicher privater Cloud-Speicher, nicht ausschließlich lokaler Speicher. Die App verschlüsselt die JSON nicht. Zugriffstoken werden nie in Sicherungen oder GitHub abgelegt. Das Google-Identity-Skript wird erst bei aktivierter Drive-Konfiguration im Drive-Bereich geladen. Als externes vertrauenswürdiges Skript läuft es im Browserkontext; keine absolute Isolation. App-Code und Updates müssen vertrauenswürdig sein. Google kann Auth-/API-Aufrufe protokollieren. HTTPS schützt den Transport. Dienstliche Zulässigkeit und Freigaben vor Übertragung realer Projektdaten prüfen. Keine öffentlichen Drive-Freigaben. MFA für GitHub und Google empfohlen.

Mock-Tests erfolgreich, jedoch keine echte OAuth-Anmeldung, kein Live-Drive-API-Test, kein iPad-PWA-Update oder Offline-Start unter realen Bedingungen geprüft. Erst mit nicht vertraulichen Testdaten testen. Keine Garantie für Google-Kontingente oder iPad-Popup-Verhalten. Bei Fehlern keine App-/Browserdaten löschen; JSON sichern. Grenzen: 30 MB pro Sicherung, bis 10.000 Einträge im abgefragten Bestand, maximal 20 Vorgänger bei Konfliktauflösung. Jede Version benötigt Drive-Speicherplatz. Keine automatische Löschung. Veraltete Sicherungen nur nach gesonderter Historienmigration bereinigen.

Offizielle Google-Dokumentation:
https://developers.google.com/identity/oauth2/web/guides/use-token-model
https://developers.google.com/workspace/guides/create-credentials
https://developers.google.com/workspace/drive/api/guides/api-specific-auth
https://developers.google.com/workspace/guides/configure-oauth-consent
