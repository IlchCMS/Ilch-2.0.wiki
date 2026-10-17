## Inhalt in selbst erstellten Boxen/Seiten oder eingegebener Code wird nicht übernommen
<details closed>
<summary><u>Inhaltsverzeichnis</u></summary>
<hr>
<ul>
  <li><a href="#inhalt-in-selbst-erstellten-boxenseiten-oder-eingegebener-code-wird-nicht-%C3%BCbernommen">Inhalt in selbst erstellten Boxen/Seiten oder eingegebener Code wird nicht übernommen</a></li>
</ul>
<hr>
</details>

Aus Sicherheitsgründen wird seit **Ilch 2.1.26** eingegebener Code z.B. in Artikeln oder selbst erstellten Boxen/Seiten nur noch "gefiltert" ausgegeben. Dies kann in einigen Fällen dazu führen, dass die Ausgabe nicht mehr funktioniert oder anders aussieht als erwartet. Die Änderungen waren nötig, da ein Benutzer mit den Rechten eines Administrators (komplett oder auch nur für einige Module) leicht Schaden anrichten konnte.

Es empfiehlt sich, nach Möglichkeit, nur vertrauenswürdigen Personen Adminrechte zu geben. Sollten Sie der einzige Administrator sein oder den anderen Administratoren vertrauen und es unbedingt erforderlich ist, die Sicherheitsmaßnahme zu deaktivieren, gibt es je nach Version verschiedene Möglichkeiten. Ab **Ilch 2.1.37** kann diese Sicherheitsmaßnahme im Admincenter unter den Einstellungen deaktiviert werden.

**Es wird nicht empfohlen, die Sicherheitsmaßnahme zu deaktivieren.**

Mit **Ilch 2.1.52** wurde von BBCode zu HTML auch im Frontend gewechselt. Die Eingaben der Benutzer oder sogar der Gäste werden nur "gefiltert" ausgegeben. Hierfür wird eine Funktion genutzt, die von der Einstellmöglichkeit unberührt bleibt. HTMLPurifier lässt sich also für diese Bereiche, sofern die richtige Funktion genutzt wird, nicht abschalten.

Mit **Ilch 2.2.4** wurde eine Konfigurationsmöglichkeit für die Domain eingeführt. Sofern Sie bei der Installation von Ilch oder auch nachträglich ihre Domain gesetzt haben, wird diese als sicher angesehen. Über diese Domain eingebundene Medien werden dann nicht herausgefiltert.

Mit **Ilch 2.2.5** wurden die Konfigurationsmöglichkeiten erweitert. Es lassen sich nun weitere Domains in die Liste der sicheren Domains hinzufügen.

![htmlpurifier-settings](https://github.com/user-attachments/assets/61f6fcde-acb1-43c0-be9e-d4bf2c76d89e)

![htmlpurifier-settings-2](https://github.com/user-attachments/assets/6a5f0089-6123-48fc-8ba9-eecef484d4b2)

In älteren Versionen kann diese Sicherheitsmaßnahme nur über eine manuelle Änderung in der Datenbank deaktiviert werden. Hierfür wäre folgende Änderung nötig:

In der Tabelle "**[prefix]_config**" den Wert für **"disable_purifier" von "0" auf "1" ändern**.

Ein übliches Werkzeug, um an der Datenbank zu arbeiten, ist z.B. phpMyAdmin.