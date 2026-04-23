### CKEditor 5 aktualisieren
1. Herunterladen der neuesten Version vom CKEditor 5 (ohne Premium-Funktionen).
https://ckeditor.com/ckeditor-5/download/#self-hosted-zip

2. Aktualisieren der genutzten Dateien mit den Dateien aus der neuesten Version. Wir benötigen nur **ckeditor5.css**, **ckeditor5.js** und den **translations**-Ordner mit den ***.umd.js**-Dateien.

Es sind Einträge in der **.gitignore**-Datei vorhanden, um dabei zu helfen unnötige Dateien nicht unbeabsichtigt ins Ilch-Repository zu übernehmen.

Siehe auch: https://github.com/IlchCMS/Ilch-2.0/blob/master/.gitignore

### Änderungen an den custom-Plugins
Erklärt anhand des ilchps-Plugins.
1. `npx ckeditor5-package-generator @ilch/ckeditor5-ilchps`

> ✔ Choose the package manager: npm
> ✔ Choose your programming language: JavaScript

2. Mit `cd ckeditor5-ilchps` ins Arbeitsverzeichnis des neu erstellten Packets wechseln.
3. Das "**static/js/ckeditor5/ckeditor5-ilchps/src**"-Verzeichnis aus dem Ilch-Repository einfügen. Dies ist der Code des ilchps-Plugins. Der Beispiel Code kann überschrieben werden. Nötige Änderungen am Plugin vornehmen.

> The package offers a few predefined scripts:
>   * `npm run start` - for creating the HTTP server with the editor sample,
>   * `npm run test` - for executing unit tests of an example plugin,
>   * `npm run lint` - for running a tool for static analyzing JavaScript files,
>   * `npm run stylelint` - for running a tool for static analyzing CSS files.

4. Bei Bedarf `npm install` ausführen, wenn z.B. das "**node_modules**"-Verzeichnis fehlt.
5. `npm build` ausführen und die erstelle **dist/browser/index.es.js**, sowie den geänderten Code des Plugins nutzen um die entsprechenden Dateien im Ilch-Repository zu aktualisieren.

### Emoji-Datenbank
Die Emoji-Datenbank wird als "emoji-definitions.json" mit Ilch ausgeliefert, um diese nicht von einem CDN laden zu müssen.
Details hierzu und ein Link zur aktuellen Version der Datei sind hier zu finden:
https://ckeditor.com/docs/ckeditor5/latest/features/emoji.html#emoji-source

Siehe auch:
* https://github.com/IlchCMS/Ilch-2.0/tree/master/static/js/ckeditor5
* https://github.com/IlchCMS/Ilch-2.0/blob/master/.gitignore