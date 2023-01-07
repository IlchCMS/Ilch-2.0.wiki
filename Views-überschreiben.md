### --- DIESE SEITE IST NOCH IN ARBEIT ---
## Views überschreiben 
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#hinweis">Hinweis</a></li>
  <li><a href="#vorgehensweise">Vorgehensweise</a></li>
  <li><a href="#beispiele">Beispiele</a>
    <ul>
      <li><a href="#beispiel---artikel-modul">Beispiel am Artikel-Modul</a></li>
      <li><a href="#beispiel---xxx">Beispiel xxx</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>


### Hinweis

**Vom Grundsatz werden persönliche Änderungen an den Modulen unter "application/modules/" nicht empfohlen**, da bei Updates der jeweiligen Module diese Dateien überschrieben werden und somit eigene Anpassungen verloren gehen. 

Verbesserungen oder empfohlene Anpassungen die in ilch 2 einfließen sollten müssten direkt in das Projekt IlchCMS - Ilch 2 eingeflochten werden. Somit ständen dann, mit der Überprüfung durch das Ilch-Team und dem Update, die Verbesserungen auch jedem zur Verfügung.

**Wenn jedoch eigene den individuellen Bedürfnissen gewünschte Anpassungen gewollt sind, dann sollten die betroffenen Views, die Template-Ausgaben des betroffenen Moduls, in das verwendete Layout eingebunden und angepasst werden**. Damit werden zukünftige Updates des betroffenen Moduls die eigenen Anpassungen nicht überschrieben.

Unter den folgenden Punkten werden die Maßnahmen und Abläufe im Allgemeinen und anhand von zwei Beispielen beschrieben.


### Vorgehensweise

Um die Views (Template-Ausgaben) den eigenen Wünschen gemäß der oben genannten Empfehlung anzupassen, müssen die betroffenen Ausgaben des jeweiligen Moduls in das eigene Layout eingebunden und auch nur hier angepasst werden.

Die jeweiligen Views sind im Modulordner „**application/modules/MODULNAME/views/**“ zu finden und müssten dann in das eigene Layout „**application/layouts/LAYOUTNAME/views/modules/MODULNAME/**“ kopiert werden. Hier können dann die persönlichen Anpassungen eingebunden werden. 

Beim Aufruf der Webseite werden vorhandene Views vom genutzten Layout geprüft und dargestellt. Wenn keine vorhanden sind, werden immer die Views der Module aus dem Ordner „**application/modules/MODULNAME/views/**“ verwendet.

Um zu erkennen wo sich die betroffene Datei befindet, die für eine Integration in das Layout notwendig ist, hilft grundlegend auch die URL beim Aufruf des jeweiligen Moduls der eigenen Webseite. So sieht man bei „**domain.de/index.php/MODULNAME/index/index**“ dass die aufgerufene View-Datei „**application/modules/MODULNAME/views/index/index.php**“ ist und die Kopie dieser Datei, für die eigene Anpassung, in die Ordnerstruktur „**application/layouts/LAYOUTNAME/views/modules/MODULNAME/index/**“ erfolgen muss.

Nun können in der „**application/layouts/LAYOUTNAME/views/modules/MODULNAME/index/index.php**“ individuelle Darstellungen integriert werden, welche vorrangig beim Aufruf deiner Seite angezeigt werden und vor allem nicht bei Updates überschrieben werden.

Es folgen jetzt zwei Beispiele um diese Grundlagen zu veranschaulichen.


### Beispiele

Es werden nun am **Artikel Modul** | „**application/modules/article/**“ individuelle Anpassungen und die notwendigen Abläufe demonstriert. Diese Beispiele zeigen nur eine Änderung, der Weg bzw. die Art und Weise der Umsetzung lässt sich natürlich auf alle Ideen und Änderungswünsche anwenden.


### Beispiel - Artikel-Modul

Als Beispiel wäre nun der Plan, dass in allen Anzeigen meiner Artikel nicht mehr der Autor bzw. der Artikelersteller angezeigt wird.

Hierzu muss man prüfen, in welchen Views der Autor angezeigt wird. In diesem Fall ist es aufgrund der vielen Anzeigemöglichkeiten etwas umfangreicher.

***
* **Vorschau - alle Artikel nach Zeit / Archiv / Liste gesamt**
* URL: domain.de/index.php/article/**archive/index**
* Screen: [screenshot_archive_list.jpg]
* Application-View: application/modules/article/views/**archive/index**.php  <-- _(Quelle / kopieren)_
* Layout-View: application/layouts/LAYOUTNAME/views/modules/article/**archive/index**.php  <-- _(Ziel / einfügen und anpassen)_

***
* **Vorschau - alle Artikel nach Zeit / Archiv / Zeitauswahl**
* URL: domain.de/index.php/article/**archive/show**/year/2022/month/12
* Screen: [screenshot_archive.jpg]
* Application-View: application/modules/article/views/**archive/show**.php  <-- _(Quelle / kopieren)_
* Layout-View: application/layouts/LAYOUTNAME/views/modules/article/**archive/show**.php  <-- _(Ziel / einfügen und anpassen)_

***
* **Vorschau - alle Artikel nach Kategorien**
* URL: domain.de/index.php/article/**cats/show**/id/1
* Screen: [screenshot_cat.jpg]
* Application-View: application/modules/article/views/**cats/show**.php  <-- _(Quelle / kopieren)_
* Layout-View: application/layouts/LAYOUTNAME/views/modules/article/**cats/show**.php  <-- _(Ziel / einfügen und anpassen)_

***
* **Anzeige - alle Artikel nach Keyword**
* URL: domain.de/index.php/article/**keywords/show**/keyword/ilch
* Screen: [screenshot_key.jpg]
* Application-View: application/modules/article/views/**keywords/show**.php  <-- _(Quelle / kopieren)_
* Layout-View: application/layouts/LAYOUTNAME/views/modules/article/**keywords/show**.php  <-- _(Ziel / einfügen und anpassen)_

***
* **Vorschau - alle Artikel**
* URL: domain.de/index.php/article/**index/index**
* Screen: [screenshot_index.jpg]
* Application-View: application/modules/article/views/**index/index**.php  <-- _(Quelle / kopieren)_
* Layout-View: application/layouts/LAYOUTNAME/views/modules/article/**index/index**.php  <-- _(Ziel / einfügen und anpassen)_

***
* **Anzeige - Vollständiger Artikel**
* URL: domain.de/index.php/article/**index/show**/id/1
* Screen: [screenshot_show.jpg]
* Application-View: application/modules/article/views/**index/show**.php  <-- _(Quelle / kopieren)_
* Layout-View: application/layouts/LAYOUTNAME/views/modules/article/**index/show**.php  <-- _(Ziel / einfügen und anpassen)_

***
* **Box - Letzte Artikel**
* Screen: [screenshot_box.jpg]
* Application-View: application/modules/article/**boxes/views/article**.php  <-- _(Quelle / kopieren)_
* Layout-View: application/layouts/LAYOUTNAME/views/modules/article/**boxes/views/article**.php  <-- _(Ziel / einfügen und anpassen)_


### Beispiel - xxx

Beschreibung und bildhafte Darstellung