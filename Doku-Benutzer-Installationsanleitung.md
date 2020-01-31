## Installationsanleitung

Die folgende Installationsanleitung für Ilch 2 beschreibt, wie Sie Ilch innerhalb weniger Minuten auf Ihrem Webspace korrekt und ohne Fehler installieren. Wir begleiten Sie hierbei Schritt für Schritt bei der Installation bis hin zur Inbetriebnahme Ihrer Webseite und erklären dabei alle notwendigen Tricks und Kniffe.

## Systemvoraussetzungen prüfen

Prüfen Sie, ob Ihr Hosting-Paket oder Ihr Webserver die Systemvoraussetzungen für das Ilch CMS erfüllt.
Damit Ilch reibungslos auf Ihrem Webserver oder Hostin-Paket läuft, müssen einige Voraussetzungen wie zum Beispiel PHP-Unterstützung oder eine MySql Datenbank gegeben sein. Mehr zu den Voraussetzungen für das Ilch CMS erfahren Sie unter den [Systemanforderungen](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Systemanforderung).

## Ilch herunterladen und entpacken

Laden Sie die aktuelle Version von Ilch herunter. [Download Link](http://www.ilch.de/ilch2/versions/master.zip).
Entpacken Sie das Zip-File mit Rechtsklick auf das Zip-File und wählen Sie "hier entpacken" oder verwenden Sie für das Entpacken ein dafür geeignetes Zip-Programm (z.B. Winrar, Winzip, 7zip).

## Dateien übertragen

Laden Sie die Dateien aus dem Ordner "Ilch-2.0-master" via FTP auf Ihren Server hoch. (Dazu benötigen Sie ein FTP Programm wie z.B. WinSCP oder FileZilla) Die FTP Login-Daten, die Sie hierfür benötigen, bekommen Sie von Ihrem Web-Hoster.

## Datenbank anlegen

Legen Sie über die Verwaltung Ihres Webservers oder Webspaces eine MySQL-Datenbank und MySQL-User an. Notieren oder merken Sie sich den Datenbank-Name, den Datenbank-User, Passwort und Servername. Diese Informationen benötigen Sie während der Installation.

* Kollation "utf8mb4_unicode_ci"

## Installation starten

Rufen Sie die Installation von Ilch über http://IhreSeite.de auf.

***

### Willkommen
Zuerst können Sie die Sprache und Zeitzone auswählen.
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install.png)

### Lizenz
Lesen Sie sich die Lizenzbestimmungen durch und setzten Sie ein Häkchen bei "Nutzungslizenz gelesen und akzeptiert".
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install2.png)

### Systemüberprüfung
Überprüfen Sie, ob die erforderlichen Server Einstellungen und Schreibrechte korrekt sind. Sollte ein rotes "fehlt" oder "nicht beschreibbar" erscheinen, müssen Sie die Server Einstellungen (PHP) oder die Schreibrechte (CHMOD) für den jeweiligen Ordner oder die jeweilige Datei korrigieren. Die Server Einstellungen, so möglich nehmen Sie in der php.ini vor. Dies Schreibrechte können Sie über Ihren FTP-Client erledigen. Anschließend klicken Sie im Browser "aktualisieren" und prüfen damit erneut die Systemüberprüfung auf Korrektheit. Sollte überall "gültig" und "Beschreibbar" stehen, können Sie mit "Weiter" bestätigen, andernfalls korrigieren Sie die Server Einstellungen oder die noch fehlenden Ordner Rechte. Die CHMOD-Rechte sind für die Installation und den Betrieb von Ilch essentiell. Sollten die Rechte nicht korrekt gesetzt sein, können Sie später Module wie die Gallery nicht verwenden.
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install3.png)

### DB Verbindung
Füllen Sie das Formular aus. Bei den MySQL-Einstellungen geben Sie die Daten ein, welche Sie in Schritt 4 von Ihrem Hoster erhalten haben. Schließen Sie diesen Schritt mit Klick auf den Button "Weiter" ab.
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install4.png)

### Datenbankauswahl
Wählen Sie eine Datenbank aus worauf Ilch 2 installiert werden soll und passen Sie ggf. den Prefix an. Mit ein Klick auf den Button "Weiter" kommen Sie weiter zu Schritt 11.
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install5.png)

### Konfiguration
Wählen Sie zunächst eines der Vorgegebenen Benutzungen der Seite aus oder entscheiden Sie selbst unter "benutzerdefiniert" welche Standard Module Sie für Ihre Seite Installieren möchten. Geben Sie den Admin Name, Passwort und Email für den Haupt-Admin der Seite an. Anschließend schließen Sie diesen Schritt mit Klick auf den Button "Installieren" ab.
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install6.png)
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install7.png)

### Installieren
Sollten keine Fehlermeldungen erscheinen, wurde die Installation erfolgreich durchgeführt und abgeschlossen. Nun können Sie auswählen ob Sie Ihre Seite im Frontend oder Backend aufrufen wollen.
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install8.png)
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install9.png)
![ilch2install.png](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/ilch2_installat/ilch2install10.png)