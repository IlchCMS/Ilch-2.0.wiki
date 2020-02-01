## Fehler nach dem Aktivieren von Mod-Rewrite
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#fehler-nach-dem-aktivieren-von-mod-rewrite">Fehler nach dem Aktivieren von Mod-Rewrite</a></li>
</ul>
<hr>
</details>

![modrewriteadmin](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/mod-rewrite/modrewriteAdmincenter.png)

Wenn nach dem Aktivieren von Mod-Rewrite im Admincenter z.B. folgende Fehler auftreten und kein Zugriff auf das Admincenter mehr möglich ist, kann das Problem wie nachfolgend beschrieben behoben werden.

> 404 Not Found<br>
> The requested URL /user/login/index was not found on this server.

* Manuelles Löschen des Inhalts der .htaccess-Datei auf dem Webspace/Server
* Deaktivieren der Funktion durch das Ändern des Wertes für mod_rewrite in der Tabelle [prefix]_config von 1 auf 0.

![modrewritesetting](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/mod-rewrite/modrewriteSettingDatabase.png)
