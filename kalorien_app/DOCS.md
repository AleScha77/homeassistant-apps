# Kalorien-App

## Einrichten

1. Trage unter **Konfiguration** die Adresse ein, unter der Home Assistant von außen erreichbar ist, ohne `https://` und ohne Port.
2. Erzeuge im Passwortmanager drei verschiedene, zufällige Werte mit mindestens 20 Zeichen für Datenbankschlüssel, Einrichtungscode und Geheimschlüssel für Messwerte.
3. Bewahre den **Datenbankschlüssel** im Passwortmanager auf. Ohne ihn lassen sich die Daten auch aus einem Backup nicht mehr lesen. Ändere ihn nach dem ersten Start nicht mehr.
4. Starte die App. Im Protokoll steht danach die Adresse, unter der sie läuft.

## Zugriff

Die App nutzt Port 8443 und das vorhandene Zertifikat, das sie nur lesen kann. Ein erneuertes Zertifikat übernimmt sie innerhalb einer Stunde ohne Neustart. Port 443 bleibt bei Home Assistant.

Von unterwegs ist sie erst erreichbar, wenn im Router Port 8443 (TCP) auf den Home-Assistant-Server freigegeben ist.

## Personen und Geräte

Die erste Person legt ihr Konto mit dem Einrichtungscode an und lädt die zweite mit einem Code ein, der einmal und 24 Stunden lang gilt. Danach ist der Haushalt voll und niemand kann sich mehr registrieren.

Verlorene Telefone meldest du unter **Angemeldete Geräte** ab.

## Backup

Home Assistant hält die App während des Backups kurz an, damit die Datenbank vollständig gesichert wird.
