Diese Seite soll alle nötigen Informationen bieten um mit Ilch 2.0 ein Modul zu schreiben.

Um ein neues Modul anzulegen muss zuerst ein neuer Ordner unter "/application/modules" angelegt werden.
Der Name des Ordners sollte den Modulkey wiederspiegeln. Als Beispiel wäre für das Gästebuch Module der Ordner "/application/modules/guestebook" anzulegen.

Die Ordnerstruktur eines Modules lautet:

* modulkey/controllers
* modulekey/views
* modulekey/mappers
* modulekey/models
* modulekey/install
* modulekey/translations

Ordner die man nicht benötigt können natürlich weggelassen werden.
Alle Dateien die eine Klasse beinhalten müssen großgeschrieben werden.

### Controller:

Ein neuer Controller ist also unter "/application/modules/modulkey/controllers/" abzulegen.
Dieser Controller enthält dann sogenannte Actions.
Eine Action wird durch eine Methode dargestellt. "public function indexAction()".
Man kann eine initAction() aufrufen, welcher vor jeder spezifischen Action aufgerufen wird.
Man kann im controllers Ordner einen admin Ordner hinterlegen, inwelchen wiederum Admin controller liegen.


URL Aufbau:

domain/index.php/modulname/controllername/actionname/paramkey1/paramvalue1/...
Beim Aufruf der Adresse "localhost/index.php/news/index/save" wird demnach das modul "news" , der controller "index" und die action "save" aufgerufen