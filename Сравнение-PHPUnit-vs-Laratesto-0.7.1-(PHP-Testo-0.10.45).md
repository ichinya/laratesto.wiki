# Laratesto 0.7.1: Rector и сравнение PHPUnit / Testo

Дата: 2026-09-08. Исходный commit: `a38dd75c8da14f0fa6172634b8084c28c1fa7d5a`.

Миграция через Rector выполнена полностью для обнаруженного набора: 142 класса,
1 186 тестовых методов, 1 272 сценария с учётом data providers. PHPUnit и Testo
обнаруживают одинаковые идентификаторы сценариев, без потерь и дублей.
Оба полных запуска завершились с кодом 0: 1 264 passed и 8 skipped.

## Результаты

Запуски выполнены последовательно: сначала исходный PHPUnit, затем мигрированный
Testo. Для обоих использован PHP 8.5.10 NTS с одинаковым PHP в PATH, SQLite
`:memory:`, тестовым окружением из `phpunit.xml` / `.env.testing`, без coverage.
Миграция и проверка обнаружения завершились до начала замеров.

| Инструмент | Всего | Прошли | Пропущены | Сбои / ошибки | Полное время процесса |
| --- | ---: | ---: | ---: | ---: | ---: |
| PHPUnit 13.3.1 | 1 272 | 1 264 | 8 | 0 | 223,136 с |
| Testo 0.10.45 + Laratesto 0.7.1 | 1 272 | 1 264 | 8 | 0 | 173,309 с |

В этом единственном последовательном прогоне Testo занял на 49,827 с, или 22,3%,
меньше времени. Это наблюдение для текущего набора и окружения.

Время измерялось внешним `Stopwatch` вокруг запуска PHP. Собственные таймеры имеют
другие границы: CLI PHPUnit сообщил 221,217 с, JUnit PHPUnit — 220,646 с;
CLI Testo сообщил 171,68 с, JSON Testo — 171,611 с. В таблице сравнивается
именно полное время процесса по одной методике.

PHPUnit выполнил 8 931 assertions, Testo — 9 005; счётчики assertions у инструментов
различаются. У Testo нет aborted или risky. В обоих JUnit-отчётах по 1 272 сценария.
Идентификаторы восьми пропущенных сценариев совпадают: шесть из
`TemporaryReportTargetDbRaceTest`, по одному из `TargetDatabaseAdminInvariantContractTest`
и `TargetDatabaseAuditUtcContractTest`. Их поведение этим прогоном не проверено.

## Миграция

В основном checkout обновлены `composer.json`, `composer.lock` и установленный
`ichinya/laratesto` до 0.7.1. Для сравнения исходные PHPUnit-тесты сохранены.
Rector применял изменения в отдельной копии текущего исходного кода:

`.laratesto-check/rector-071-20260908/candidate/`

Копия содержит собственный `vendor`, `.env.testing`, собранные ресурсы и `testo.php`.
Конфигурация Testo выбирает рекурсивно `*Test.php` в `tests/Unit` и `tests/Feature`,
повторяя выбор файлов PHPUnit. Вспомогательные PHP-файлы доступны через autoload.
Старый результат миграции 0.7.0 в корневом `tests/Testo` в это сравнение не входит
и остаётся историческим кандидатом из предыдущей проверки.

Rector-пакет подключён только в копии через Composer path repository из
`packages/rector` того же тега `v0.7.1`, commit
`29bf1316c3cc8dafd89499a0f4b3dbf089fcc1b8`. Его установленная копия побайтово
совпадает с исходниками тега. Зависимости: Rector 2.6.2, `testo/bridge-rector` 0.2.4;
Laravel 13.25.0. Локальная Composer-метка Rector-пакета — `dev-main`, исходники
при этом закреплены на теге 0.7.1.

Выполнены dry-run, apply и повторный apply с отдельным пустым TEMP/TMP для каждого
прохода. Все три завершились с кодом 0 и нулём manual residuals. Первый apply
изменил 145 файлов. Повторный apply не изменил ни одного байта в 209 файлах `tests`.
Синтаксических ошибок нет; ни один из 142 тестовых классов не наследуется от PHPUnit.
Обнаружение через Testo SuiteProvider и перечисление статических data providers
дали точное совпадение всех 1 272 идентификаторов с PHPUnit до запуска тестовых тел.

Ручных исправлений результата Rector не делалось. Для `--allow-dirty` использована
заранее сохранённая копия исходников; этот флаг применялся только внутри `candidate`.

## Команды и свидетельства

Из каталога `candidate`, с PHP 8.5.10 в PATH:

```powershell
php artisan laratesto:migrate-rector --path=tests --report=laratesto-residuals-dry.json --no-ansi
php artisan laratesto:migrate-rector --path=tests --apply --allow-dirty --report=laratesto-residuals-apply.json --no-ansi
php artisan laratesto:migrate-rector --path=tests --apply --allow-dirty --report=laratesto-residuals-second.json --no-ansi
```

После проверки миграции, из основного checkout:

```powershell
php vendor/bin/phpunit --colors=never --log-junit=.laratesto-check/rector-071-20260908/phpunit.xml
```

После завершения PHPUnit, из каталога `candidate`:

```powershell
php vendor/bin/testo run --no-ansi --no-coverage --log-json=../testo.json --log-junit=../testo.xml
```
