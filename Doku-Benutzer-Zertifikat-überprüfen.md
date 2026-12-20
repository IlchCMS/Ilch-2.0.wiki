## Prüfung des Zertifikats
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis</u></summary>
<ul>
  <li><a href="#pr%C3%BCfung-des-zertifikats">Prüfung des Zertifikats</a>
    <ul>
      <li><a href="#pr%C3%BCfen-ob-das-richtige-zertifikat-vorliegt">Prüfen, ob das richtige Zertifikat vorliegt</a></li>
      <li><a href="#fingerabdruck-unter-windows">Fingerabdruck unter Windows</a></li>
      <li><a href="#fingerabdruck-im-admincenter-von-ilch">Fingerabdruck im Admincenter von Ilch</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

Ilch verwendet derzeit zwei Zertifikate, um zu prüfen, ob ein Update, Modul oder Layout von den Ilch-Entwicklern kommt und nicht
inzwischen manipuliert wurde:

- **Certificate.crt** – RSA-4096-Zertifikat. Wird auf allen Systemen zur Verifikation herangezogen.
- **Certificate.pqc.crt** – ML-DSA-87-Zertifikat (post-quantenresistent). Wird zusätzlich auf Systemen mit ML-DSA-87-Unterstützung (PHP 8.4 bzw. neuer mit OpenSSL 3.5 bzw. neuer) herangezogen.

Entsprechend tragen Updates, Module und Layouts beide Signaturen (RSA und ML-DSA-87). Auf Systemen mit ML-DSA-87-Unterstützung ist die
ML-DSA-87-Signatur zwingend erforderlich: Ohne gültiges „Certificate.pqc.crt" ist es auf diesen Systemen nicht möglich, Updates, Module
oder Layouts zu installieren. Auf Systemen ohne ML-DSA-87-Unterstützung wird ausschließlich das RSA-Zertifikat herangezogen.

Beide Zertifikate werden durch Updates aktuell gehalten. Sollte dennoch der Fall eintreten, dass ein Zertifikat abgelaufen ist, weil
z. B. lange keine Updates installiert wurden, ist es erforderlich, das Zertifikat manuell zu aktualisieren. Die aktuellen Zertifikate
können hierfür von der offiziellen Ilch-Seite heruntergeladen werden. Nachdem geprüft wurde, ob die richtigen Zertifikate vorliegen,
müssen die alten Zertifikate durch die aktuellen ersetzt werden. Die Zertifikate liegen im Ordner „certificate" und tragen die
Dateinamen „Certificate.crt" (RSA) und „Certificate.pqc.crt" (ML-DSA-87). Der Ordner enthält darüber hinaus weitere Dateien
(z. B. „cacert.pem" und „pqc-probe.json"), die ebenfalls Bestandteil der aktuellen Version sind und nicht gelöscht werden dürfen.

Siehe auch: [Signierte Updates, Module und Layouts](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Benutzer-Signierte-Updates,-Module-und-Layouts) – Abschnitt „Handhabung von bereits abgelaufenen Zertifikaten".

### Prüfen, ob das richtige Zertifikat vorliegt

Jedes der beiden Zertifikate kann durch einen Fingerabdruck eindeutig identifiziert werden. Anhand dieser Fingerabdrücke kann überprüft
werden, ob man die richtigen Zertifikate hat. Die Fingerabdrücke sind an mehreren Orten einsehbar.

### Fingerabdruck unter Windows

Der Fingerabdruckcheck unter Windows ist nur für das RSA-Zertifikat („Certificate.crt") möglich. Durch einen Doppelklick auf das
Zertifikat öffnet sich folgendes Fenster:

![zertifikat](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat/zertifikat-windows.png)

Hier wird neben dem Namen auch der Gültigkeitszeitraum des Zertifikats angezeigt. Klickt man nun auf den Reiter „Details", ist unter
„Fingerabdruck" der Fingerabdruck des Zertifikats ersichtlich.

![fingerprint](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/zertifikat/zertifikat-windows-fingerprint.png)

Das ML-DSA-87-Zertifikat („Certificate.pqc.crt") nutzt einen Signaturalgorithmus, der von Windows in dieser Form nicht unterstützt wird.
Einen Fingerabdruck für dieses Zertifikat können Sie im Windows-Dialog daher nicht ablesen; verwenden Sie stattdessen die Angabe im
Admincenter von Ilch (siehe unten).

### Fingerabdruck im Admincenter von Ilch

Im Admincenter von Ilch (Admincenter → Infos → Zertifikat) werden beide Zertifikate angezeigt: das RSA-4096-Zertifikat sowie – falls
vorhanden – das ML-DSA-87-Zertifikat in einem separaten Abschnitt „ML-DSA-87 Zertifikat". Neben diversen anderen Informationen wie dem
Gültigkeitszeitraum, dem Typ und der Schlüssellänge wird für jedes Zertifikat der Fingerabdruck (SHA-1 und SHA-256) angezeigt. Im
Abschnitt „ML-DSA-87 Zertifikat" wird zusätzlich ausgegeben, ob das eigene System ML-DSA-87 unterstützt.

<img width="615" height="506" alt="certificates admincenter" src="https://github.com/user-attachments/assets/5fe3a08f-662b-41fb-b3a3-260de5257dbd" />

Lassen Sie sich von anderen Nutzern und/oder Ilch-Entwicklern bestätigen, dass die Ihnen angezeigten Fingerabdrücke denen der aktuellen
Zertifikate entsprechen. Sollte dies nicht der Fall sein, haben Sie alte oder gar manipulierte Zertifikate erhalten. Wenn Sie die
Zertifikate von der offiziellen Ilch-Seite heruntergeladen haben und dennoch unerwartete Fingerabdrücke sehen, dann melden Sie dies
bitte dem Ilch-Team. Danke.