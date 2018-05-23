***

[Обновление ядра Linux до новой версии](https://losst.ru/obnovlenie-yadra-linux-do-4-4)

Определяем свою версию Linux
`uname -r`

> 4.6.7-040607-generic

Идем на [сайт с ядрами](http://kernel.ubuntu.com/~kernel-ppa/mainline/).
Чтобы определиться, что качать, смотрим что у нас уже установлено:

`dpkg -l | grep linux-image`

> rc  linux-image-4.4.0-116-generic                               4.4.0-116.140                                            amd64        Linux kernel image for version 4.4.0 on 64 bit x86 SMP

Видим amd64, его и качаем.

Качаем нужные файлы и ложим отдельно в любую директорию, например у меня:
> v4.6.7 mainline build
>
> Build for amd64 succeeded (see BUILD.LOG.amd64):
>
>   linux-headers-4.6.7-040607_4.6.7-040607.201608160432_all.deb
>
>   linux-headers-4.6.7-040607-generic_4.6.7-040607.201608160432_amd64.deb
>
>   linux-image-4.6.7-040607-generic_4.6.7-040607.201608160432_amd64.deb

Заходим терминалом во временную папку со скачанными файлами:

`dpkg -i *.deb`

`sudo update-grub`

Перегружаемся и пользуемся. Если Linux перестал работать или работает нестабильно, то выбираем в меню перед загрузкой ОС старое ядро.

Удалить можно через Synaptic либо dpkg

Сначала смотрим как называются паркеты.

`dpkg-query -l | grep "4.6.7"`

>ii  linux-headers-4.6.7-040607                                  4.6.7-040607.201608160432                                all          Header files related to Linux kernel version 4.6.7
>
> ii  linux-headers-4.6.7-040607-generic                          4.6.7-040607.201608160432                                amd64        Linux kernel headers for version 4.6.7 on 64 bit x86 SMP
>
> ii  linux-image-4.6.7-040607-generic                            4.6.7-040607.201608160432                                amd64        Linux kernel image for version 4.6.7 on 64 bit x86 SMP

Затем удаляем (не проверял). Встречается упоминание, что порядок удаляемых пакетов имеет значение.

`dpkg -r linux-headers-4.6.7-040607 linux-headers-4.6.7-040607-generic linux-image-4.6.7-040607-generic`

`sudo update-grub`

***
