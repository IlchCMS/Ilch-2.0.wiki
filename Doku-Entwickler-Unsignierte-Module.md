## Unsignierte Module installieren
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#unsignierte-module-installieren">Unsignierte Module installieren</a></li>
</ul>
<hr>
</details>

> **Diese Anleitung ist nicht für Benutzer von Ilch 2 gedacht. Nicht signierte Module bzw. Module aus anderer Quelle als den Updateservern können schädlich sein, indem sie z.B. Hintertüren enthalten oder Informationen ausspähen. Module, die von den Updateservern installiert werden, sind signiert und wurden vorher überprüft. Benutzern wird daher empfohlen Module nur von den Updateservern zu installieren.**

Modul-Entwickler können ihr Modul installieren, ohne das dieses signiert sein muss. Voraussetzung hierfür ist, dass mindestens die config.php im config-Ordner des Moduls vorhanden und gültig ist. Näheres zum Aufbau der config.php kann hier nachgelesen werden: [config.php](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Entwickler-Config.php)

Das Modul muss hierzu in application\modules abgelegt werden. Anschließend wird dieses Modul im Admincenter unter Module bei den nicht installierten Modulen aufgelistet und kann installiert werden.

![notinstalledModule](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/unsignmodul/notinstalledModule.png)

Auf ähnliche Weise können auch Updates für Module eingespielt werden. Dazu die aktuelle Version des Moduls in application\modules ablegen und anschließend im Admincenter bei den installierten Modulen oder Updates auf die Update-Schaltfläche klicken (seit Version 2.1.15).