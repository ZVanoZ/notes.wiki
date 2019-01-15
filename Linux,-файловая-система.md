`cd /var/www/`

Рекурсивно сменить владельца и группу для директории "site.local"

`sudo chown -R ivan:ivan site.local`

Рекурсивно выдать полные права на директорию "site.local" (1+2+4=7 << 1 - запуск, 2 - изменение, 4 - чтение)



`sudo chmod -R 777 site.local`
