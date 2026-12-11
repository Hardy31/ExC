# Что находится в каких заголовочных файлах (C)

Шпаргалка: какой стандартный заголовок подключать ради конкретных функций, типов и макросов, которые встречаются в задачах `03_*`–`08_*`.

> Если объявление не подключено, компилятор C99+ выдаёт `implicit declaration of function`, а с `-Werror` это **ошибка сборки**. Поэтому «не собирается — забыл `#include`» — самая частая причина.

---

## 1. Быстрая таблица: символ → заголовок

| Заголовок | Что оттуда берём |
|-----------|------------------|
| `<stdio.h>` | `printf`, `scanf`, `fgets`, `fputs`, `fgetc`, `fputc`, `getchar`, `putchar`, `fopen`, `fclose`, `fread`, `fwrite`, `fprintf`, `fscanf`, `sscanf`, `snprintf`, `perror`, `fflush`, `fseek`, `ftell`, `feof`, `ferror`, `FILE`, `EOF`, `stdin`, `stdout`, `stderr` |
| `<stdlib.h>` | `malloc`, `calloc`, `realloc`, `free`, `qsort`, `bsearch`, `atoi`, `atol`, `atoll`, `strtol`, `strtoll`, `strtod`, `abs`, `labs`, `llabs`, `rand`, `srand`, `exit`, `EXIT_SUCCESS`, `EXIT_FAILURE` |
| `<string.h>` | `strlen`, `strcpy`, `strncpy`, `strcat`, `strncat`, `strcmp`, `strncmp`, `strchr`, `strrchr`, `strstr`, `strcspn`, `strspn`, `strtok`, `strerror`, `memcpy`, `memmove`, `memset`, `memcmp` |
| `<ctype.h>` | `isspace`, `isdigit`, `isalpha`, `isalnum`, `isupper`, `islower`, `isxdigit`, `ispunct`, `isprint`, `isgraph`, `iscntrl`, `isblank`, `tolower`, `toupper` |
| `<math.h>` | `round`, `fabs`, `sqrt`, `pow`, `floor`, `ceil`, `fmod`, `isfinite`, `isnan`, `isinf` |
| `<limits.h>` | `INT_MAX`, `INT_MIN`, `UINT_MAX`, `LONG_MAX`, `LONG_MIN`, `LLONG_MAX`, `LLONG_MIN`, `CHAR_BIT`, `CHAR_MIN`, `CHAR_MAX`, `SCHAR_MAX`, `UCHAR_MAX`, `SHRT_MAX` |
| `<stdint.h>` | `int8_t`…`uint64_t`, `intptr_t`, `uintptr_t`, `SIZE_MAX`, `INT8_MAX`, `UINT32_MAX`, `INT64_MAX` и т.п. |
| `<stddef.h>` | `size_t`, `ptrdiff_t`, `NULL`, `offsetof` |
| `<stdbool.h>` | `bool`, `true`, `false` |
| `<errno.h>` | `errno`, коды `EINVAL`, `ENOMEM`, `ERANGE`… |
| `<float.h>` | `FLT_MAX`, `DBL_MAX`, `FLT_EPSILON`, `DBL_EPSILON`, `DBL_DIG` |
| `<stdarg.h>` | `va_list`, `va_start`, `va_arg`, `va_end` |
| `<time.h>` | `time_t`, `clock_t`, `time`, `clock`, `struct tm`, `localtime`, `strftime` |
| `<assert.h>` | `assert` |

---

## 2. Детально по заголовкам

### `<stdio.h>` — ввод/вывод

Почти все задачи. Содержит типы и объекты потоков:

- `FILE` — тип файлового потока; `stdin`, `stdout`, `stderr` — стандартные потоки.
- `EOF` — признак конца файла (обычно `-1`).
- Форматированный ввод-вывод: `printf`, `scanf`, `fprintf`, `fscanf`, `sscanf`, `snprintf`.
- Строчный ввод-вывод: `fgets`, `fputs`, `fgetc`, `fputc`, `getchar`, `putchar`.
- Файлы: `fopen`, `fclose`, `fread`, `fwrite`, `fseek`, `ftell`, `fflush`, `feof`, `ferror`, `perror`.

Примеры из задач:

```c
#include <stdio.h>

if (scanf("%127[^\n]", text) != 1) { /* ... */ }   /* 07_03 */
FILE *file = fopen("text.txt", "r");                /* 08_05 */
perror("Не удалось открыть файл");                  /* 08_06 */
fwrite(copyright_utf8, 1, 2, stdout);               /* 08_07 */
```

