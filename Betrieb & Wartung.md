# Betrieb & Wartung

## Status prüfen

```bash
curl -fsS 'http://127.0.0.1:8080/health?ready=1'
# {"ok":true,"gallery":true,"version":"4.2.0"}
```

Bei der Git-Installation zusätzlich:

```bash
docker compose ps
docker compose logs --tail 60 foto-upload
```

Der Container führt einen Docker-Healthcheck alle 30 Sekunden gegen `/health?ready=1` aus (`start-period` 20 s, Timeout 4 s).

## Aktualisieren

1. Vor dem Update in der Verwaltung **Sicherung & Pflege → Backup herunterladen** ausführen.
2. Git-Installation: im Projektordner `./update.sh` ausführen. Das Skript sperrt mit `flock`, zieht mit `git pull --ff-only origin main`, startet `docker compose up -d --build --wait` und merkt sich den Revisionstand in `.deployed-revision`.
3. CasaOS: App-Einstellungen öffnen und das Image auf die aktuelle Version setzen. Der Datenordner muss auf den bisherigen Speicherpfad zeigen.
4. Release-Installation: neues Archiv derselben Architektur laden (`docker load`) und die neue YAML mit identischem Speicherpfad und den eigenen Einstellungen anwenden.

Manuell äquivalent:

```bash
cd foto-upload
git pull --ff-only origin main
docker compose up -d --build --wait
docker compose ps
```

## Sicherung

Über **Verwaltung → Sicherung & Pflege → Backup herunterladen** wird ein ZIP erzeugt. Für sensible Archive steht zusätzlich **Verschlüsseltes Backup** mit AES-256 und einem mindestens zwölf Zeichen langen Kennwort bereit. Enthalten sind:

- Albumkatalog `.events.json`, Session-Secret `.secret`, Admin-Hash und optional die Erstpasswort-Datei,
- Einstellungen `.backup-settings.json`, Gastenamen `.meta.jsonl`, Titelbilder, Papierkörbe,
- alle Originale und Vorschaubilder.

Das ZIP enthält auch Zugangsdaten und gehört auf einen **privaten** Speicher.

Vor einer Wiederherstellung kann das Archiv in der Verwaltung geprüft werden. Die Vorschau entschlüsselt es nur in einen temporären Bereich, prüft ZIP-Integrität, Pfade, Größenlimits, Manifest und enthaltene Alben und verändert keine laufenden Daten. Das Kennwort wird weder gespeichert noch protokolliert.

### Zweite Kopie und automatische Sicherung

Einen zweiten Datenträger als Volume einbinden, z. B. unter `/backup`, und im Container setzen:

```dotenv
PHOTO_BACKUP_DIR=/backup
```

- Bei jedem Backup-Download entsteht dort zusätzlich eine ZIP-Datei.
- Unter **Sicherung & Pflege** kann eine **tägliche automatische Sicherung** aktiviert werden. Sie setzt `PHOTO_BACKUP_DIR` voraus.
- Solange die App läuft, prüft ein Hintergrundthread jede Minute, ob eine Sicherung fällig ist. Status und letzter Fehler stehen in `.backup-status.json`.

### Cloud-Sicherung mit rclone

Version 4.2.0 kann Sicherungen über rclone zu Google Drive, OneDrive, Dropbox, S3, Nextcloud und weiteren Diensten übertragen. Auf einem Computer mit `rclone config` ein Remote einrichten, optional darüber ein `crypt`-Remote erstellen und anschließend die von `rclone config file` angezeigte `rclone.conf` unter **Verwaltung → Cloud-Sicherung** hochladen. Die Verwaltung erkennt ein `crypt`-Remote, prüft die Verbindung und verwaltet tägliche, wöchentliche und monatliche Aufbewahrung (Standard: 14/8/12).

Vorhandene Cloud-Sicherungen können aufgelistet und zuerst als Vorschau auf Integrität, Pfade, Größe und Alben geprüft werden. Erst das genaue Bestätigungswort `WIEDERHERSTELLEN` startet den Vorgang. Davor entsteht eine lokale Rückrollsicherung; aktuelle Admin-, Sitzungs- und Cloud-Zugangsdaten werden nicht überschrieben.

