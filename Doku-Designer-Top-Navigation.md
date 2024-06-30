## Top-Navigation
Diese Dokumentation beschreibt die Integrierung eines dynamischen Menüs in das eigene Layout auf Basis von Ilch v.2.2 und Bootstrap 5.3 oder neuer.

<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#top-navigation">Top-Navigation</a>
    <ul>
      <li><a href="#top-navigation-mit-dropdown">Top Navigation mit Dropdown</a></li>
      <li><a href="#topmenu">2</a></li>
      <li><a href="#topmenu">3</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

### Top Navigation mit Dropdown

Hier ein Beispiel für ein Top-Menü auf Grundlagen von Bootstraps "navbar" als responsive Navigation.
Die Parameter des Menüs wurden in der [Doku Designer Dynamische Menüs](https://github.com/IlchCMS/Ilch-2.0/wiki/Doku-Designer-Dynamische-Men%C3%BCs) behandelt.

Zuerst zum Vergleich die Menüeinstellung im Backend / Adminbereich
![topnav1](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_backend.png)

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
                                'ul-class-child' => '',
                                'li-class-root'  => '',
                                'li-class-child' => '',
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
![topnav2](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_frontend_dropdown.png)

Mobile Ansicht<br>
![topnav2mobile](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/topnav/topnav_frontend_dropdown_mobile.png)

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
