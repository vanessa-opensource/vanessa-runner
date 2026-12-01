---
title: test
---

# test - Запуск тестов

Запуск тестов 1С: модульных через [Vanessa-ADD](https://github.com/vanessa-opensource/vanessa-add) (xUnit) и [YAxUnit](https://github.com/bia-technologies/yaxunit), функциональных (BDD) через Vanessa-ADD и в открытом сеансе Vanessa Automation.

```bash
vrunner test <подкоманда> [опции] [аргументы]
```

Отчёты о прогоне у всех подкоманд задаются общей парой `--report-format` / `--report-path` ([Отчёты о результатах](./reports)), покрытие кода - опциями `--coverage-*` ([Сбор покрытия тестами](./coverage)).

## xunit

Запускает тесты через обработку `xddTestRunner.epf` (xUnit for 1C) из vanessa-add и ждёт завершения 1С:Предприятия.

```bash
vrunner test xunit [опции] <TESTSPATH>
```

### Аргументы

| Аргумент | Переменная окружения | Описание |
|----------|---------------------|----------|
| `TESTSPATH` | `VRUNNER_TESTSPATH` | Каталог или файл с тестами; с `--config-tests` - имя расширения с тестами (значение с точкой передаётся загрузчику тестов из подсистем конфигурации). Поддерживается макрос `$addRoot` (каталог установки vanessa-add). Обязателен; в файле настроек - ключ `testspath` |

### Опции

| Опция | Переменная окружения | Описание |
|-------|---------------------|----------|
| `--workspace` | `VRUNNER_WORKSPACE` | Папка проекта (`workspaceRoot` для макросов `$workspace`), по умолчанию - текущий каталог |
| `--pathxunit` | `VRUNNER_PATHXUNIT` | Путь к `xddTestRunner.epf` (по умолчанию из vanessa-add) |
| `--reportsxunit` | `VRUNNER_REPORTSXUNIT` | _(устарела)_ Отчёты в виде `Формат{Путь};Формат{Путь}` |
| `--reportxunit` | - | _(устарела)_ Путь к отчёту jUnit |
| `--xddExitCodePath` | - | Путь к файлу статуса тестирования: `0` - пройдены, `1` - не пройдены |
| `--xddConfig` | - | Путь к конфигурационному файлу xUnitFor1C |
| `--testclient` | - | Тест-клиент: `Пользователь:Пароль:Порт`; `::` или `::Порт` - подставить `--db-user`/`--db-pwd` |
| `--testclient-additional` | - | Дополнительные параметры запуска тест-клиента |
| `--config-tests` | `VRUNNER_CONFIG_TESTS` | Загружать тесты, встроенные в конфигурацию |
| `--no-wait` | - | Не ожидать завершения 1С:Предприятия |
| `--xdddebug` | - | Выводить отладочные сообщения при прогоне |
| `--no-shutdown` | - | Не завершать 1С:Предприятие после тестов |
| `--clear-reports` | - | Удалять каталоги отчётов целиком перед запуском: у `allure` - сам каталог, у файловых форматов - каталог файла отчёта (`--report-path ./build/junit.xml` очистит весь `./build`) |

> Общие опции: [подключение к ИБ](./common-options#подключение-к-информационной-базе), [платформа](./common-options#платформа), [запуск клиента](./common-options#запуск-клиента), [отчёты](./reports), [покрытие](./coverage), [файл настроек](./common-options#файл-настроек).

Форматы `--report-format`: `junit`, `allure`, `json`, `mxl`, `genericexecution` либо полное имя генератора Vanessa-ADD (`ГенераторОтчетаJUnitXML`, `GenerateReportJUnitXML`, в том числе генератор-плагин). Если задан только `--report-path`, формат - `junit`. Те же форматы принимает устаревшая `--reportsxunit`: `junit{./build/junit.xml};allure{./build/allure}` - её оставили для случая, когда каждому генератору нужен свой путь.

Код возврата vrunner зависит от результата тестов только при заданном `--xddExitCodePath`: после прогона файл читается: `0` - успех, `2` - предупреждение, `1` и прочие значения - ошибка; если файла нет - предупреждение, команда успешна. С `--no-wait` файл не читается. Клиент запускается с ключом `/TESTMANAGER`.

### Примеры

```bash
# Запустить тесты и сформировать JUnit-отчёт
vrunner test xunit \
  --ibconnection /F./ib \
  --report-format junit \
  --report-path ./build/reports/junit.xml \
  --xddExitCodePath ./build/status.txt \
  ./tests

# Два формата за прогон - путь становится каталогом
vrunner test xunit \
  --ibconnection /F./ib \
  --report-format junit \
  --report-format allure \
  --report-path ./build/reports \
  ./tests

# Тесты из расширения, загруженного в базу
vrunner test xunit \
  --ibconnection /F./ib \
  --config-tests \
  --report-format junit \
  --report-path ./build/reports/junit.xml \
  ТестыКонфигурации

# Встроенные дымовые тесты vanessa-add (макрос $addRoot)
vrunner test xunit \
  --ibconnection /F./ib \
  '$addRoot/tests/smoke'

# С тест-клиентом (клиент-серверный режим)
vrunner test xunit \
  --ibconnection "/SMyServer\MyIB" \
  --testclient "Тест:password:1538" \
  --report-format junit \
  --report-path ./build/reports/junit.xml \
  ./tests
```

## yaxunit

Запускает модульные тесты [YAxUnit](https://github.com/bia-technologies/yaxunit). Внешняя обработка не нужна: движок и тесты работают как расширения конфигурации, vrunner формирует файл запуска `yaxunit.json` и запускает 1С:Предприятие с ключом `/C RunUnitTests=<файл>`.

```bash
vrunner test yaxunit [опции]
```

::: warning Подготовка ИБ
Перед запуском в базу должны быть загружены через [`cfe load`](./cfe) расширение-движок YAxUnit и расширения с тестовыми модулями, а конфигурация БД - обновлена (не указывайте `--no-update-db`). Безопасный режим у расширений должен быть выключен, иначе движок не прочитает файл запуска.
:::

### Опции

| Опция | Переменная окружения | Описание |
|-------|---------------------|----------|
| `--yaxunit-config` | `VRUNNER_YAXUNIT_CONFIG` | Готовый `yaxunit.json` - используется как есть; опции, из которых vrunner собирает файл запуска (фильтры, отчёт, `--exitcode`, `--project-path`, `--workspace`, `--show-report`, `--no-close`), игнорируются |
| `--ext` | `VRUNNER_YAXUNIT_EXT` | Имена расширений с тестами через запятую (`filter.extensions`) |
| `--modules` | - | Имена модулей с тестами через запятую (`filter.modules`) |
| `--tests` | - | Полные имена тестов через запятую: `Модуль.Тест` (`filter.tests`) |
| `--tags` | - | Теги тестов через запятую (`filter.tags`) |
| `--suites` | - | Имена наборов тестов через запятую (`filter.suites`) |
| `--report` | `VRUNNER_YAXUNIT_REPORT` | _(устарела)_ То же, что `--report-path` |
| `--exitcode` | `VRUNNER_YAXUNIT_EXITCODE` | Файл кода возврата, который пишет YAxUnit (`exitCode`): `0` - пройдены, `1` - есть ошибки |
| `--project-path` | `VRUNNER_PROJECT_PATH` | Каталог проекта для зависимостей `ФайлыПроекта` (`projectPath`), по умолчанию - текущий |
| `--workspace` | `VRUNNER_WORKSPACE` | Каталог рабочего пространства YAxUnit (`workspacePath`) |
| `--show-report` | - | Открывать форму отчёта после тестов |
| `--no-close` | - | Не закрывать 1С:Предприятие после тестов |
| `--no-wait` | - | Не ожидать завершения 1С:Предприятия |

> Общие опции: [подключение к ИБ](./common-options#подключение-к-информационной-базе), [платформа](./common-options#платформа), [запуск клиента](./common-options#запуск-клиента), [отчёты](./reports), [покрытие](./coverage), [файл настроек](./common-options#файл-настроек).

Форматы `--report-format`: `junit` (по умолчанию), `json`, `allure` - ровно один за прогон.

Опции фильтра комбинируются по «И»: `--ext МоиТесты --tags smoke` запустит тесты с тегом `smoke` только из расширения `МоиТесты`. Без фильтра выполняются все найденные тесты.

### Результат и код возврата

Если путь отчёта не задан (`--report-path` или устаревшая `--report`), отчёт формируется во временном файле в выбранном формате (по умолчанию jUnit). По отчёту jUnit vrunner печатает саммари и выставляет код возврата: `0` - все тесты пройдены, ошибка - есть провалы или ошибки либо отчёт не сформирован (не загружены движок или расширения с тестами). Для форматов `json` и `allure` выводится только путь к отчёту, код возврата от результата не зависит; то же при `--yaxunit-config` без `reportPath`.

```
YAxUnit: всего 12, успешно 11, провалено 1, ошибок 0, пропущено 0
  [x] МойМодуль.ПроверкаСложения - ожидали 4, получили 5
```

### Примеры

```bash
# Минимальный запуск: отчёт во временный файл, саммари в консоль
vrunner test yaxunit --ibconnection /F./ib

# Тесты из расширения с JUnit-отчётом для CI
vrunner test yaxunit \
  --ibconnection /F./ib \
  --ext МоиТесты \
  --report-format junit \
  --report-path ./build/reports/yaxunit.xml

# Только тесты с заданными тегами из конкретных модулей
vrunner test yaxunit \
  --ibconnection /F./ib \
  --modules МодульТестовКаталога,МодульТестовДокумента \
  --tags "smoke,critical"

# Готовый файл запуска
vrunner test yaxunit \
  --ibconnection /F./ib \
  --yaxunit-config ./yaxunit.json
```

Формат `yaxunit.json` описан в [документации YAxUnit](https://bia-technologies.github.io/yaxunit/).

## vanessa

Запускает сценарии в формате Gherkin через обработку `bddRunner.epf` (Vanessa-ADD) и ждёт завершения 1С:Предприятия.

```bash
vrunner test vanessa [опции]
```

### Опции

| Опция | Переменная окружения | Описание |
|-------|---------------------|----------|
| `--feature-path` | `VRUNNER_FEATUREPATH` | Каталог с фичами или файл `.feature`; поддерживается макрос `$addRoot`. Несовместим с `--ordinaryapp` |
| `--bddrunner-path` | `VRUNNER_PATHVANESSA` | Путь к `bddRunner.epf` (по умолчанию из vanessa-add) или к обработке Vanessa Automation |
| `--vanessasettings` | `VRUNNER_VANESSASETTINGS` | Файл настроек Vanessa-ADD (`VBParams`); относительный путь и макросы `$workspaceRoot`/`$workspace` разрешаются от `--workspace` |
| `--workspace` | `VRUNNER_WORKSPACE` | Папка проекта (`workspaceRoot`), по умолчанию - текущий каталог |
| `--scenario` | - | Имя сценария для выполнения; можно указать несколько раз. Только для Vanessa Automation |
| `--tags-ignore` | - | Теги игнорирования фич (`TagsIgnore`) |
| `--tags-filter` | - | Теги фильтрации фич (`TagsFilter`) |
| `--additional-keys` | - | Дополнительные параметры, передаваемые в `/C` |
| `--no-wait` | - | Не ожидать завершения 1С:Предприятия |

> Общие опции: [подключение к ИБ](./common-options#подключение-к-информационной-базе), [платформа](./common-options#платформа), [запуск клиента](./common-options#запуск-клиента), [отчёты](./reports), [покрытие](./coverage), [файл настроек](./common-options#файл-настроек).

Путь к фичам передаётся в Vanessa-ADD переменной окружения `VANESSA_FEATUREPATH` и переопределяет `КаталогФич` из файла настроек. Форматы `--report-format`: `junit`, `allure`, `cucumberjson`; для всех путь - каталог, поэтому `--report-path` обязателен. У `bddRunner.epf` нет ключей запуска для отчётов, поэтому vrunner накладывает их на настройки из `--vanessasettings` (исходный файл не меняется, опции командной строки перекрывают одноимённые настройки). Клиент запускается с ключом `/TESTMANAGER`.

`--scenario` выполняет только перечисленные сценарии файла `.feature`, структура сценария - со всеми строками примеров. Имя сравнивается целиком, с учётом регистра. Отбор есть только у Vanessa Automation (`--bddrunner-path` указывает на `vanessa-automation-single.epf`): vrunner записывает имена в настройку `СписокСценариевДляВыполнения` (`scenariofilter`) копии файла настроек, одноимённая настройка из `--vanessasettings` перекрывается. С `bddRunner.epf` команда завершается ошибкой.

### Примеры

```bash
# Запустить все фичи с настройками проекта
vrunner test vanessa \
  --ibconnection /F./ib \
  --feature-path ./features \
  --vanessasettings ./tools/vanessa/vb-params.json

# Фильтр по тегам
vrunner test vanessa \
  --ibconnection /F./ib \
  --feature-path ./features \
  --tags-filter "@smoke" \
  --tags-ignore "@wip"

# Выбранные сценарии одной фичи (Vanessa Automation)
vrunner test vanessa \
  --ibconnection /F./ib \
  --bddrunner-path ./tools/vanessa-automation-single.epf \
  --feature-path ./features/Catalog.feature \
  --scenario "Создание элемента" \
  --scenario "Удаление элемента"

# Одна фича и отчёты JUnit + Allure в каталог
vrunner test vanessa \
  --ibconnection /F./ib \
  --feature-path ./features/Catalog.feature \
  --report-format junit \
  --report-format allure \
  --report-path ./build/reports
```

Формат файла настроек Vanessa-ADD описан в репозитории [vanessa-add](https://github.com/vanessa-opensource/vanessa-add).

## Покрытие тестами

Все три подкоманды умеют собирать покрытие кода конфигурации и расширений: достаточно указать `--coverage-report` - путь к XML-отчёту (`generic` для SonarQube, `cobertura`, `clover`). Опции `--coverage-*`, сервер отладки и ограничения описаны на странице [Сбор покрытия тестами](./coverage).

```bash
vrunner test yaxunit --ibconnection /F./ib --coverage-report ./build/coverage.xml
```

## vanessa-mcp

Работа с уже открытым сеансом [Vanessa Automation](https://github.com/Pr-Mex/vanessa-automation) через её сервер MCP. Сеанс не перезапускается между прогонами, поэтому повторный запуск сценария не тратит время на старт 1С:Предприятия и загрузку Vanessa Automation.

```bash
vrunner test vanessa-mcp <start|run|status|stop> [опции]
```

::: warning Подготовка ИБ
Сервер MCP поднимает расширение [`client_mcp`](https://github.com/1c-neurofish/onec-client-mcp-devkit): оно должно быть загружено в базу менеджера тестирования под этим именем и активно. Нужна Vanessa Automation 1.2.043.47 или новее. Vanessa-ADD сервера MCP не имеет.
:::

Адрес сеанса у всех подкоманд задаётся одинаково:

| Опция | Переменная окружения | Описание |
|-------|---------------------|----------|
| `--mcp-host` | `VRUNNER_VANESSA_MCP_HOST` | Компьютер с сеансом Vanessa Automation, по умолчанию `localhost` |
| `--mcp-port` | `VRUNNER_VANESSA_MCP_PORT` | Порт сервера MCP, по умолчанию `9874` |

### start

Запускает на этом компьютере 1С:Предприятие в режиме менеджера тестирования (`/TESTMANAGER`) с Vanessa Automation и сервером MCP, дожидается ответа Vanessa Automation и возвращает управление. Сеанс остаётся открытым. Если сеанс по адресу уже отвечает, команда ничего не запускает.

| Опция | Переменная окружения | Описание |
|-------|---------------------|----------|
| `--vanessa-path` | `VRUNNER_VANESSA_AUTOMATION_PATH` | Путь к обработке Vanessa Automation (`vanessa-automation-single.epf`) |
| `--vanessasettings` | - | Файл настроек Vanessa Automation (`VBParams`). Настройки не должны запускать сценарии и завершать работу 1С:Предприятия |
| `--start-timeout` | - | Сколько секунд ждать ответа Vanessa Automation, по умолчанию `120` |

> Общие опции: [подключение к ИБ](./common-options#подключение-к-информационной-базе), [платформа](./common-options#платформа), [запуск клиента](./common-options#запуск-клиента), [файл настроек](./common-options#файл-настроек).

### run

Выполняет сценарии файла `.feature` в открытом сеансе и ждёт завершения прогона.

| Опция | Переменная окружения | Описание |
|-------|---------------------|----------|
| `--feature-path` | - | Файл `.feature`; каталог не принимается. Обязательна |
| `--scenario` | - | Имя сценария; по умолчанию выполняются все сценарии файла. Имя сравнивается целиком, с учётом регистра |
| `--no-wait` | - | Не ждать завершения: вывести идентификатор прогона и вернуть управление |

После завершения прогона команда выводит JSON: `runId` - идентификатор прогона, `isRunning`, `state` - состояние сеанса (`get_vanessa_automation_state`), `results` - результаты последнего выполненного сценария (`get_test_results`). Итог по всем сценариям прогона - в `state.currentScenario.counters`. Код возврата `1`, если есть упавшие сценарии или прогон остановлен; в этом случае после JSON выводится строка с ошибкой. С `--no-wait` выводятся только `runId` и `isRunning`.

### status

Выводит тот же JSON для последнего прогона сеанса.

| Опция | Переменная окружения | Описание |
|-------|---------------------|----------|
| `--run-id` | - | Идентификатор прогона. Vanessa Automation хранит результаты только последнего прогона: если он другой, команда завершается ошибкой |

### stop

Останавливает выполнение сценариев. Сеанс остаётся открытым.

### Примеры

```bash
# Открыть сеанс Vanessa Automation с сервером MCP
vrunner test vanessa-mcp start \
  --ibconnection /F./ib \
  --vanessa-path ./tools/vanessa-automation-single.epf

# Выполнить один сценарий и дождаться результата
vrunner test vanessa-mcp run \
  --feature-path ./features/Catalog.feature \
  --scenario "Создание элемента"

# Запустить файл целиком без ожидания, затем опросить и остановить
vrunner test vanessa-mcp run --feature-path ./features/Catalog.feature --no-wait
vrunner test vanessa-mcp status --run-id 3fa0d094-81e0-4911-b5e6-b3d4bf7a1e31
vrunner test vanessa-mcp stop
```
