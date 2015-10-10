```
boolean isConnected()
```

Проверяет установлено ли соединение с удаленным сервером.

###### Пример:
```php
$icq = new WebIcqPro();
$icq->connect('111111', 'password') or die($icq->error);

while ($icq->isConnected()) {
    $msg = $icq->readMessage();
}
```