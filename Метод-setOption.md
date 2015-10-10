```
boolean setOption( string $name, mixed $value)
```

Устанавливает **дополнительные** настройки:
- `MessageType` - rtf (по умолчанию), plain_text (offline message)
- `MessageCapabilities` - utf, rtf
- `UserAgent` - miranda, sim, trillian, licq, kopete, micq, andrq, randq, mchat, jimm, macicq, icqlite
- `Server` - login.icq.com:5190
- `ServerPort` - 5190, 80, 8080
- `Timeout` - время ожидания сообщения от сервера в секундах.

> Не меняйте настройки, если не знаете что делаете. Все будет работать и при настройках по умолчанию.

###### Пример:
```php
$icq = new WebIcqPro();
$icq->connect('111111', 'password') or die($icq->error);
$icq->setOption('UserAgent', 'miranda');

if($icq->sendMessage('22-22-22', 'Hello world!!!')) {
    echo "Message send";
}
else {
    echo $icq->error;
}
```