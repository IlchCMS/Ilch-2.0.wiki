## Signierte Updates, Module und Layouts

<details>
<summary><u>Inhaltsverzeichnis</u></summary>

- [Signierte Updates, Module und Layouts](#signierte-updates-module-und-layouts)
  - [Signieren des Updates](#signieren-des-updates)
  - [Verifizieren des Updates](#verifizieren-des-updates)
  - [Ablauf](#ablauf)
  - [Aktualisieren der Zertifikate](#aktualisieren-der-zertifikate)
  - [Umgang mit bereits abgelaufenen Zertifikaten](#umgang-mit-bereits-abgelaufenen-zertifikaten)

</details>

Die folgenden Erläuterungen gelten sinngemäß auch für Module und Layouts.

Die Update-Funktion von Ilch 2 erleichtert es, Ilch auf dem aktuellen Stand zu halten. Sie erkennt, ob ein Update verfügbar ist, lädt es vom Ilch-Server herunter und ermöglicht die Installation mit wenigen Mausklicks.

Dabei muss sichergestellt werden, dass das Update tatsächlich von den Ilch-Entwicklern stammt und nicht nachträglich manipuliert wurde. Kryptografische Signaturen helfen dabei, die Herkunft und Unverändertheit des Updates zu überprüfen.

Dafür werden zwei Schlüsselpaare verwendet: eines für das klassische asymmetrische Kryptosystem RSA mit einer Schlüssellänge von 4096 Bit [1] und eines für den postquantenresistenten Signaturalgorithmus ML-DSA-87 [3]. Jedes Schlüsselpaar besteht aus einem öffentlichen und einem privaten Schlüssel.

Der öffentliche Schlüssel wird jeweils zusammen mit weiteren Informationen, zum Beispiel der Gültigkeitsdauer, in einem Zertifikat bereitgestellt. Beide Zertifikate liegen Ilch bei: **Certificate.crt** für RSA und **Certificate.pqc.crt** für ML-DSA-87. Sie befinden sich im Ordner `certificate` und sind beispielsweise zwei Jahre gültig.

Die privaten Schlüssel werden streng vertraulich behandelt. Nur die Ilch-Entwickler, die Updates herausgeben dürfen, haben Zugriff darauf. Zusätzlich sind die privaten Schlüssel durch eine Passphrase geschützt.

### Signieren des Updates

Nachdem die Entwickler ein Update fertiggestellt haben, signieren sie es mit beiden privaten Schlüsseln. So entstehen zwei Signaturen: eine RSA-Signatur und eine ML-DSA-87-Signatur. Die ML-DSA-87-Signatur ist an der Dateiendung `.mldsa87.sig` erkennbar.

Vereinfacht läuft die Signierung für jede Signatur so ab:

1. Für die Update-Datei wird ein kryptografischer Hashwert berechnet.
2. Mit dem jeweiligen privaten Schlüssel wird eine digitale Signatur für die Datei erstellt.

Anschließend werden das Update und die beiden Signaturdateien auf dem Update-Server abgelegt. Die Update-Funktion von Ilch lädt diese Dateien herunter.

<img width="1200" height="700" alt="01-update-signieren" src="https://github.com/user-attachments/assets/a234f45a-1bdc-4386-9d88-d74ee1c6d5e9" />

### Verifizieren des Updates

Wenn die Update-Funktion ein neues Update erkannt und zusammen mit den Signaturen heruntergeladen hat, wird vor der Installation geprüft, ob die Signaturen gültig sind. Dazu wird jede Signatur mit dem zugehörigen Zertifikat beziehungsweise dem darin enthaltenen öffentlichen Schlüssel verifiziert. Dabei wird geprüft, ob die Signatur zum Update passt und mit dem zugehörigen privaten Schlüssel erstellt wurde.

Auf Systemen mit ML-DSA-87-Unterstützung (PHP 8.4 oder neuer und OpenSSL 3.5 oder neuer) müssen beide Signaturen gültig sein. Das Update wird also erst installiert, wenn sowohl die RSA- als auch die ML-DSA-87-Signatur erfolgreich verifiziert wurden. Auf Systemen ohne ML-DSA-87-Unterstützung wird nur die RSA-Signatur mit dem RSA-Zertifikat verifiziert.

<img width="1400" height="800" alt="02-update-verifizieren" src="https://github.com/user-attachments/assets/baa4a94e-0dce-4547-9ac0-957f744624e3" />

### Ablauf

<img width="1600" height="900" alt="03-gesamtprozess-signierter-updates" src="https://github.com/user-attachments/assets/42ae3344-c20e-40ca-abed-786d4b56d43e" />

### Aktualisieren der Zertifikate

Die Zertifikate müssen aktualisiert werden, wenn eines bald abläuft, ein Entwickler mit Zugriff auf die privaten Schlüssel das Team verlässt, die Gefahr besteht, dass ein privater Schlüssel in falsche Hände geraten ist oder sich herausstellt, dass beispielsweise die Schlüssellänge nicht mehr ausreicht.

Dazu werden neue Schlüsselpaare und die zugehörigen Zertifikate erstellt. Anschließend wird ein Update mit den neuen Zertifikaten herausgegeben, das noch mit den bisherigen privaten Schlüsseln signiert ist. Dieses Update wird mit den bisherigen Zertifikaten verifiziert. Danach werden die alten Zertifikate durch die neuen ersetzt.

Nachfolgende Updates werden dann mit den privaten Schlüsseln der neuen Schlüsselpaare signiert und mithilfe der neuen Zertifikate verifiziert.

### Umgang mit bereits abgelaufenen Zertifikaten

Ein Ablauf der Zertifikate sollte vermieden werden. Sind sie bereits abgelaufen, sollte der Webmaster die aktuellen Zertifikate von der offiziellen Ilch-Website herunterladen: sowohl das RSA-Zertifikat **Certificate.crt** als auch das ML-DSA-87-Zertifikat **Certificate.pqc.crt**.

Vor der Verwendung muss sichergestellt werden, dass es sich um die richtigen Zertifikate handelt. Dazu kann der Webmaster deren Echtheit beispielsweise von anderen Webmastern oder Ilch-Entwicklern bestätigen lassen. Anschließend müssen die alten Zertifikate durch die neuen ersetzt werden.

- [Asymmetrisches Kryptosystem](https://de.wikipedia.org/wiki/Asymmetrisches_Kryptosystem)
- [Digitales Zertifikat](https://de.wikipedia.org/wiki/Digitales_Zertifikat)
- [Post-Quanten-Kryptografie](https://de.wikipedia.org/wiki/Post-quanten-Kryptografie)