### `<stdlib.h>` — память, сортировка, преобразования

- Память: `malloc`, `calloc`, `realloc`, `free`.
- Сортировка/поиск: `qsort`, `bsearch`.
- Числовые преобразования строк: `atoi`, `atol`, `atoll`, `strtol`, `strtoll`, `strtod`.
- Целые модули: `abs`, `labs`, `llabs` (для `double` — `fabs` из `<math.h>`!).
- Случайные числа: `rand`, `srand`.
- Завершение: `exit`, `EXIT_SUCCESS`, `EXIT_FAILURE`.

```c
#include <stdlib.h>

values = malloc(sizeof(int) * (size_t)capacity);     /* 05_03 */
grown = realloc(values, sizeof(int) * (size_t)capacity * 2);
free(values);
qsort(students, (size_t)n, sizeof(Student), compare_students);  /* 08_02 */
```

### `<string.h>` — строки и блоки памяти

- Длина/копирование/сравнение: `strlen`, `strcpy`, `strncpy`, `strcmp`, `strncmp`.
- Поиск: `strchr`, `strrchr`, `strstr`, `strcspn`, `strspn`.
- Блоки памяти: `memcpy`, `memmove`, `memset`, `memcmp`.
- `strerror` — текст ошибки по `errno`.

```c
#include <string.h>

text_length = strlen(text);                          /* 07_02 */
text[strcspn(text, "\n")] = '\0';                    /* 08_04, 08_05 */
memmove(text + position, text + position + pattern_length,
        text_length - position - pattern_length + 1);
```

### `<ctype.h>` — классификация символов

Все функции принимают `int` в диапазоне `unsigned char` или `EOF`, **поэтому обязателен каст**:

```c
#include <ctype.h>

if (!isspace((unsigned char)ch)) { /* ... */ }       /* 03_01, 07_01, ... */
if (isdigit((unsigned char)ch))   { /* ... */ }      /* 04_04, 04_05 */
tolower((unsigned char)text[left]);                  /* 07_03 */
```

> Передавать в них «голый» `char` нельзя: если `char` знаковый и код > 127, получится отрицательное число → неопределённое поведение.

### `<math.h>` — математика с плавающей точкой

- `isfinite(x)`, `isnan(x)`, `isinf(x)` — проверки `double`.
- `round`, `floor`, `ceil`, `fabs`, `sqrt`, `pow`, `fmod`.

```c
#include <math.h>

if (!isfinite(radius) || radius <= 0.0) { /* ... */ }  /* 03_01 */
double rounded = round(mass);                          /* 03_01 */
rounded = fabs(rounded);                               /* 03_02 */
```

`M_PI` **не входит в стандарт** — его определяют вручную (как в [`03_01.md`](03_01.md)):

```c
#ifndef M_PI
#define M_PI 3.14159265358979323846
#endif
```

При сборке на некоторых системах нужен `-lm`: `gcc main.c -o main -lm`.

### `<limits.h>` — пределы целых типов

`INT_MAX`, `INT_MIN`, `LLONG_MAX`, `CHAR_BIT`, `UCHAR_MAX` и т.д.

```c
#include <limits.h>

if (size_input > INT_MAX) { /* ... */ }               /* 05_01, 06_01 */
if (capacity > INT_MAX / 2) { /* ... */ }             /* 05_03 */
if (value < INT_MIN || value > INT_MAX) { /* ... */ } /* 06_01 */
```

### `<stdint.h>` — типы фиксированной ширины и `SIZE_MAX`

`int8_t`…`uint64_t`, `intptr_t`, а также `SIZE_MAX` (максимум `size_t`).

```c
#include <stdint.h>

if ((size_t)cells_count > SIZE_MAX / sizeof(int)) { /* ... */ }  /* 06_01 */
```

> `SIZE_MAX` живёт в `<stdint.h>`, а **не** в `<limits.h>`.

### `<stddef.h>` — `size_t`, `NULL`, `offsetof`

Формально `size_t` и `NULL` объявлены здесь, но их «перетягивают» `<stdio.h>`, `<stdlib.h>`, `<string.h>`, поэтому отдельный `#include <stddef.h>` в задачах не нужен.

### `<stdbool.h>` — `bool`, `true`, `false`

В задачах не требуется (используют `int`), но если нужен «настоящий» `bool`:

```c
#include <stdbool.h>

bool ok = true;
```

### `<errno.h>` — `errno`

Код последней ошибки системных/библиотечных вызовов. `perror` из `<stdio.h>` печатает его текст; `strerror` из `<string.h>` возвращает строку.

