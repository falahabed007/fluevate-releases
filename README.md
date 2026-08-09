# FlueVate Releases

Öffentliche Ablage der fertigen Android-APKs für die FlueVate-Gastronomiesysteme.

**Hier liegt kein Quellcode** — nur die gebauten Apps, damit die Geräte in den Restaurants
sich selbst aktualisieren können, ohne dass sich jemand bei GitHub anmelden muss.

## Apps

| App | Paket | Zweck |
|---|---|---|
| **Fluevate Kasse** | `app.fluevate.merchant` | Bestellannahme und Bondruck am Tresen |
| **Fluevate Print Bridge** | `app.fluevate.printbridge` | lokaler Druckdienst für Restaurants am Web-Dashboard |

## Installation

Neuestes Release unter [Releases](../../releases) öffnen und die passende `.apk` herunterladen.
Auf dem Gerät muss „Installation aus unbekannten Quellen" für den Dateimanager erlaubt sein.

Installierte Geräte melden sich von selbst, sobald eine neue Version hier erscheint.

## Update-Datei

Die Apps fragen `latest.json` des jeweils neuesten Releases ab:

```json
{
  "versionCode": 42,
  "versionName": "1.2.0",
  "apkUrl": "https://github.com/.../merchant-release.apk",
  "notes": "Was sich geändert hat",
  "minSdk": 24
}
```
