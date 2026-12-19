# Shoom Browser

Shoom ist ein Browser für Windows x64 auf Basis von WebView2. Er bietet Tabgruppen, anpassbare Startseiten mit Widgets, getrennte Profile und einen Lesezeichenmanager.

## Installation

Lade unter [Releases](https://github.com/ShadowDev008/Shoom-/releases/latest) die Datei `Shoom-Setup-<Version>-x64.exe` herunter. Die Datei `shoom-update.json` verwendet Shoom für die Updateprüfung. Das Setup enthält die .NET-Laufzeit und kann bei Bedarf WebView2 nachinstallieren.

Das Windows-Setup von Version 1.3.1 ist unsigniert. Windows kann eine Warnung zum unbekannten Herausgeber anzeigen. Speichere vor einem Update offene Arbeiten.

## Updates und Cloud

Unter **Einstellungen → Allgemein** lässt sich die automatische Updateprüfung beim Start abschalten. Der Installer startet erst nach Bestätigung.

Shoom lässt sich ohne Anmeldung verwenden. Shoom Cloud ist in der Testphase. Die öffentliche Registrierung ist noch nicht verfügbar. Bei einem bestätigten Abgleich speichert Supabase die ausgewählten Lesezeichen oder Schnellzugriffe einschließlich URLs, Namen und gegebenenfalls Ordnerpfaden ohne Ende-zu-Ende-Verschlüsselung. Der Passworttresor bleibt auf dem Gerät.
