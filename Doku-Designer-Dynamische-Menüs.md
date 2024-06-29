## Dynamische Menüs
Diese Dokumentation beschreibt die Integrierung eines dynamischen Menüs in das eigene Layout auf Basis von Ilch v.2.2.0 und Bootstrap 5.3 oder neuer.
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#dynamische-men%C3%BCs">Dynamische Menüs</a>
    <ul>
      <li><a href="#men%C3%BC-parameter">Menü Parameter / Aufbau im Quellcode</a></li>
      <li><a href="#vertikales-men%C3%BC">vertikales Menü</a></li>
      <li><a href="#allow-nesting">allow-nesting</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

### Menü Parameter

* Menü-Nummer
> Mit dem ersten Parameter, hier die "1", wird festgelegt, um welches Menü es sich in Bezug auf die Einrichtung im Backend / Adminbereich handelt.
* Titel
> Der Aufbau erfolgt in diesem Beispiel auf Bootstrap "card" als flexibler Container. In der Kopfzeile mit der Klasse "card-header" wird der Titel des Menüs oder der jeweiligen eingebundenen Boxen dynamisch mit der Variable "%s" eingesetzt.
* Inhalt
> Der zweite Parameter "%c", welcher mit der Klasse "card-body" eingefügt ist, enthält das HTML-Gerüst für die Ausgabe der einzelnen Menüpunkte oder eines Boxeninhaltes.
* Menü-Parameter
> Die Beschreibung der einzelnen Parameter wurde dem nun folgenden Quellcode hinzugefügt.

```php
<?=$this->getMenu
(
    1,
    '<div class="card mb-3">
        <div class="card-header">%s</div>
        <div class="card-body">%c</div>
    </div>', [
        'menus' => [
            // Integriert eine Klasse in alle <ul>'s in Ebene 1
            'ul-class-root' => '',

            // Integriert eine Klasse in alle <ul>'s ab Ebene 2
            'ul-class-child' => '',

            // Integriert eine Klasse in alle <li>'s in Ebene 1
            'li-class-root' => '',

            // Integriert eine Klasse in alle <li>'s ab Ebene 2
            'li-class-child' => '',

            // Integriert eine Klasse in dem aktiven Menüpunkt
            'li-class-active' => '',

            // Integriert eine Klasse in alle <a>'s ab Ebene 1
            'a-class' => '',

            // Integriert eine Klasse in alle <span>'s ab Ebene 1
            'span-class' => '',

            // Erlaubt "true" oder verbietet "false" eine Menüverschachtelung / Untermenüpunkt
            'allow-nesting' => true,
        ],
        'boxes' => [
            // Erlaubt "true" oder verbietet "false" das Anzeigen von Boxen in diesem Menü
            'render' => true,
        ],
    ]
); ?>
```

### Vertikales Menü

Zuerst zum Vergleich die Menüeinstellung im Backend / Adminbereich 

![backend](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/dynmenu/vertical_menu_backend.png)

1. Hier nun ein Beispiel eines vertikalen Menü´s mit erlaubten Boxen und verbotenen Untermenüpunkten, sowie Basis von Bootstraps "list-group" als flexible Anzeige einer Reihe von Inhalten:

```php
<?=$this->getMenu
(
    1,
    '<div class="card mb-3">
        <div class="card-header">%s</div>
        <div class="card-body">%c</div>
    </div>', [
        'menus' => [
            'ul-class-root' => 'list-group list-group-flush',
            'ul-class-child' => 'list-group list-group-flush my-2',
            'li-class-root' => 'list-group-item list-group-item-action pe-0',
            'li-class-child' => 'list-group-item list-group-item-action',
            'li-class-active' => 'active',
            'a-class' => 'nav-link',
            'allow-nesting' => false,
        ],
        'boxes' => [
            'render' => true,
        ],
    ]
); ?>
```

![vertmenu1](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/dynmenu/vertical_menu_list-group_with_box_without_nesting.png)

2. Nun wenn man die Boxen verbietet:

```php
<?=$this->getMenu
(
    1,
    '<div class="card mb-3">
        <div class="card-header">%s</div>
        <div class="card-body">%c</div>
    </div>', [
        'menus' => [
            'ul-class-root' => 'list-group list-group-flush',
            'ul-class-child' => 'list-group list-group-flush my-2',
            'li-class-root' => 'list-group-item list-group-item-action pe-0',
            'li-class-child' => 'list-group-item list-group-item-action',
            'li-class-active' => 'active',
            'a-class' => 'nav-link',
            'allow-nesting' => false,
        ],
        'boxes' => [
            'render' => false,
        ],
    ]
); ?>
```

![vertmenu1](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/dynmenu/vertical_menu_list-group_without_box_without_nesting.png)






```php
```
***


Das `<ul>`, in dem Artikel und Kalender liegen, hat dadurch jetzt die Klassen `list-group` und `ilch_menu_ul`. Die `<li>`s der beiden Verlinkungen die Klasse list-group-item. Alle anderen `<ul>`s und `<li>`s haben keine weitere Klasse, da diese oben als leer überschrieben wurden.
Das `<a>` innerhalb der Liste, überschreibt die Klasse `ilch_menu_a`.

Die vorerst letzte Einstellungsmöglichkeit ist boxes.render. Diese hat hauptsächlich den Sinn, die Ausgabe von Boxen zu unterdrücken, wenn eine Box in dem Menü an dieser Stelle des Layouts nicht sinnvoll eingebunden werden kann. Ist render nun auf false gesetzt, passiert das folgende:

![horizmenu](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/dynmenu/xah7cEi.png)

![admmenu](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/dynmenu/3PkWbI9.png)

Wie man sieht, wird die Box 'Archive' nicht im Layout ausgegeben.

### allow-nesting

![nestingmenu](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/dynmenu/navAllowNestingFalse.png)

![admnestingmenu](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/dynmenu/navAllowNestingFalseAdmin.png)