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

* https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-12-extended-coding-style-guide.md
* **Veraltet:** https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md

Siehe auch: https://github.com/IlchCMS/Ilch-2.0/blob/master/CONTRIBUTING.md

### Beispiel:
```php
/**
 * Test Function.
 *
 * @param string $pageKey
 * @return bool
 * @since 2.1.99
 */
public function testAction($pageKey)
{
    if ($a === $b) {
        echo 'test';
    }

    $test = [
        'test' => 123,
    ];

    $pageMapper = new Page_PageMapper();
    $pageKey = $this->getRequest()->getParam('page');
    $page = $pageMapper->getPageByKey($pageKey);

    return true;  
}
```