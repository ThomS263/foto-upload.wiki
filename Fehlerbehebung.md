# Fehlerbehebung

| Meldung / Symptom | Ursache | Lösung |
| --- | --- | --- |
| `destination path 'foto-upload' already exists` | Checkout existiert bereits | Mit `cd foto-upload` in das vorhandene Verzeichnis wechseln und dort Compose ausführen. Für eine zweite Installation einen anderen Ordnernamen wählen. |
| `no configuration file provided` | Falsches Verzeichnis oder falsche Datei | Git-Weg: in den Ordner mit `compose.yaml` wechseln. Release-Weg: `docker compose -f foto-upload-casaos.yaml …` verwenden. |
| CasaOS zeigt „App may not be available" | Falsche Kachel-Adresse | In den App-Einstellungen Schema `http`, Web-UI-Port = veröffentlichter Host-Port, Pfad `/` setzen. Bei Git-Installation `git pull --ff-only` und `docker compose up -d --build` ausführen und die Kachel erneut öffnen. |
| `unknown flag: --wait` | Alte Docker-Compose-Version | `docker compose up -d --build` ohne `--wait` verwenden; bei der Release-YAML `docker compose -f foto-upload-casaos.yaml up -d --pull never`. Sobald `docker compose ps` `healthy` meldet, das Erstpasswort lesen. |
| `port is already allocated` | Port 8080 belegt | In `.env` `PHOTO_PORT=8081` setzen und Compose neu starten; bei der CasaOS-YAML den veröffentlichten Port auf `8081` ändern. Der Container-Port bleibt `8080`. |
| `denied` beim Image-Abruf | Kein Zugriff auf die Registry | Docker-Archiv für die eigene Architektur mit `docker load --input DATEINAME.tar.gz` laden und den Terminal-Befehl mit `--pull never` verwenden. |
| Erstpasswort-Datei fehlt | Container noch nicht bereit oder Passwort bereits gesetzt | Warten, bis `healthy` gemeldet wird. Bei gesetztem `PHOTO_ADMIN_PASSWORD` oder bereits geändertem Passwort mit diesem anmelden. |
| `Die Datei oder Anfrage ist zu groß.` | Datei über 2 GiB oder Anfrage über Limit | Datei verkleinern oder in kleineren Dateien hochladen; Antwort 413. |
| `Der Speicher ist voll.` | Weniger als 1 GB frei oder Quota (`ENOSPC`/`EDQUOT`) | Speicher freigeben oder größeres Volume einbinden; Antwort 507. |
| `Dieser Dateityp wird nicht unterstützt.` | Endung und Inhalt nicht in der erlaubten Liste | Nur Bilder/Videos der unterstützten Formate hochladen. Der Inhalt muss zur Endung passen (Signaturprüfung). |
| `Zu viele Versuche. Bitte in einigen Minuten erneut versuchen.` | Ratenlimit erreicht (Anmeldung, Verwaltung oder Upload) | Einige Minuten warten; Limits: 15/10/1000 Versuche pro 10 Minuten. |
| `Diese Anfrage stammt von einer anderen Seite.` | Origin-Prüfung (CSRF-Schutz) | Seite neu laden und den Upload aus der aktuellen Oberfläche erneut starten; Antwort 403. |
| `Bitte zuerst im Album anmelden.` (401) | Gastsitzung abgelaufen oder Album gewechselt | Album erneut mit Passwort öffnen. |
| `Das geöffnete Album hat gewechselt.` (409) | Mehrere Alben in verschiedenen Tabs | Seite neu laden und nur ein Album pro Sitzung verwenden. |
| QR-Code zeigt nicht die gewünschte Adresse | `PHOTO_PUBLIC_URL` fehlt oder falsch | Unter **Verwaltung → Öffentliche Adresse & QR-Codes** die vollständige HTTPS-Adresse ohne Pfad speichern. |
| HTTPS-Zugriff funktioniert, Cookie wird nicht gesetzt | Reverse-Proxy leitet `X-Forwarded-Proto` nicht weiter | Proxy so konfigurieren, dass `X-Forwarded-Proto: https` ankommt; die App markiert den Cookie dann als secure. |

## Logs und Healthcheck

```bash
docker compose logs --tail 60 foto-upload
curl -fsS 'http://127.0.0.1:8080/health?ready=1'
```

## Weiterführende Seiten

- [Installation](https://github.com/ThomS263/foto_upload_offiziel/wiki/Installation)
- [Betrieb & Wartung](https://github.com/ThomS263/foto_upload_offiziel/wiki/Betrieb-%26-Wartung)
- [Fehlerbehebung](https://github.com/ThomS263/foto_upload_offiziell_androidapp/wiki/Fehlerbehebung)
