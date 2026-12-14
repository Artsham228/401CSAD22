---
name: github-actions
description: Застосовуй, коли потрібно створити або перевірити GitHub Actions workflow для кросплатформної збірки Rust-проєкту.
---

# GitHub Actions

## Вхід

У корені репозиторію наявні `ci.sh` і `ci.bat`. Workflow має запускатися для гілок `develop` і `master`.

## Вихід

Створи або перевір workflow `.github/workflows/ci.yml`. Він має делегувати збірку й тести скриптам проєкту, а після успіху завантажувати артефакт із `dist/`.

- Тригери `push` і `pull_request`, кожен лише для гілок `develop` та `master`.
- Одна job зі strategy matrix:

  ```yaml
  strategy:
    fail-fast: false
    matrix:
      os: [ubuntu-latest, windows-latest, macos-latest]
  ```

- Job запускається на `${{ matrix.os }}` і має такі кроки:
  1. Checkout репозиторію через `actions/checkout@v4`.
  2. На Linux/macOS запустити лише `./ci.sh` із `shell: bash`.
  3. На Windows запустити лише `ci.bat` із `shell: cmd`.
  4. Завантажити `dist/` через `actions/upload-artifact@v4`, використовуючи унікальне ім'я `hello-${{ matrix.os }}` та `if-no-files-found: error`.

Крок запуску скрипту можна подати як два умовні кроки:

```yaml
- name: Run CI script (Unix)
  if: runner.os != 'Windows'
  run: ./ci.sh
  shell: bash
- name: Run CI script (Windows)
  if: runner.os == 'Windows'
  run: ci.bat
  shell: cmd
```

Для артефакту вкажи:

```yaml
- name: Upload build artifact
  uses: actions/upload-artifact@v4
  with:
    name: hello-${{ matrix.os }}
    path: dist/
    if-no-files-found: error
```

## Обмеження та правила

- У `run` кроків workflow дозволено лише запуск `./ci.sh` або `ci.bat` відповідно до ОС. Не додавай прямі виклики `cargo` чи `rustc`.
- Не додавай секрети, токени, паролі або кроки для публікації даних.
- Перед створенням або зміною перевір наявний `.github/workflows/ci.yml`. Не перезаписуй його без перевірки; за наявності відмінної конфігурації повідом про конфлікт.
- Переконайся, що `ci.sh` має права на виконання в Git. Якщо права відсутні, застосуй `git update-index --chmod=+x ci.sh` лише до цього файла. Якщо файл ще не відстежується, додай до індексу лише `ci.sh`; не додавай сторонні зміни.
- Зберігай одну job і не створюй дубльованих кроків під час повторного запуску.

## Перевірки

1. Перевір синтаксис через `actionlint`, якщо він доступний. Інакше, якщо встановлено PyYAML, виконай:

   ```text
   python -c "import yaml; yaml.load(open('.github/workflows/ci.yml', encoding='utf-8'), Loader=yaml.BaseLoader)"
   ```

2. Перевір, що workflow має обидва тригери, гілки `develop` і `master`, а matrix містить `ubuntu-latest`, `windows-latest` та `macos-latest`.
3. Перевір, що `fail-fast` вимкнено, кроки запускають відповідні скрипти з відповідними shell, а завантаження артефакту має правильну дію, ім'я, шлях і `if-no-files-found: error`.
4. Переглянь кожен `run`: не повинно бути прямих команд `cargo` або `rustc`. Переконайся, що у файлі немає слів `token`, `password` або `secret`.
5. Якщо перевірка не пройшла, повідом точну причину й не вважай workflow валідним.

## Приклад

Вхід:

```text
Створи GitHub Actions CI для наявних ci.sh і ci.bat.
```

Очікуваний результат:

```text
.github/workflows/ci.yml
  push і pull_request: develop, master
  одна job, matrix: ubuntu-latest, windows-latest, macos-latest
  запуск ci.sh або ci.bat залежно від ОС
  артефакт dist/ з окремою назвою для кожної ОС
```

Типова помилка — `ci.sh` не має права на виконання. Виправ лише executable bit цього файла в Git та повторно перевір workflow.
