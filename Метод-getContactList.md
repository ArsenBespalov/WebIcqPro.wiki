```
array getContactList()
```

Получает лист контактов с сервера. Возвращает массив контактов.

> Функция вернет список контактов только после прочтения, если вернулся пустой массив значит еще не получен список с сервера. В WIP >= 1.4.2b в методе Метод readMessage type contactlist сообщает что произошли изменения списка контактов.

```
<?php

    include('WebIcqPro.class.php');

    

    $icq = new WebIcqPro();



    $icq->connect('111111', 'password') or die($icq->error);



    while($icq->isConnected()) {

        // вычитываем системные сообщения.

        $msg = $icq->readMessage();

        if($msg === false) {

            $list = $icq->getContactList();

            var_dump($list);

        }

    }

    else

    {

        echo $icq->error;

    }
```