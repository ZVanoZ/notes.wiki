Установить утилите zdpack атрибут "запускаемый"

`$ cd /usr/local/bin/`

`$ sudo chmod 775 zdpack`

`$ ll`

`-rwxrwxr-x  1 root root  4879317 июл 15 15:56 zdpack*`


***

`cd /var/www/`

Рекурсивно сменить владельца и группу для директории "site.local"

`sudo chown -R ivan:ivan site.local`

Рекурсивно выдать полные права на директорию "site.local" (1+2+4=7 << 1 - запуск, 2 - изменение, 4 - чтение). По разрядам: 1я цифра - владелец, 2я - группа владельцев, 3я - другие.

`sudo chmod -R 777 site.local`
