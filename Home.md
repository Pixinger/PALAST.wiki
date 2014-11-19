###Download 
Aktuell befindet sich PALAST in der Betaphase [(download PALAST)](https://github.com/Pixinger/YetAnotherArmaLauncher/blob/master/_releases/setupPALAST.exe?raw=true).
###Anleitung
* [Anleitung PALAST](https://github.com/Pixinger/PALAST/wiki/PALAST)
* [Anleitung PALAST RepoManager](https://github.com/Pixinger/PALAST/wiki/PALAST---RepoManager) (nur für Admins interessant)
* [Anleitung PALAST RSM Service](https://github.com/Pixinger/PALAST/wiki/PALAST---RSM-Service) (nur für Admins interessant)

###Was ist PALAST?

PALAST bedeutet **P** ixingers **A** rma **L** aunch **A** nd **S** ync **T** ool.

Es besteht aus drei Komponenten. Jede Komponente kann einzeln, oder zusammen im Verbund verwendet werden. 

1. PALAST
2. PALAST - RepoManager
3. PALAST - RSM Service (Remote Server Manager)

###PALAST
PALAST ist ein einfacher ARMA3 Launcher (also Starter). Dieses kleine Tool kann installierte Addons unkompliziert auswählen und ARMA starten. Außerdem unterstützt es den Benutzer bei der Auswahl der von ARMA3 unterstützen Kommandozeilen Parameter (z.B. das Abschalten des Intros, ...).

Wenn auf dem Gameserver der "PALAST RepoManager" installiert ist, können über PALAST auch Addons heruntergladen und aktuell gehalten werden.

Ist auf dem Server der "PALAST RSM Service" installiert, kann jeder mit entsprechender Zugangsberechtigung den Gameserver starten, stoppen und die verwendeten Addons konfigurieren.

###PALAST - RepoManager
Der RepoManager ist ein kleines Programm für Gameserver-Administratoren, reine Anwender benötigen es nicht. Es erstellt sogenannte Addon-Repositories, eine kleine Datenbank die anderen Anwendern eine Auswahl an Addons zum Herunterladen zur Verfügung stellt. Dazu benötigen die Anwender lediglich das PALAST Tool.

Das Repository wird direkt aus dem Gameserververzeichnis generiert und automatisch auf den Webserver hochgeladen. Wenn der PALAST RSM Service verwendet wird, kann dies auch automatisch beim Starten der arma3server.exe erledigt werden. 

###PALAST - RSM Service
Der Remote Server Manager ist ein zusätzliches Tool für Gameserver-Administratoren um den Gameserver bequem über PALAST starten und stoppen zu können. Benötigte Addons können über eine Auswahlliste unkompliziert aus der Ferne definiert werden. 

***
###Wie kam es zu PALAST?

PALAST basiert auf dem schon vor einiger Zeit entwickelten Programm YAAL, einem einfachen Arma-Launcher.

Entstanden ist das Tool vor allem aus Neugierde gepaart mit einem Schuss Frustration. So haben alle bisher getesteten Programme nicht wirklich den Kern meiner Anforderung getroffen. Zu aufwändig, zu einfach, zu dick, zu dünn. Vor allem auf der Serverseite habe ich mir eine Lösung gewünscht, die es dem Admin erlaubt die Addons direkt aus dem Arma-Verzeichnis heraus mit einem Klick auf dem Webserver bereit zustellen. 
Bei der Entscheidung um OpenSource geht es nicht darum das Programm kostenfrei anzubieten, sondern um die Möglichkeit jedem Einblick in die Quellen zu gewähren. So kann jeder Helfen das Programm sicher und stabil zu gestalten. Wer also wissen möchte was das Programm auf seinem Rechner anstellt, ist hier an der richtigen Adresse. 

Arma-Launcher oder Addon-Sync-Tools gibt es bereits einige und PALAST wird kein Konkurenzprodukt! Meiner ist nicht besser, er ist nicht schneller und er hat wahrscheinlich sogar auch weniger Funktionen - aber er ist meiner, und OpenSource! Ziel ist es nicht, eine große Verbreitung zu erreichen. Das Ziel war es, mir die Administration zu erleichtern.

***
###Changelog:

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

***

Die alte Version von YAAL findet Ihr hier:
[YAAL v1.6](https://github.com/Pixinger/YetAnotherArmaLauncher/blob/master/_releases/YAAL_1_6.rar?raw=true).