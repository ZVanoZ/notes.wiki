Команда strace позволяет мониторить деятельность указанного процесса.

Например, следующий вызов показывает поиск файла "HeadStyle.php" в несколькольких директориях

**sudo strace -p 10627**

***
...

getrusage(RUSAGE_SELF, {ru_utime={3, 553764}, ru_stime={1, 526320}, ...}) = 0

access("/var/www/mySite.local/application/modules/msg/views/helpers/HeadStyle.php", R_OK) = -1 ENOENT (No such file or directory)

...

access("Zend/View/Helper/HeadStyle.php", R_OK) = -1 ENOENT (No such file or directory)

access("/usr/share/php/Zend/View/Helper/HeadStyle.php", R_OK) = -1 ENOENT (No such file or directory)

access("/var/www/libs/ZendFramework-1.11.11/Zend/View/Helper/HeadStyle.php", R_OK) = 0

...

***
