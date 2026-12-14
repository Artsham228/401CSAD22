[**401CSAD22**](https://github.com/Artsham228/401CSAD22 "https://github.com/Artsham228/401CSAD22")

- **ПІП:** Шамрик Артем Русланович
- **Група:** КІ-401
- **Варіант:** 22 (Rust, Cargo, `cargo test`)

## Опис проєкту

AI-агент для VS Code Copilot, який створює кросплатформний Rust-проєкт Hello World, налаштовує збірку й тести через Cargo та CI на GitHub Actions для Windows, Linux і macOS.

## Запуск агента

1. Відкрийте папку репозиторію у VS Code.
2. Відкрийте Copilot Chat.
3. Виберіть агента `build-engineer`.
4. Виконайте команду `/init`.

## Доступні команди

- `/git-init` — перевірити Git-репозиторій і налаштувати `.gitignore`.
- `/create-project` — створити початкову структуру Rust-проєкту.
- `/create-build` — налаштувати Cargo, тест і скрипти збірки.
- `/create-actions` — створити GitHub Actions workflow.
- `/check` — перевірити проєкт, збірку, тести та CI.
- `/init` — послідовно виконати всі кроки ініціалізації.
