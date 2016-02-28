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

##  Чтениея 0.1M ключей - 1.3с

0.1M keys - **79K krps**

```
PROC: 24
//// LOADING ////
4 ms
//// MAP ////
53 ms
//// REDUCE ////
1 ms
//// INDEXING ////
Allocate filters
Created 779 bloom filters
9 ms
Filling filters
65 ms
//// TEST ////
Loading keys 1 ms
Vectorize keys 6 ms
seg_bloom: [0..1024) 779
Init storage for 100000 keys 1 ms
Restore 100000 keys 1300 ms
Cleanup 7 ms
//// CLEANUP ////
Free blooms
Free integral seg counter
Free seg_keys[] and seg_cnts[]
7 ms
```

## Чтение 28М ключей - 580с

28M keys - **49K krps**

```
PROC: 24
//// LOADING ////
1258 ms
//// MAP ////
2371 ms
//// REDUCE ////
3 ms
//// INDEXING ////
Allocate filters
Created 880 bloom filters
26 ms
Filling filters
24484 ms
//// TEST ////
Loading keys 400 ms
Vectorize keys 1793 ms
seg_bloom: [0..2048) 880
Init storage for 28389029 keys 321 ms
Restore 28389029 keys 580317 ms
Cleanup 2673 ms
//// CLEANUP ////
Free blooms
Free integral seg counter
Free seg_keys[] and seg_cnts[]
2177 ms
```

## Оценка хранения данных

**2.1G -> 0.18G**

### 1 Дамп

| Параметр | Значение |
|----------|----------|
| Размер исходного дампа | 2.1G |
| Погрешность bloom | 0.01 (1%) |
| Ко-во ключей | 28.4 * 10<sup>6</sup> |
| Средние ко-во сегментов/ключ | ~5.4 |
| Ко-во записей в bloom фильтры |5.4 * 28.4 * 10<sup>6</sup>  = 0.153 * 10<sup>9</sup> |
| Ko-во бит на запись в фильтре| ~10 |
| Ko-вo байт на bloom фильтры | 1.534 / 8 * 10<sup>9</sup> = **0.18G** (8.6%)

### Полный сет 109 дампов / ~3 * 10<sup>9</sup> ключей

Объём взят из расчета 12 * 10<sup>9</sup> блум записей на 3 * 10<sup>9</sup> ключей.

|Погрешность     | bpe  | Объём фильтров [G]|
|----------------|------|-----|
|10<sup> -2</sup> (1%)   |  9.6 | 13.4|
|10<sup> -3</sup> (0.1%) | 14.4 | 20.1|
|10<sup> -4</sup> (0.01%)| 19.2 | 26.8|
|10<sup> -5</sup>| 24.0 | 33.5|
|10<sup> -6</sup>| 28.8 | 40.2|
|10<sup> -7</sup>| 33.5 | 46.9|
|10<sup> -8</sup>| 38.3 | 53.6|
|10<sup> -9</sup>| 43.1 | 60.3|
|10<sup>-10</sup>| 47.9 | 67.0|
|10<sup>-11</sup>| 52.7 | 73.6|
|10<sup>-12</sup>| 57.5 | 80.3|
|10<sup>-13</sup>| 62.3 | 87.0|

bpe - bits per entry 