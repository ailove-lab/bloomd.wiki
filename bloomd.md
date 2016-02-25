### Настройки 

```
[bloomd]
tcp_port = 8673
data_dir = ./db
log_level = INFO
flush_interval = 3000
workers = 24
in_memory = 1
initial_capacity = 50000
default_probability = 0.01
```

### Запуск

`./bloomd -f bloomd.cfg`

### Тестовый дамп

|Параметр |Значение      |
|---------|--------------|
|Размер   | 2.1G         |
|Ключей   | 28.3М        |
|Сегментов| 880          |

## Нагрузочное тестирование

### Тестовая система

```
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                24
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 44
Stepping:              2
CPU MHz:               2800.237
BogoMIPS:              5599.86
Virtualization:        VT-x
```

## Показатели 

|Действие |Значение                 |
|---------|-------------------------|
|everse   | 6с (из кеша)<br>4.7М/с  |
|Загрузка | 124с<br>0.22M/с         |
|Выгрузка | 9998 - 24465с<br>3 - 6ч<br>3 - 1К/с :(  |

## Общие показатели

| Параметр | Значение |
|----------|----------|
|Общий объём | 220Г |
|Ключей | 3*10<sup>9</sup> |
|Объём в lzo | 900Г |
|Объём фильтров | 22Г |
|Сжатие | ~90% |

## Cheatsheet

### Подключение

`nc localhost 8673`

### [[Выворачивание|Преобразование данных]] дампа

`./everser ../data/p1 > ../data/p1.reversed`

### Загрузка дампа в bloomd

```
cat ../data/p1.bloomd | \
nc -q 3 localhost 8673
```

### Восстановление значений

```
cat ../data/p1.keys    | \
sed 's/^/g /'          | \
nc -q 1 localhost 8673 | \
grep -v Done           > \
../data/p1.restored
```

> В bloomd при загрузке и восстановлении значений нагружен только 1 тред из 24, очевидно работает только 1 worker, остальные ждут новых подключений
