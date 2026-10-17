## E-Mail-Sperrliste
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis</u></summary>
<ul>
  <li><a href="#e-mail-sperrliste">E-Mail-Sperrliste</a>
    <ul>
      <li><a href="#beispiele">Beispiele</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

Im Admincenter unter „Einstellungen" und dort unter „Mail-Einstellungen" können E-Mail-Adressen oder Domains in einer Sperrliste eingetragen werden.

Es wird empfohlen, Einträge wie `@domain.de`, `mustermann@` oder `mustermann@domain.de` (die E-Mail-Adresse explizit angeben) vorzunehmen. Es wird pro Zeile ein Eintrag vorgenommen.

![emailblacklist](https://www.ilch.de/include/downs/downloads/IMG_WIKI_GITHUB/email/emailblacklist.png)

### Beispiele

Eintrag in der E-Mail-Sperrliste | E-Mail-Adresse | Status dieser E-Mail-Adresse
----- | ----- | -----
`@domain.de` | `mustermann@domain.de` | E-Mail-Adresse ist **gesperrt**
`mustermann@domain.de` | `mustermann@domain.de` | E-Mail-Adresse ist **gesperrt**
`mustermann@` | `mustermann@domain.de` | E-Mail-Adresse ist **gesperrt**
`mustermann@domain.de` | `musterfrau@domain.de` | E-Mail-Adresse ist **nicht gesperrt**