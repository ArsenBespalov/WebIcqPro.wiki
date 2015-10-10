```
mixed sendMessage( string $uin, string $message)
```

Отравляет сообщение `$message` на указанный номер `$uin`. Возвращает ID сообщения при успешной отправке(WIP >= 1.4.2b), TRUE(WIP < 1.4.2b) и FALSE в другом случае. 

> ID нужен для проверки дошло ли сообщение до сервера. См. Метод [[readMessage type accepted|Метод-readMessage]]

###### Пример:
```php
$icq = new WebIcqPro();
$icq->connect('111111', 'password') or die($icq->error);

if($icq->sendMessage('22-22-22', 'Hello world!!!')) {
    echo "Message send";
}
else {
    echo $icq->error;
}
```