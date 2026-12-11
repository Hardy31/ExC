# Паттерны для практических задач (C)

Сборник повторяющихся приёмов из задач `03_*`–`08_*`. Каждый блок — готовый к копированию фрагмент.

---

## 1. Проверка на «мусор» после считывания значения

После успешного `scanf` в потоке могут остаться лишние непробельные символы (например `12abc` или `10 20 30` там, где ждали одно число). Функция вычитывает остаток потока и сообщает, был ли мусор.

### Вариант A — читать до конца строки `\n`

Используется в задачах [`03_01.md`](03_01.md), [`03_04.md`](03_04.md), [`03_05.md`](03_05.md), [`04_01.md`](04_01.md), [`05_01.md`](05_01.md), [`05_05.md`](05_05.md), [`06_01.md`](06_01.md).

```c
#include <ctype.h>
#include <stdio.h>

static int has_trailing_garbage(void) {
  int ch = 0;
  while ((ch = getchar()) != '\n' && ch != EOF) {
    if (!isspace((unsigned char)ch)) {
      return 1;  /* найден непробельный символ — это мусор */
    }
  }
  return 0;
}
```

### Вариант B — читать до конца потока `EOF`

Если ввод не заканчивается переводом строки, дочитывают до `EOF` (например [`03_02.md`](03_02.md), [`04_02.md`](04_02.md)).

```c
static int has_trailing_garbage(void) {
  int ch = 0;
  while ((ch = getchar()) != EOF) {
    if (!isspace((unsigned char)ch)) {
      return 1;
    }
  }
  return 0;
}
```

### Использование

```c
if (scanf("%lf", &radius) != 1) {
  printf("n/a");
  return 0;
}

if (has_trailing_garbage()) {
  printf("n/a");
  return 0;
}
```

> Приведение `(unsigned char)` перед `isspace` обязательно: в `isspace` нельзя передавать отрицательные значения.

### Вариант C — проверка по ходу посимвольного чтения

Когда число читают по символам (`getchar`), мусор ловят сразу после цифр ([`04_04.md`](04_04.md), [`04_05.md`](04_05.md)):

```c
int has_garbage = 0;
while (ch != EOF) {
  if (!isspace((unsigned char)ch)) {
    has_garbage = 1;
    break;
  }
  ch = getchar();
}

if (max_digit < 0 || has_garbage) {
  printf("n/a");
  return 0;
}
```

---

## 2. Проверка результата `scanf`

Всегда сверяем количество успешно прочитанных полей и при ошибке печатаем `n/a`.

```c
if (scanf("%d", &number) != 1) {
  printf("n/a");
  return 0;
}
```

```c
if (scanf("%d %d %d", &a, &b, &c) != 3) {
  printf("n/a");
  return 0;
}
```

Счётчик-цикл: читаем, пока `scanf` возвращает `1`.

```c
while (scanf("%d", &value) == 1 && value != -1) {
  /* ... */
}
```

---

## 3. Расширение динамического массива (strategy: capacity doubling)

Начальная ёмкость `4`, при заполнении `count == capacity` удваиваем через `realloc`. Важно: результат `realloc` пишем в **отдельный** указатель, иначе при `NULL` потеряем исходный буфер. Используется в [`05_03.md`](05_03.md), [`05_04.md`](05_04.md), [`05_05.md`](05_05.md).

```c
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

int main(void) {
  int capacity = 4;
  int count = 0;
  int *values = malloc(sizeof(int) * (size_t)capacity);

  if (values == NULL) {
    printf("n/a");
    return 0;
  }

  int finished = 0;
  while (!finished) {
    long long input = 0;

    if (scanf("%lld", &input) != 1) {
      free(values);
      printf("n/a");
      return 0;
    }

    if (input == -1) {
      finished = 1;
    } else if (input < 0 || input > INT_MAX) {
      free(values);
      printf("n/a");
      return 0;
    } else {
      /* --- само расширение --- */
      if (count == capacity) {
        int *grown = NULL;
        if (capacity > INT_MAX / 2) {   /* защита от переполнения */
          free(values);
          printf("n/a");
          return 0;
        }
        grown = realloc(values, sizeof(int) * (size_t)(capacity * 2));
        if (grown == NULL) {
          free(values);
          printf("n/a");
          return 0;
        }
        values = grown;
        capacity *= 2;
      }
      values[count] = (int)input;
      ++count;
    }
  }

  free(values);
  return 0;
}
```

