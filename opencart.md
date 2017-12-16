## Fatal error: Call to undefined function DB\mysql_error()

После некоторого времени вылезла ошибка:

```
Warning: mysqli::mysqli(): (HY000/2002): Connection refused in /var/www/html/system/library/db/mysqli.php on line 7
Fatal error: Call to undefined function DB\mysql_error() in /var/www/html/system/library/db/mysqli.php on line 10
```

Скорее всего это происходит из-за zombie-контейнера mysql. лечится перезапуском docker-engine и проекта через dcoker-compose


## ERR_TOO_MANY_REDIRECTS

Выключить в cloudflare кеширующий прокси