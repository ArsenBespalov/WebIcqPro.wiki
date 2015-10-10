```
boolean connect( string $uin, string $pass)
```

Устанавливает соединение с ICQ сервером используя метод MD5 авторизации, инициирует последовательность команд входа.

###### Пример:
```php
$icq = new WebIcqPro();
$icq->connect('111111', 'password') or die($icq->error);
```