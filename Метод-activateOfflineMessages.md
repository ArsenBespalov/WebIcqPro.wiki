```
boolean activateOfflineMessages([string $uin])
```

Активирует возможность получения сообщение посланных вам во время offline. После активации, offline сообщения будут доступны как простые сообщения. Метод используется после установления соединения методом [[connect|Метод-connect]].

`$uin` - ваш UIN для версии >= 1.3b не обязателен.

###### Пример:
```php
$icq = new WebIcqPro();
$icq->connect('111111', 'password') or die($icq->error);
$icq->activateOfflineMessages('111111');

while($icq->isConnected) {
    $msg = $icq->readMessage();

    if($msg) {
        // do something
    }
    else {
        $icq->disconect();
    }
}
```