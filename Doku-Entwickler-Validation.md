## Validation
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#validation">Validation</a>
    <ul>
      <li><a href="#einfache-nutzung">Einfache Nutzung</a></li>
      <li><a href="#mit-den-fehlern-arbeiten">Mit den Fehlern arbeiten</a>
        <ul>
          <li><a href="#auf-vorhandene-fehler-pr%C3%BCfen">Auf vorhandene Fehler prüfen</a></li>
          <li><a href="#fehlermeldungen-auslesen">Fehlermeldungen auslesen</a></li>
          <li><a href="#fehler-je-feld-auslesen">Fehler je Feld auslesen</a></li>
          <li><a href="#pr%C3%BCfen-ob-ein-bestimmtes-feld-einen-fehler-hat">Prüfen, ob ein bestimmtes Feld einen Fehler hat</a></li>
        </ul>
      </li>
      <li><a href="#regelsyntax">Regelsyntax</a>
        <ul>
          <li><a href="#negierung-mit-dem-not-pr%C3%A4fix">Negierung mit dem NOT-Präfix</a></li>
        </ul>
      </li>
      <li><a href="#verf%C3%BCgbare-validatoren">Verfügbare Validatoren</a>
        <ul>
          <li><a href="#boolean">Boolean</a>
            <ul>
              <li><a href="#fehlermeldungen">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#captcha">Captcha</a>
            <ul>
              <li><a href="#fehlermeldungen-1">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#date">Date</a>
            <ul>
              <li><a href="#fehlermeldungen-2">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#domain">Domain</a>
            <ul>
              <li><a href="#fehlermeldungen-3">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#email">Email</a>
            <ul>
              <li><a href="#fehlermeldungen-4">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#exists">Exists</a>
            <ul>
              <li><a href="#aufbau">Aufbau</a></li>
              <li><a href="#fehlermeldungen-5">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#grecaptcha">Grecaptcha</a>
            <ul>
              <li><a href="#fehlermeldungen-6">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#in">In</a>
            <ul>
              <li><a href="#fehlermeldungen-7">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#integer">Integer</a>
            <ul>
              <li><a href="#fehlermeldungen-8">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#ip">Ip</a>
            <ul>
              <li><a href="#fehlermeldungen-9">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#max">Max</a>
            <ul>
              <li><a href="#numerische-werte">Numerische Werte</a></li>
              <li><a href="#arrays">Arrays</a></li>
              <li><a href="#zeichenketten">Zeichenketten</a></li>
              <li><a href="#fehlermeldungen-10">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#min">Min</a>
            <ul>
              <li><a href="#numerische-werte-1">Numerische Werte</a></li>
              <li><a href="#arrays-1">Arrays</a></li>
              <li><a href="#zeichenketten-1">Zeichenketten</a></li>
              <li><a href="#fehlermeldungen-11">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#numeric">Numeric</a>
            <ul>
              <li><a href="#fehlermeldungen-12">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#required">Required</a>
            <ul>
              <li><a href="#fehlermeldungen-13">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#requiredif">RequiredIf</a>
            <ul>
              <li><a href="#fehlermeldungen-14">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#same">Same</a>
            <ul>
              <li><a href="#fehlermeldungen-15">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#size">Size</a>
            <ul>
              <li><a href="#numerische-werte-2">Numerische Werte</a></li>
              <li><a href="#arrays-2">Arrays</a></li>
              <li><a href="#zeichenketten-2">Zeichenketten</a></li>
              <li><a href="#fehlermeldungen-16">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#timezone">Timezone</a>
            <ul>
              <li><a href="#fehlermeldungen-17">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#unique">Unique</a>
            <ul>
              <li><a href="#andere-spalte-in-der-datenbank">Andere Spalte in der Datenbank</a></li>
              <li><a href="#einen-datensatz-von-der-%C3%BCberpr%C3%BCfung-ausnehmen">Einen Datensatz von der Überprüfung ausnehmen</a></li>
              <li><a href="#fehlermeldungen-18">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#url">Url</a>
            <ul>
              <li><a href="#fehlermeldungen-19">Fehlermeldungen</a></li>
            </ul>
          </li>
          <li><a href="#uuid">Uuid</a>
            <ul>
              <li><a href="#fehlermeldungen-20">Fehlermeldungen</a></li>
            </ul>
          </li>
        </ul>
      </li>
      <li><a href="#eigene-validatoren">Eigene Validatoren</a>
        <ul>
          <li><a href="#invertierung-not-pr%C3%A4fix-unterst%C3%BCtzen">Invertierung (NOT-Präfix) unterstützen</a></li>
          <li><a href="#mindestanzahl-an-parametern">Mindestanzahl an Parametern</a></li>
          <li><a href="#inhalte-bekommen">Inhalte bekommen</a></li>
          <li><a href="#ergebnis-setzen">Ergebnis setzen</a></li>
          <li><a href="#weitere-parameter-f%C3%BCr-die-%C3%BCbersetzung-%C3%BCbergeben">Weitere Parameter für die Übersetzung übergeben</a></li>
        </ul>
      </li>
      <li><a href="#feldnamen%C3%BCbersetzung-%C3%BCberschreiben">Feldnamenübersetzung überschreiben</a></li>
      <li><a href="#fehlermeldungen-%C3%BCberschreiben">Fehlermeldungen überschreiben</a></li>
      <li><a href="#auto-ausf%C3%BChrung">Auto-Ausführung</a></li>
      <li><a href="#breakchain">BreakChain</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

