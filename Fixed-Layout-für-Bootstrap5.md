Das System wurde von Bootstrap3 auf Bootstrap5 umgestellt. Bootstrap5 supportet einige klassen von Bootstrap3 nicht mehr oder wurden im namen geändert, so mussten alles Module und das Standard Layout geändert werden.

> _**Diese Dokumantaion ist wichtig für Nutzer die das Standard Layout auf ihren bedürfnissen geändert haben.**_
Alle hier stehenden Codes sind für Bootstrap5. Ihr könnt diese mit "strg+c" oder Rechte Maustaste - Kopieren und in der index.php/index_full.php mit "strg+V" oder rechte Maustaste - einfügen. Damit ersichtlich ist ab welche Zeile welcher Code ersetzt werden soll, werden euch die Zeile von/bis angegeben.

### Vollgendes wurde am Standard Layout application/layouts/clan3colmns geändert:
* Inhalt des Headers
* Grid System
* Content style Klasse .panel zu .card

### **Inhalt des Headers**

Öffnet unter application/layouts/clan3columns/index.php , ersetzt alles von einschließlich Zeile 13 ( https://github.com/IlchCMS/Ilch-2.0/blob/master/application/layouts/clan3columns/index.php#L13 ) - einschließlich  Zeile 76 ( https://github.com/IlchCMS/Ilch-2.0/blob/master/application/layouts/clan3columns/index.php#L76 ) mit dem unten stehenden Code. Das gleiche vorhaben bitte auch in der application/layouts/clan3columns/index_full.php durchführen.

> <header>
          <nav class="navbar navbar-expand-lg navbar-light navbar-gaming bg-light fixed-top d-sm-block d-md-none">
            <div class="container-fluid">
              <a class="navbar-brand" href="<?=$this->getUrl() ?>"><?=$this->getTrans('navigation') ?></a>
              <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="<?=$this->getTrans('togglenavigation') ?>">
                <span class="navbar-toggler-icon"></span>
              </button>
              <div class="collapse navbar-collapse" id="navbarNav">
                <?php
                echo $this->getMenu(
                    1,
                    '<div class="card card-gaming">
                         <div class="card-header">%s</div>
                            <div class="card-body">
                                %c
                            </div>
                     </div>'
                );
                ?>
              </div>
            </div>
          </nav>

          <div class="container">
              <div class="gaming">
                  <div id="carousel-generic" class="carousel slide" data-bs-ride="carousel">
                      <div class="carousel-indicators">
                          <button type="button" data-bs-target="#carousel-generic" data-bs-slide-to="0" class="active" aria-current="true" aria-label="<?=$this->getTrans('slide1') ?>"></button>
                          <button type="button" data-bs-target="#carousel-generic" data-bs-slide-to="1" aria-label="<?=$this->getTrans('slide2') ?>"></button>
                          <button type="button" data-bs-target="#carousel-generic" data-bs-slide-to="2" aria-label="<?=$this->getTrans('slide3') ?>"></button>
                      </div>
                      <div class="carousel-inner">
                          <div class="carousel-item active">
                              <img src="<?=$this->getBaseUrl($this->getLayoutSetting('slider1')) ?>" alt="<?=$this->getTrans('slider1') ?>">
                          </div>
                          <div class="carousel-item">
                              <img src="<?=$this->getBaseUrl($this->getLayoutSetting('slider2')) ?>" alt="<?=$this->getTrans('slider2') ?>">
                          </div>
                          <div class="carousel-item">
                              <img src="<?=$this->getBaseUrl($this->getLayoutSetting('slider3')) ?>" alt="<?=$this->getTrans('slider3') ?>">
                          </div>
                      </div>
                      <button class="carousel-control-prev carousel-control left" type="button" data-bs-target="#carousel-generic" data-bs-slide="prev">
                          <span class="carousel-control-prev-icon" aria-hidden="true"></span>
                          <span class="visually-hidden"><?=$this->getTrans('previous') ?></span>
                      </button>
                      <button class="carousel-control-next carousel-control right" type="button" data-bs-target="#carousel-generic" data-bs-slide="next">
                         <span class="carousel-control-next-icon" aria-hidden="true"></span>
                         <span class="visually-hidden"><?=$this->getTrans('next') ?></span>
                     </button>
                  </div>

                  <div class="gaming-name">
                      <?=$this->getLayoutSetting('header')?>
                  </div>
              </div>
          </div>

### **Grid System**

Auch das Grid-System hat sich bei Bootstrap5 geändert. Auch hier bitte wie folgt vor gehen.

_**Öffnte application/layouts/clan3coumns/index.php und ersetzt folgende Codes:**_

Zeile82 oder nach bearbeitung des Header zeile 74

alter Code:
`<div class="hidden-xs col-sm-2 col-md-3 col-lg-2">`

neuer Code:
`<div class="d-none d-md-block col-lg-3 col-xl-2">`

Zeile 95 oder nach bearbeitung des Header zeile 87

alter Code:
`<div class="col-xs-12 col-sm-8 col-md-7 col-lg-8">`

Neuer Code:
`<div class="col-12 col-lg-7 col-xl-8">`

Zeile 103 oder nach bearbeitung des Header zeile 95

alter code:
`<div class="col-xs-12 col-md-2">`

neuer code:
`<div class="col-12 col-lg-2">`

Zeile 124 oder nach bearbeitung des Header zeile 116

alter code:
`<div class="col-xs-12 col-sm-6">`

neuer code:
`<div class="col-12 col-lg-6">`

Zeile 127 oder nach bearbeitung des Header zeile  119

alter code:
`<div class="col-xs-12 col-md-6 nav">`

neuer code:
`<div class="col-12 col-md-6 nav">`


_**Öffnte application/layouts/clan3coumns/index_full.php und ersetzt folgende Codes:**_


Zeile82 oder nach bearbeitung des Header zeile 74

alter code:
`<div class="hidden-xs col-sm-3 col-md-2">`

Neuer code:
`<div class="d-none d-md-block col-lg-3 col-xl-2">`

Zeile95 oder nach bearbeitung des Header zeile 87

alter code:
`<div class="col-12 col-md-9 col-lg-10">`

neuer code:
`<div class="col-xs-12 col-lg-9 col-xl-10">`

Zeile 111 oder nach bearbeitung des Header zeile 103

alter code:
`<div class="col-xs-12 col-sm-6">`

neuer code:
`<div class="col-12 col-lg-6">`

Zeile 114 oder nach bearbeitung des Header zeile  106

alter code:
`<div class="col-xs-12 col-md-6 nav">`

neuer code:
`<div class="col-12 col-md-6 nav">`

### Content style Klasse .panel zu .card

Unter Bootstrap5 wurde die klasse .panel in .card geändert, daher ersetzt alle .panel in der application/layouts/clan3columns/index.php und index_full.php

alte style klassen:
`.panel .panel-gaming .panel-heading .panel-body .panel-default`

neue style klassen:
`.card .card-gaming .card.header .card-body .card-default`