### Расширение символьного буфера (строка)

Для строк нужен запас под терминатор, поэтому условие `length + 1 >= capacity` ([`07_02.md`](07_02.md)):

```c
if (length + 1 >= capacity) {
  char *grown = NULL;
  if (capacity > INT_MAX / 2) {
    free(line);
    return NULL;
  }
  grown = realloc(line, (size_t)capacity * 2);
  if (grown == NULL) {
    free(line);
    return NULL;
  }
  line = grown;
  capacity *= 2;
}
line[length] = (char)ch;
++length;
/* после цикла: */
line[length] = '\0';
```

---

## 4. Печать через разделитель: пробел после каждого, кроме последнего

Классика для вывода массива/последовательности без хвостового пробела.

### Вариант A — по индексу

```c
for (int k = 0; k <= n; ++k) {
  if (k > 0) {
    printf(" ");
  }
  printf("%llu", binomial(n, k));
}
```

Обратный порядок (реверс, [`05_05.md`](05_05.md)):

```c
for (int i = count - 1; i >= 0; --i) {
  if (i < count - 1) {
    printf(" ");
  }
  printf("%d", values[i]);
}
```

### Вариант B — флаг `need_space` (когда индекс неудобен)

```c
int need_space = 0;
for (int i = 0; i < count; ++i) {
  if (need_space) {
    printf(" ");
  }
  printf("%d", values[i]);
  need_space = 1;
}
```

### Разделитель `, ` (список имён, [`08_01.md`](08_01.md))

```c
int printed = 0;
for (int i = 0; i < n; ++i) {
  if ((double)students[i].rate > average) {
    if (printed) {
      printf(", ");
    }
    printf("%s", students[i].name);
    printed = 1;
  }
}
```

---

## 5. Перевод строки после каждой строчки, кроме последней

Главный приём для матриц и списков: `\n` печатаем **условно**, не после последнего элемента.

### Матрица ([`06_01.md`](06_01.md), [`06_02.md`](06_02.md), [`06_03.md`](06_03.md), [`06_04.md`](06_04.md), [`06_05.md`](06_05.md))

```c
for (int i = 0; i < n; ++i) {
  for (int j = 0; j < n; ++j) {
    if (j > 0) {
      printf(" ");          /* разделитель внутри строки */
    }
    printf("%d", matrix[i * n + j]);
  }
  if (i + 1 < n) {
    printf("\n");           /* перевод строки после всех, кроме последней */
  }
}
```

### Список строк/записей ([`08_02.md`](08_02.md))

```c
for (int i = 0; i < n; ++i) {
  if (i > 0) {
    printf("\n");
  }
  printf("%s %d", students[i].name, students[i].rate);
}
```

### Флаг `first` (чтобы «не последний» срабатывал и для частичного вывода)

```c
int first = 1;
while (fgets(line, SIZE, file)) {
  line[strcspn(line, "\n")] = '\0';

  if (!first) {
    printf("\n");
  }
  first = 0;
  printf("%s", ...);
}
```

> Эквивалент «перевод строки **до** каждого элемента, кроме первого» — `if (i > 0) printf("\n");`.

---

## 6. Матрица как одномерный массив

Вместо `int **` удобнее один `malloc` и адресация `i * cols + j`.

```c
matrix[i * n + j]          /* элемент (i, j) квадратной матрицы */
values[k * n + j]          /* строка k, столбец j */

/* транспонирование/поворот на месте: */
values[(m - 1 - j) * n + i]
```

