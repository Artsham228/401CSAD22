---
name: build-and-test
description: Застосовуй, коли потрібно налаштувати Cargo, додати юніт-тест, зібрати Rust-проєкт або перевірити його build/test-скриптами.
---

# Build and Test

## Вхід

У корені проєкту наявні `src/lib.rs` і `src/main.rs`. Бібліотека експортує `hello_lib::add`, а пакет має назву `hello`.

## Вихід

Налаштуй збірку й тестування проєкту та створи такі файли:

- `Cargo.toml`:

  ```toml
  [package]
  name = "hello"
  version = "0.1.0"
  edition = "2021"

  [lib]
  name = "hello_lib"
  path = "src/lib.rs"

  [[bin]]
  name = "hello"
  path = "src/main.rs"
  ```

- `tests/test_basic.rs`:

  ```rust
  #[test]
  fn basic_addition() {
      assert_eq!(hello_lib::add(2, 3), 5);
  }
  ```

- `Cargo.lock`, створений командою `cargo build`.
- `ci.sh` — Bash-скрипт, який:

  ```bash
  #!/usr/bin/env bash
  set -euo pipefail

  cargo build --release
  cargo test --release
  mkdir -p dist
  cp target/release/hello dist/hello
  ```

- `ci.bat` — Windows-скрипт, який виконує ті самі кроки, створює `dist/` до копіювання та після кожної команди перевіряє `%errorlevel%`. Завершуй скрипт із ненульовим кодом при першій помилці. Виконуваний файл має шлях `target\release\hello.exe`, копія — `dist\hello.exe`. Орієнтуйся на такий порядок:

  ```bat
  @echo off
  cargo build --release
  if errorlevel 1 exit /b %errorlevel%
  cargo test --release
  if errorlevel 1 exit /b %errorlevel%
  if not exist dist mkdir dist
  if errorlevel 1 exit /b %errorlevel%
  copy /Y target\release\hello.exe dist\hello.exe
  if errorlevel 1 exit /b %errorlevel%
  ```

  Не запускай копіювання, якщо збірка або тести завершилися помилкою.

## Правила роботи

- Перед змінами перевір наявні файли та їхній вміст. Не перезаписуй наявні файли без перевірки; якщо наявний файл відрізняється від очікуваного, повідом про конфлікт і не вважай відповідний крок успішним.
- Під час оновлення `Cargo.toml` перевіряй секції `[package]`, `[lib]` і `[[bin]]`. Повторний запуск не повинен додавати дублікати секцій. Збережи інші наявні налаштування.
- Створи `dist/` до копіювання виконуваного файла.
- Після успішної збірки перевір наявність виконуваного файла. На Linux/macOS це `target/release/hello`; на Windows — `target\release\hello.exe`.
- Щоб `ci.sh` був виконуваним у Git, застосуй `git update-index --chmod=+x ci.sh`. Якщо файл ще не відстежується Git, додай до індексу лише `ci.sh`, перш ніж застосувати цю команду; не додавай до індексу сторонні зміни.
- Якщо команда `cargo` недоступна, повідом про це й зупинись. Для встановлення Rust toolchain користувачеві потрібен `rustup`; не заявляй про успішну збірку.

## Перевірки

1. Виконай `cargo build`, щоб створити або оновити `Cargo.lock`.
2. Виконай `cargo test` і перевір, що вивід містить `test basic_addition ... ok`.
3. Перевір повний сценарій відповідної платформи через `ci.sh` або `ci.bat`.
4. Переконайся, що виконуваний файл є в `target/release/` і його копія — у `dist/` (`.exe` на Windows).
5. При помилці покажи команду та причину; не продовжуй як після успішного кроку й не оголошуй роботу завершеною.

## Приклад

Вхід:

```text
Наявні: src/lib.rs, src/main.rs
```

Очікуваний результат тестування:

```text
running 1 test
test basic_addition ... ok
```

Очікуваний результат збірки — виконуваний `target/release/hello` (Windows: `target\release\hello.exe`) і його копія в `dist/`.

Типові помилки:

- `cargo` не знайдено — потрібен встановлений Rust toolchain через `rustup`.
- На Windows виконуваний файл має розширення `.exe`.
- Копіювання в `dist/` завершується помилкою, якщо каталог не створено перед копіюванням.
