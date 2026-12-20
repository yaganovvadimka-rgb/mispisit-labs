# Разработка

## Из исходников или ZIP

В корне проекта с Dockerfile откройте терминал. Нужны Docker с Compose v2 и свободный порт 8080. Соберите локальный образ с тегом, указанным в Compose. Эти команды не публикуют его.

```sh
docker build -t yaganovvadimkargb/mispisit-labs:0.0.7 .
docker compose -p yaganov-lab7-test up -d
docker compose -p yaganov-lab7-test exec app python manage.py check
docker compose -p yaganov-lab7-test exec app python manage.py makemigrations --check --dry-run
```

Откройте http://localhost:8080 и пройдите [проверку](testing.md). При первом запуске имя yaganov-lab7-test выделяет отдельный том. При повторном запуске он сохраняется. Для чистого прогона возьмите новое имя проекта во всех командах. Каталог backup общий для запусков из одной папки. Остановка — `docker compose -p yaganov-lab7-test down`.

После правок повторите сборку и запуск. Исходники копируются в образ при сборке. Для публикации нового тега владелец входит через `docker login` и один раз выполняет команду для Intel:

```sh
docker buildx build --platform linux/amd64 -t yaganovvadimkargb/mispisit-labs:0.0.7 --push .
```

Если этот тег уже опубликован, выберите следующий номер во всех файлах выпуска.

## Карта проекта

| Путь | Назначение |
|---|---|
| config/ | Настройки, версия, маршруты и подключение к БД |
| booking/models.py, migrations/ внутри booking | Сущности и история схемы |
| booking/forms.py, rules.py, views.py | Проверка полей, занятость, поиск и сохранение |
| templates/, static/ | Страницы, стили и локальная копия Bootstrap |
| entrypoint.sh, docker-compose.yml | Автоматическая миграция, запуск, копия и восстановление |
| docs/ | Инструкции и примеры экранов |

## Изменения

1. В [Issues](https://github.com/yaganovvadimka-rgb/mispisit-labs/issues) укажите цель и критерии. Для ошибки добавьте версию, действия, ожидаемый и фактический результат без персональных данных.
2. Для обычной задачи создайте ветку от актуальной main вида `feature/12-calendar` или `fix/13-phone`. Ветка лабораторной — lab7 на основе кода 0.0.6. Коммит описывает одно действие, например «Добавить отбор записей по мастеру».
3. Новую схему оформляйте отдельной миграцией Django. Проверьте чистый запуск и обновление на копии. Обновите руководство, сценарий и CHANGELOG.
4. Откройте Pull Request в main, приложите ссылку на задачу, результат проверки и снимок изменённого интерфейса. После создания PR замените ссылку сравнения в README фактической ссылкой. Сохраните ветки lab5, lab6 и lab7.
