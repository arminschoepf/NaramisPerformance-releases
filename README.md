# NPAnalyse – Releases

Hier liegen ausschließlich die **signierten Versionen** von NPAnalyse (NaramisPerformance), dem Diagnosewerkzeug für
Naramis-Kasseninstallationen. Der Quellcode ist nicht öffentlich.

NPAnalyse arbeitet nur lesend: Es ändert nichts an der Datenbank und überträgt keine Messdaten. Die Update-Prüfung ruft
nur die öffentliche Release-Liste dieses Repositorys ab, ohne Anmeldung und ohne Daten über das System.

## Installation

1. Unter **Releases** die neueste Version öffnen und `NPAnalyse_<version>.zip` laden.
2. Das ZIP in den Installationsordner entpacken (z. B. `C:\NPAnalyse`). Eine vorhandene `appsettings.json` bleibt erhalten.
3. Den Ordner so einrichten, dass nur Administratoren und der Benutzer, der das Programm startet, schreiben dürfen.

## Echtheit prüfen

Jedes Release enthält `release.json` (Version, Dateien, SHA-256) und die Signatur `release.json.sig` (ECDSA P-256, SHA-256).
NPAnalyse installiert ein Update nur, wenn die Signatur zu einem der fest eingebauten Release-Schlüssel passt, die Version
höher ist als die installierte und alle Prüfsummen stimmen. Nicht signierte oder veränderte Pakete werden verworfen.

Fingerprints der Release-Schlüssel (SHA-256 des öffentlichen Schlüssels):

| Schlüssel | Fingerprint |
|---|---|
| Release-Schlüssel `NPAnalyse-Release-2026` | `e36d275a8b1d39e924ba52e16910429270cd7905baaa59a1a53cf8983ddd0754` |
| Ersatzschlüssel (offline) `NPAnalyse-Backup-2026` | `32cffc12d657911eaf0eda500355136385655dd9ffbc00139fd4dca5a4cf95da` |

Die öffentlichen Schlüssel selbst liegen im Ordner [keys/](keys/). Der Fingerprint ist der SHA-256 des DER-kodierten
Schlüssels (Inhalt zwischen den PEM-Zeilen, base64-dekodiert).

Manuelle Prüfung der Prüfsumme in PowerShell: `Get-FileHash .\NPAnalyse_<version>.zip -Algorithm SHA256`. Der Wert muss mit
`release.json` übereinstimmen.

## Kontakt

Fragen und Fehlermeldungen bitte über den Naramis-Support, nicht über GitHub. Dieses Repository hat bewusst keine Issues,
damit keine Kunden- oder Systemdaten öffentlich werden.

## Lizenz

Siehe [LICENSE](LICENSE) und [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
