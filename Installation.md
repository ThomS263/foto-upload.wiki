# Installation

Es gibt vier Wege: CasaOS-Oberfläche, Git mit Docker Compose, fertige Release-Archive und direkter Python-Betrieb.

## Voraussetzungen

- Docker mit Compose v2: `docker info --format '{{.ServerVersion}}'` und `docker compose version`
- Für den Git-Weg: Git und beim ersten Build eine Internetverbindung
- Bei `permission denied`: Konto mit Docker-Rechten verwenden oder `sudo docker …`
- Offizielle Anleitung: <https://docs.docker.com/compose/install/linux/>

## 1. CasaOS über die Oberfläche

1. [CasaOS-Konfiguration für Foto-Upload 3.1.1](https://raw.githubusercontent.com/ThomS263/foto_upload_offiziel/v3.1.1/Apps/FotoUpload/docker-compose.yml) im Browser öffnen und den **gesamten Text** kopieren.
2. Im CasaOS-Dashboard **App Store → Custom Install** öffnen, oben rechts das **Import**-Symbol wählen, YAML einfügen und bestätigen.
3. Unter **Umgebungsvariablen** bei `PHOTO_ADMIN_PASSWORD` ein eigenes Erstpasswort vergeben. Optional `PHOTO_PUBLIC_URL` für eine bestehende externe HTTPS-Adresse setzen. Host-Port ist `8080`, Datenordner `/DATA/AppData/foto-upload/data`.
4. **Installieren** wählen. CasaOS lädt das Image passend zur Architektur (`amd64` oder `arm64`). Danach Kachel **Foto-Upload** → **Verwaltung** öffnen.

Wird das Passwortfeld leer gelassen, erzeugt der Server beim ersten Start ein Zufallspasswort:

```bash
docker exec foto-upload cat /data/.initial-admin-password
```

## 2. Git und Docker Compose

```bash
git clone https://github.com/ThomS263/foto_upload_offiziel.git foto-upload
cd foto-upload
docker compose up -d --build --wait
docker compose exec -T foto-upload cat /data/.initial-admin-password
```

`git clone` legt den Unterordner `foto-upload` an. Der Datenordner `./data` entsteht beim ersten Start neben `compose.yaml`. Besteht der Ordner bereits, einfach mit `cd foto-upload` hineinwechseln und die Compose-Befehle dort ausführen.

## 3. Release-Archive (offline / ohne Registry)

1. Architektur prüfen: `uname -m` → `x86_64` = **amd64**, `aarch64`/`arm64` = **arm64**.
2. Archive und Import-YAML herunterladen:
   - [AMD64](https://github.com/ThomS263/foto_upload_offiziel/releases/download/v3.1.1/foto-upload-3.1.1-linux-amd64.tar.gz)
   - [ARM64](https://github.com/ThomS263/foto_upload_offiziel/releases/download/v3.1.1/foto-upload-3.1.1-linux-arm64.tar.gz)
   - [Import-YAML für geladenes Image](https://github.com/ThomS263/foto_upload_offiziel/releases/download/v3.1.1/foto-upload-casaos.yaml)
3. Image lokal laden:

```bash
docker load --input foto-upload-3.1.1-linux-amd64.tar.gz
# oder
docker load --input foto-upload-3.1.1-linux-arm64.tar.gz
```

4. In CasaOS die `foto-upload-casaos.yaml` per **Import** einfügen, Speicherpfad prüfen und installieren. Ohne Oberfläche:

```bash
docker compose -f foto-upload-casaos.yaml up -d --pull never --wait
docker exec foto-upload cat /data/.initial-admin-password
```

Die Datei `SHA256SUMS` im Release enthält die Prüfsummen, z. B. Prüfung mit `sha256sum foto-upload-3.1.1-linux-amd64.tar.gz`.

## 4. Direkt mit Python

Für Linux mit Python 3.12 und virtuellen Umgebungen; der Webserver läuft im Vordergrund.

```bash
git clone https://github.com/ThomS263/foto_upload_offiziel.git foto-upload
cd foto-upload
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
gunicorn --bind 0.0.0.0:8080 --workers 2 --threads 4 --timeout 180 'foto_upload:create_app()'
```

In einem zweiten Terminal im Projektverzeichnis `cat data/.initial-admin-password` ausführen. Einstellungen wie `PHOTO_PUBLIC_URL` oder `PHOTO_DATA_DIR` vor dem Start als Umgebungsvariable exportieren.

## Umgebungsvariablen

| Variable | Standard | Zweck |
| --- | --- | --- |
| `PHOTO_DATA_DIR` | `data` (Container: `/data`) | Persistenter Datenordner mit Alben, Originalen und Einstellungen |
| `PHOTO_ADMIN_PASSWORD` | leer | Erstpasswort; bei leerem Wert wird `.initial-admin-password` erzeugt |
| `PHOTO_ADMIN_PASSWORD_HASH` | leer | Extern verwalteter Hash; deaktiviert die Passwortänderung in der Verwaltung |
| `PHOTO_PUBLIC_URL` | leer | Öffentliche Basisadresse für QR-Codes, HTTP(S) ohne Pfad |
| `PHOTO_BACKUP_DIR` | leer | Zweiter eingebundener Speicher für automatische Sicherungen |
| `PHOTO_PORT` | `8080` | Nur in `compose.yaml`: veröffentlichter Host-Port |

## Erste Anmeldung und QR-Code

1. Handy und Server im selben Netz. `http://SERVER-IP:8080` öffnen, z. B. `http://192.168.1.20:8080`.
2. **Verwaltung** → mit Erstpasswort anmelden → unter **Adminpasswort** ein eigenes Passwort speichern. Danach wird `.initial-admin-password` entfernt.
3. **Album anlegen**: Namen und Albumpasswort vergeben. Album öffnen und ein Foto hochladen; sobald „1 von 1 gespeichert" erscheint, ist es in der Galerie sichtbar.
4. Gäste scannen den QR-Code auf der Startseite. Für den direkten Zugang zu einem Album in der Verwaltung **Gästelink ohne Passwort freigeben** aktivieren.

## Öffentliche Adresse für QR-Codes

Der Standard-QR-Code verwendet die Adresse, mit der die Seite geöffnet wurde. Hinter einem HTTPS-Reverse-Proxy oder Tunnel die eigene öffentliche Adresse setzen:

- Empfohlen: **Verwaltung → Öffentliche Adresse & QR-Codes** → vollständige HTTPS-Adresse ohne Pfad eintragen. Die Einstellung liegt im Datenordner (`.public-url`).
- Alternativ bei Git-Installation eine `.env` neben `compose.yaml` anlegen:

```dotenv
PHOTO_PUBLIC_URL=https://fotos.example.org
PHOTO_PORT=8080
```

Danach `docker compose up -d --wait`. In CasaOS `PHOTO_PUBLIC_URL` in den App-Einstellungen ändern; den Container-Port immer auf `8080` lassen. Die Adresse muss von außen erreichbar sein, wenn Gäste unterwegs scannen.

**Hinweis:** Über die Umgebungsvariable sind `http` und `https` erlaubt; über die Verwaltung wird ausschließlich `https` ohne Pfad akzeptiert. Ein Pfad, Query-String oder Fragment ist in beiden Fällen ungültig.

## Weiterführende Seiten

- [Bedienung](https://github.com/ThomS263/foto_upload_offiziel/wiki/Bedienung)
- [Betrieb & Wartung](https://github.com/ThomS263/foto_upload_offiziel/wiki/Betrieb-%26-Wartung)
- [Fehlerbehebung](https://github.com/ThomS263/foto_upload_offiziel/wiki/Fehlerbehebung)
