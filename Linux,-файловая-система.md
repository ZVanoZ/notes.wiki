
***

Установить утилите zdpack атрибут "запускаемый"

`$ cd /usr/local/bin/`

`$ sudo chmod 775 zdpack`

`$ ll`

`-rwxrwxr-x  1 root root  4879317 июл 15 15:56 zdpack*`


***

Рекурсивно сменить владельца и группу для директории "site.local"

`$ cd /var/www/`

`$ sudo chown -R ivan:ivan site.local`

***

Рекурсивно выдать полные права на директорию "site.local" (1+2+4=7 << 1 - запуск, 2 - изменение, 4 - чтение). По разрядам: 1я цифра - владелец, 2я - группа владельцев, 3я - другие.

`$ cd /var/www/`

`$ sudo chmod -R 777 site.local`

***

Создать три каталога ["branches", "tags", "trunk"]

`$ mkdir branches tags trunk`

***

Переместить все файлы кроме "trunk" в директорию "trunk"

`$ mv !(trunk) trunk/`

***