### Einfache Nutzung

```
<?php
/**
 * @copyright Ilch 2.0
 */

namespace Modules\Example\Controllers;

use Ilch\Validation;

class Index extends \Ilch\Controller\Frontend
{
    public function indexAction()
    {
        // ...
    }

    public function saveAction()
    {
        // ...

        $validation = Validation::create($this->getRequest()->getPost(), [
            'name' => 'required',
            'email' => 'required|email',
            'address.street' => 'required',
            'address.zipcode' => 'required|integer',
        ]);

        if ($validation->isValid()) {
            // ...
        }

        // ...
    }
}
```

Dieses Beispiel zeigt, wie einfach die Validationklasse genutzt werden kann.

### Mit den Fehlern arbeiten

Wenn die Validation fehlerhaft war, ist es wichtig zu wissen, wie man mit diesen Fehlern weiterarbeiten kann. Die einfachste Möglichkeit mit den Fehlern zu arbeiten ist es, sich die ErrorBag-Instanz der Validation zu holen.

```
<?php
    //...

    $errorBag = $validation->getErrorBag();

    //...
```

Die ErrorBag-Instanz bietet einige Methoden, die das Ausgeben und Prüfen der Fehler vereinfacht.

#### Auf vorhandene Fehler prüfen

```
<?php
    //...

    $errorBag->hasErrors();

    //...
```

Gibt, wie der Name vermuten lässt, einen booleschen Wert zurück. True, wenn Fehler vorhanden sind, oder False, wenn keine vorhanden sind.

#### Fehlermeldungen auslesen

```
<?php
    //...

    $errorBag->getErrorMessages();

    //...
```

Diese Methode gibt ein Array mit allen bereits übersetzten Fehlermeldungen zurück. Wenn keine Fehlermeldungen vorhanden sind, wird ein leeres Array zurück gegeben. Dies verhindert u.a. Fehlermeldungen bei der Nutzung einer foreach()-Schleife.

#### Fehler je Feld auslesen

```
<?php
    //...

    $errorBag->getErrors();       // Array: Feldname => [Fehlermeldungen]
    $errorBag->getErrorFields();  // Array aller Feldnamen, die Fehler haben

    //...
```

Die Validation-Instanz selbst stellt die gleichen Daten über `$validation->getErrors()`, `$validation->getFieldsWithError()` sowie `$validation->hasError('feldname')` zur Verfügung.

#### Prüfen, ob ein bestimmtes Feld einen Fehler hat

```
<?php
    //...

    $errorBag->hasError('name');

    //...
```

Diese Methode gibt einen booleschen Wert zurück. Als Parameter wird der Name eines Formularfeldes als Zeichenkette erwartet. Diese Funktion ist sinnvoll, wenn man Formularfelder mit, z.B. Bootstrap, entsprechend ihres Validationstatuses gestalten möchte. Beispiel:

```
&lt;div class="form-group<?= !$errorBag->hasError('name') ?: ' has-error' ?>">
```

### Regelsyntax

Die Validationsregeln werden pro Feld als Zeichenketten übergeben, in denen die einzelnen Regeln durch Pipe-Zeichen (`|`) getrennt sind:

```
'email' => 'required|email'
```

