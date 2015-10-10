```
boolean setXStatus([string $xstatus])
```

Устанавливает X статус клиента:

- Angry
- Taking a bath
- Tired
- Party
- Drinking beer
- Thinking
- Eating
- Watching TV
- Meeting
- Coffee
- Listening to music
- Business
- Shooting
- Having fun
- On the phone
- Gaming
- Studying
- Shopping
- Feeling sick
- Sleeping
- Surfing
- Browsing
- Working
- Typing
- Picnic
- Cooking
- Smoking
- I'm high
- On WC
- To be or not to be
- Watching pro7 on TV
- Love

Если статус не указан, убирает X статус.

###### Пример:
```php
$icq = new WebIcqPro();
$icq->connect('111111', 'password') or die($icq->error);
$xstats = $icq->getXStatuses();
$icq->setXStatus($xstats[0]);
$icq->setOption('UserAgent', 'miranda');

if($icq->sendMessage('22-22-22', 'Hello world!!!')) {
    echo "Message send";
}
else {
    echo $icq->error;
}
```