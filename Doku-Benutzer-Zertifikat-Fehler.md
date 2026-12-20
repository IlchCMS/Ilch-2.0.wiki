## Fehlermeldung „Zertifikat fehlt oder ist abgelaufen“

<details>
<summary><u>Inhaltsverzeichnis</u></summary>

- [Fehlermeldung „Zertifikat fehlt oder ist abgelaufen“](#fehlermeldung-zertifikat-fehlt-oder-ist-abgelaufen)
  - [Manuelles Aktualisieren der Zertifikate](#manuelles-aktualisieren-der-zertifikate)

</details>

Wenn beim Installieren oder Aktualisieren eines Moduls oder Layouts oder beim Aktualisieren von Ilch selbst die Fehlermeldung „Zertifikat fehlt oder ist abgelaufen“ erscheint, ist wahrscheinlich eines der Zertifikate abgelaufen oder fehlt. Das kann insbesondere dann vorkommen, wenn Ilch längere Zeit nicht aktualisiert wurde. Es wird empfohlen, Ilch und die Module auf dem aktuellen Stand zu halten – vor allem, wenn dadurch Sicherheitslücken behoben werden.

Ilch verwendet zwei Zertifikate, die durch Ilch-Updates aktuell gehalten werden:

- **Certificate.crt** – RSA-4096-Zertifikat. Es muss auf allen Systemen gültig sein.
- **Certificate.pqc.crt** – ML-DSA-87-Zertifikat (postquantenresistent). Es muss zusätzlich auf Systemen gültig sein, die ML-DSA-87 unterstützen (PHP 8.4 oder neuer und OpenSSL 3.5 oder neuer).

Die Fehlermeldung „Zertifikat fehlt oder ist abgelaufen“ erscheint, wenn das RSA-Zertifikat fehlt oder abgelaufen ist. Auf Systemen, die ML-DSA-87 unterstützen, wird sie auch angezeigt, wenn das ML-DSA-87-Zertifikat fehlt oder abgelaufen ist. Die Meldung kann daher erscheinen, obwohl das RSA-Zertifikat noch gültig ist.

Siehe auch: [Prüfung des Zertifikats](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Zertifikat-%C3%BCberpr%C3%BCfen)

Fehlermeldung beim Versuch, ein Modul mit einem abgelaufenen Zertifikat zu installieren:

<img width="482" height="248" alt="certificates-expired-03" src="https://github.com/user-attachments/assets/4d5c1601-994b-48cd-9db5-d42cf4bd249f" />

Fehlermeldung beim Versuch, ein Ilch-Update mit einem abgelaufenen Zertifikat zu installieren:

<img width="779" height="416" alt="certificates-expired-02" src="https://github.com/user-attachments/assets/7f695fb5-eca5-41ca-8c7d-9e4664688d89" />

Im Admincenter werden verschiedene Informationen zu beiden Zertifikaten angezeigt: zum RSA-4096-Zertifikat sowie – sofern vorhanden – in einem separaten Abschnitt „ML-DSA-87 Zertifikat“ zum ML-DSA-87-Zertifikat. Prüfen Sie anhand dieser Informationen, ob die Zertifikate gültig sind. Siehe auch: [Prüfung des Zertifikats](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Zertifikat-%C3%BCberpr%C3%BCfen)

Hier sehen Sie ein Beispiel für ein abgelaufenes Zertifikat:

<img width="993" height="484" alt="certificates-expired-01" src="https://github.com/user-attachments/assets/99299d1a-1d77-4522-8bd5-5ab4565a7d20" />

Das unter „Gültig bis“ angegebene Datum liegt in der Vergangenheit. Dies kann bei beiden Zertifikaten der Fall sein. Prüfen Sie daher jedes Zertifikat einzeln.

### Manuelles Aktualisieren der Zertifikate

Ohne gültige Zertifikate kann Ilch keine Module oder Layouts installieren oder aktualisieren. Auch Ilch-Updates lassen sich dann nicht mehr installieren. Wenn Sie Ilch regelmäßig aktualisieren, sollte dieses Problem nicht auftreten, da vor Ablauf der Zertifikate neue Zertifikate mit einem Update verteilt werden. Ist ein Zertifikat bereits abgelaufen und können deshalb keine Updates mehr installiert werden, müssen die Zertifikate manuell aktualisiert werden.

Nachdem Sie zum Beispiel anhand der Informationen im Admincenter festgestellt haben, dass ein Zertifikat abgelaufen ist, gehen Sie wie folgt vor:

1. Laden Sie die aktuelle Version von Ilch herunter: https://github.com/IlchCMS/Ilch-2.0/releases/latest
2. Entpacken Sie das Archiv und laden Sie die Dateien **Certificate.crt** (RSA) und **Certificate.pqc.crt** (ML-DSA-87) aus dem Ordner `certificate` in den entsprechenden Ordner auf Ihrem Webspace oder Server hoch. Auf Systemen ohne ML-DSA-87-Unterstützung ist nur **Certificate.crt** erforderlich. Es wird dennoch empfohlen, beide Dateien zu aktualisieren, da sie stets gemeinsam verteilt werden. Sie können vorher prüfen, ob es sich um die richtigen Zertifikate handelt. Siehe auch: [Prüfung des Zertifikats](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Zertifikat-%C3%BCberpr%C3%BCfen)

<img width="534" height="102" alt="certificates-expired-04" src="https://github.com/user-attachments/assets/932138f4-f504-4601-ae40-1db3716e33d6" />

3. Prüfen Sie im Admincenter die Informationen zu beiden Zertifikaten und stellen Sie sicher, dass es sich um die richtigen Zertifikate handelt. Siehe auch: [Prüfung des Zertifikats](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Zertifikat-%C3%BCberpr%C3%BCfen)
4. Wenn die Zertifikate gültig sind, installieren Sie nacheinander alle veröffentlichten Updates. Fahren Sie damit fort, bis Ilch auf dem neuesten Stand ist. Es wird empfohlen, vor dem Update eine Sicherungskopie der Installation und der Datenbank anzulegen.

<img width="370" height="230" alt="certificates-expired-05" src="https://github.com/user-attachments/assets/fde2c396-610e-4453-9d26-1c7d40ec3738" />

Aktualisieren Sie bei Bedarf auch Ihre Module. Auch in deren aktuellen Versionen können Sicherheitslücken behoben worden sein.
Siehe: [Wie halte ich Ilch auf dem aktuellen Stand?](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Ilch-aktuell-halten)

Falls Ilch keine Verbindung zum Update-Server herstellen kann, ist dieser möglicherweise vorübergehend oder dauerhaft nicht erreichbar. In diesem Fall können Sie versuchen, einen anderen Update-Server auszuwählen.

Siehe: [Update-Server](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Update-Server)