- Einzelne Regeln eines Feldes werden durch `|` getrennt.
- Parameter einer Regel folgen nach einem Doppelpunkt (`:`) und werden durch Kommas getrennt, z.B. `min:5` oder `unique:users,email`.
- Einige Validatoren unterstützen zusätzlich benannte Optionen in der Form `name=wert`, z.B. `date:Y-m-d,min=2020-01-01` oder `grecaptcha:submit_contact,score=0.7`.
- Ein Doppelpunkt innerhalb eines Parameters kann mit einem Backslash escaped werden (`\:`). In PHP (einfache Anführungszeichen) muss das Backslash dafür als `\\` geschrieben werden, z.B. `'date:H\\:i\\:s'`.

#### Negierung mit dem NOT-Präfix

Eine Regel kann durch Voranstellen von `NOT` negiert werden, sofern der entsprechende Validator die Invertierung unterstützt:

```
'numericField' => 'NOTnumeric'
```

Nur die folgenden Validatoren unterstützen die Negierung: `exists`, `integer`, `numeric`, `required`, `required_if`, `same` und `unique`. Wird das `NOT`-Präfix auf einen anderen Validator angewendet, wird seit Version 2.2.23 eine `InvalidArgumentException` geworfen.

Bei negierten Regeln wird ein eigener (invertierter) Übersetzungsschlüssel für die Fehlermeldung verwendet, der im jeweiligen Validator-Abschnitt aufgeführt ist.

### Verfügbare Validatoren

Aktuell sind die folgenden Validatoren vorhanden:

- boolean ¹
- captcha
- date
- domain
- email
- exists
- grecaptcha
- in ¹
- integer
- ip ¹
- max
- min
- numeric
- required
- required_if ¹
- same
- size
- timezone
- unique
- url
- uuid ¹

¹ neu ab Version 2.2.23

Mehr zum jeweiligen Validator gibt es im entsprechenden Absatz.

#### Boolean

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'activeField' => 'boolean',
]);

// ...
```

Dieser Validator prüft, ob der Wert im Feld `activeField` einen booleschen Wert darstellt. Gültig sind (unabhängig von der Groß-/Kleinschreibung): `0`, `1`, `true`, `false`, `yes`, `no`, `on` und `off`.

**Wichtig**: Ein leerer Wert sowie echte boolesche Werte (`true`/`false`) zählen als valider Wert.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.boolean.notBoolean`

#### Captcha

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'captchaField' => 'captcha',
]);

// ...
```

Dieser Validator prüft, ob die Zeichenkette im Feld `captchaField` dem generierten Captcha entspricht. Er hat keine weiteren Parameter.

##### Fehlermeldungen

- `validation.errors.captcha.wrongCaptcha`

#### Date

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'dateField' => 'date',
]);

// ...
```

Dieser Validator prüft, ob das angegebene Datum gültig ist.

Standardmäßig wird geprüft, ob das Datum das Format "Y-m-d" hat. Dem Validator kann das gewünschte Format übergeben werden.

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'dateField' => 'date:d.m.Y',
]);

// ...
```

Sollten im Format Doppelpunkte vorkommen, wie es z.B. bei Uhrzeiten der Fall ist, müssen diese mit einem Backslash escaped werden (`\:`). Beispiele für gültige Formate:

```
d.m.Y
Y-m-d H\\:i\\:s
H\\:i\\:s
```

(Im PHP-Code werden die Backslashes dafür als `\\` geschrieben, z.B. `'date:H\\:i\\:s'`.)

Seit Version 2.2.23 unterstützt der Validator zusätzlich benannte Optionen für den erlaubten Bereich:

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'dateField' => 'date:Y-m-d,min=2020-01-01,max=2030-01-01',
]);

// ...
```

- `min=`: Das Datum darf nicht früher als der angegebene Wert sein.
- `max=`: Das Datum darf nicht später als der angegebene Wert sein.

Die Werte von `min=` und `max=` müssen im selben Format wie der Feldwert angegeben werden. Das Format ist immer der erste Parameter und ist optional (Standard: `Y-m-d`).

**Wichtig**: Ein leerer Wert ist hier **kein** valider Wert; das Feld muss ein gültiges Datum enthalten (anders als z.B. bei `email` oder `integer`).

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.date.mustBeDate`
- Bei zu frühem Datum: `validation.errors.date.tooEarly`
- Bei zu spätem Datum: `validation.errors.date.tooLate`

#### Domain

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'domain' => 'domain',
]);

// ...
```

Dieser Validator prüft, ob es sich um eine gültige Domain handelt.

Standardmäßig wird auf eine gültige Domain geprüft. Auf Wunsch kann geprüft werden, ob die Domain auch ein gültiger Hostname ist.

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'domain' => 'domain:hostname',
]);