Die Zugangskonfiguration liegt nur als `/data/.rclone.conf` mit restriktiven Rechten vor und wird nicht in Backups aufgenommen. Foto-Upload führt keine frei eingegebenen Shell-Befehle aus. Für private Fotos wird ein `crypt`-Remote empfohlen. Cloud-Sicherungen ergänzen, aber ersetzen keine lokale Sicherung.
- Jedes automatische ZIP wird vor dem Veröffentlichen mit `zipfile.testzip()` auf Integrität geprüft.

### Benachrichtigungen

Unter **Verwaltung → Benachrichtigungen** lassen sich Webhook/Home Assistant und SMTP getrennt oder gemeinsam konfigurieren. Meldungen werden bei fehlgeschlagenem Cloud-Backup, knappem Speicher und nach einer einstellbaren Zahl neuer Uploads gesendet. Zugangsdaten werden nicht über die Statusschnittstelle ausgegeben; nach Änderungen sollte **Test senden** ausgeführt werden.

## Wiederherstellen

1. Dienst stoppen.
2. Backup in ein **leeres** Datenverzeichnis entpacken.
3. Dieses Verzeichnis wieder als `/data` einbinden.
4. Dienst starten.

Wurde `PHOTO_ADMIN_PASSWORD_HASH` extern gesetzt, muss derselbe Wert wieder gesetzt werden.

## Diagnose

**Verwaltung → Diagnose** meldet unter anderem:

| Prüfung | Meldung |
| --- | --- |
| Keine öffentliche Adresse | „Keine feste öffentliche HTTPS-Adresse für QR-Codes eingerichtet." |
| Adresse ohne HTTPS | „Die öffentliche Adresse verwendet kein HTTPS." |
| Freier Speicher ≤ 2 GB | „Der freie Speicher wird knapp." |
| Keine erfolgreiche automatische Sicherung | „Noch keine erfolgreiche automatische Sicherung vorhanden." |
| Abgelaufene Freigaben | Anzahl der Alben mit abgelaufenem Gästelink |

Die Verwaltung zeigt außerdem den empfohlenen Update-Befehl und die aktuelle sowie die auf GitHub veröffentlichte Version.

## Status-Token für Home Assistant

Die detaillierten, nur lesbaren Betriebsdaten unter `/api/status` sind durch ein eigenes Status-Token geschützt. Das Token kann unter **Verwaltung → Diagnose → Token erneuern** sicher ersetzt werden. Danach funktioniert das alte Token sofort nicht mehr und das neue Token muss in Home Assistant hinterlegt werden. Das Adminpasswort wird dafür nicht verwendet.

## Grenzwerte

| Grenze | Wert |
| --- | --- |
| Maximale Dateigröße | 2 GiB (`MAX_FILE_BYTES`) |
| Freier Speicher beim Upload | mindestens 1 GB (`MIN_FREE_BYTES`) |
| Upload-Blockgröße | 8 MiB (`CHUNK`) |
| Maximale Blockanzahl | 512 |
| Fortsetzen nach Abbruch | Standard 24 Stunden, in der Verwaltung konfigurierbar |
| Papierkorb | Standard 30 Tage, in der Verwaltung konfigurierbar |
| Sitzungsdauer | 12 Stunden |
| Anmeldung Album | 15 Versuche / 10 Minuten pro IP |
| Anmeldung Verwaltung | 10 Versuche / 10 Minuten pro IP |
| Uploads | 1000 Blöcke / 10 Minuten pro Gerät |
| Gastenamensfeld | 40 Zeichen |
| Passwort | 1–256 Zeichen (Adminpasswort nach erster Änderung mindestens 10) |

## Sicherheitsmaßnahmen im Betrieb

- Container läuft mit `no-new-privileges:true`; als root gestartet gibt er die Rechte an den Volume-Owner bzw. UID/GID 10001 ab.
- CSP, `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options` und `Cache-Control: private, no-store` werden für jede Antwort gesetzt.
- Origin-Prüfung für alle nicht schreibgeschützten Anfragen.
- Ratenlimits in SQLite (`.limits.sqlite`).
- Keine Symlinks im Datenordner, Signaturprüfung hochgeladener Dateien, sichere Dateinamen.

## Weiterführende Seiten

- [Installation](https://github.com/ThomS263/foto-upload/wiki/Installation)
- [Bedienung](https://github.com/ThomS263/foto-upload/wiki/Bedienung)
- [Fehlerbehebung](https://github.com/ThomS263/foto-upload/wiki/Fehlerbehebung)
