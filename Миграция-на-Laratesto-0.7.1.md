В Laratesto 0.7.1 через Rector перенесли 142 класса и 1 186 тестовых методов.
Проверка обнаружения подтвердила совпадение всех 1 272 сценариев, включая
наборы данных. [Результаты запусков PHPUnit и Testo](https://github.com/ichinya/laratesto/wiki/%D0%A1%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-PHPUnit-vs-Laratesto-0.7.1-%28PHP-Testo-0.10.45%29).

## Подготовка и проверка переноса

В основном checkout обновлены `composer.json`, `composer.lock` и установленный
`ichinya/laratesto` до 0.7.1. Для сравнения исходные PHPUnit-тесты сохранены.
Rector применял изменения в отдельной копии исходного кода.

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

## Команды Rector

Из каталога `candidate`, с PHP 8.5.10 в PATH:

```powershell
php artisan laratesto:migrate-rector --path=tests --report=laratesto-residuals-dry.json --no-ansi
php artisan laratesto:migrate-rector --path=tests --apply --allow-dirty --report=laratesto-residuals-apply.json --no-ansi
php artisan laratesto:migrate-rector --path=tests --apply --allow-dirty --report=laratesto-residuals-second.json --no-ansi
```
