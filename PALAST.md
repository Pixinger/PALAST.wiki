#Benutzeranleitung PALAST
Nachdem PALAST gestartet wurde, wirst Du aufgefordert die Angabe deines ARMA Verzeichnisses zu überprüfen. Gib in diesem Dialog an, an welchem Ort Deine arma3.exe liegt. PALAST wird dann in diesem Ordner nach Addons suchen und die angegebene arma3.exe zum Starten von ARMA verwenden. Es werden *ausschließlich* Addons gesucht, deren Name mit dem Zeichen "@" anfängt!

In der Liste auf der linken Seite werden Deine erstellten Vorlagen angezeigt. Zu jeder Vorlage können verschiedene Addons aktiviert und gewünschte Kommandozeilen Parameter definiert werden. In der Regel definiert man für jeden Server eine eigene Vorlage.

In der mittleren Liste werden die gefundenen Addons angezeigt. Aktivierte Addons werden mit einem grünen Haken dargestellt. Addons die beim Starten von ARMA nicht verwendet werden sind durch ein rotes Symbol gekennzeichnet. Durch klicken auf das Symbol kann zwischen aktiviert und deaktiviert gewechselt werden.

In der Liste auf der rechten Seite werden die sogenannten Kommandozeilen Parameter definiert. 
Durch setzen der Häkchen kannst du den entsprechenden Parameter aktivieren. Um Details zu dem Parameter zu erfahren, klicke einfach auf das *Informationssymbol* das rechts von dem Parameter steht. 
Solltest Du Parameter benötigen die nicht vordefiniert sind, kannst Du diese in der letzten Zeile eintragen.

![PALAST](https://raw.githubusercontent.com/Pixinger/PALAST/master/wiki/PALAST01.png)

Um ARMA mit den gewählten Parametern zu starten, klicke einfach auf das *Spiel starten* Symbol über der Addonliste.

##Addons aktualisieren
Um Addons zu aktualisieren kannst Du auf das Puzzlestück mit dem grünen Pfeil klicken. Du benötigst zum synchronisieren der Addons eine Repository Adresse. Diese erhälst Du von dem Admin des Gameservers auf dem Du spielen möchtest. Diese Adresse musst Du in die erste Zeile des Dialoges eintragen.

![PALAST](https://raw.githubusercontent.com/Pixinger/PALAST/master/wiki/PALAST03.png)

Mit einem Klick auf die Taste *Überprüfen* startet PALAST den aktualisierungs Vorgang. Gefundene Änderungen werden Dir dann aufgelistet. Je nach Server und Addon Anzahl kann der Vorgang etwas dauern. Bis jetzt hat PALAST noch keine Änderungen auf Deinem Rechner vorgenommen. Du kannst genauere Informationen zu den Änderungen anzeigen lassen, indem Du auf das jeweilige Addon klickst.
Um die Aktualisierung zu starten, musst Du auf *Synchronisieren* drücken. Dadurch wird der Vorgang gestartet. Das kann wieder etwas dauern, je nach Server und je nach Internetleitung. 
Sollte in dem Addon das aktialisiert wird ein *Userconfig* Ordner liegen wird dich PALAST nach Beenden des Downloads fragen, ob diese Ordner automatisch in den ARMA Ordner kopiert werden sollen. Achtung! Wenn Du Deine Userconfig speziell angepasst hast. Diese wird dann natürlich überschrieben. Wenn die Userconfig nicht kopiert wird, kann es aber je nach Addon sein, dass es zu Fehlfunktionen kommt - das hat aber nichts mit PALAST zu tun ;-)

![PALAST](https://raw.githubusercontent.com/Pixinger/PALAST/master/wiki/PALAST06.png)

Wenn Du fertig bist und den Dialog beendest, können die Addons sofort verwendet werden.

##Task Force Arrowhead Radio - Installer
PALAST kann Dir ein wenig Arbeit beim Installieren der TFAR DLLs in Teamspeak abnehmen. Dazu muss PALAST in der Regel als Administrator gestartet werden, das es sonst keine Schreibrechte im Teamspeak Verzeichnis hat.
Um den Installer zu starten, klicke auf das TFAR-Addon. Wenn dieses Addon Teamspeak-DLLs enthält, wird die TFAR Taste über der Addonliste automatisch aktiv. PALAST wird nun automatisch nach dem Teamspeak Plugin Ordner suchen und die Dateien kopieren. Teamspeak muss dazu kurz beendet werden.

![PALAST](https://raw.githubusercontent.com/Pixinger/PALAST/master/wiki/PALAST08.png)

## Remote Server Manager (nur für Administratoren interessant)
PALAST verfügt über einen *Remote Server Manager*, ein kleines Tool über das Du den Status Deines Gameserver abfragen und die arm3server.exe starten und stoppen kannst. Dazu muss auf dem Server *PALAST.RSM.Service* installiert und eingerichtet sein.

Zum öffnen des RSM Dialoges klicke auf das Schild rechts neben den Tasten für Deine Vorlagen.

![PALAST](https://raw.githubusercontent.com/Pixinger/PALAST/master/wiki/PALAST09.png)

PALAST wird nun versuchen eine Verbindung zum RSM Service des Gameservers aufzubauen. 
Danach kannst Du über den Dialog ganz einfach Addons auswählen und die arma3server.exe starten und stoppen.

![PALAST](https://raw.githubusercontent.com/Pixinger/PALAST/master/wiki/PALAST10.png)

## Was kann PALAST sonst noch?
Nichts! Außer den Dingen die ich vergessen habe ;-)