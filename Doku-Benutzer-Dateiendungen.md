## Meldung "Sie haben versucht eine unerlaubte Dateiendung einzutragen." wird ausgegeben
<details closed>
<summary><u>Inhaltsverzeichnis</u></summary>
<hr>
<ul>
  <li><a href="#meldung-sie-haben-versucht-eine-unerlaubte-dateiendung-einzutragen-wird-ausgegeben">Meldung "Sie haben versucht eine unerlaubte Dateiendung einzutragen." wird ausgegeben</a></li>
</ul>
<hr>
</details>

![mediaExtensionBlacklist](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/extensions/mediaExtensionBlacklist.png)

Seit Ilch 2.1.26 werden die eingegebenen Dateiendungen mit einer internen Liste von potenziell gefährlichen Dateiendungen verglichen (Blacklist). Ilch verweigert das Hinzufügen von Dateiendungen, die in dieser Liste eingetragen sind.

Administratoren mit Zugriff auf die Datenbank können diese Liste anpassen.

Die Blacklist ist in der Tabelle "**[prefix]_config**" unter "**media_extensionBlacklist**" zu finden.

**Achtung: Es wird nicht empfohlen, vorhandene Einträge zu entfernen.**

Einträge in der Blacklist (Stand 21.10.2019):

> html htm xht xhtml php php2 php3 php4 php5 phtml pwml inc asp aspx ascx jsp cfm cfc pl bat exe com dll vbs js reg cgi htaccess asis sh shtml shtm phtm