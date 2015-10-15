@kctier ты, кстати, проверяльщик делал?

kctier 00:49
какой из них?

egorpuzyrev 00:55
на уникальность

kctier 00:50
таки да
ток его надо слегка допилить
https://github.com/aq1/WillBeams/tree/master/pipeline/unicheck

по образу и подобию md5 можно добавить своё
https://github.com/aq1/WillBeams/blob/master/pipeline/unicheck/md5.py

всего три функции

вот так юзать
https://github.com/aq1/WillBeams/blob/master/pipeline/downloader.py#L35

причём точно так же его юзать можно и в парсере.
без вызова md5_compute_key.
потому что md5 уже готов.

допил нужен совершенно идиотский. дело в том что в kvstorage пишется тупо значение md5, а должно 'md5:value'
чтобы разнородные ключи не пересекались никак.

вот здесь можно добавить ещё разных типов kvstorage
https://github.com/aq1/WillBeams/tree/master/pipeline/kvstorage

egorpuzyrev 01:00
у тебя всё в кучу в kvstorage что ли?

kctier 00:54
выбор конкретного стораджа делается через dependency injection тут
https://github.com/aq1/WillBeams/blob/master/unicheck.py

все настройки берутся отсюда
https://github.com/aq1/WillBeams/blob/master/pipeline/config.py

egorpuzyrev 01:01
а если понадобится много записей добавить через put?

kctier 00:56
по сути у нас запускаются отдельные процессы

```
python downloader.py
python unicheck.py
```

добавить нужно

```
python webserver.py
python sosach_parser.py
python <another_board>_parser.py
etc
```

ну вот батчинг тоже пока что TODO

Ещё один TODO: если у нас завалилось скачивание, с большой вероятностью оно будет заваливаться и дальше. То есть нужно убрать acknowledge очереди. Взяли задание на скачку, и хоть справились, хоть свалились, это задание уже никому не попадётся.