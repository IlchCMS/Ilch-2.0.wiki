## Überprüfung des Zertifikats
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#%C3%9Cberpr%C3%BCfung-des-zertifikats">Überprüfung des Zertifikats</a>
    <ul>
      <li><a href="#%C3%9Cberpr%C3%BCfen-ob-das-richtige-zertifikat-vorliegt">Überprüfen ob das richtige Zertifikat vorliegt</a></li>
      <li><a href="#fingerabdruck-unter-windows">Fingerabdruck unter Windows</a></li>
      <li><a href="#fingerabdruck-im-admincenter-von-ilch">Fingerabdruck im Admincenter von Ilch</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

Das Zertifikat, welches benötigt wird um zu prüfen ob ein Update, Modul oder Layout von den Ilch-Entwicklern kommt und nicht zwischenzeitlich manipuliert wurde, wird durch Updates aktuell gehalten. Sollte dennoch der Fall eintreten, dass das Zertifikat abgelaufen ist, weil z.B. lange keine Updates installiert wurden, ist es erforderlich das Zertifikat manuell zu aktualisieren. Das aktuelle Zertifikat kann hierfür von der offiziellen Ilch-Seite heruntergeladen werden. Nachdem geprüft wurde ob das richtige Zertifikat vorliegt, muss das alte Zertifikat durch das aktuelle ersetzt werden. Das Zertifikat liegt im Ordner "certificate" und hat den Dateinamen "Certificate.crt".

Siehe auch [Signierte Updates, Module und Layouts](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Signierte-Updates,-Module-und-Layouts) "Handhabung von bereits abgelaufenen Zertifikaten".

### Überprüfen ob das richtige Zertifikat vorliegt

Das Zertifikat kann durch einen Fingerabdruck eindeutig identifiziert werden. Anhand dieses Fingerabdrucks kann überprüft werden ob man das richtige Zertifikat hat. Der Fingerabdruck ist an mehreren Orten einsehbar.

### Fingerabdruck unter Windows

Durch einen Doppelklick auf das Zertifikat öffnet sich folgendes Fenster:

![zertifikat](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat/zertifikat-windows.png)

Hier wird neben den Namen auch der Gültigkeitszeitraum des Zertifikats angezeigt. Klickt man nun auf den Reiter "Details" ist unter "Fingerabdruck" der Fingerabdruck des Zertifikats ersichtlich.

![fingerprint](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat/zertifikat-windows-fingerprint.png)

### Fingerabdruck im Admincenter von Ilch

Auch im Admincenter von Ilch wird der Fingerabdruck des Zertifikats neben diversen anderen Informationen angezeigt.

![admincenter](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat/zertifikat-admincenter.png)

Lassen Sie sich von anderen Nutzern und/oder Ilch-Entwicklern bestätigen, dass der Fingerabdruck den Sie angezeigt bekommen, dem des aktuellen Zertifikats entspricht. Sollte dies nicht der Fall sein, haben Sie ein altes Zertifikat oder gar ein manipuliertes Zertifikat erhalten. Wenn Sie das Zertifikat von der offiziellen Ilch-Seite heruntergeladen haben und dennoch einen unerwarteten Fingerabdruck sehen, dann melden Sie dies bitte dem Ilch-Team. Danke.