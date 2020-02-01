## Mitarbeiten und Versionierung
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#mitarbeiten-und-versionierung">Mitarbeiten und Versionierung</a>
    <ul>
      <li><a href="#forken-vom-orginal-repository">Forken vom Orginal Repository</a></li>
      <li><a href="#%C3%84nderungen--aktualisieren">Änderungen / Aktualisieren</a></li>
      <li><a href="#n%C3%BCtzliche-tools">Nützliche Tools</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

### Forken vom Orginal Repository
1. Forke über GitHub das Orginal Repository unter "https://github.com/IlchCMS/Ilch-2.0"
2. Klone dein geforktes Repository mittels:<br>
`git clone {your ssh clone path}`
3. Erstelle einen pull request, sobald du deine Änderungen in deinen Klon hochgeladen(gepusht) hast.

### Anpassungen / Aktualisieren
1. Commite deine Änderungen mittels:<br>
`git commit . -m "commitmsg"`
2. Erstelle einen Remote:<br>
`git remote add ilchorig git@github.com:IlchCMS/Ilch-2.0.git`
3. Pull von dem Remote:<br>
`git pull ilchorig master`

### Nützliche Tools
1. Windows GitHub (http://windows.github.com)
2. mergetool (http://git-scm.com/docs/git-mergetool)