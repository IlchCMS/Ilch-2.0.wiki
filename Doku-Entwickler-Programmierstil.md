## Programmierstil
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis<u></summary>
<ul>
  <li><a href="#programmierstil">Programmierstil</a>
    <ul>
      <li><a href="#beispiel">Beispiel</a></li>
    </ul>
  </li>
</ul>
<hr>
</details>

* https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md
* https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-12-extended-coding-style-guide.md

### Beispiel:
```php
public function showAction()
{
    if ($a === $b) {
        echo 'test';
    }

    $test = array (
        'test' => 123,
    );

    $pageMapper = new Page_PageMapper();
    $pageKey = $this->getRequest()->getParam('page');
    $page = $pageMapper->getPageByKey($pageKey);

    return;  
}
```