<a name="проверка-миграции-phpunit--testo"></a>

Историческая проверка встроенного конвертера Laratesto 0.7.0. Следующий этап описан в [отчёте о миграции через Rector](https://github.com/ichinya/laratesto/wiki/%D0%9C%D0%B8%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%BD%D0%B0-Laratesto-0.7.1).

Дата: 2026-09-07. Исходный commit: `c895c36305bae53e9a3b5a0f2915283da5ba375f`.

**Автоматическая миграция выполнена частично и не прошла проверку.**
Созданные тесты в `tests/Testo` являются кандидатом для дальнейшей доработки.
Исходные PHPUnit-тесты сохранены, поэтому `php artisan test` выполняет оба набора.

## Окружение и установка

| Компонент | Проверенная версия |
| --- | --- |
| PHP | 8.5.10, Windows x64 NTS |
| Laravel | 13.25.0 |
| PHPUnit | 13.3.1 |
| ichinya/laratesto | 0.7.0 |
| testo/testo | 0.10.45 |
| testo/bridge-mockery | 0.1.2 |

Установлены dev-зависимости `ichinya/laratesto` и `testo/bridge-mockery`.
Версии ранее установленных зависимостей не изменились.
В `testo.php` добавлены отдельные Unit/Feature suites, NamingConventionPlugin,
MockeryPlugin, LaravelPlugin и переменные окружения из `phpunit.xml`.

Для локального запуска использован PHP из `.laratesto-check/php-8.5.10`;
его каталог добавлялся в `PATH` процесса, чтобы дочерние процессы также
использовали PHP 8.5. Системный PHP 8.4 не подходит требованиям проекта.
Ассеты предварительно собраны командой `npm run build`.

## Результат

| Проверка | Результат |
| --- | --- |
| PHPUnit до установки | 1266 сценариев: 1257 прошли, 1 failure, 8 skipped |
| Миграция Unit | 43 файла созданы, 8 отказов, 4 предупреждения |
| Миграция Feature | 86 файлов созданы, 6 отказов, 4 предупреждения |
| Testo после пяти исправлений генерации | 1072 теста: 921 passed, 18 failed, 126 error, 5 aborted, 1 risky, 1 skipped |
| PHPUnit после установки и миграции | 1266 сценариев: 1258 прошли, 8 skipped, ошибок нет |
| Общий php artisan test | Оба набора выполнены; exit 1 из-за Testo |
| Сопоставление обнаруженных тестов | Все 1072 сценария из преобразованных исходных файлов обнаружены; лишних нет |
| Осталось без конвертации | 194 исходных сценария в 14 файлах |
| PHP lint созданных файлов | 129 файлов без синтаксических ошибок после исправлений |
| Composer validate --strict / check-platform-reqs | Успешно |
| Pint для testo.php | Успешно |

129 созданных файлов включают 127 файлов `*Test.php` и два вспомогательных
файла `PaymentModesDemo.php`, `PaymentControllerTestNew.php`. Последние два
не обнаруживаются стандартными соглашениями об именах ни в исходном
PHPUnit-прогоне, ни в Testo.

Исходный сбой до установки:
`TargetDatabaseAdminInvariantContractTest::dead_worker_without_cleanup_disposition_blocks_feature_parent_downstream_cleanup`,
`tests/Feature/TargetDatabaseAdminInvariantContractTest.php:347`.
В повторном полном PHPUnit-прогоне этот сбой не воспроизвёлся; исходный тест
не менялся. Причина его нестабильности в этой задаче не исследовалась.

## Подтверждённые проблемы

1. **Конфликт импортов.** Конвертер добавил `use Testo\Assert` в четыре файла,
   уже содержащие `AssertableInertia as Assert`. PHP не мог загрузить эти файлы.
   В созданных копиях `AuditLogControllerTest`, `DashboardTest`,
   `EmployerBalanceCarryOverTest`, `WelcomeTest` псевдоним Inertia и его
   аннотации типов переименованы в `InertiaAssert`.
2. **Оставленный трейт.** В `RealUsersPermissionTest` конвертер создал
   `#[RefreshDatabase]`, но не удалил `use RefreshDatabase;` с комментарием
   в той же строке. Теперь импорт указывал на класс атрибута, и класс теста
   не загружался. В созданной копии удалено только использование трейта.
3. **Неподдерживаемые методы проходят конвертацию.** 112 runtime errors
   вызваны отсутствующим `LaravelResponse::assertInertia()`. Остальные
   примеры: `assertSessionHasNoErrors()`, `viewData()`, `assertJsonCount()`,
   `assertJsonMissing()`, `assertCookie()`, `assertServerError()`,
   `withMiddleware()`, `withExceptionHandling()`, `mock()`.
   Пять тестов прерваны в setup из-за `withoutVite()`.
4. **Потеря настройки проектного TestCase.** Созданные классы наследуют
   непосредственно `Laratesto\Testing\LaravelTestCase`. Настройка
   `NativeAtomicAddArrayStore` из `tests/TestCase.php` не перенесена.
   При проверке 2FA приложение сообщает, что cache store не поддерживает
   native atomic add; HTTP-сценарии получают 500. Проектный bootstrap требует
   отдельного переноса с сохранением порядка инициализации.
5. **Изменена семантика сообщения исключения.** Пара PHPUnit
   `expectException(RuntimeException::class)` / `expectExceptionMessage(...)`
   преобразована в два независимых `Expect::exception(...)`, второе для
   `Throwable` с `withMessage(...)`. Дополнительный минимальный пример
   подтвердил: точное сообщение проходит, но сообщение с ожидаемой подстрокой
   и дополнительным текстом проходит в PHPUnit и падает в Testo.
   Следовательно, сама пара ожиданий не является достаточным условием сбоя:
   конвертация теряет substring-семантику `expectExceptionMessage()`.
   В Testo доступен `withMessageContaining(...)`. Сценарии в
   `TwoFactorRecoveryServiceTest` и `TargetDatabaseAuditUtcContractTest`
   падают на проверке ожиданий.
6. **Совместимость команды CI.** Пакет заменяет `php artisan test`.
   Существующая CI-опция `--min=70` больше не принимается:
   `The "--min" option does not exist.` Полная совместимость текущего
   coverage workflow не подтверждена; локальный coverage не запускался.

Исходные результаты генерации сохранены отдельно; изменения в пяти файлах
потребовались для загрузки и проверки всего созданного набора. Прикладной код,
исходные PHPUnit-тесты и код в `vendor` для обхода runtime failures не менялись.

## Отказы конвертера

| Файлы относительно tests/ | Причина |
| --- | --- |
| Unit/AuditLogTest.php | assertModelExists |
| Unit/EmployerMonthlyBalanceServiceTest.php | Data providers |
| Unit/Security/TemporaryReport/TemporaryReportFieldCatalogTest.php | Lifecycle чистого PHPUnit |
| Unit/TargetAdminInvariantAcquisitionBoundaryTest.php | Data providers |
| Unit/TargetAdminInvariantCleanupHandoffTest.php | assertDirectoryExists / assertDirectoryDoesNotExist |
| Unit/TargetAdminInvariantDurableOwnerTest.php | Data providers |
| Unit/TargetAdminInvariantIdentityLifecycleTest.php | Data providers |
| Unit/TargetAdminInvariantIsolatedIdentityTest.php | Data providers |
| Feature/Auth/TwoFactorChallengeTest.php | Data providers |
| Feature/Auth/TwoFactorMigrationTest.php | Data providers |
| Feature/Security/TemporaryReportAuditVisibilityTest.php | assertEqualsCanonicalizing |
| Feature/Security/TemporaryReportTargetDbRaceTest.php | PHPUnit test doubles |
| Feature/Settings/TwoFactorSettingsTest.php | Data providers |
| Feature/TargetDatabaseAdminInvariantContractTest.php | Data providers |

Выполнен встроенный `laratesto:migrate-phpunit`, поставляемый с релизом 0.7.0.
Он помечен deprecated. Рекомендованный в
[документации релиза](https://github.com/ichinya/laratesto/blob/v0.7.0/README.md#migrating-with-rector)
отдельный пакет `ichinya/laratesto-rector` не найден в стабильном или dev-каталоге
Packagist при этой проверке. Rector-миграция не запускалась.

## Команды и свидетельства

Команды ниже требуют PHP 8.5 с расширениями проекта:

```sh
composer require --dev ichinya/laratesto testo/bridge-mockery
php artisan laratesto:migrate-phpunit tests/Unit --dry-run
php artisan laratesto:migrate-phpunit tests/Feature --dry-run
php artisan laratesto:migrate-phpunit tests/Unit
php artisan laratesto:migrate-phpunit tests/Feature
php artisan test --testo-only
php artisan test --legacy-only
```

Итоговая проверка обоих наборов с сохранением отчётов:

```sh
php artisan test --no-ansi --testo-arg=--no-ansi --testo-arg=--log-json=.laratesto-check/testo-verified.json --testo-arg=--log-junit=.laratesto-check/testo-verified.xml --legacy-arg=--colors=never --legacy-arg=--log-junit=.laratesto-check/phpunit-after.xml
```

Повторная генерация в текущую папку обнаружит ручные исправления как конфликт;
`--force` перезапишет их, поэтому его не использовали.

Локальные логи и исходный результат генерации находятся в игнорируемом каталоге
`.laratesto-check/`: `migrate-unit.log`, `migrate-feature.log`,
`generated-original/`, `generated-lint-failures.json`, `manual-adjustments.txt`,
`phpunit-before.xml`, `testo-verified.json`, `testo-verified.xml`,
`phpunit-after.xml`, `verification.log`, `summary.json`.
JSON Testo содержит failed/error; подробности aborted/risky также отражены
в JUnit XML и `summary.json`.

Хеши всех 207 исходных файлов в `tests` и существующего изменения
`package-lock.json` сверены с сохранённым состоянием: изменений нет.
Коммит, push и изменение CI не выполнялись.