// ...
```

**Wichtig**: Ein leerer Wert zählt als valider Wert.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.domain.noValidDomain`

#### Email

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'emailField' => 'email',
]);

// ...
```

Der Email-Validator prüft, ob die in `emailField` befindliche E-Mail eine gültige E-Mail-Adresse ist.

**Wichtig**: In diesem Fall zählt ein leeres `emailField` als valider Wert. Soll eine gültige E-Mail-Adresse jedoch ein Pflichtfeld sein, muss zusätzlich der required-Validator verwendet werden.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.email.noValidEmail`

#### Exists

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'existsField' => 'exists:groups,name,id,1',
]);

// ...
```

Mit diesem Validator kann ein/mehrere Feld/Felder in der Datenbank auf Existenz überprüft werden.

##### Aufbau

1. Datenbank-Tabelle

2. Feld-Spalte

3. Feld-Spalte,Wert

Der dritte Punkt kann beliebig wiederholt angegeben werden (muss also immer als Paare `Spalte,Wert` vorliegen). Der Tabellenname ist Pflichtparameter.

Ein leerer Wert des zu prüfenden Feldes zählt als valider Wert (außer es handelt sich um `0` bzw. `'0'`).

Unterstützt Invertierung/Negierung durch Voranstellung von "NOT".

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'existsField' => 'NOTexists:groups,name,id,1',
]);

// ...
```

##### Fehlermeldungen

- `validation.errors.exists.resourceNotFound`

- Bei Invertierung/Negierung: `validation.errors.exists.resourceFound`

#### Grecaptcha

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'grecaptchaField' => 'grecaptcha:submit_contact,score=0.7',
]);

// ...
```

Dieser Validator prüft den von Google reCAPTCHA erzeugten Token.

- Erster Parameter: Der `action`-Wert, der zugleich in der `data-action`-Eigenschaft des reCAPTCHA-Widgets gesetzt sein muss. Bei Version 3 wird exakt auf diese Übereinstimmung geprüft.
- Benannte Option `score=` (neu ab Version 2.2.23): Minimales Score als Gleitkommazahl. Standard ist `0.5`.

Voraussetzung sind die Konfigurationswerte `captcha_apikey` und `captcha_seckey` (API-Key und Secret-Key von <https://www.google.com/recaptcha/admin/create>).

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.grecaptcha.wrongCaptcha`

#### In

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'roleField' => 'in:admin,editor,viewer',
]);

// ...
```

Dieser Validator prüft, ob der Wert im Feld `roleField` einer der angegebenen Parameter ist (Vergleich als Zeichenkette).

**Wichtig**: Ein leerer Wert zählt als valider Wert. Array-Werte und `null` sind niemals gültig.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.in.notInList` (die erlaubten Werte werden in der Meldung aufgeführt)

#### Integer

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'integerField' => 'integer',
]);

// ...
```

Hier wird einfach nur geprüft, ob es sich bei dem Wert von `integerField` um eine Ganzzahl handelt.

**Wichtig**: In diesem Fall zählt ein leeres `integerField` als valider Wert. Soll ein gültiger Zahlenwert jedoch ein Pflichtfeld sein, muss zusätzlich der required-Validator verwendet werden.

Unterstützt Invertierung/Negierung durch Voranstellung von "NOT".

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'integerField' => 'NOTinteger',
]);

// ...
```

##### Fehlermeldungen

- `validation.errors.integer.mustBeInteger`

- Bei Invertierung/Negierung: `validation.errors.integer.dontBeInteger`

#### Ip

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'ipField' => 'ip',
]);

// ...
```

Dieser Validator prüft, ob es sich bei dem Wert von `ipField` um eine gültige IP-Adresse handelt (IPv4 oder IPv6).

Mithilfe eines optionalen Parameters kann auf eine bestimmte IP-Version eingeschränkt werden:

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'ipField' => 'ip:ipv4',  // nur IPv4
]);

// ...
```

Ebenso ist `'ip:ipv6'` möglich, um nur IPv6-Adressen zu akzeptieren.

**Wichtig**: Ein leerer Wert zählt als valider Wert.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.ip.noValidIp`

#### Max

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'name' => 'max:5',
]);

// ...
```

Dieser Validator prüft den Inhalt von Feld `name` auf eine maximale Größe von 5.

##### Numerische Werte

Wenn es sich bei dem Inhalt von `name` um einen numerischen Wert handelt, dann wird auch auf Basis dieses numerischen Wertes geprüft. Das heißt, dass in diesem Fall alles über dem Wert 5 zu einem Fehler führen würde.

