#Download
Der Download wurde mit dem Onlinescanner [VirusTotal.com](virustotal.com) geprüft.
Sollte es Probleme mit Virenscannern geben, bitte ich um eine Information, damit ich dem Problem nachgehen kann. Bitte beachtet, dass PALAST zwangsläufig andere Programme startet (Arma.exe, BattleyEye, ...) und Daten aus dem Internet herunterlädt (Addons). 

Einige Virenscanner finden dieses Verhalten verdächtig - aber was will man machen !? Dafür ist das Programm ja nun einmal da. Weitere Informationen findet Ihr unter [Probleme](https://github.com/Pixinger/PALAST/wiki/Probleme).

Die Verwendung von PALAST geschieht auf eigene Gefahr!

Download [PALAST](https://github.com/Pixinger/YetAnotherArmaLauncher/blob/master/_releases/setupPALAST.exe?raw=true).

#Videos:
Tutorials [für Spieler](https://www.youtube.com/watch?v=d40yOAvx_nk).

***

###Changelog:

***
12.11.2015 (Version 3.15)
* Fix: Der Dialog wurde etwas vergrößert. Bei einigen Leuten mit geänderten Schriften im Windows, hatten die Tasten keinen Platz mehr und wurden deshalb ausgeblendet (z.B. der Sync-Knopf).
* Fix: Verschiedene Kleinigkeiten die im Laufe der Zeit aufgefallen sind.

***
25.08.2015 (Version 3.14)
* keine Änderungen, der Download wurde wieder aktiviert. Die Dateien wurden über den Onlinescanner "virustotal.com" geprüft.

***

01.06..2015 (Version 3.13)
* Fix: Formularausrichtung auf dem Parameter Panel

***
31.01.2015 (Version 3.12)
* Neu: BattlEye Autostart (-useBE)

***
31.01.2015 (Version 3.9)
* Neu: Addon Verzeichnisse
* Fix: Ungültige Repo Adresse nach anlegen eines neuen Servers.
* Änderung: Automatische Prüfung des Repositories nach Öffnen des Sync-Dialoges.

***
23.01.2015 (Version 3.7)
* Änderung: Startbutton blinkt anders.
* Fix: Arma 3 Other Profiles Ordner ist anscheinend nicht auf allen Systemen vorhanden und hat dort einen Fehler verursacht.

***
06.01.2015 (Version 3.6)
* Änderung: Startbutton blinkt.

***
06.01.20154 (Version 3.5)
* Änderung: Oberfläche angepasst, da es immer wieder Leute gibt, welche die "Start" Taste nicht finden.
* Änderung: RSM Fenster zeigt nun den Servernamen an um Verwechslungen auszuschliessen.
* Entfernt: Die Arma3.cfg kann über PALAST angepasst werden. 

Wer in der Arma3.cfg geänderte Werte zurücksetzen will, kann dies über die Datei "Bibiotheken\Dokumente\Arma 3\Arma3.cfg" tun. Die Datei einfach mit einem Editor öffnen (z.B. Notepad) und dann den Eintrag "forcedAdapterId" auf "forcedAdapterId=-1;" setzen.

***
03.12.2014 (Version 3.4)
* Neu: Die Arma3.cfg kann über PALAST angepasst werden / aktuell nur "forceDisplayAdapterId" (thx M@cGyver).
* Fix: RSM: Hochgeladene Missionen mit Sonderzeichen erhielten falsche Dateinamen.
* Fix: RSM: Aktivierte Addons wurden nicht korrekt zurückgeliefert.

***
25.11.2014 (Version 3.3)
* Neu: Administratoren können über den RSM Missionen direkt hochladen (thx ACE5th).
* Neu: RSM Rechtesystem (Start/Stop/Upload).
* Änderung: RSM-Service bleibt online, während der Einstellungs-Dialog geöffnet ist. Das birgt zwar ein paar Gefahren, aber ich werde das im Auge behalten.
* Änderung: RSM-Service XML hat eine Formatänderung erhalten :-( Dadurch werden alte Konfigurationen leider nicht mehr automatisch übernommen. Sorry dafür, aber es hat sich ein blöder Tippfehler eingeschlichen.
* Änderung: Icon
* Fix: Kleinigkeiten die eigentlich keinem auffallen sollten ;-).

***
develop only (Version 3.2)

***
21.11.2014 (Version 3.1)
* Neu: Serverinfromationen können abgefragt werden (thx OneTwo).
* Neu: Parameter können auf- und zugeklappt werden.

***
18.11.2014 (Version 3.0)
* Neu: RSM Service
* Neu: RepoManager
* Neu: Vieles, vieles, vieles... das meiste aber auf der Serverseite?
* Änderung: Kleinigkeiten an der Oberfläche
* Änderung: Konfigurationsdatei liegt nun im Userordner

***
12.11.2014 (Version 2.6)
* Fix: TS3 Erkennung
* Änderung: Sicherheitsabfragen an bestimmten Stellen
* Änderung: Log-Dateien werden nun im Local-App Verzeichnis des Benutzers abgelegt und nicht mehr direkt im Installationsverzeichnis.
* Neu: Verbesserungen im Installer
* Neu: Automatischer Download von neuen Updates möglich.

***
10.11.2014 (Version 2.5)
* Fix: Crash bei TS3 Erkennung *wurgs*

***
10.11.2014 (Version 2.4)
* Neu: Updateerinnerung mit Link auf die Webseite (thx M@cGyver).
* Neu: Erweiterte Teamspeak 3 Erkennung für den TFAR Installer (thx Wolf).
* Fix: Logging System funktionierte nicht (thx Wolf).

***
09.11.2014 (Version 2.3)

* Neu: Updatecheck kann im Einstellungsdialog deaktiviert werden.
* Neu: Armaverzeichnis wird strenger geprüft.
* Neu: Armaverzeichnis wird nach Möglichkeit aus der Registry gelesen.
* Änderung: GUI nach Idee von M@cGyver angepasst.
