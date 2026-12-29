# TraceCraft Extension Hub – Registry

Zentrales Registry-Repository für TraceCraft-Extensions (Game Adapter + Diagnose-Regeln),
angelehnt an CKAN bei KSP: die Metadaten liegen in einem öffentlichen GitHub-Repository,
die TraceCraft-App liest den Index (`registry.json`) und installiert Pakete von den
dort verzeichneten Raw-URLs — mit SHA-256-Hash-Prüfung.

## Struktur

```
registry.json                          Index (liest die TraceCraft-App)
extensions/<extensionId>.json          Installierbares Paket (Manifest + Regeln)
```

## Einreichen einer Extension (wie bei CKAN: per Pull Request)

1. Erstelle dein Paket nach `docs/EXTENSIONS.md` (Beispiel: `examples/ark-community-pack.json`).
   Validiere es vorab lokal: TraceCraft → Extensions → „Paket-Datei wählen“.
2. Lege die Paketdatei unter `extensions/<deine-extension-id>.json` ab.
3. Berechne den SHA-256-Hash (Windows PowerShell):
   ```powershell
   (Get-FileHash extensions\deine-extension-id.json -Algorithm SHA256).Hash.ToLower()
   ```
4. Ergänze den Eintrag in `registry.json` (extensionId, Name, Entwickler, Version, gameId,
   packUrl = Raw-URL **dieses Repositories**, sha256 = Hash, official: false).
5. Pull Request stellen. Nach Prüfung wird gemergt — alle TraceCraft-Nutzer sehen die Extension im Hub.

## Regeln

- `official: true` nur für vom TraceCraft-Team geprüfte Einträge (Community: `false`).
- `packUrl` muss auf `raw.githubusercontent.com` zeigen (https).
- Der `sha256`-Eintrag ist Pflicht; TraceCraft lehnt Installationen mit abweichendem Hash ab.
- Versionen im SemVer-Format (`1.0.0`) halten die Update-Erkennung zuverlässig.

## Nach dem Veröffentlichen

Raw-URL des Index (in TraceCraft unter Extensions → Hub eintragen):
`https://raw.githubusercontent.com/<user>/tracecraft-hub/main/registry.json`
