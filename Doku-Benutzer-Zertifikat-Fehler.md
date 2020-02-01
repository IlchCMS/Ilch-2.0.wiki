## Fehlermeldung "Zertifikat fehlt oder ist abgelaufen."
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#fehlermeldung-zertifikat-fehlt-oder-ist-abgelaufen">Fehlermeldung "Zertifikat fehlt oder ist abgelaufen."</a>
    <ul>
      <li><a href="#manuelles-aktualisieren-des-zertifikats">Manuelles Aktualisieren des Zertifikats</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

Wenn beim Versuch ein Modul/Layout zu installieren/aktualisieren oder auch beim Aktualisieren von Ilch selber die Fehlermeldung "Zertifikat fehlt oder ist abgelaufen." ausgegeben wird, ist wahrscheinlich das Zertifikat abgelaufen. Dies gilt insbesondere, wenn schon länger Ilch nicht aktualisiert wurde. Es wird empfohlen Ilch und die Module auf den aktuellen Stand zu halten. Dies ist vor allem wichtig, wenn Sicherheitslücken behoben wurden. Das Zertifikat, welches benötigt wird um zu prüfen ob ein Update, Modul oder Layout von den Ilch-Entwicklern kommt und nicht
zwischenzeitlich manipuliert wurde, wird durch Ilch-Updates aktuell gehalten.

Fehlermeldung beim Versuch mit einem abgelaufenen Zertifikat ein Modul zu installieren.

![certificat3](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat_fehl/certificateExpired-03.png)

Fehlermeldung beim Versuch mit einem abgelaufenen Zertifikat ein Ilch-Update zu installieren.

![certificate2](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat_fehl/certificateExpired-02.png)

Im Admincenter werden diversen Informationen zum Zertifikat angezeigt. Nutzen Sie dies um zu überprüfen ob das Zertifikat in Ordnung ist. Siehe auch: [Überprüfung des Zertifikats](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Zertifikat-%C3%BCberpr%C3%BCfen)

Hier ist ein Beispiel für ein abgelaufenes Zertifikat:

![certificate1](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat_fehl/certificateExpired-01.png)
Das bei "Gültig bis" angegebene Datum liegt in der Vergangenheit.

### Manuelles Aktualisieren des Zertifikats

Ohne ein gültiges Zertifikat ist es Ilch nicht mehr möglich ein Modul/Layout zu installieren/aktualisieren oder auch ein Ilch-Update selber zu installieren. Sofern regelmäßig Ilch-Updates installiert werden, sollte dieses Problem nie auftreten, da vor Ablaufen des Zertifikats mit einem Update ein neues Zertifikat verteilt wird. Wenn das Zertifikat nun bereits abgelaufen ist und somit keine Updates mehr installiert werden können, ist es notwendig das Zertifikat manuell zu aktualisieren.

Nachdem Sie z.B. mit den angezeigten Informationen im Admincenter festgestellt haben, dass das Zertifikat abgelaufen ist, aktualisieren Sie das Zertifikat manuell wie folgt:

1. Die aktuelle Version von Ilch hier herunterladen: https://github.com/IlchCMS/Ilch-2.0/releases/latest
2. Das Archiv entpacken und die Datei "Certificate.crt" aus dem Ordner "certificate" in den entsprechenden Ordner auf dem Webspace/Server hochladen. Sie können vor dem Hochladen des Zertifikats auch vorab prüfen ob es das richtige Zertifikat ist. Siehe auch: [Überprüfung des Zertifikats](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Zertifikat-%C3%BCberpr%C3%BCfen)
![certificate4](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat_fehl/certificateExpired-04.png)
3. Im Admincenter die angezeigten Informationen zum Zertifikat überprüfen. Sicherstellen, dass es das richtige Zertifikat ist. Siehe wieder: [Überprüfung des Zertifikats](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Zertifikat-%C3%BCberpr%C3%BCfen)
4. Wenn das Zertifikat in Ordnung ist, können nun nacheinander alle veröffentlichten Updates installiert werden.
Installieren Sie die angebotenen Ilch-Updates solange bis Sie den aktuellsten Stand erreicht haben. Es wird empfohlen eine Sicherheitskopie der Installation und der Datenbank anzulegen, bevor ein Update durchgeführt wird.

![certificate5](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat_fehl/certificateExpired-05.png)

Aktualisieren Sie bei Bedarf auch ihre Module. Die aktuellen Versionen der Module können ebenfalls Sicherheitslücken behoben haben. Siehe: [Wie halte ich Ilch auf den aktuellen Stand?](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Ilch-aktuell-halten)

Sollte Ilch Probleme haben eine Verbindung mit den Updateserver aufzubauen, ist dieser möglicherweise vorübergehend oder dauerhaft nicht erreichbar. In diesem Fall können Sie versuchen einen anderen Updateserver auszuwählen. Siehe: [Update-Server](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Update-Server)