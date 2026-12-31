# Craftalyzer Extension Hub

Zentrale Registry für Craftalyzer-Extensions (Game Adapter + Diagnose-Regeln) — nach dem
CKAN-Prinzip: Metadaten in einem öffentlichen GitHub-Repository, die App installiert
Pakete von dort per Ein-Klick mit SHA-256-Hash-Prüfung.

## Für Nutzer: eigenen Hub einbinden

Craftalyzer nutzt standardmäßig den offiziellen Hub. Du kannst in der App
(**Extensions → Extension Hub**) die Adresse jedes beliebigen öffentlichen GitHub-Hubs
eintragen – einfache Repository-Adresse genügt, z. B. `github.com/Nutzer/MeinHub`.

## Für Entwickler: eigenen Hub aufsetzen (3 Schritte)

1. **Vorlage kopieren:** Dieses Repository als Vorlage nutzen (Button „Use this template“
   auf GitHub oder Dateien manuell übernehmen): `registry.json` + Ordner `extensions/`.
2. **Eintragen:** Deine Pakete als `extensions/<extension-id>.json` ablegen und jeden im
   `registry.json` verzeichnen (extensionId, Name, Entwickler, Version, gameId, packUrl =
   Raw-URL im eigenen Repo, sha256 = Hash der Paketdatei, official: false).
3. **Pushen:** Fertig. Nutzer geben `github.com/<du>/<dein-hub>` in Craftalyzer ein.

## Einreichen in DIESEM Hub (Beispiel-Registry)

1. Extension nach `docs/EXTENSIONS.md` im Craftalyzer-Projekt bauen (Beispiel:
   `examples/ark-community-pack.json`) und lokal in Craftalyzer validieren.
2. Paketdatei unter `extensions/<deine-extension-id>.json` ablegen.
3. SHA-256 berechnen (Windows PowerShell):
   ```powershell
   (Get-FileHash extensions\deine-extension-id.json -Algorithm SHA256).Hash.ToLower()
   ```
4. Eintrag in `registry.json` ergänzen (packUrl = Raw-URL **dieses** Repositories).
5. Pull Request stellen – nach Prüfung ist die Extension für alle Nutzer sichtbar.

## Wie finden Nutzer die Extensions anderer?

Es gibt zwei Wege:

1. **Zentraler Hub (Standard):** Entwickler reichen ihre Extension per Pull Request in die
   `registry.json` dieses Repos ein. Nach dem Merge erscheint sie **bei allen Nutzern** automatisch
   unter „Extensions → Hub durchsuchen" – genau wie bei CKAN.
2. **Eigene Hubs + Hub-Verzeichnis:** Wer einen eigenen Hub betreibt, kann sich im `hubs`-Feld der
   `registry.json` eintragen lassen:
   ```json
   "hubs": [
     { "name": "Community-Hub Name", "url": "https://github.com/Nutzer/MeinHub", "description": "Kurzbeschreibung" }
   ]
   ```
   Nutzer sehen diese Hubs dann direkt in der App als Buttons („Weitere Community-Hubs entdecken")
   und können mit einem Klick dorthin wechseln, ohne eine Adresse zu kennen.

## Regeln

- `official: true` nur für vom Craftalyzer-Team geprüfte Einträge (Community: `false`).
- `packUrl` und `image` müssen auf `raw.githubusercontent.com` zeigen (https).
- `sha256` ist Pflicht; Craftalyzer bricht Installationen mit abweichendem Hash ab.
- Versionen im SemVer-Format (`1.0.0`) halten die Update-Erkennung zuverlässig.
