# Как устроен Angular Spring Starter

Для запуска с чистого клона следуйте [README](../README.md#start). Compose запускает Angular в Nginx, Spring Boot и PostgreSQL. Для локальной разработки достаточно заполнить `.env` и выполнить `docker compose up --build -d --wait`.

## Где находятся настройки

| Путь                                                                                                                    | Назначение                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| [frontend/](../frontend/README.md)                                                                                      | Angular-приложение, Vitest, прокси для разработки, сборка браузерных файлов и Nginx.                                           |
| [backend/](../backend/README.md)                                                                                        | Spring Boot на Java и Kotlin, Maven, JUnit, Spotless, Flyway и инициализация ролей PostgreSQL.                                 |
| [e2e/](../e2e/README.md)                                                                                                | Отдельный npm-пакет для браузерных тестов Playwright. Его зависимости можно устанавливать отдельно от Angular.                 |
| [helm/](../helm/README.md)                                                                                              | Helm chart и команды для запуска тех же образов в локальном кластере Kubernetes.                                               |
| [compose.yml](../compose.yml) и [.env.example](../.env.example)                                                         | Сервисы, сети и том базы. Файл `.env.example` задаёт имена переменных, а Git игнорирует локальный `.env`.                      |
| [.editorconfig](../.editorconfig) и [.gitattributes](../.gitattributes)                                                 | Общие правила отступов и переводов строк в редакторе и Git. LF позволяет использовать те же текстовые файлы в Windows и Linux. |
| [prettier.config.mjs](../prettier.config.mjs) и [.prettierignore](../.prettierignore)                                   | Правила форматирования TypeScript, Angular-шаблонов и других поддерживаемых файлов. Шаблоны Helm проверяет Helm.               |
| [Настройки VS Code](../.vscode/settings.json), [расширения](../.vscode/extensions.json) и [cspell.json](../cspell.json) | Форматирование в редакторе, рекомендуемые расширения и общий словарь для английского и русского текста.                        |
| [quality.yml](../.github/workflows/quality.yml)                                                                         | Проверки на GitHub и архив готовых образов.                                                                                    |

## Как запрос попадает в Spring

```mermaid
flowchart LR
    browser["Браузер"] -->|"HTML и /api"| nginx["Nginx · порт 8081 на ПК"]
    nginx -->|"файлы из образа"| angular["Статика Angular"]
    nginx -->|"запросы /api"| spring["Spring Boot · порт 8080 в сети Docker"]
    spring -->|"JDBC и Flyway"| postgres["PostgreSQL · порт 5432 в сети Docker"]
    postgres --> data[("Том postgres-data")]
```

Обычная страница открывается с `/`. Когда в приложении появится контроллер, Angular сможет вызвать его относительным адресом, например `/api/items`. Nginx сохранит путь и отправит запрос в Spring. Порты Spring и PostgreSQL доступны внутри сети Compose. На машине опубликован только порт Nginx, по умолчанию `127.0.0.1:8081`.

При разработке интерфейса `npm start` включает Angular dev server на 4200. Он показывает изменения после сохранения и пересылает `/api` в работающий Compose-стек. Поэтому адрес запроса в коде Angular одинаковый при разработке и при запуске собранного образа. [Маршрутизация Nginx](../frontend/nginx/default.conf) · [Прокси Angular](../frontend/proxy.conf.json)

В Compose Nginx узнаёт адрес Spring через DNS Docker `127.0.0.11`. При пересоздании backend-контейнера его IP может измениться. Nginx заново разрешает имя `backend` и продолжает отправлять запросы по тому же маршруту. Dev server Angular обращается к Nginx через опубликованный порт, поэтому после изменения `FRONTEND_PORT` этот порт нужно обновить и в прокси Angular. [Подключение к Spring](../frontend/nginx/backend-upstream.conf)

## PostgreSQL и миграции

Compose сначала запускает PostgreSQL и ждёт появления его TCP-сервера через `pg_isready`. Затем запускается Spring. На новом томе образ PostgreSQL выполняет `postgres-roles.sh`. Скрипт разделяет администратора, роль миграций и роль приложения. Spring получает два последних пароля и при запуске применяет миграции.

| Файл                                                                                                                  | Назначение                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [compose.yml](../compose.yml) и [.env.example](../.env.example)                                                       | Три сервиса, адреса в сети Docker, имя тома и внешние параметры. Рабочие пароли хранятся в локальном `.env`. |
| [postgres-roles.sh](../backend/postgres-roles.sh)                                                                     | Создаёт роли при инициализации пустого хранилища.                                                            |
| [application.properties](../backend/src/main/resources/application.properties)                                        | Передаёт JDBC и Flyway настройки PostgreSQL. Flyway и JDBC используют разные учётные записи.                 |
| [V1__baseline.sql](../backend/src/main/resources/db/migration/V1__baseline.sql)                                       | Начальная миграция. Следующие изменения схемы получают новые номера.                                         |
| [PostgresMigrationPlaceholders.java](../backend/src/main/java/com/example/starter/PostgresMigrationPlaceholders.java) | Подставляет имя роли JDBC в SQL-миграции как правильно экранированный идентификатор.                         |

Для первой таблицы можно добавить `V2__create_readings.sql` и дать приложению нужные права.

```sql
CREATE TABLE public.readings (value integer NOT NULL);
GRANT SELECT ON TABLE public.readings TO ${app_role};
```

`docker compose down` остановит сервисы и сохранит данные. Тот же `STARTER_PROJECT_NAME` повторно подключает том прежнего полного стека. У старого режима «только БД» был отдельный том с суффиксом проекта `-db`. Если в нём есть данные, перенесите их через резервную копию. Смена значений в `.env` не меняет пароли существующих ролей PostgreSQL.

## Что собирается

| Файл                                                                                                                                        | Назначение                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| [frontend/package.json](../frontend/package.json) и [lock-файл](../frontend/package-lock.json)                                              | Устанавливают Angular с зафиксированными зависимостями и дают команды `start`, `build` и `test`.                                        |
| [angular.json](../frontend/angular.json) и [tsconfig.json](../frontend/tsconfig.json)                                                       | Выбирают конфигурацию Angular CLI, строгую проверку типов и стабильный путь для браузерной сборки `dist/app/browser/`.                  |
| [main.ts](../frontend/src/main.ts), [app.config.ts](../frontend/src/app/app.config.ts) и [app.routes.ts](../frontend/src/app/app.routes.ts) | Запускают Angular, регистрируют HTTP-клиент и маршрутизацию. Стартовая страница находится в [home.html](../frontend/src/app/home.html). |
| [backend/pom.xml](../backend/pom.xml) и [StarterApplication.java](../backend/src/main/java/com/example/starter/StarterApplication.java)     | Собирают исполняемый `app.jar` и запускают Spring. Java и Kotlin компилируются в один артефакт.                                         |
| [frontend/Dockerfile](../frontend/Dockerfile)                                                                                               | Собирает Angular в Node и копирует браузерные файлы в непривилегированный Nginx.                                                        |
| [backend/Dockerfile](../backend/Dockerfile)                                                                                                 | Собирает JAR в Maven и копирует его в непривилегированный контейнер с JRE.                                                              |
| [quality.yml](../.github/workflows/quality.yml)                                                                                             | GitHub Actions собирает два образа после push и в PR. Оба попадают в один скачиваемый архив.                                            |

Локальный Compose и GitHub используют одни и те же Dockerfile. У каждого приложения своя сборка. Frontend проходит стадию сборки в Node.js, после чего Nginx получает статику из `dist/app/browser/`. Backend компилируется в Maven. Плагин Spring Boot собирает исполняемый JAR, а рабочий образ содержит JRE и `app.jar`. PostgreSQL берётся из закреплённого официального образа и запускается при развёртывании.

## Что происходит при сохранении, коммите и push

При сохранении в VS Code расширение Prettier форматирует поддерживаемые файлы по правилам репозитория. Для Java и Kotlin правила применяет Spotless через команды Maven. Git сохраняет подготовленные изменения при коммите. В чистом клоне у стартера нет pre-commit hook. CI запускается после push и при открытии или обновлении pull request. GitHub может требовать успешный **Quality Gate** через правила защиты ветки.

```mermaid
flowchart LR
    changes["Push или pull request"] --> backend["Maven verify и образ Spring"]
    backend --> frontend["Vitest, сборка Angular и образ Nginx"]
    frontend --> stack["Compose с этими образами и PostgreSQL"]
    stack --> e2e["Playwright в Chromium"]
    e2e -->|успех| artifact["starter-images.tar"]
```

Workflow вызывает сборку с `RUN_TESTS=true`. Backend выполняет `mvn verify` и проверяет JUnit и Spotless. Frontend запускает Vitest и production-сборку. Затем GitHub устанавливает зависимости из отдельного lock-файла `e2e/`, проверяет типы тестов и устанавливает Chromium. Compose стартует с `--no-build` и запускает те же образы. CI использует отдельное имя проекта, временные пароли и отдельный том PostgreSQL. После Playwright Compose удаляет временный стек и его том.

При успешной проверке CI сохраняет два образа Linux amd64 в `starter-images.tar`. Оба тега привязаны к `GITHUB_SHA`. Для push это коммит, который отправили в ветку. Для PR это тестовый merge-коммит, на котором GitHub проверяет слияние. Для выкладки удобно брать архив из успешного push в `main`. Скачанный архив позволяет загрузить те же образы и запустить их повторно. [Workflow](../.github/workflows/quality.yml) · [Как запустить билд из CI](../README.md#run-a-ci-build)

## Ручные модульные тесты

Команда `npm test` из `frontend/` запускает Vitest. Пример проверяет заголовок стартовой страницы. Команда `mvn test` из `backend/` запускает JUnit. Пример проверяет, как Spring подставляет имя роли JDBC в миграцию Flyway. Оба теста выполняются без контейнеров и базы. [Команды из корня](../README.md#run-tests) · [Тест Angular](../frontend/src/app/home.spec.ts) · [Тест Java](../backend/src/test/java/com/example/starter/PostgresMigrationPlaceholdersTest.java)

Обычная локальная сборка через Compose использует Dockerfile с выключенным `RUN_TESTS`. Модульные тесты можно запускать отдельно по мере разработки.

## Форматирование Java и Kotlin

Spotless запускает `google-java-format` для Java и `ktlint` для Kotlin. Он проверяет исходники и тесты. Команда `spotless:apply` правит файлы, а `spotless:check` показывает нарушения. В CI backend собирается через `mvn verify`, поэтому нарушение форматирования останавливает сборку образа. При обычной сборке Compose Maven выполняет `package`, а в VS Code Spotless запускается командой Maven из терминала. [Команды](../backend/README.md#run-checks-locally) · [Конфигурация Maven](../backend/pom.xml)

## Браузерные тесты

Playwright открывает уже запущенный стек в Chromium. По умолчанию это Compose на `127.0.0.1:8081`. Переменная `E2E_BASE_URL` позволяет указать другой порт или адрес развёрнутого приложения. Первый сценарий проверяет заголовок Angular и отправляет запрос из браузера через Nginx на `/api`. Spring возвращает JSON с кодом 404 и путём запроса для отсутствующего маршрута. Так тест проверяет проксирование ещё до появления прикладного API. Тесты пользовательских фич можно добавлять в ту же папку. [Сценарий Playwright](../e2e/tests/stack.spec.ts) · [Ручной запуск](../e2e/README.md)

## Kubernetes и Helm

Chart в `helm/starter` разворачивает те же образы в Kubernetes. Helm формирует манифесты из `templates/` и значений `values.yaml`. Kubernetes запускает Angular и Spring через два Deployment, а PostgreSQL через StatefulSet с постоянным томом. Локальный кластер kind получает образы из Docker. Доступ из браузера во время проверки даёт `kubectl port-forward`. [Ручной запуск](../helm/README.md) · [Параметры chart](../helm/starter/values.yaml)

```mermaid
flowchart LR
    browser["Браузер · localhost:8082"] -->|port-forward| frontend["Service frontend → Nginx + Angular"]
    frontend -->|"/api"| backend["Service backend → Spring"]
    backend -->|JDBC| postgres["Service postgres → PostgreSQL"]
    postgres --> pvc[("Том по PVC")]
```

| Файл                                                                       | Назначение                                                                                                |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| [Chart.yaml](../helm/starter/Chart.yaml)                                   | Имя, тип и версия chart.                                                                                  |
| [frontend.yaml](../helm/starter/templates/frontend.yaml)                   | Запускает Nginx и даёт ему внутренний Service. Подключает конфигурацию upstream через ConfigMap.          |
| [frontend-upstream.yaml](../helm/starter/templates/frontend-upstream.yaml) | Указывает адрес Spring по имени Service.                                                                  |
| [backend.yaml](../helm/starter/templates/backend.yaml)                     | Запускает Spring, передаёт адрес БД и ссылки на ключи Secret для JDBC и Flyway.                           |
| [postgres.yaml](../helm/starter/templates/postgres.yaml)                   | Запускает PostgreSQL с внутренним Service и запрашивает том через PVC.                                    |
| [postgres-init.yaml](../helm/starter/templates/postgres-init.yaml)         | Передаёт в PostgreSQL существующий `backend/postgres-roles.sh`, который Helm получает через `--set-file`. |

Общий [`default.conf`](../frontend/nginx/default.conf) задаёт маршруты Angular и `/api`. Compose использует [`backend-upstream.conf`](../frontend/nginx/backend-upstream.conf) из образа с DNS Docker. Kubernetes подставляет файл с адресом своего Service. При изменении этого файла Deployment обновляет Pods Nginx.

Kubernetes направляет запросы только в готовые Pods. Для Nginx проверяется ответ на `/`, для Spring проверяется TCP-порт, а для PostgreSQL используется `pg_isready`. Flyway повторяет подключение во время первого запуска PostgreSQL, пока образ инициализирует базу. PostgreSQL берёт пароли трёх ролей из заранее созданного Secret. Spring получает только пароли прикладной роли и роли миграций. Имя PVC привязано к имени Helm-релиза. При повторной установке в том же namespace с тем же именем релиза PostgreSQL подключает прежний том.

Это ручной режим для локального кластера. Проверка push и PR использует Compose. Для доступа извне в целевом окружении понадобится настроить маршрутизацию, а для ограничения трафика между Pods — NetworkPolicy на поддерживающей её сетевой реализации кластера.

## Как готовый билд попадает на окружение

На отдельном Linux-сервере можно загрузить архив в Docker и запустить Compose с `--no-build`. Для запуска нужны Compose-файл и скрипт инициализации PostgreSQL из той же ревизии, а также `.env` окружения. Для публичного доступа TLS завершается на серверном reverse proxy, который направляет запросы на опубликованный локальный порт Nginx. Имя Compose-проекта определяет, какой том подключится при обновлении приложения.

В Kubernetes внешний кластер получает те же образы через registry. Helm передаёт их ссылки в Deployment. Настройки домена, маршрутизации, TLS, Secret и StorageClass зависят от окружения. В обоих режимах приложение запускается из сборки, которую уже проверил CI.
