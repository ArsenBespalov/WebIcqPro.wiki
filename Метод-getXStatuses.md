```
array getXStatuses()
```

Возвращает массив доступных X статусов.

###### Пример:
```php
$icq = new WebIcqPro();
$xstats = $icq->getXStatuses();
var_dump($xstats);
```