##### Arrays

Handelt es sich um ein Array, also z.B. ein `<select>`, mit dem mehrere Werte ausgewählt werden können, dann prüft der Validator, ob maximal fünf Optionen ausgewählt wurden.

##### Zeichenketten

Soll es sich bei dem Inhalt um eine Zeichenkette handeln, so sollte der Validationsregel der Parameter `string` mitgegeben werden (`'max:5,string'`). Dieser Parameter sorgt dafür, dass auch Werte von `12345` als Zeichenkette behandelt werden, da diese normalerweise als numerischer Wert zählen würden und somit **einen** Fehler werfen würden.

**Wichtig**: Ein leerer Wert zählt als valider Wert.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.max.numeric`

- `validation.errors.max.array`

- `validation.errors.max.string`

#### Min

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'name' => 'min:5',
]);

// ...
```

Dieser Validator prüft den Inhalt von Feld `name` auf eine minimale Größe von 5.

##### Numerische Werte

Wenn es sich bei dem Inhalt von `name` um einen numerischen Wert handelt, dann wird auch auf Basis dieses numerischen Wertes geprüft. Das heißt, dass in diesem Fall alles unter dem Wert 5 zu einem Fehler führen würde.

##### Arrays

Handelt es sich um ein Array, also z.B. ein `<select>`, mit dem mehrere Werte ausgewählt werden können, dann prüft der Validator, ob mindestens fünf Optionen ausgewählt wurden.

##### Zeichenketten

Soll es sich bei dem Inhalt um eine Zeichenkette handeln, so sollte der Validationsregel der Parameter `string` mitgegeben werden (`'min:5,string'`). Dieser Parameter sorgt dafür, dass auch Werte von `1234` als Zeichenkette behandelt werden, da diese normalerweise als numerischer Wert zählen würden und somit **keinen** Fehler werfen würden.

**Wichtig**: Ein leerer Wert zählt als valider Wert.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.min.numeric`

- `validation.errors.min.array`

- `validation.errors.min.string`

#### Numeric

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'numericField' => 'required|numeric',
]);

// ...
```

Hier wird einfach nur geprüft, ob es sich bei dem Wert von `numericField` um einen numerischen Wert handelt. Numerische Werte sind alle Ganzzahlen oder auch Fließkommazahlen, also z.B. `5`, `5.5`, `2.32135`, aber **nicht** `5,5`.

**Wichtig**: In diesem Fall zählt ein leeres `numericField` als valider Wert. Soll ein gültiger Zahlenwert jedoch ein Pflichtfeld sein, muss zusätzlich der required-Validator verwendet werden.

Unterstützt Invertierung/Negierung durch Voranstellung von "NOT".

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'numericField' => 'required|NOTnumeric',
]);

// ...
```

##### Fehlermeldungen

- `validation.errors.numeric.mustBeNumeric`

- Bei Invertierung/Negierung: `validation.errors.numeric.dontBeNumeric`

#### Required

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'name' => 'required',
]);

// ...
```

Dies ist wohl der meistgenutzte Validator überhaupt. Er prüft, ob das Feld `name` ausgefüllt wurde.

Unterstützt Invertierung/Negierung durch Voranstellung von "NOT".

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'name' => 'NOTrequired',
]);

// ...
```

##### Fehlermeldungen

- `validation.errors.required.fieldIsRequired`

- Bei Invertierung/Negierung: `validation.errors.required.fieldIsNotRequired`

#### RequiredIf

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'endDate' => 'required_if:archive,1',
]);

// ...
```

Dieser Validator macht ein Feld nur dann zum Pflichtfeld, wenn der Wert eines anderen Feldes einem angegebenen Wert entspricht.

- Erster Parameter: Der Name des anderen Feldes. Für verschachtelte Felder kann die Punkt-Notation verwendet werden, z.B. `address.country`.
- Zweiter Parameter: Der Wert, bei dessen Vorhandensein das aktuelle Feld ein Pflichtfeld wird. Der Vergleich erfolgt nicht typsensitiv (`==`).

Im Beispiel muss das Feld `endDate` nur ausgefüllt werden, wenn das Feld `archive` den Wert `1` hat.

Beide Parameter sind erforderlich; fehlt einer, wird eine `InvalidArgumentException` geworfen.

Unterstützt Invertierung/Negierung durch Voranstellung von "NOT".

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'endDate' => 'NOTrequired_if:archive,1',
]);

