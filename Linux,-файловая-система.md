
***

Рекурсивно удаляет все файлы и каталоги внутри папки "backend/data/sessions/"

-v (--verbose) отладочная информация в консоль; -r (-R, --recursive) рекурсивно; -i prompt before every removal; -f (--force) ignore nonexistent files and arguments, never prompt


`$ rm -vrif backend/data/sessions/*`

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

Создать "мягкую ссылку".  Ссылка является аналогом ярлыка в Windows.

Создаем ссылку с именем "Android" в домашней директории, а источник это папка ".../link.home/Android/".

`$ ln -s /media/ivan/myDisk/links/link.home/Android/ ~/Android`

Создаем линк на приложение. Важно указывать полный путь чтобы корректно работал переход (иначе ссылка скорее всего будет нерабочей).

`$ ln -s /media/ivan/myDisk/links/link.opt/eclipse/ /opt/eclipse`

***