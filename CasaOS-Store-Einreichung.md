# CasaOS-Store-Einreichung

## Vorbereiten

1. Den aktuellen Release und alle GitHub-Actions prüfen.
2. `python scripts/package_store.py` ausführen.
3. `Apps/FotoUpload/docker-compose.yml`, Symbol, Vorschaubild und Screenshots kontrollieren.
4. Eine frische Installation mit dem Release-Image durchführen und `/health?ready=1` prüfen.

## Beim offiziellen Store einreichen

1. Das Repository `IceWhaleTech/CasaOS-AppStore` auf GitHub forken.
2. Einen neuen Branch im Fork anlegen.
3. Den erzeugten Ordner `Apps/FotoUpload` in den gleichnamigen Pfad des Forks übernehmen.
4. Die offizielle CasaOS-Validierung ausführen beziehungsweise den Pull Request erstellen und dessen Prüfungen abwarten.
5. Im Pull Request kurz Funktionen, unterstützte Architekturen (`amd64`, `arm64`), Datenpfad und Testinstallation beschreiben.
6. Korrekturen aus dem Review in denselben Branch pushen.

Vor jeder neuen Store-Version müssen `version`, Image-Tag und Bild-URLs gemeinsam aktualisiert werden. Der Datenpfad `/data` und Container-Port `8080` dürfen bei Updates nicht geändert werden.