// ...
```

##### Fehlermeldungen

- `validation.errors.required.fieldIsRequired`

- Bei Invertierung/Negierung: `validation.errors.required.fieldIsNotRequired`

#### Same

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'password' => 'required',
    'password_confirmation' => 'same:password',
]);

// ...
```

Dieser Validator prüft, ob das Feld `password_confirmation` den gleichen Wert wie das Feld `password` hat.

Standardmäßig erfolgt der Vergleich nicht typsensitiv (`==`). Mit einem zweiten Parameter wird der Vergleich typsensitiv (`===`); üblicherweise wird dafür der Wert `strict` verwendet:

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'password' => 'required',
    'password_confirmation' => 'same:password,strict',
]);

// ...
```

Bei einem typsensitiven Vergleich gelten z.B. die Zeichenkette `'1'` und die Zahl `1` als unterschiedliche Werte.

Unterstützt Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.same.fieldsDontMatch`

- Bei Invertierung/Negierung: `validation.errors.same.fieldsMatch`

#### Size

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'name' => 'size:5',
]);

// ...
```

Dieser Validator prüft den Inhalt von Feld `name` auf eine **exakte** Größe von 5.

##### Numerische Werte

Wenn es sich bei dem Inhalt von `name` um einen numerischen Wert handelt, dann wird auch auf Basis dieses numerischen Wertes geprüft. Das heißt, dass in diesem Fall alles außer dem Wert 5 zu einem Fehler führen würde.

##### Arrays

Handelt es sich um ein Array, also z.B. ein `<select>`, mit dem mehrere Werte ausgewählt werden können, dann prüft der Validator, ob exakt fünf Optionen ausgewählt wurden.

##### Zeichenketten

Soll es sich bei dem Inhalt um eine Zeichenkette handeln, so sollte der Validationsregel der Parameter `string` mitgegeben werden (`'size:5,string'`). Dieser Parameter sorgt dafür, dass auch Werte von `12345` als Zeichenkette behandelt werden, da diese normalerweise als numerischer Wert zählen würden und somit einen Fehler werfen würden.

**Wichtig**: Ein leerer Wert zählt als valider Wert.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.size.numeric`

- `validation.errors.size.array`

- `validation.errors.size.string`

#### Timezone

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'timezone' => 'timezone',
]);

// ...
```

Dieser Validator prüft, ob es sich um eine gültige Zeitzone handelt.

Standardmäßig wird auf eine aktuell gültige Zeitzone geprüft. Auf Wunsch können aus Gründen der Abwärtskompatibilität auch inzwischen nicht mehr gültige Zeitzonen akzeptiert werden.

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'timezone' => 'timezone:backwardsCompatible',
]);

// ...
```

**Wichtig**: Ein leerer Wert zählt als valider Wert.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.timezone.notAValidTimezone`

#### Unique

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'email' => 'required|unique:users',
]);

// ...
```

Dieser Validator prüft, ob der Wert des Feldes `email` bereits in der Datenbank vorhanden ist. Als ersten Parameter wird die Tabelle in der Datenbank angegeben, in diesem Fall `[prefix]_users`.

Der Vergleich erfolgt groß-/kleinschreibungunabhängig.

**Wichtig**:

- Ein leerer Wert zählt als valider Wert (es wird in diesem Fall keine Datenbankabfrage ausgeführt).
- Ein Array-Wert ist immer ungültig.
- Fehlt der Tabellenname, wird eine `InvalidArgumentException` geworfen.

Unterstützt Invertierung/Negierung durch Voranstellung von "NOT".

##### Andere Spalte in der Datenbank

Normalerweise wird davon ausgegangen, dass die Spalte den gleichen Namen hat, wie das Formularfeld, also in diesem Fall `email`. Sollte dies einmal nicht der Fall sein, kann ein weiterer Parameter mit dem Namen der Spalte angefügt werden.

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'email' => 'required|unique:users,emailaddress',
]);

// ...
```

In diesem Fall würde nun geprüft werden, ob der Inhalt des Feldes `email` bereits irgendwo in der Tabelle `[prefix]_users` in der Spalte `emailaddress` vorhanden ist.

##### Einen Datensatz von der Überprüfung ausnehmen

Ein weiteres Szenario ist das Bearbeiten eines bestehenden Datensatzes. Wendet man in diesem Fall den unique-Validator an, bekommt man zwangsweise einen Fehler, da sich die E-Mail-Adresse bereits in der Datenbank befindet.

Da man den Datensatz lediglich verändern will und keinen weiteren mit diesem Wert hinzufügen will, kann man einen weiteren Parameter anhängen, der einen bestimmten Datensatz von der Überprüfung ausnimmt.

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'email' => 'required|unique:users,emailaddress,1',
]);

// ...
```