```c
#include <errno.h>

if (fclose(dst) != 0) {
  perror("Ошибка при закрытии");   /* errno читается внутри perror */
  return EXIT_FAILURE;
}
```

### `<float.h>` — пределы `float`/`double`

`DBL_MAX`, `DBL_EPSILON`, `FLT_MAX`. В задачах не использовались, но полезны для проверок диапазона.

### `<stdarg.h>`, `<time.h>`, `<assert.h>`

- `<stdarg.h>` — свои функции с переменным числом аргументов (`va_list`).
- `<time.h>` — `time`, `clock`, `struct tm`.
- `<assert.h>` — `assert(условие)` для отладки (в финальном коде обычно не нужен).

---

## 3. Частые заблуждения (что где НЕ лежит)

| Символ | Часто думают | На самом деле |
|--------|--------------|---------------|
| `round`, `fabs`, `isfinite` | `<stdlib.h>` | `<math.h>` (в `<stdlib.h>` — только целые `abs`/`labs`) |
| `SIZE_MAX` | `<limits.h>` | `<stdint.h>` |
| `EXIT_SUCCESS`, `EXIT_FAILURE` | `<stdio.h>` | `<stdlib.h>` |
| `perror` | `<errno.h>` | `<stdio.h>` (читает `errno`, но объявлен в stdio) |
| `strerror` | `<errno.h>` | `<string.h>` |
| `memmove`, `memcpy` | `<stdlib.h>` | `<string.h>` |
| `qsort`, `bsearch` | `<string.h>` | `<stdlib.h>` |
| `tolower`, `toupper`, `isspace` | `<string.h>` | `<ctype.h>` |
| `snprintf` | `<string.h>` | `<stdio.h>` |
| `fgets`, `sscanf` | `<string.h>` | `<stdio.h>` |
| `fflush` | `<unistd.h>` | `<stdio.h>` |
| `M_PI` | где-то в стандарте | нигде — определять самому |
| `NULL`, `size_t` | только `<stddef.h>` | также приходят через `<stdio.h>`/`<stdlib.h>`/`<string.h>` |

---

## 4. Диагностика: сообщение → чего не хватает

| Сообщение компилятора | Добавить |
|-----------------------|----------|
| `implicit declaration of function 'malloc'` | `#include <stdlib.h>` |
| `implicit declaration of function 'strlen'` / `memmove` | `#include <string.h>` |
| `implicit declaration of function 'isspace'` / `isdigit` | `#include <ctype.h>` |
| `implicit declaration of function 'round'` / `fabs` / `isfinite` | `#include <math.h>` (и `-lm`) |
| `implicit declaration of function 'printf'` / `scanf` / `fopen` | `#include <stdio.h>` |
| `'INT_MAX' undeclared` | `#include <limits.h>` |
| `'SIZE_MAX' undeclared` | `#include <stdint.h>` |
| `unknown type name 'size_t'` | `#include <stddef.h>` (или `<stdio.h>`) |
| `'bool' undeclared` | `#include <stdbool.h>` |
| `'EXIT_FAILURE' undeclared` | `#include <stdlib.h>` |

---

## 5. Проверка и сборка

- Посмотреть, где объявлена функция: `man 3 printf` (раздел 3 — библиотечные функции).
- Посмотреть, что подключается: `gcc -E main.c | less` (после препроцессинга видно содержимое заголовков).
- Сборка с жёсткими предупреждениями:

```bash
gcc -Wextra -Wall -Werror main.c -o main
# при использовании <math.h> на части систем:
gcc -Wextra -Wall -Werror main.c -o main -lm
```

---

## 6. Минимальный набор для типовых задач

| Тип задачи | Заголовки |
|------------|-----------|
| Числа + проверка мусора (`03_*`, `04_*`) | `<stdio.h>`, `<ctype.h>`, часто `<math.h>` |
| Динамический массив (`05_*`) | `<stdio.h>`, `<stdlib.h>`, `<limits.h>` |
| Матрицы (`06_*`) | `<stdio.h>`, `<stdlib.h>`, `<limits.h>`, `<stdint.h>` |
| Текст/строки (`07_*`) | `<stdio.h>`, `<string.h>`, `<ctype.h>`, `<stdlib.h>` |
| Структуры + сортировка (`08_*`) | `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<limits.h>` |
| Файлы (`08_05`, `08_06`) | `<stdio.h>`, `<stdlib.h>` (+ `<errno.h>` при работе с `perror`) |
