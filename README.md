# WB Space: сервис атрибутов карточек

Сервис возвращает типизированные атрибуты по списку артикулов. Шлюз на Go принимает HTTP-запросы, читает события из Kafka и нормализует значения. По gRPC он передаёт их ядру на C++20. Ядро хранит атрибуты по колонкам, применяет обновления с учётом версии карточки и сохраняет данные вместе с позициями чтения Kafka в снапшотах.

Этот репозиторий содержит материалы проектирования. Код сервиса, инструкции по запуску и тесты находятся в [wb-card-attrs](https://github.com/mxewwy/wb-card-attrs).

## Параметры варианта 2

| Параметр | Значение |
|---|---|
| Размер батча (`BATCH_MAX`) | до 500 артикулов |
| Партиции снапшота (`PARTITIONS`) | 8 |
| Число сохраняемых версий при одной схеме (`SNAPSHOT_KEEP`) | 2 |
| Ключ с приоритетом `specs` (`RESOLVE_SPECS_FIRST`) | `items_in_pack` |

## Материалы по заданиям

| Задание | Материалы |
|---|---|
| 2.1. Требования и декомпозиция | [Бриф](docs/task-2.1.md), [диаграмма компонентов](docs/components.drawio) |
| 2.2. Архитектурные решения | [Колоночное ядро](docs/adr/0003-core-cpp-columnar.md), [параметры варианта](docs/adr/0004-variant-2.md), [оценка памяти и стоимости шардирования](docs/napkin-2.2.md) |
| 2.3. Совместимость | [Чек-лист этапа проектирования](docs/compatibility-checklist.md), [проект формата снапшота](core/README.md), [оценка окна отката](docs/estimate-2.3.md) |
| 2.4. Реализация ядра | [Исходники и тесты ядра](https://github.com/mxewwy/wb-card-attrs/tree/stage-2/core), [контракт проверки](https://github.com/mxewwy/wb-card-attrs/blob/stage-2/docs/verification-contract.md) |
| 2.5. Метрики и инциденты | [Пороги алертов](https://github.com/mxewwy/wb-card-attrs/blob/stage-3/docs/adr/0005-observability-alerts.md), [дашборд Grafana](https://github.com/mxewwy/wb-card-attrs/blob/stage-3/deploy/grafana/dashboards/card-attrs.json), [оценка объёма метрик и логов](https://github.com/mxewwy/wb-card-attrs/blob/stage-3/docs/estimate-2.5.md) |
| Этап 4. Сборка и проверка | [Чек-лист DoD и отчёты](https://github.com/mxewwy/wb-card-attrs/blob/stage-4/docs/stage4/dod.md), [изменения для ревью (PR №2)](https://github.com/mxewwy/wb-card-attrs/pull/2) |

В [прогоне GitHub Actions для варианта 2](https://github.com/mxewwy/wb-card-attrs/actions/runs/51077549365) проверены восстановление после остановки ядра и переход к предыдущему снапшоту при повреждении последнего. Логи сохранены в артефакте `stage3-evidence`.

В [полном прогоне этапа 4](https://github.com/mxewwy/wb-card-attrs/actions/runs/51088672206) прошли все пять стадий `make ci`, 14 из 14 сценариев gRPC и 27 из 27 сценариев HTTP, включая задержку и потерю связи с Kafka через Toxiproxy. Проверен коммит [`e87ccbd`](https://github.com/mxewwy/wb-card-attrs/commit/e87ccbde1dced2b4644b88352954130773374b45).