---

## 7. Безопасная валидация размера матрицы

Перед `malloc` проверяем переполнение умножения и лимиты `INT_MAX` / `SIZE_MAX` ([`06_01.md`](06_01.md)–[`06_05.md`](06_05.md)).

```c
#include <limits.h>
#include <stdint.h>

long long rows_input = 0;
long long cols_input = 0;
long long cells_count = 0;
int m = 0;
int n = 0;

if (scanf("%lld %lld", &rows_input, &cols_input) != 2 || rows_input <= 0 ||
    cols_input <= 0 || rows_input > INT_MAX || cols_input > INT_MAX) {
  printf("n/a");
  return 0;
}

cells_count = rows_input * cols_input;
if (cells_count > INT_MAX || (size_t)cells_count > SIZE_MAX / sizeof(int)) {
  printf("n/a");
  return 0;
}

m = (int)rows_input;
n = (int)cols_input;

values = malloc((size_t)cells_count * sizeof(int));
if (values == NULL) {
  printf("n/a");
  return 0;
}
```

---

## 8. Чтение матрицы с проверкой диапазона

Выносим в функцию: читаем в `long long`, проверяем коридор `INT_MIN..INT_MAX`, только потом сужаем до `int` ([`06_01.md`](06_01.md), [`06_02.md`](06_02.md), [`06_03.md`](06_03.md)).

```c
static int read_values(int *values, int count) {
  for (int i = 0; i < count; ++i) {
    long long value = 0;
    if (scanf("%lld", &value) != 1 || value < INT_MIN || value > INT_MAX) {
      return 0;   /* ошибка чтения или выход за диапазон int */
    }
    values[i] = (int)value;
  }
  return 1;
}

/* вызов: */
if (!read_values(values, (int)cells_count)) {
  free(values);
  printf("n/a");
  return 0;
}
```

---

## 9. Чтение строки фиксированной длины

### Строка целиком до `\n` (с ограничением ширины)

Ширина `%127[^\n]` — максимум `127` символов + терминатор в `char text[128]` ([`07_03.md`](07_03.md)).

```c
#define MAX_LENGTH 128

char text[MAX_LENGTH];

if (scanf("%127[^\n]", text) != 1) {
  text[0] = '\0';
}
```

### Слово (без пробелов)

```c
#define MAX_NAME 128

char name[MAX_NAME];

if (scanf("%127s", name) != 1) {
  printf("n/a");
  return 0;
}
```

### `fgets` + удаление перевода строки

```c
char text[1024];

if (!fgets(text, sizeof(text), stdin)) {
  return 1;
}
text[strcspn(text, "\n")] = '\0';   /* убираем '\n', если он попал в буфер */
```

---

## 10. Чтение строки произвольной длины

Читаем посимвольно `getchar` до `\n`/`EOF`, растим буфер `realloc`, в конце ставим `'\0'` ([`07_02.md`](07_02.md)).

```c
#include <limits.h>
#include <stdlib.h>

static char *read_line(void) {
  int capacity = 16;
  int length = 0;
  int ch = 0;
  char *line = malloc((size_t)capacity);

  if (line == NULL) {
    return NULL;
  }
  while ((ch = getchar()) != EOF && ch != '\n') {
    if (length + 1 >= capacity) {
      char *grown = NULL;
      if (capacity > INT_MAX / 2) {
        free(line);
        return NULL;
      }
      grown = realloc(line, (size_t)capacity * 2);
      if (grown == NULL) {
        free(line);
        return NULL;
      }
      line = grown;
      capacity *= 2;
    }
    line[length] = (char)ch;
    ++length;
  }
  line[length] = '\0';
  return line;
}
```

---

## 11. Посимвольное чтение числа через `getchar`

Пропускаем пробелы, необязательный знак, читаем цифры ([`04_04.md`](04_04.md), [`04_05.md`](04_05.md)).

