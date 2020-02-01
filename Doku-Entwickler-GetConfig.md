## GetConfig
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#getconfig">GetConfig</a></li>
</ul>
<hr>
</details>

getConfig()->set() speichert eine Einstellung in der Tabelle [prefix]_config, während getConfig()->get() diese ausliest.
Diese Funktionen sind z.B. im Controller eines Moduls wie folgt nutzbar:
```php
$this->getConfig()->set('bezeichner', $wert);
$wert = $this->getConfig()->get('bezeichner');
```

**Beispiel Kassen-Modul:**
Im Admincenter unter Module und dort das Kassen-Modul. Dieses Kassen-Modul hat Einstellungen. Für diese Einstellungen gibt es eine Settings-Action (settingsAction()) im Index-Controller unter Admin.
application/modules/checkoutbasic/controllers/admin/Index.php<br>
https://github.com/IlchCMS/Ilch-2.0/blob/v2.1.14/application/modules/checkoutbasic/controllers/admin/Index.php#L113

Die "Oberfläche" (View) hierzu ist hier zu finden:
application/modules/checkoutbasic/views/admin/index/settings.php<br>
https://github.com/IlchCMS/Ilch-2.0/blob/v2.1.14/application/modules/checkoutbasic/views/admin/index/settings.php

Wenn also die Einstellungen dann gespeichert werden, kommt dies bei der Settings-Action an (settingsAction()).

Hier werden die Eingaben "entgegen genommen" und in der Datenbank gespeichert (Tabelle [prefix]_config):<br>
https://github.com/IlchCMS/Ilch-2.0/blob/v2.1.14/application/modules/checkoutbasic/controllers/admin/Index.php#L128
```php
$this->getConfig()->set('checkoutbasic_contact', $this->getRequest()->getPost('checkoutContact'));
```

Hier wird der entsprechende Wert abgefragt:<br>
https://github.com/IlchCMS/Ilch-2.0/blob/v2.1.14/application/modules/checkoutbasic/controllers/admin/Index.php#L141
```php
$this->getConfig()->get('checkoutbasic_contact')
```

So sehen die Einträge in phpMyAdmin in der Tabelle [prefix]_config dann aus:
![getconfig](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/getconfig/img_2647.png)