In diesem Fall würde nun der Datensatz mit der Id 1 nicht überprüft. Wäre also die `emailaddress` des Datensatzes mit der Id 1 die gleiche, wie im Feld `email`, würde es keinen Fehler geben, da dieser Datensatz eine Ausnahme bildet.

Handelt es sich bei dem Feld, das eine Ausnahme angeben soll, nicht um die Spalte `id`, kann mit einem weiteren Parameter auch dieser Wert überschrieben werden.

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'email' => 'required|unique:users,emailaddress,1,user_id',
]);

// ...
```

So würde nun der Datensatz mit der `user_id`=`1` nicht in die Überprüfung einfließen.

##### Fehlermeldungen

- `validation.errors.unique.valueExists`

- Bei Invertierung/Negierung: `validation.errors.unique.valueNotExists`

#### Url

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'homepage' => 'required|url',
]);

// ...
```

Hier wird einfach nur geprüft, ob es sich bei dem Wert von `homepage` um eine gültige URL handelt.

**Wichtig**: In diesem Fall zählt ein leeres `homepage` Feld als valider Wert. Soll eine gültige Homepage jedoch ein Pflichtfeld sein, muss zusätzlich der required-Validator verwendet werden.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.url.noValidUrl`

#### Uuid

```
<?php
// ...

$validation = Validation::create($this->getRequest()->getPost(), [
    'uuidField' => 'uuid',
]);

// ...
```

Dieser Validator prüft, ob der Wert eine nach RFC 4122 gültige UUID (Version 1–5) ist. Umgebende geschweifte Klammern (`{…}`) werden toleriert, die Hexadezimalziffern dürfen klein- oder großgeschrieben sein.

Beispiel: `3f34c17c-4b6a-4f5c-9a3e-1b2c3d4e5f60`

**Wichtig**: Ein leerer Wert zählt als valider Wert. Werte, die keine Zeichenketten sind (z.B. Zahlen oder Arrays), sind ungültig.

Unterstützt keine Invertierung/Negierung durch Voranstellung von "NOT".

##### Fehlermeldungen

- `validation.errors.uuid.noValidUuid`

### Eigene Validatoren

Eigene Validatoren können ganz einfach erstellt werden. Zunächst müssen sie jedoch von `\Ilch\Validation\Validators\Base` erben und anschließend über `Validation::addValidator()` registriert werden:

```
<?php
    //...

    Validation::addValidator('meinvibrator', 'Modules\Example\Validation\MyValidator');

    //...
```

Als ersten Parameter wird der Alias angegeben, unter dem der Validator in den Regeln verfügbar ist, als zweiten Parameter der Name der Validator-Klasse (oder ein Closure). Ist der Alias bereits belegt, wird eine `InvalidArgumentException` geworfen.

Als Beispiel, wie ein Validator mindestens aufgebaut sein muss, dient der Integer-Validator:

```
<?php
/**
 * @copyright Ilch 2.0
 */

namespace Ilch\Validation\Validators;

/**
 * Integer validation class.
 */
class Integer extends Base
{
    /**
     * Default error key for this validator.
     *
     * @var string
     */
    protected $errorKey = 'validation.errors.integer.mustBeInteger';

