```
void disconnect()
```

Закрывает соединение с удаленным сервером.

###### Пример:
```php
$icq = new WebIcqPro();
$icq->connect('111111', 'password') or die($icq->error);
$icq->disconnect();
```

