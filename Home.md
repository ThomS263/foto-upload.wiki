# Foto-Upload – Start

Foto-Upload sammelt Fotos und Videos einer Feier oder Reise auf dem **eigenen Server**. Gäste scannen einen QR-Code, öffnen ihr Album und laden die Originale direkt vom Handy hoch. Die Weboberfläche ist auf Deutsch. Die App läuft auf CasaOS und auf anderen Linux-Servern mit Docker.

- Repository: <https://github.com/ThomS263/foto-upload>
- Aktuelle Version: **4.1.0** (Image-Tag `ghcr.io/thoms263/foto_upload_offiziel:4.1.0`)
- [Sichere Live-Sandbox ausprobieren](https://thoms263.github.io/foto-upload/) – nur Beispieldaten, keine Uploads und keine Speicherung
- Begleit-App: [Android-App](https://github.com/ThomS263/foto-upload-android)
- Home Assistant: [Integration und Add-on](https://github.com/ThomS263/foto-upload-home-assistant)
- Lizenz: GNU AGPL v3.0 (`AGPL-3.0-only`)

![Aktuelle Albumübersicht](https://raw.githubusercontent.com/ThomS263/foto-upload/main/Apps/FotoUpload/thumbnail.png)

## Was die App kann

- Upload von Fotos und Videos aus der Mediathek oder direkt von der Kamera. Große Dateien werden in **8-MiB-Blöcken** übertragen; nach einer Unterbrechung kann derselbe Browser die Übertragung innerhalb von 24 Stunden fortsetzen.
- Maximale Dateigröße **2 GiB**, mindestens **1 GB** freier Speicher wird beim Upload vorgehalten.
- Unterstützte Formate: `jpg`, `jpeg`, `png`, `gif`, `bmp`, `tif`, `tiff`, `webp`, `heic`, `heif`, `avif`, `mp4`, `m4v`, `mov`, `3gp`, `mkv`, `webm`, `avi`. Für HEIC/HEIF erzeugt der Server JPEG-Vorschauen; Videos bekommen bei Bedarf ebenfalls Vorschaubilder.
- Galerie mit Suche, Foto-/Videofilter, Zeitstrahl, GPS-Kartenliste, Diashow, Video-Laufzeit und Download einzeln, als Auswahl oder als komplettes Album (ZIP).
- Alben mit eigenem Passwort, Titelbild, Farbe, Datum und getrennten Rechten für **Upload**, **Galerie** und **Download**. Vorhandene Albumordner unter `uploads/` werden beim Start automatisch erkannt.
- Gästelinks mit Ablaufdatum, die über den signierten QR-Code ohne Passwort öffnen.
- Papierkorb pro Album mit Wiederherstellung, Speicheranzeige, Diagnose und Bereinigung verwaister Vorschaubilder.
- Sicherung als ZIP über die Verwaltung sowie optionale **tägliche automatische Sicherung** auf einen zweiten eingebundenen Speicher.
- Optionale Cloud-Sicherung über rclone für Google Drive, OneDrive, Dropbox, S3, Nextcloud und viele weitere Anbieter; ein rclone-`crypt`-Remote ermöglicht Ende-zu-Ende-Verschlüsselung.

## Schnellstart (Docker Compose)

```bash
git clone https://github.com/ThomS263/foto-upload.git foto-upload
cd foto-upload
docker compose up -d --build --wait
docker compose exec -T foto-upload cat /data/.initial-admin-password
```

Danach `http://SERVER-IP:8080` öffnen, unter **Verwaltung** mit dem angezeigten Passwort anmelden und ein Album anlegen. `hostname -I` zeigt die LAN-Adresse des Servers.

## Erst ausprobieren

Die [Live-Sandbox](https://thoms263.github.io/foto-upload/) zeigt Albumwahl, Upload-Oberfläche und Galerie auf Handy und Desktop. Ausgewählte Dateien verlassen das Gerät nicht. Für echte Uploads ist eine eigene Installation nötig.

## Schnellstart (CasaOS)

In der CasaOS-Oberfläche **App Store → Custom Install → Import** öffnen und die [YAML für 4.1.0](https://raw.githubusercontent.com/ThomS263/foto-upload/v4.1.0/Apps/FotoUpload/docker-compose.yml) einfügen. Bei `PHOTO_ADMIN_PASSWORD` ein eigenes Erstpasswort setzen, den Host-Port (`8080`) und den Datenpfad (`/DATA/AppData/foto-upload/data`) prüfen und installieren.

## Weiterführende Seiten

- [Installation](https://github.com/ThomS263/foto-upload/wiki/Installation) – alle vier Installationswege im Detail
- [Bedienung](https://github.com/ThomS263/foto-upload/wiki/Bedienung) – Funktionen für Gäste und Gastgeber
- [Betrieb & Wartung](https://github.com/ThomS263/foto-upload/wiki/Betrieb-%26-Wartung) – Updates, Backups, Diagnose
- [Fehlerbehebung](https://github.com/ThomS263/foto-upload/wiki/Fehlerbehebung)
- [Entwicklung](https://github.com/ThomS263/foto-upload/wiki/Entwicklung)
- [CasaOS-Store-Einreichung](https://github.com/ThomS263/foto-upload/wiki/CasaOS-Store-Einreichung)
