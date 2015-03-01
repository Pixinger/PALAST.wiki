Wir haben fest gestellt, dass es ab und zu Probleme mit Antivirus Programmen gibt (festgestellt mit Kasperski).
Beim Synchronisieren eines Addons, werden von einigen Programm fälschlicher Weise die *.bisign Dateien als Viren erkannt. Im Falle von Kasperski werden die Dateien dann (ohne jede Meldung) geblockt. PALAST meldet dann, dass der Vorgang mit Fehlern beendet wurde.

Wir vermuten das der Virenscanner die *.bisign Dateien muniert, weil sie eine für den Scanner unbekannte Signatur beinhaltet und einen "verschlüsselten" Charakter haben. Das können wir nicht beeinflussen, denn das ist der Sinn der *bisign Dateien. Mit Hilfer dieser Dateien kann der Server feststellen ob die Addons korrekt sind, oder vom benutzer verändert wurde. Den Vorgang nennt Bohemia Interaktive "PBO-Dateien signieren". 

Reproduzieren lässt sich das Problem, indem ihr das Addon mit deaktiviertem Virescanner herunter ladet. Danach löscht Ihr einfach die *.bisign-Dateien aus dem Addon Verzeichnis und synchronisiert das Addon erneut, mit aktiviertem Virenscanner. Der Virenscanner sollte nun wieder den Vorgang blockieren. Da ihr nur die *.bisign-Dateien heruntergeladen habt, muss es an den bisign-Dateien liegen.

Sollte jemand eine Lösung, oder bessere Erklärung für das Problem haben - immer her damit.