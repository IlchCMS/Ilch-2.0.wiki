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
      <li><a href="#beispiel---seite">Beispiel Seite</a></li>
      <li><a href="#beispiel---box">Beispiel Box</a></li>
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

Einführung in Beispiele


### Beispiel - Seite

Beschreibung und bildhafte Darstellung bzgl. einer Änderung an einer Seite 


### Beispiel - Box

Beschreibung und bildhafte Darstellung bzgl. einer Änderung an einer Box