    /**
     * Runs the validation.
     *
     * @return self
     */
    public function run(): self
    {
        $this->setIsValid($this->getValue() === '' || filter_var($this->getValue(), FILTER_VALIDATE_INT) !== false);

        return $this;
    }
}
```

Im Einzelnen:

```
protected $errorKey = 'validation.errors.integer.mustBeInteger';
```

Hier muss ein gültiger Übersetzungsschlüssel eingetragen werden. Dieser dient als Standardfehlermeldung, wenn keine andere Fehlermeldung gesetzt wird. Dies kann nämlich mit `$this->setErrorKey('new.validation.error.translation.key')` überall in der Validatorklasse überschrieben werden.

Die Validationklasse ruft immer nur die `run()`-Methode des Validators auf. Sie muss immer die aktuelle Validatorinstanz (`$this`) zurückgeben.

#### Invertierung (NOT-Präfix) unterstützen

Standardmäßig unterstützt ein Validator keine Negierung. Soll der Validator mit `NOT` negiert werden können, muss das Flag `$hasInvertLogic` gesetzt und ein invertierter Übersetzungsschlüssel als `$invertErrorKey` definiert werden:

```
protected $hasInvertLogic = true;
protected $invertErrorKey = 'validation.errors.integer.dontBeInteger';
```

Ist `$hasInvertLogic` nicht gesetzt, wirft das `NOT`-Präfix eine `InvalidArgumentException`.

#### Mindestanzahl an Parametern

Erfordert der Validator zwingend eine bestimmte Anzahl an Parametern, kann diese über `$minParams` definiert werden:

```
protected $minParams = 1;
```

Werden weniger Parameter übergeben, wird eine `InvalidArgumentException` geworfen.

#### Inhalte bekommen

```
<?php
    //...

    $this->getField(); // Das Feld, das durch den Validator geprüft wird
    $this->getValue(); // Gibt den Wert des zu prüfenden Feldes zurück
    $this->getInput(); // Gibt ein Array mit allen der Validation gegebenen Inhalten zurück ($this->getRequest()->getPost())
    $this->getParameters(); // Gibt ein Array mit allen Parametern des Validators zurück
    $this->getParameter($n); // Gibt den Paramter '$n' zurück, wenn dieser nicht existiert, wird null zurückgegeben. (z.B. 0, 1, 2, 3)

    //...
```

#### Ergebnis setzen

Das Ergebnis der Validation wird immer mit `$this->setIsValid(true) // or false` gesetzt.

#### Weitere Parameter für die Übersetzung übergeben

Manchmal möchte man der Übersetzung noch weitere Parameter übergeben, dies ist z.B. der Fall, wenn man etwas auf eine bestimmte Länge prüft und in der Fehlermeldung die notwendige Länge angeben möchte (`Feld muss mindestens 10 Zeichen lang sein, nicht 5.`). Dies geschieht mit `$this->setErrorParameters([10, 5])`.

Es muss **immer** ein Array an die Methode `setErrorParameters` übergeben werden.

### Feldnamenübersetzung überschreiben

Stimmen Feldnamen und Übersetzungsschlüssel nicht überein, können die Übersetzungsschlüssel auch überschrieben werden.

```
<?php
    //...
        Validation::setCustomFieldAliases([
            'homepage' => 'page',
        ]);
    //...
```

Wichtig ist, dass dies vor dem Erstellen der Validation (`Validation::create()`) ausgeführt werden muss. In diesem Fall wird der Übersetzungsschlüssel des Feldes `homepage` von `homepage` auf `page` geändert.

### Fehlermeldungen überschreiben

Alle Fehlermeldungen können durch eigene Fehlermeldungen ersetzt werden.

```
<?php
    //...
        Validation::setCustomErrorKeys([
            'name' => [
                'required' => [
                    'validation.errors.required.fieldIsRequired' => 'guestbook.custom.error',
                ],
                'min' => [
                    'validation.errors.min.string' => 'another.custom.error',
                ],
            ],
        ]);
    //...
```

In diesem Fall werden nur beim Feld `name` die Fehlermeldungen `validation.errors.required.fieldIsRequired` des `required`-Validators sowie `validation.errors.min.string` des `min`-Validators überschrieben.

Die möglichen Fehlermeldungen können aus den entsprechenden Absätzen über die einzelnen Validatoren entnommen werden.

### Auto-Ausführung

Standardmäßig werden die Validatoren direkt beim Erstellen der Validation (`Validation::create()`) ausgeführt. Möchte man den Zeitpunkt der Ausführung selbst steuern, kann die automatische Ausführung vorher deaktiviert werden:

```
<?php
    Validation::setAutoRun(false);
```

Die Validierung wird in diesem Fall manuell gestartet:

```
<?php
    $validation = Validation::create($this->getRequest()->getPost(), [
        'name' => 'required',
    ]);

    // ...

    $validation->run();
```

### BreakChain

Standardmäßig werden bei einem fehlschlagenden Parametersatz die restlichen Parametersätze desselben Validators übersprungen; die übrigen Validatoren des Feldes (und der weiteren Felder) werden dennoch ausgeführt.

Möchte man dieses Verhalten überschreiben, kann vor Ausführung der Validation (`Validation::create()`), breakChain deaktiviert werden.

```
<?php
    Validation::setBreakChain(false);
```

Dokumentation für **ilch 2** \| Content-Management-System \| Copyright © 2004-2026 by [ilch.de](https://www.ilch.de/)
