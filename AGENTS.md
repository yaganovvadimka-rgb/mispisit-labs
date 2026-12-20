# Работа с проектом

Python 3.13, Django 5.2.19, PostgreSQL 16, Bootstrap 5.3.9. Настройки находятся в config/, модели, формы, обработчики, правила и миграции в booking/, страницы в templates/, стили в static/, инструкции в docs/.

## Локальная проверка

```sh
docker build -t yaganovvadimkargb/mispisit-labs:0.0.7 .
docker compose -p yaganov-lab7-test up -d
docker compose -p yaganov-lab7-test exec app python manage.py check
docker compose -p yaganov-lab7-test exec app python manage.py makemigrations --check --dry-run
```

Откройте http://localhost:8080 и пройдите docs/testing.md на чистом тестовом томе. Остановите проект командой `docker compose -p yaganov-lab7-test down`.

## Правила

- Следуйте docs/development.md. Одна задача на ветку, один смысл в коммите, PR в main.
- Меняйте схему новой миграцией. Не правьте применённые миграции, имя проекта и том dbdata.
- Сохраняйте блокировку мастера и общую транзакцию визита с уведомлением.
- Не включайте в Git каталог backup/, пользовательские данные и секреты. Не перезаписывайте опубликованные теги.
- Обновляйте инструкции, CHANGELOG и сценарий вместе с поведением программы.
