## EmailBlacklist
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#emailblacklist">EmailBlacklist</a></li>
</ul>
<hr>
</details>

_isEmailOnBlacklist() verfügbar ab Ilch 2.1.10._

Im Admincenter können E-Mail-Adressen oder auch Domains in einer Sperrliste eingetragen werden. Mit isEmailOnBlacklist() kann abfragt werden ob eine E-Mail-Adresse oder Domain in dieser Liste eingetragen wurde.

```php
$emailOnBlacklist = isEmailOnBlacklist($this->getRequest()->getPost('email'));
```

Beim Aufruf der Funktion gibt man dieser eine E-Mail-Adresse als Argument mit. Der Rückgabewert hat den Datentyp boolean (True/False). True wird zurückgegeben, wenn die E-Mail-Adresse auf der Sperrliste ist - andernfalls false.

Eine E-Mail-Adresse kann gesperrt sein, wenn entweder die E-Mail-Adresse explizit eingetragen wurde oder dessen Domain.

**Beispiele:**
> Eintrag in der Sperrliste lautet "<i></i>@domain.de".<br>
> E-Mail-Adresse lautet "mustermann<i></i>@domain.de".<br>
> isEmailOnBlacklist() gibt in diesem Fall true zurück - die E-Mail-Adresse ist gesperrt.

> Eintrag in der Sperrliste lautet "mustermann<i></i>@".<br>
> E-Mail-Adresse lautet "mustermann<i></i>@domain.de".<br>
> isEmailOnBlacklist() gibt in diesem Fall true zurück.

> Eintrag in der Sperrliste lautet "mustermann<i></i>@domain.de".<br>
> E-Mail-Adresse lautet "musterfrau<i></i>@domain.de".<br>
> isEmailOnBlacklist() gibt in diesem Fall false zurück.