```c
#include <ctype.h>
#include <stdio.h>

int ch = getchar();

while (ch != EOF && isspace((unsigned char)ch)) {
  ch = getchar();
}

if (ch == '+' || ch == '-') {
  ch = getchar();
}

int max_digit = -1;
while (ch != EOF && isdigit((unsigned char)ch)) {
  int digit = ch - '0';
  if (digit > max_digit) {
    max_digit = digit;
  }
  ch = getchar();
}
```

---

## 12. Проверка `double` и нормализация `-0.0`

Проверяем конечность значения `isfinite`, а `-0.0` приводим к `0.0` через `fabs` ([`03_01.md`](03_01.md), [`03_02.md`](03_02.md)).

```c
#include <math.h>

if (!isfinite(radius) || radius <= 0.0) {
  printf("n/a");
  return 0;
}

/* ...вычисления... */

if (!isfinite(rounded)) {
  printf("n/a");
  return 0;
}

if (rounded == 0.0) {
  rounded = fabs(rounded);   /* убираем "-0" */
}

printf("%.0lf", rounded);
```

---

## 13. Удаление последнего вхождения подстроки (`strncmp` + `memmove`)

Ищем последнее совпадение, затем сдвигаем хвост вместе с `'\0'` ([`07_02.md`](07_02.md)).

```c
#include <string.h>

size_t text_length = strlen(text);
size_t pattern_length = strlen(pattern);
size_t position = 0;
int has_position = 0;

if (pattern_length > 0 && pattern_length <= text_length) {
  for (size_t i = 0; i + pattern_length <= text_length; ++i) {
    if (strncmp(text + i, pattern, pattern_length) == 0) {
      position = i;
      has_position = 1;   /* запоминаем последнее совпадение */
    }
  }
}

if (has_position) {
  memmove(text + position, text + position + pattern_length,
          text_length - position - pattern_length + 1);  /* +1 — терминатор */
}
printf("%s", text);
```

---

## 14. Подсчёт частот («Map») статическим массивом

Если диапазон значений известен и невелик — массив-счётчик вместо хеш-таблицы ([`08_08.md`](08_08.md)).

```c
#define MAX_VALUE 1000   /* числа 0..999 */

int cnt[MAX_VALUE] = {0};  /* обязательная инициализация нулями */

int num = 0;
while (scanf("%d", &num) == 1) {
  if (num == -1) {
    break;             /* признак конца */
  }
  if (num < 0 || num >= MAX_VALUE) {
    continue;          /* вне диапазона — пропускаем */
  }
  cnt[num]++;
}

for (int v = 0; v < MAX_VALUE; v++) {
  if (cnt[v] > 0) {
    printf("%d : %d\n", v, cnt[v]);
  }
}
```

---

## 15. Файловый ввод-вывод

### Текстовый файл: `fopen` → `fgets` → `strcspn` → `sscanf` ([`08_05.md`](08_05.md))

```c
#include <stdio.h>
#include <string.h>

#define SIZE 128

FILE *file = fopen("text.txt", "r");
if (file == NULL) {
  printf("ERROR");
  return 1;
}

char line[SIZE];
char name[SIZE / 2];
char phone[SIZE / 4];
int code = 0;

while (fgets(line, SIZE, file)) {
  line[strcspn(line, "\n")] = '\0';

  if (sscanf(line, "%[^:]:8-%d-%s", name, &code, phone) == 3) {
    printf("%s (%d) %s", name, code, phone);
  } else {
    printf("n/a");
  }
}

fclose(file);
```

> Формат `%[^:]` читает всё до `:`; литералы `:8-` в строке формата должны совпасть буквально.

### Бинарный файл: `fread`/`fwrite` блоками ([`08_06.md`](08_06.md))

