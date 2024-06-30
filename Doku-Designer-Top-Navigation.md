## Top-Navigation
Diese Dokumentation beschreibt die Integrierung eines dynamischen Menüs in das eigene Layout auf Basis von Ilch v.2.2 und Bootstrap 5.3 oder neuer.

<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#top-navigation">Top-Navigation</a>
    <ul>
      <li><a href="#top-navigation-mit-dropdown">Top Navigation mit Dropdown</a></li>
      <li><a href="#top-navigation-mit-men%C3%BClinks">Top Navigation mit Menülinks</a></li>
      <li><a href="#topmenu">Top Navigation mit Menülinks eigener Style</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

### Top Navigation mit Dropdown

Hier ein Beispiel für ein Top-Menü auf Grundlagen von Bootstraps "navbar" als responsive Navigation.
Die Parameter des Menüs wurden in der [Doku Designer Dynamische Menüs](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Designer-Dynamische-Men%C3%BCs) behandelt.

Zuerst zum Vergleich die Menüeinstellung im Backend / Adminbereich
![topnav_dropdown_backend](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_backend.png)

```php
<!-- top navigation -->
<nav id="navigation" class="navbar navbar-expand-lg bg-dark navbar-dark">
    <div class="container-fluid">
        <a class="navbar-brand" href="<?=$this->getUrl() ?>">Logo</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#collapsibleNavbar">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="collapsibleNavbar">
            <ul class="navbar-nav ms-auto">
                <?=$this->getMenu(
                    1, 
                    '<li class="nav-item dropdown">
                        <a href="#" class="nav-link dropdown-toggle" role="button" data-bs-toggle="dropdown" aria-expanded="false" title="%s">%s</a>%c
                    </li>', [
                        'menus' => [
                            'ul-class-root'  => 'dropdown-menu dropdown-menu-dark',
                            'a-class'        => 'dropdown-item',
                            'allow-nesting' => false
                        ],
                        'boxes' => [
                            'render' => false
                        ],
                    ]
                ); ?>
            </ul>
        </div>
    </div>
</nav><!-- /top navigation -->
```
Normale Ansicht<br>
![topnav_dropdown](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_frontend_dropdown.png)

Mobile Ansicht<br>
![topnav_dropdown_mobile](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_frontend_dropdown_mobile.png)

Bootstraps "navbar" erwartet einen aktiven Klick auf den Menüpunkt um ihn zu öffnen, wenn jedoch auf der nicht mobilen Ansicht ein Öffnen per hover gewünscht ist, kann folgendes Javascript helfen:

```js
document.addEventListener("DOMContentLoaded", function() {
    // make it as accordion for smaller screens
    if (window.innerWidth > 992) {
        document.querySelectorAll('.navbar .nav-item').forEach(function(everyitem) {
            everyitem.addEventListener('mouseover', function(e) {
                let el_link = this.querySelector('a[data-bs-toggle]');
                if (el_link != null) {
                    let nextEl = el_link.nextElementSibling;
                    el_link.classList.add('show');
                    nextEl.classList.add('show');
                }
            });
            everyitem.addEventListener('mouseleave', function(e) {
                let el_link = this.querySelector('a[data-bs-toggle]');
                if (el_link != null) {
                    let nextEl = el_link.nextElementSibling;
                    el_link.classList.remove('show');
                    nextEl.classList.remove('show');
                }
            });
        });
    }
});
```

Insgesamt würde dann der Code des Layouts mit einem responsiven Dropdown-Topmenü wie folgt aussehen:

