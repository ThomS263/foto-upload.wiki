# Entwicklung

## Technischer Aufbau

- Python 3.12, Flask 3.x, Gunicorn (2 Worker, 4 Threads, Timeout 180 s)
- `pytest` für Applikationstests, Playwright/Chromium für Browsertests, `zxing-cpp` liest QR-Codes aus Screenshots
- `qrcode[pil]` erzeugt QR-Codes, Pillow + pillow-heif erzeugen Vorschauen (auch für HEIC/HEIF)
- SQLite nur für Ratenlimits und ZIP-Tickets; der Albumkatalog liegt als JSON vor
- Container-Image: `python:3.12-slim`, Target `store`, nur `requirements.txt`, `LICENSE` und `foto_upload/` im Kontext

## Dateistruktur

```text
foto_upload/
├── __init__.py        Application Factory, Config, Security-Header, Errorhandler
├── views.py           Startseite, Album-Login, QR-Code, Health, Manifest
├── media.py           Upload (ganz/Block), Galerie, Vorschau, ZIP-Download
├── admin.py           Verwaltung, Alben-API, Papierkorb, Backup, Diagnose
├── storage.py         Store: Katalog, Locks, Passwörter, Ratenlimits
├── serve.py           Container-Einstieg: Rechte abgeben, Gunicorn starten
├── static/            CSS und JavaScript (admin.js, album.js, gallery.js, …)
└── templates/         home, login, album, admin, message, share, base
scripts/
├── package_store.py   CasaOS-ZIP und manuelle YAML erzeugen
├── store_images.py    Screenshots mit Beispieldaten erzeugen
└── verify_install.py  frische Installation per HTTP prüfen
test_app.py, test_browser.py
Apps/FotoUpload/       docker-compose.yml, Icon, Thumbnail, Screenshots
.github/workflows/     tests.yml, release.yml, verify-installation.yml
```

## Wichtige HTTP-Endpunkte

| Methode | Pfad | Funktion |
| --- | --- | --- |
| GET | `/` | Albumübersicht und QR-Code |
| GET | `/event/<slug>` | Album anzeigen / Gästelink auswerten |
| GET | `/qr.png`, `/qr/<slug>.png` | QR-Code als PNG |
| GET | `/health?ready=1` | Healthcheck mit `{"ok":true,...}` |
| GET | `/manifest.webmanifest`, `/service-worker.js` | PWA-Manifest und Service Worker |
| POST | `/enter`, `/gallery/login` | Gast anmelden |
| POST | `/leave` | Gastsitzung beenden |
| POST | `/upload`, `/upload/chunk` | Datei bzw. Block hochladen |
| GET | `/upload/status/<id>` | Fortschritt eines Uploads |
| GET | `/gallery/list`, `/gallery/file/<fn>`, `/gallery/thumb/<fn>` | Galerie und Originale |
| GET/POST | `/gallery/zip` | ZIP-Download (mit Ticket für die Android-App) |
| GET/POST | `/admin` | Verwaltung anmelden / anzeigen |
| GET/POST/PUT/DELETE | `/admin/api/events[/<slug>]` | Alben verwalten |
| GET/PUT | `/admin/api/public-url`, `/admin/api/automatic-backup` | Einstellungen |
| GET | `/admin/api/diagnostics`, `/admin/api/version`, `/admin/api/storage` | Diagnose |
| GET | `/admin/backup` | Sicherung herunterladen |

Alle Antworten sind JSON, sofern es sich um API-Endpunkte handelt. Fehler liefern `{"ok":false,"error":"…"}` mit den Statuscodes 400/401/403/404/409/413/429/500/507.

## Datenmodell

Der Albumkatalog `.events.json` ist ein Dictionary, dessen Schlüssel der Slug ist. Ein Album enthält unter anderem:

```json
{
  "folder": "gartenfest",
  "title": "Gartenfest",
  "subtitle": "",
  "password_hash": "scrypt:…",
  "archived": false,
  "public_access": false,
  "allow_upload": true,
  "allow_gallery": true,
  "allow_download": true,
  "event_date": "2026-08-15",
  "tone": "green",
  "revision": 0,
  "share_expires": 0
}
```

Schreibzugriffe laufen über `fcntl.flock` auf `.locks/catalog`, damit mehrere Gunicorn-Worker sich nicht gegenseitig überschreiben. JSON-Dateien werden atomar über eine temporäre Datei und `os.replace` geschrieben.

## Lokale Entwicklung

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m playwright install --with-deps chromium
python -m pytest -q test_app.py test_browser.py
python scripts/package_store.py
```

Für den Kamera- und Playback-Test wird FFmpeg benötigt. Die Browsertests prüfen den Gastablauf bei 360, 390 und 1280 Pixeln Bildschirmbreite und lesen QR-Codes aus Screenshots. `package_store.py` legt unter `dist/` das CasaOS-ZIP und `foto-upload-casaos.yaml` ab.

## CI/CD

| Workflow | Auslöser | Inhalt |
| --- | --- | --- |
| `tests.yml` | Push/PR auf `main`, manuell | pytest, Playwright, FFmpeg, Compose- und CasaOS-Metadatenprüfung, Container-Build für amd64/arm64, README-Schnellstart in frischem Clone |
| `release.yml` | Tag `v[0-9]*`, manuell | Versionsabgleich Image-Tag ↔ Tag, Multi-Arch-Image nach ghcr.io, Docker-Archive via skopeo, `SHA256SUMS`, Installation aus den Downloads vor dem Veröffentlichen, GitHub-Release |
| `verify-installation.yml` | manuell | Installiert aus der öffentlich verlinkten CasaOS-YAML und prüft Health, QR und Erstlogin |

Die Versionsnummer muss an drei Stellen übereinstimmen: `VERSION` in `admin.py`, das Image-Tag in `Apps/FotoUpload/docker-compose.yml` und der Git-Tag `v<Version>`. Der Release-Workflow prüft das explizit.

## Weiterführende Seiten

- [Foto-Upload-Server](https://github.com/ThomS263/foto_upload_offiziel/wiki/Home)
- [Betrieb & Wartung](https://github.com/ThomS263/foto_upload_offiziel/wiki/Betrieb-%26-Wartung)
- [Entwicklung](https://github.com/ThomS263/foto_upload_offiziell_androidapp/wiki/Entwicklung)
