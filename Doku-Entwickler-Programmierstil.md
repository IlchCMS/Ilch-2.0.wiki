## Programmierstil
* https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md
* https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-12-extended-coding-style-guide.md

#### Beispiel:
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