```php
<?php /** @var $this \Ilch\Layout\Frontend */ ?><!doctype html>
<html lang="de">

<head>
    <!-- required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- required ilch header -->
    <?=$this->getHeader() ?>
    <!-- bootstrap css -->
    <link href="<?=$this->getVendorUrl('twbs/bootstrap/dist/css/bootstrap.min.css') ?>" rel="stylesheet">
    <!-- layout css -->
    <link href="<?=$this->getLayoutUrl('style.css') ?>" rel="stylesheet">
    <?=$this->getCustomCSS() ?>
    <!-- bootstrap javascript -->
    <script src="<?=$this->getVendorUrl('twbs/bootstrap/dist/js/bootstrap.bundle.min.js') ?>"></script>
    <script>
        document.addEventListener("DOMContentLoaded", function() {
            // make it as accordion for smaller screens
            if (window.innerWidth > 992) {
                document.querySelectorAll('.navbar .nav-item').forEach(function(everyitem) {
                    everyitem.addEventListener('mouseover', function(e) {
                        let el_link = this.querySelector('a[data-bs-toggle]');
                        if (el_link != null) {
                            let nextEl = el_link.nextElementSibling;
                            el_link.classList.add('show');
                            nextEl.classList.add('show');
                        }
                    });
                    everyitem.addEventListener('mouseleave', function(e) {
                        let el_link = this.querySelector('a[data-bs-toggle]');
                        if (el_link != null) {
                            let nextEl = el_link.nextElementSibling;
                            el_link.classList.remove('show');
                            nextEl.classList.remove('show');
                        }
                    });
                });
            }
        });
    </script>
</head>

<body class="d-flex flex-column min-vh-100">

    <!-- site -->
    <div id="site" class="wrapper flex-grow-1">

        <!-- top navigation -->
        <nav id="navigation" class="navbar navbar-expand-lg bg-dark navbar-dark">
            <div class="container-fluid">
                <a class="navbar-brand" href="<?=$this->getUrl() ?>">Logo</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#collapsibleNavbar">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="collapse navbar-collapse" id="collapsibleNavbar">
                    <ul class="navbar-nav ms-auto">
                        <?=$this->getMenu(
                            1, 
                            '<li class="nav-item dropdown">
                                <a href="#" class="nav-link dropdown-toggle" role="button" data-bs-toggle="dropdown" aria-expanded="false" title="%s">%s</a>%c
                            </li>', [
                                'menus' => [
                                    'ul-class-root'  => 'dropdown-menu dropdown-menu-dark',
                                    'a-class'        => 'dropdown-item',
                                    'allow-nesting' => false
                                ],
                                'boxes' => [
                                    'render' => false
                                ],
                            ]
                        ); ?>
                    </ul>
                </div>
            </div>
        </nav><!-- /top navigation -->

        <!-- header -->
        <div id="header" class="py-5 text-center">
            <h2>HEADER</h2>
        </div><!-- /header -->

        <!-- main -->
        <div id="main" class="container pt-3">
            <div class="row">
                <div class="col-12">

                    <!-- content -->
                    <div class="card">
                        <div class="card-body">
                            <!-- breadcrumb -->
                            <?=$this->getHmenu() ?>
                            <?=$this->getContent() ?>
                        </div>
                    </div><!-- /content -->

                </div>
            </div>
        </div><!-- /main -->

    </div><!-- /site -->
    
    <!-- footer -->
    <div id="footer" class="py-5 text-center">
        <h2>FOOTER</h2>
    </div><!-- /footer -->
    
    <!-- required ilch footer -->
    <?=$this->getFooter() ?>
</body>

</html>
```

### Top Navigation mit Menülinks

Zuerst zum Vergleich die Menüeinstellung im Backend / Adminbereich
![topnav_link_backend](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_backend2.png)

```php
<!-- top navigation -->
<nav id="navigation" class="navbar navbar-expand-lg bg-dark navbar-dark">
    <div class="container-fluid">
        <a class="navbar-brand" href="<?=$this->getUrl() ?>">Logo</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#collapsibleNavbar">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="collapsibleNavbar">
            <?=$this->getMenu(
                1, 
                '%s %c', [
                    'menus' => [
                        'ul-class-root'  => 'navbar-nav ms-auto',
                        'li-class-root'  => 'nav-item',
                        'a-class'        => 'nav-link',
                        'allow-nesting' => false
                    ],
                    'boxes' => [
                        'render' => false
                    ],
                ]
            ); ?>
        </div>
    </div>
</nav><!-- /top navigation -->
```
Normale Ansicht<br>
![topnav2_link](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_frontend_link.png)

Mobile Ansicht<br>
![topnav2_link_mobile](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_frontend_link_mobile.png)

### Top Navigation mit Menülinks eigener Style
