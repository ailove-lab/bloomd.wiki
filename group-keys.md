Утилита группирующая строки из pipe (ключи) в группы по `N` элементов с префиксом `g|get`.
Применяется для формирования bulk запросов в bloomd

## Компиляция

```
clang -Wall -Ofast -o group-keys group-keys.c dstr.c
```

## Использование

```
group-keys 1000 < data.keys | nc -q 1 localtost 8673
```

```
lzop -dc part-00001.lzo \
| cut -d '   ' -f1 \
| head -100 \
|./group-keys 3 \
| nc -q 1 localhost 8673
```