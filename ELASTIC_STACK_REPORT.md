# Домашнее задание 15. Система сбора логов Elastic Stack

Стенд развёрнут на Ubuntu 26.04 LTS в VMware. Все компоненты Elastic Stack работают на версии `8.19.26`. Конфигурации подготовлены с нуля для варианта повышенной сложности, без использования директории `help`.

## Задание 1. Развёртывание стека

| Контейнер | Назначение |
| --- | --- |
| `es-hot` | Узел Elasticsearch с ролями `master`, `data_hot`, `data_content` и `ingest`. Шаблон `logstash-docker-*` направляет Docker-логи на hot-узел |
| `es-warm` | Узел Elasticsearch с ролью `data_warm`. Шаблон `logstash-tcp-*` направляет тестовые TCP-события на warm-узел |
| `logstash` | Принимает логи Filebeat по Beats на порту 5044 и отдельные JSON-сообщения по TCP на порту 5000 |
| `filebeat` | Читает `*-json.log` контейнеров через `filestream` и отправляет события в Logstash |
| `kibana` | Позволяет просматривать события Elasticsearch через Data Views и Discover |

### Конфигурации

- [Docker Compose](compose.yaml)
- [Pipeline Logstash](logstash.conf)
- [Настройки Filebeat](filebeat.yml)
- [Настройки Kibana](kibana.yml)
- [Шаблон индексов Docker для hot-узла](template-hot.json)
- [Шаблон индексов TCP для warm-узла](template-warm.json)

### Запуск

Из каталога с `compose.yaml`:

```bash
sudo env DOCKER_LOG_ROOT="$(sudo docker info --format '{{.DockerRootDir}}')" docker compose up -d --wait --wait-timeout 600
sudo docker ps --filter 'label=com.docker.compose.project=netology-elk-15'
```

Elasticsearch, Kibana и TCP-вход Logstash опубликованы на локальном интерфейсе `127.0.0.1` на портах `9200`, `5601` и `5000`. Аутентификация Elasticsearch отключена для локального стенда.

На скриншоте пять контейнеров в состоянии `Up` спустя 31–33 минуты работы. В выводе API Elasticsearch выше таблицы видны индексы `logstash-docker-*` и `logstash-tcp-*` со статусом `green`.

![Пять контейнеров Docker и состояние индексов Elasticsearch](https://github.com/user-attachments/assets/96cae8cd-1256-42d9-9046-f0d321961cab)

## Задание 2. Data Views и поиск по логам

В Kibana созданы три представления с полем времени `@timestamp`.

| Data View | Index pattern |
| --- | --- |
| Logstash All | `logstash-*` |
| Docker Logs | `logstash-docker-*` |
| TCP Events | `logstash-tcp-*` |

![Data Views в интерфейсе Kibana](https://github.com/user-attachments/assets/56c7424e-55bf-45c6-a58b-fd60223809f4)

Для проверки тестовый контейнер записал в stdout 25 сообщений с текстом `netology-elk15-docker`. Отдельное JSON-сообщение `netology-elk15-tcp` отправлено на TCP-порт Logstash. В Discover для **Logstash All** выполнен KQL-запрос:

```text
message : "netology-elk15-docker" or message : "netology-elk15-tcp"
```

Поиск вернул **26 документов**. В результатах видны события обоих типов с полями `lab_input: docker` и `lab_input: tcp`.

![Discover с результатами поиска по Docker-логам и TCP-событиям](https://github.com/user-attachments/assets/b40c143c-2e1e-4c80-b6df-c5573d7779a5)
