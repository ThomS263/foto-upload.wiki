# Bedienung

## Für Gäste

1. QR-Code auf der Startseite scannen (oder von der Verwaltung einen Albumlink erhalten).
2. Albumpasswort eingeben, sofern kein Gästelink ohne Passwort aktiv ist.
3. **Fotos auswählen** verwenden: Bilder und Videos aus der Mediathek oder direkt mit der Kamera aufnehmen. Mehrere Dateien sind möglich. Ein optionales Feld erfasst den Namen des Gastes; der Name wird in der Galerie und im ZIP als Ordnername verwendet.
4. Nach Abschluss erscheinen die Dateien in der Galerie. Große Dateien werden in Blöcken gesendet; bei Abbruch genügt es, dieselbe Datei im selben Browser innerhalb von 24 Stunden erneut auszuwählen.

In der Galerie lassen sich Dateien nach Dateiname oder Gast durchsuchen, nach Fotos/Videos filtern und als Kacheln, Zeitstrahl oder GPS-Kartenliste anzeigen. Die Diashow wechselt automatisch; die Großansicht zeigt Aufnahmedatum, Dateigröße und bei Videos die Laufzeit. Ein Kartenlink wird nur angeboten, wenn das Original GPS-Metadaten enthält. Downloads sind einzeln, als Auswahl oder als ganzes Album (ZIP) möglich.

## Für Gastgeber (Verwaltung)

Die Verwaltung ist unter `/admin` erreichbar. Nach der Anmeldung stehen folgende Bereiche zur Verfügung:

| Bereich | Funktionen |
| --- | --- |
| Alben | Suchen und sortieren, Anzahl Dateien, Speicherverbrauch, letzte Uploads, alarmierende Vorschauen, Gästelinks |
| Album bearbeiten | Titel, Untertitel, Veranstaltungsdatum (`YYYY-MM-DD`), Farbe (`green`, `blue`, `rose`, `gold`), Titelbild, Albumpasswort |
| Berechtigungen | Upload, Galerie und Download **getrennt** erlauben oder sperren |
| Freigabe | Gästelink ohne Passwort aktivieren, Ablaufdatum setzen, QR-Code anzeigen |
| Lebenszyklus | Album archivieren und wiederherstellen (kein endgültiges Löschen) |
| Dateien | Einzelne Dateien in den Papierkorb verschieben, wiederherstellen und mögliche Duplikate als Hinweis prüfen |
| Pflege | Verwaiste Vorschaubilder entfernen, Speicherplatz anzeigen, Aufbewahrung für Papierkorb und abgebrochene Uploads festlegen |
| Einstellungen | Adminpasswort ändern, öffentliche Adresse & QR-Codes, Version prüfen, Diagnose, Sicherung & Pflege |

Unter **Sicherung & Pflege** lassen sich verschlüsselte AES-256-Backups erstellen und vor einer Wiederherstellung gefahrlos als Vorschau prüfen. Die automatische Pflege entfernt nur Papierkorbdateien und eindeutig erkannte Upload-Zwischenstände, die älter als die eingestellten Fristen sind. Der Wert `0` deaktiviert die jeweilige automatische Löschung.

Unter **Cloud-Sicherung** kann eine zuvor mit rclone erzeugte Konfiguration hochgeladen werden. Die Verwaltung erkennt die enthaltenen Remotes, bietet einen Verbindungstest und kann sofort oder täglich ein geprüftes ZIP-Backup übertragen.

Der **Albumexport** lädt Originale, Vorschaubilder, Titelbild, Gastenamen, Kommentare, Favoriten und die nicht geheimen Albumeinstellungen in einem ZIP. Die Duplikatprüfung vergleicht Größe und SHA-256-Inhalt, zeigt nur Treffergruppen an und löscht niemals automatisch Dateien.

### Album anlegen

In der Verwaltung **Album anlegen** wählen und eine Adresse (Slug) vergeben. Erlaubt sind Kleinbuchstaben, Ziffern und Bindestriche, beginnend mit einem Kleinbuchstaben oder einer Ziffer, maximal 64 Zeichen. Jedes Album erhält:

- einen eigenen Ordner unter `data/uploads/<Ordnername>/`,
- ein eigenes Passwort (Werkzeug-Hash in `.events.json`),
- eigene Rechte und eine eigene Revisionsnummer.

Bereits vorhandene Ordner unter `uploads/` werden beim Start automatisch als **archivierte** Alben erkannt. Sie müssen vor der Wiederherstellung mit einem Albumpasswort versehen werden.

### Gästelinks und QR-Codes

- Der normale QR-Code (`/qr.png`) führt zur Albumübersicht.
- Ein Gästelink wird mit `itsdangerous` signiert (`URLSafeTimedSerializer`, Salt `event-access-v1`) und ist maximal **365 Tage** gültig.
- Jede Änderung an Passwort, Freigabe, Ablaufdatum oder Archivstatus erhöht die **Revision** und macht alte Links ungültig.
- Ein Ablaufdatum (`share_expires`) deaktiviert den Link automatisch; die Verwaltung weist auf abgelaufene Freigaben hin.
- QR-Codes für Alben mit aktiver Freigabe sind nur für angemeldete Gäste oder Administratoren sichtbar.

## Zugriffsschutz und Dateiablage

- Sitzungen laufen über den Cookie `foto_session` (12 Stunden, `SameSite=Lax`, Secure bei HTTPS).
- Bei allen schreibenden Anfragen wird der `Origin` geprüft; Cross-Site-Anfragen werden mit 403 abgewiesen.
- Hochgeladene Dateien werden umbenannt: `YYYYMMDD-HHMMSS-<Upload-ID>-<bereinigter Name><Endung>`.
- Der Dateiinhalt wird anhand seiner Signatur geprüft und muss zu einem unterstützten Bild- oder Videoformat passen.
- Symlinks im Datenordner werden abgelehnt; Verzeichnisse werden mit `umask 077` angelegt.
- Pro Album gibt es `.thumbs/` für Vorschauen, `.pending/` für laufende Uploads, `.trash/` für gelöschte Dateien, `.meta.jsonl` für Gastenamen und optional `.cover.jpg` für das Titelbild.

## Weiterführende Seiten

- [Installation](https://github.com/ThomS263/foto-upload/wiki/Installation)
- [Betrieb & Wartung](https://github.com/ThomS263/foto-upload/wiki/Betrieb-%26-Wartung)
- [Fehlerbehebung](https://github.com/ThomS263/foto-upload/wiki/Fehlerbehebung)
