# Sandbox & Home Assistant

## Live-Sandbox

<https://thoms263.github.io/foto-upload/>

Die Sandbox ist eine statische Vorschau mit Beispieldaten. Sie lädt nichts auf einen Server und speichert keine ausgewählten Dateien.

## Home Assistant

Die Integration unter <https://github.com/ThomS263/foto-upload-home-assistant> ist im HACS-Standardkatalog verfügbar.

1. In Foto-Upload als Administrator anmelden.
2. Unter **Home Assistant** den nur lesbaren **Statustoken** kopieren. Nicht das Admin-Passwort und nicht einen GitHub-Token verwenden.
3. In HACS nach **Foto-Upload** suchen und installieren.
4. Home Assistant neu starten und unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** „Foto-Upload“ wählen.
5. Serveradresse und Statustoken eintragen.

Der Token erlaubt nur das Lesen von Statuswerten. Wenn er öffentlich sichtbar geworden ist, in Foto-Upload neu erzeugen und anschließend in Home Assistant aktualisieren.
