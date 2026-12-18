# Матрица трассировки

Автор — MK  
Версия документации 1.0.0 от 18.12.2026. Версия программы 0.1.0.

Краткие имена модулей относятся к `src/`. Имена `test_…` взяты из `tests/test_delivery.py`, а номера C — из [протокола запусков](verification.md). Для R20 зафиксировано фактическое ограничение обработки ошибок. Оно не является обещанием конкретного кода при любом сбое.

| ID | Требование | Модуль и функция | Документ и раздел | Тест или запуск | Статус |
| --- | --- | --- | --- | --- | --- |
| R01 | Вес от 0.1 до 50 кг включительно | `delivery.validate` | [Описание § 3.2](program.md) | `test_validate_weight_too_small` + [C06, C07, C08, C24](verification.md) | Подтверждено |
| R02 | Расстояние от 1 до 1000 км включительно | `delivery.validate` | [Описание § 3.2](program.md) | `test_validate_distance_too_big` + [C06, C07, C09, C25](verification.md) | Подтверждено |
| R03 | Отказ для bool при прямом вызове | `delivery.validate` | [Описание § 3.2](program.md) | `test_validate_rejects_bool` | Подтверждено |
| R04 | Цена до 1 кг и 10 км равна 200 ₽ | `delivery.base_cost` | [Описание § 3.3](program.md) | `test_base_cost_min_weight` + [C01](verification.md) | Подтверждено |
| R05 | Каждый начатый лишний кг стоит 50 ₽ | `delivery.base_cost` | [Записка § 3.2](note.md) | `test_base_cost_2_1_kg` + [C05](verification.md) | Подтверждено |
| R06 | До 10 км доплата равна нулю | `delivery.distance_cost` | [Описание § 3.3](program.md) | `test_distance_cost_within_included` + [C01](verification.md) | Подтверждено |
| R07 | Начатый лишний км стоит 20 ₽ | `delivery.distance_cost` | [Записка § 3.2](note.md) | `test_distance_cost_15_5_km` + [C05](verification.md) | Подтверждено |
| R08 | Экспресс добавляет 30 % | `delivery.calculate` | [Оператор § 3.1](operator.md) | `test_calculate_express` + [C02, C26](verification.md) | Подтверждено |
| R09 | Страхование добавляет 5 % | `delivery.calculate` | [Оператор § 3.2](operator.md) | `test_calculate_insurance` + [C03](verification.md) | Подтверждено |
| R10 | Оба флага дают +35 % от одной суммы | `delivery.calculate` | [Записка § 3.2](note.md) | `test_calculate_both_markups_additive` + [C04](verification.md) | Подтверждено |
| R11 | Вывести цену с двумя знаками и вернуть 0 | `cli.main` | [Описание § 7](program.md) | [C01, C02](verification.md) | Подтверждено |
| R12 | Вернуть 1 при выходе за пределы | `cli.main` | [Оператор § 4](operator.md) | [C08, C09](verification.md) | Подтверждено |
| R13 | Обрабатываемые ошибки YAML дают 2 | `config.load_config → cli.main` | [Оператор § 4](operator.md) | [C10, C16–C18, C22](verification.md) | Подтверждено |
| R14 | Некорректная команда даёт 2 до чтения YAML | `cli.build_parser → cli.main` | [Оператор § 4](operator.md) | [C11, C12, C23](verification.md) | Подтверждено |
| R15 | Исключение в расчёте даёт 3 и запись со стеком | `cli.main` | [Оператор § 4](operator.md) | [C13](verification.md) | Подтверждено |
| R16 | Выбрать другой тариф через --config | `config.load_config` | [Системный программист § 4](system.md) | [C14](verification.md) | Подтверждено |
| R17 | Дублировать INFO и ERROR в файл и stderr | `logger.setup_logger → cli.main` | [Системный программист § 3.2](system.md) | [C01, C08, C13](verification.md) | Подтверждено |
| R18 | Применять уровень и имя файла журнала | `logger.setup_logger` | [Системный программист § 3.2](system.md) | [C14, C20](verification.md) | Подтверждено |
| R19 | Справка завершается с кодом 0 | `cli.build_parser` | [Оператор § 3.1](operator.md) | [C15](verification.md) | Подтверждено |
| R20 | Различать сбой и штатную ошибку ввода | `cli.main → delivery.validate` | [Системный программист § 6](system.md) | [C19, C21](verification.md) | Наблюдение |