```c
#define BUF_SIZE 8192

FILE *src = fopen("images.jpeg", "rb");
if (!src) {
  perror("Не удалось открыть images.jpeg");
  return EXIT_FAILURE;
}

FILE *dst = fopen("copy.jpeg", "wb");
if (!dst) {
  perror("Не удалось создать copy.jpeg");
  fclose(src);
  return EXIT_FAILURE;
}

unsigned char buffer[BUF_SIZE];
size_t bytes_read = 0;

while ((bytes_read = fread(buffer, 1, sizeof(buffer), src)) > 0) {
  if (fwrite(buffer, 1, bytes_read, dst) != bytes_read) {
    perror("Ошибка записи");
    fclose(src);
    fclose(dst);
    return EXIT_FAILURE;
  }
}

if (ferror(src)) {   /* чтение прервалось ошибкой, а не по EOF */
  perror("Ошибка чтения");
  fclose(src);
  fclose(dst);
  return EXIT_FAILURE;
}

fclose(src);
if (fclose(dst) != 0) {
  perror("Ошибка при закрытии");
  return EXIT_FAILURE;
}
```

---

## 16. Вывод UTF-8 символа независимо от локали

Печатаем готовые байты через `fwrite`, а не `printf("%c", ...)` ([`08_07.md`](08_07.md)).

```c
const unsigned char copyright_utf8[] = {0xC2, 0xA9};  /* © U+00A9 */

if (fwrite(copyright_utf8, 1, sizeof(copyright_utf8), stdout)
        != sizeof(copyright_utf8)) {
  return 1;
}
if (fflush(stdout) != 0) {
  return 1;
}
```

---

## 17. Массив структур и сортировка `qsort`

Компаратор возвращает `(a > b) - (a < b)`; для устойчивости добавляем tie-break по исходному индексу ([`08_02.md`](08_02.md)).

```c
#include <stdlib.h>

typedef struct {
  char name[MAX_NAME];
  int rate;
  int index;
} Student;

static int compare_students(const void *left, const void *right) {
  const Student *first = (const Student *)left;
  const Student *second = (const Student *)right;

  if (first->rate != second->rate) {
    return (first->rate < second->rate) - (first->rate > second->rate);
  }
  return (first->index > second->index) - (first->index < second->index);
}

/* вызов: */
qsort(students, (size_t)n, sizeof(Student), compare_students);
```

---

## 18. Чек-лист освобождения памяти на всех путях ошибок

В этих задачах принята схема «одна ветка — свой `return` с освобождением». Ошибки не оставляют утечек:

```c
/* 1. ошибка выделения */
if (values == NULL) {
  printf("n/a");
  return 0;
}

/* 2. ошибка чтения */
if (!read_values(values, count)) {
  free(values);
  printf("n/a");
  return 0;
}

/* 3. ошибка ввода/мусор */
if (has_trailing_garbage()) {
  free(values);
  printf("n/a");
  return 0;
}

/* 4. нормальный выход */
free(values);
return 0;
```

Правила:
- `realloc` пишем во временный указатель `grown`, проверяем `NULL`, только потом присваиваем.
- При нескольких буферах освобождаем **все** (например `free(first); free(second);`).
- `fopen` при ошибке не требует `fclose`, но второй открытый файл нужно закрыть.

---

## 19. Шаблон `main` для задачи с числом/последовательностью

```c
#include <ctype.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

static int has_trailing_garbage(void) {
  int ch = 0;
  while ((ch = getchar()) != EOF) {
    if (!isspace((unsigned char)ch)) {
      return 1;
    }
  }
  return 0;
}

int main(void) {
  /* 1. чтение входа + проверка возврата scanf */
  /* 2. проверка диапазона / корректности */
  /* 3. has_trailing_garbage() */
  /* 4. вычисления */
  /* 5. вывод без лишнего разделителя/перевода строки */
  return 0;
}
```

---

## 20. Сборка, проверка и форматирование

```bash
gcc -Wextra -Wall -Werror main.c -o main
valgrind --leak-check=full ./main
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes -s ./main
clang-format -style=Google -i main.c
```
