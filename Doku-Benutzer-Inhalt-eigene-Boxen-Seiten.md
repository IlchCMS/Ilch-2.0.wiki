## Inhalt in selber erstellten Boxen/Seiten oder eingegebener Code wird nicht übernommen
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#inhalt-in-selber-erstellten-boxenseiten-oder-eingegebener-code-wird-nicht-%C3%BCbernommen">Inhalt in selber erstellten Boxen/Seiten oder eingegebener Code wird nicht übernommen</a></li>
</ul>
<hr>
</details>

Aus Sicherheitsgründen wird seit **Ilch 2.1.26** eingegebener Code z.B. in Artikeln oder selbst erstellen Boxen/Seiten nur noch "gefiltert" ausgegeben. Dies wird in einigen Fällen dazu führen, dass die Ausgabe nicht mehr funktioniert oder anders aussieht als erwartet. Die Änderungen wurden nötig, da ein Benutzer mit den Rechten eines Administrators (komplett oder auch nur für einige Module) leicht Schaden anrichten konnte.

Es empfiehlt sich nach Möglichkeit nur vertrauenswürdigen Personen Adminrechte zu geben. Sollten Sie der einzige Administrator sein oder Sie den anderen Administratoren vertrauen und es unbedingt erforderlich ist die Sicherheitsmaßnahme zu deaktivieren gibt es ja nach Version verschiedene Möglichkeiten.
Ab Ilch 2.1.37 kann diese Sicherheitsmaßnahme im Admincenter unter Einstellungen deaktiviert werden. 

**Es wird nicht empfohlen die Sicherheitsmaßnahme zu deaktivieren.**

![disableHtmlPurifier](https://www.ilch.de/include/images/usergallery/img_2923.png)

In älteren Versionen kann diese nur über eine manuelle Änderung in der Datenbank deaktiviert werden. Hierfür wäre folgende Änderung nötig: 

In der Tabelle "**[prefix]_config**" den Wert für **"disable_purifier" von "0" auf "1" ändern**. 

Ein übliches Werkzeuge um an der Datenbank zu arbeiten ist z.B. phpMyAdmin.

