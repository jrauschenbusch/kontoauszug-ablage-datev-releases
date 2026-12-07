# Kontoauszug Ablage für DATEV – Downloads

Kontoauszug Ablage für DATEV legt Kontoauszüge (PDF) aus den ProfiCash-Exporten automatisch beim richtigen Mandanten
in DATEV DMS ab. Was sich nicht eindeutig zuordnen lässt, geht zur Prüfung.

Dieses Verzeichnis enthält nur die veröffentlichten Versionen, keinen Quelltext.

## Herunterladen

Die aktuelle Version steht unter **[Releases](../../releases/latest)**. Zu jeder Version gehören:

| Datei | Wofür |
| --- | --- |
| `kontoauszug-ablage-<Version>-x64.msi` | Installationsprogramm für Windows (Dienst, Einstellungen, Prüfoberfläche) |
| `kontoauszug-ablage-v<Version>-win-x64.zip` | Kommandozeilenprogramm ohne Installation (Probelauf, Prüfbericht) |
| `Kontoauszug-Ablage-Installation-Anleitung-….pdf` | Installation Schritt für Schritt für die IT |
| `Kontoauszug-Ablage-Einstellungen-Anleitung-….pdf` | Einstellungen |
| `Kontoauszug-Ablage-Pruefoberflaeche-Bedienung-….pdf` | Prüfoberfläche |
| `Kontoauszug-Ablage-Testserver-Anleitung-….pdf` | DATEV-Testserver zum Ausprobieren ohne DATEV |
| `Kontoauszug-Ablage-Anleitung-….pdf` | Gesamtbeschreibung mit Konfiguration und Fehlercodes |

Was sich in einer Version geändert hat, steht im Text des jeweiligen Release. Die Programme und das
Installationsprogramm sind digital signiert.

## Aktualisieren

Die neue MSI als Administrator über die installierte Version installieren. Einstellungen, Datenbank und Zugangsdaten
bleiben erhalten; muss die Datenbank umgestellt werden, legt der Dienst vorher eine Sicherung an. Was vor dem
Aktualisieren zu beachten ist, steht im Release-Text unter „Wichtig für den Betrieb“.

## Voraussetzungen

Windows 10 1809 / Windows Server 2019 oder neuer, 64 Bit, auf dem Rechner mit DATEVconnect. Einzelheiten in der
Installationsanleitung.
