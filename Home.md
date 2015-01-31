###Download
Hier geht es zur [Download/Changelog Seite](https://github.com/Pixinger/PALAST/wiki/Download).

###Videos
Tutorial [für Spieler](https://www.youtube.com/watch?v=d40yOAvx_nk).

###Features
Für alle Spieler:
* Übersichtlicher Arma-Launcher.
* Schnelle Auswahl der benötigten Addons.
* Unterstützt Arma3 Kommandozeilen Parameter.
* Direkte Verbindung auf den Gameserver möglich.
* Verwaltung von verschiedenen Servern und Konfigurationen.
* Anzeige der Serverinformationen (inkl. aktuelle Spieler, Serverversion, etc.)
* Addon Synchronisierung von PALAST-Repositories.
* Einfacher TFAR Installer.
* Automatische Installation von "userconfig"s nach einem Addon-Sync.
* OpenSource

Für Serveradmins:
* Generierung der Addon-Repositories direkt aus dem Gameserver Verzeichnis.
* Automatische Aktualisierung der Addon-Repositories vor dem Starten des Gameservers.
* Starten und stoppen des Gameservers über PALAST (inkl. Benutzermanagement).
* Anzeigen, aktivieren und deaktivieren der Addons des Gameservers über PALAST.
* Hochladen von Missionen über PALAST (inkl. Benutzermanagement).

###Anleitung
* [Anleitung PALAST](https://github.com/Pixinger/PALAST/wiki/Doku-PALAST)
* [Anleitung PALAST RepoManager](https://github.com/Pixinger/PALAST/wiki/Doku-RepoManager) (nur für Admins interessant)
* [Anleitung PALAST RSM Service](https://github.com/Pixinger/PALAST/wiki/Doku-RSM-Service) (nur für Admins interessant)

###Was ist PALAST?

PALAST bedeutet **P** ixingers **A** rma **L** aunch **A** nd **S** ync **T** ool.

Es besteht aus drei Komponenten. Jede Komponente kann einzeln, oder zusammen im Verbund verwendet werden. 

1. PALAST
2. PALAST - RepoManager
3. PALAST - RSM Service (Remote Server Manager)

###Modul: PALAST
PALAST ist ein einfacher ARMA3 Launcher (also Starter). Dieses kleine Tool kann installierte Addons unkompliziert auswählen und ARMA starten. Außerdem unterstützt es den Benutzer bei der Auswahl der von ARMA3 unterstützen Kommandozeilen Parameter (z.B. das Abschalten des Intros, ...).

Wenn auf dem Gameserver der "PALAST RepoManager" installiert ist, können über PALAST auch Addons heruntergladen und aktuell gehalten werden.

Ist auf dem Server der "PALAST RSM Service" installiert, kann jeder mit entsprechender Zugangsberechtigung den Gameserver starten, stoppen und die verwendeten Addons konfigurieren.

###Modul: RepoManager
Der RepoManager ist ein kleines Programm für Gameserver-Administratoren, reine Anwender benötigen es nicht. Es erstellt sogenannte Addon-Repositories, eine kleine Datenbank die anderen Anwendern eine Auswahl an Addons zum Herunterladen zur Verfügung stellt. Dazu benötigen die Anwender lediglich das PALAST Tool.

Das Repository wird direkt aus dem Gameserververzeichnis generiert und automatisch auf den Webserver hochgeladen. Wenn der PALAST RSM Service verwendet wird, kann dies auch automatisch beim Starten der arma3server.exe erledigt werden. 

###Modul: RSM Service
Der Remote Server Manager ist ein zusätzliches Tool für Gameserver-Administratoren um den Gameserver bequem über PALAST starten und stoppen zu können. Benötigte Addons können über eine Auswahlliste unkompliziert aus der Ferne definiert werden. 

***
###Wie kam es zu PALAST?

PALAST basiert auf dem schon vor einiger Zeit entwickelten Programm YAAL, einem einfachen Arma-Launcher.

Entstanden ist das Tool vor allem aus Neugierde gepaart mit einem Schuss Frustration. So haben alle bisher getesteten Programme nicht wirklich den Kern meiner Anforderung getroffen. Zu aufwändig, zu einfach, zu dick, zu dünn. Vor allem auf der Serverseite habe ich mir eine Lösung gewünscht, die es dem Admin erlaubt die Addons direkt aus dem Arma-Verzeichnis heraus mit einem Klick auf dem Webserver bereit zustellen. 
Bei der Entscheidung um OpenSource geht es nicht darum das Programm kostenfrei anzubieten, sondern um die Möglichkeit jedem Einblick in die Quellen zu gewähren. So kann jeder Helfen das Programm sicher und stabil zu gestalten. Wer also wissen möchte was das Programm auf seinem Rechner anstellt, ist hier an der richtigen Adresse. 

Arma-Launcher oder Addon-Sync-Tools gibt es bereits einige und PALAST wird kein Konkurenzprodukt! Meiner ist nicht besser, er ist nicht schneller und er hat wahrscheinlich sogar auch weniger Funktionen - aber er ist meiner, und OpenSource! Ziel ist es nicht, eine große Verbreitung zu erreichen. Das Ziel war es, mir die Administration zu erleichtern.