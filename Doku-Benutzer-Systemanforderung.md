## Systemanforderungen
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#systemanforderungen">Systemanforderungen</a>
    <ul>
      <li><a href="#webserver---voraussetzungen">Webserver - Voraussetzungen</a></li>
      <li><a href="#ben%C3%B6tigte-php-erweiterungen">Benötigte PHP Erweiterungen</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

* Im Vergleich zu anderer Software wird das Content Management System Ilch nicht auf Ihrem lokalen Computer installiert. Die Installation von Ilch erfolgt auf einem Webserver. Damit Ilch auf diesem Webserver läuft, muss dieser einige Standards unterstützen.

### Webserver - Voraussetzungen

* Das Betriebssystem Ihres Servers ist für Ilch nicht entscheidend. Sie können Ilch auf Servern mit Windows, Linux oder Mac Betriebssystemen installieren.

* Entscheidend ist das der Server mit einem aktuellen Webserver ausgestattet ist. Ilch empfiehlt einen Apache Webserver, aber auch die Verwendung anderer Webserver wie z.B. dem Microsoft IIS ist möglich.

Software | Mindestens | Empfohlen
----- | ----- | -----
PHP Unterstützung | Ab Version 7.0 | Ab Version 7.2
MySQL Datenbank | 5.5.3 | aktuelle Version
Speicher/Webspace | 50 MB Speicher um Ilch installieren zu können | 250 MB und mehr um u.a. Bilder für Galerie oder Avatare und Downloads speichern zu können
Apache-Webserver | - | aktuelle Version
Windows-Webserver | - | aktuelle Version

### Benötigte PHP Erweiterungen

* cURL
* gd
* Multibyte String (mbstring)
* MySQLi (mysqli)
* OpenSSL
* Zip
