```
int getShortInfo( string $uin)
```

Отправляет запрос о пользователе на сервер. Возвращает ID запроса или FALSE если запрос не удалось отправить. Ответ на запрос будет доступен как простое сообщение через метод readMessage но будет отличаться по структуре, type=shortinfo WIP >= 1.4.2b.

###### Пример:
```php
$icq = new WebIcqPro();
$icq->connect('111111', 'password') or die($icq->error);
$id = $icq->getShortInfo('22-22-22');

if($id !== false) {
    while($icq->isConnected()) {
        $msg = $icq->readMessage();

        if(isset($msq['id'])) {
            var_dump($msg);
        }
    }
}
else {
    echo $icq->error;
}
```