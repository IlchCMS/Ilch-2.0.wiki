Das System wurde von Bootstrap3 auf Bootstrap5 umgestellt. Bootstrap5 supportet einige klassen von Bootstrap3 nicht mehr oder wurden im namen geändert, so mussten alles Module und das Standard Layout geändert werden.

> _**Diese Dokumantaion ist wichtig für Nutzer die das Standard Layout auf ihren bedürfnissen geändert haben.**_
Alle hier stehenden Codes sind für Bootstrap5. Ihr könnt diese mit "strg+c" oder Rechte Maustaste - Kopieren und in der index.php/index_full.php mit "strg+V" oder rechte Maustaste - einfügen. Damit ersichtlich ist ab welche Zeile welcher Code ersetzt werden soll, werden euch die Zeile von/bis angegeben.

> Vorab Wichtige Information, wenn das Layout nach euren wünschen von euch bearbeitet, der Ordner name jedoch nicht geändert wurde, ist es !!!!Wichtig!!! euer Layout vor Update zu sichern und die Änderungen in eurem gesicherten Layout durchzuführen. Bei Update wird auch das application/layouts/clan3columns Layout überschrieben und bei nicht sichern eures bearbeiteten Layout würden die Arbeiten nicht mehr vorhanden sein.

### Vollgendes wurde am Standard Layout application/layouts/clan3colmns geändert:
* Inhalt des Headers
* Grid System
* Content style Klasse .panel zu .card
* style.css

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
`<div class="col-12 col-md-6">`

Zeile 114 oder nach bearbeitung des Header zeile  106

alter code:
`<div class="col-xs-12 col-sm-6 nav">`

neuer code:
`<div class="col-12 col-md-6 nav">`

### Content style Klasse .panel zu .card

Unter Bootstrap5 wurde die klasse .panel in .card geändert, daher ersetzt alle .panel in der application/layouts/clan3columns/index.php und index_full.php

alte style klassen:
`.panel .panel-gaming .panel-heading .panel-body .panel-default`

neue style klassen:
`.card .card-gaming .card.header .card-body .card-default`

### style.css

Durch dieverse änderungen in der index.php und index_full.php, sowie auch darstellungsänderung von bootstrap3 zu Bootstrap5, muss auch die style.css bearbeitet werden. Hier bitte folgende Codes in eure application/layouts/clan3columns/style.css einfügen

@media (min-width: 768px) {
    .footer .container .gaming .nav {
        display:block;
    }
}

.btn-primary,
.bg-primary{
    background-color:#337ab7 !important;
    color:#ffffff !important;
}

.btn-primary {
    border-color:#2e6da4;
}

.border-primary {
    border-color:#337ab7 !important;
}

/*-- begin carusel -- */

header .carousel-control.left{
    background-image: -webkit-linear-gradient(left,rgba(0,0,0,.5) 0,rgba(0,0,0,.0001) 100%);
    background-image: -o-linear-gradient(left,rgba(0,0,0,.5) 0,rgba(0,0,0,.0001) 100%);
    background-image: -webkit-gradient(linear,left top,right top,from(rgba(0,0,0,.5)),to(rgba(0,0,0,.0001)));
    background-image: linear-gradient(to right,rgba(0,0,0,.5) 0,rgba(0,0,0,.0001) 100%);
    filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#80000000', endColorstr='#00000000', GradientType=1);
    background-repeat: repeat-x;
}

header .carousel-control.right{
    right: 0;
    left: auto;
    background-image: -webkit-linear-gradient(left,rgba(0,0,0,.0001) 0,rgba(0,0,0,.5) 100%);
    background-image: -o-linear-gradient(left,rgba(0,0,0,.0001) 0,rgba(0,0,0,.5) 100%);
    background-image: -webkit-gradient(linear,left top,right top,from(rgba(0,0,0,.0001)),to(rgba(0,0,0,.5)));
    background-image: linear-gradient(to right,rgba(0,0,0,.0001) 0,rgba(0,0,0,.5) 100%);
    filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#00000000', endColorstr='#80000000', GradientType=1);
    background-repeat: repeat-x;
}

/*-- ende carusel -- */
.navbar-gaming >.container-fluid>#navbarNav {
    margin-top:8px;
    max-height:550px;
    overflow: scroll;
}

Jetzt müssen wir noch noch die style Klasse .panel in der style.css ändern auf .card 

alte style klassen:
`.panel .panel-gaming .panel-heading .panel-body .panel-default`

neue style klassen:
`.card .card-gaming .card.header .card-body .card-default

Jetzt müssen wir noch noch die style Klasse .panel in der style.css ändern auf .card 

alte style klassen:
`.panel .panel-gaming .panel-heading .panel-body .panel-default`

neue style klassen:
`.card .card-gaming .card.header .card-body .card-default

Jetzt müssen wir noch noch die style Klasse .panel in der style.css ändern auf .card 

alte style klassen:
`.panel .panel-gaming .panel-heading .panel-body .panel-default`

neue style klassen:
`.card .card-gaming .card.header .card-body .card-default`

Nach diesen Änderungen ist euer Layout bereit für Bootstrap5.
