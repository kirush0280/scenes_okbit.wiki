Создаем скрипт /var/www/okbit.sh, не забываем дать права на исполнение:
`chmod +x /var/www/okbit.sh`
Создаем временную папку: 
`mkdir /var/www/tmp`

`#!/bin/bash`
`sudo mysqldump -u root -p**ВАШ_ПАРОЛЬ_ОТ_MYSQL** db_terminal -t event > /var/www/tmp/event.sql`
`date=$(/bin/date '+%d-%m-%Y %H:%M:%S')`
`echo $date >> /var/www/okbit_key.log`
`cat /var/www/tmp/event.sql | grep INSERT >> /var/www/okbit_key.log`
--------------
Для ротации логов создаем файл /etc/logrotate.d/okbit_key.conf:
`/var/www/okbit_key.log {`
        `daily`
        `rotate 10`
        `compress`
`}`
--------------
Добавляем в cron (у меня стоит 1 раз в минуту):
