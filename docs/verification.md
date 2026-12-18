# Протокол проверок

Автор — MK  
Версия документации 1.0.0 от 18.12.2026. Версия программы 0.1.0.

## 1. Условия и способ проверки

Проверочная среда — Linux, Python 3.12.16, PyYAML 6.0.2, pytest 8.3.3. Команда `python -m pytest` из корня проекта дала **12 passed**. В методичке показано 11, но в переданном файле 12 функций с префиксом `test_`. Запуск через модуль обеспечивает доступ к `src` из корня проекта.

Штатный набор проверяет функции расчёта и валидации. Дополнительно выполнены 26 отдельных запусков CLI. Для повторения добавьте содержимое столбца «Аргументы» после `python -m src.cli`. Каждый пример проверялся в отдельном процессе. Перед запуском использовался чистый рабочий каталог без прежних журналов.

Сразу после запуска проверьте код завершения. В PowerShell выполните `$LASTEXITCODE`, в cmd — `echo %ERRORLEVEL%`, в Bash или zsh — `echo $?`. Следующая команда может изменить это значение.

## 2. Наблюдаемые результаты

Для цен в таблице приведены две десятичные цифры после точки из строки stdout. Если цена отсутствует, указан характерный фрагмент сообщения. При штатном уровне INFO результат расчёта сопровождается записью `Calculated:` в stderr и в журнале.

| ID | Что проверено | Аргументы | Код | Результат или фрагмент сообщения |
| --- | --- | --- | --- | --- |
| C01 | Базовая цена | `--weight 1 --distance 10` | 0 | `Стоимость: 200.00 ₽` |
| C02 | Дробный вес, расстояние и экспресс | `--weight 2.5 --distance 15 --express` | 0 | `Стоимость: 520.00 ₽` |
| C03 | Только страхование | `--weight 1 --distance 10 --insurance` | 0 | `Стоимость: 210.00 ₽` |
| C04 | Надбавки складываются | `--weight 2.5 --distance 15 --express --insurance` | 0 | `Стоимость: 540.00 ₽` |
| C05 | Округление обоих превышений вверх | `--weight 1.01 --distance 10.01 --config configs/default.yaml` | 0 | `Стоимость: 270.00 ₽` |
| C06 | Нижние границы | `--weight 0.1 --distance 1` | 0 | `Стоимость: 200.00 ₽` |
| C07 | Верхние границы | `--weight 50 --distance 1000` | 0 | `Стоимость: 22450.00 ₽` |
| C08 | Вес ниже минимума | `--weight 0.05 --distance 15` | 1 | `Ошибка ввода: weight must be in 0.1..50` |
| C09 | Расстояние выше максимума | `--weight 1 --distance 1500` | 1 | `Ошибка ввода: distance must be in 1..1000` |
| C10 | Нет файла | `--weight 1 --distance 10 --config nope.yaml` | 2 | `Config file not found` |
| C11 | Пропущен обязательный ключ | `--weight 1` | 2 | `usage:` |
| C12 | Запятая вместо точки | `--weight 2,5 --distance 15` | 2 | `invalid float value` |
| C13 | Исключение в calculate | `--weight 1 --distance 10 --config docs/fixtures/bad-tariffs.yaml` | 3 | `Внутренняя ошибка:` |
| C14 | Альтернативные тариф и журнал | `--weight 1 --distance 10 --config docs/fixtures/other.yaml` | 0 | `Стоимость: 250.00 ₽` |
| C15 | Справка без расчёта | `--help` | 0 | Справка в stdout |
| C16 | Синтаксис YAML | `--weight 1 --distance 10 --config syntax.yaml` | 2 | `Invalid YAML` |
| C17 | Неверный тип корня | `--weight 1 --distance 10 --config list.yaml` | 2 | `Config root must be a mapping` |
| C18 | Нет раздела limits | `--weight 1 --distance 10 --config section.yaml` | 2 | `Missing required section: limits` |
| C19 | Необработанная ошибка limits | `--weight 1 --distance 10 --config empty.yaml` | 1 | `KeyError:` |
| C20 | Умолчания без секции logging | `--weight 1 --distance 10 --config nolog.yaml` | 0 | `Стоимость: 200.00 ₽` |
| C21 | Нет каталога для журнала | `--weight 1 --distance 10 --config folder.yaml` | 1 | `FileNotFoundError` |
| C22 | Нет раздела tariffs | `--weight 1 --distance 10 --config no-tariffs.yaml` | 2 | `Missing required section: tariffs` |
| C23 | Неизвестный параметр | `--weight 1 --distance 10 --foo` | 2 | `unrecognized arguments` |
| C24 | Вес выше максимума | `--weight 50.1 --distance 10` | 1 | `Ошибка ввода: weight must be in 0.1..50` |
| C25 | Расстояние ниже минимума | `--weight 1 --distance 0.9` | 1 | `Ошибка ввода: distance must be in 1..1000` |
| C26 | Экспресс от базовой цены | `--weight 1 --distance 10 --express` | 0 | `Стоимость: 260.00 ₽` |

## 3. Проверка журнала и конфигурации

В C01–C07 и C26 подтверждены записи с итоговой суммой в обоих каналах, в C08 и C09 — `Validation failed`. В C10–C12 файл не создаётся. В C13 присутствуют стек и `Unexpected error`. В C14 новый `alternative.log` пуст из-за уровня WARNING. В C19 файл уже открыт, но сообщение об отказе валидации отсутствует. В C20 используются имя `delivery.log` и уровень INFO по умолчанию.

Для C10 оставьте путь `nope.yaml` несуществующим. Для C13 и C14 в документацию включены [неполный тариф](fixtures/bad-tariffs.yaml) и [альтернативный тариф](fixtures/other.yaml). В C16–C22 использованы временные файлы в корне копии проекта. Для воспроизведения сохраните только указанный текст или измените копию исходного YAML согласно таблице.

| Файл | Точное содержимое или способ создания |
| --- | --- |
| syntax.yaml | `tariffs: [` |
| list.yaml | `[]` |
| section.yaml | `tariffs: {}` |
| empty.yaml | `{tariffs: {}, limits: {}}` |
| nolog.yaml | Копия штатного файла без всего раздела logging |
| folder.yaml | Копия штатного файла, в которой logging.file равен `absent_dir/delivery.log`. Каталога absent_dir нет. |
| no-tariffs.yaml | `limits: {}` |

В C19 и C21 код 1 отражает результат необработанного исключения Python в проверочной среде. Это наблюдение, а не гарантированный контракт CLI. Штатные тесты, эти примеры и [матрица](traceability.md) проверяют разные уровни поведения.
