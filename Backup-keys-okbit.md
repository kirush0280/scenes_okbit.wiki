Создаем временную папку: 
```
mkdir /var/www/tmp
```
Создаем скрипт **/var/www/okbit.sh**:
```
#!/bin/bash
sudo mysqldump -u root -pВАШ_ПАРОЛЬ_ОТ_MYSQL db_terminal -t event > /var/www/tmp/event.sql
date=$(/bin/date '+%d-%m-%Y %H:%M:%S')
echo $date >> /var/www/okbit_key.log
cat /var/www/tmp/event.sql | grep INSERT >> /var/www/okbit_key.log
```
не забываем дать права на исполнение:
```
chmod +x /var/www/okbit.sh
```
Для ротации логов создаем файл **/etc/logrotate.d/okbit_key.conf**:
```
/var/www/okbit_key.log {
        daily
        rotate 10
        compress
}
```
Добавляем в cron (у меня стоит каждую минуту) **/var/spool/cron/crontabs/root**:
```
* * * * * /var/www/okbit.sh
```