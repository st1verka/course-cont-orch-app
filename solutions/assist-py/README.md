[![CI · lab-6](https://github.com/st1verka/course-cont-orch-app/actions/workflows/ci.yml/badge.svg?branch=lab-6)](https://github.com/st1verka/course-cont-orch-app/actions/workflows/ci.yml?query=branch%3Alab-6)

# Assistant · ЛР №6

Ивановский Роман Евгеньевич · К3320 · ИСУ 466021

[Отчёт в PDF](../reports/lab-6/ЛР6_Ивановский_РЕ_466021.pdf) · [Workflow](../../.github/workflows/ci.yml) · [Сборка образа](https://github.com/st1verka/course-cont-orch-app/actions/runs/49780030282) · [Коммит манифеста](https://github.com/st1verka/course-cont-orch-app/commit/3efaa86)

## CI/CD и кластер

Четыре реплики FastAPI обслуживают запросы через NodePort **30021** в пространстве имён `ivanovsky`. После обновления приложение отвечает версией **1.1**. PostgreSQL хранит заметки на томе `local-path` размером 1 GiB. Redis кэширует погоду на 120 секунд.

```text
MacBook Air M5 · Multipass · Ubuntu 24.04 ARM64
  lab6-node1  192.168.3.113  ivanovsky-master  k3s server  role=db
      │ eth1 · Wi-Fi bridge · 192.168.3.0/24
  lab6-node2  192.168.3.114  fedchenko-worker  k3s agent   role=app
      └── SSH через Tailscale с Windows

NodePort 30021 → Service ivanovsky-assistant → FastAPI :5451 на двух узлах
                                          ├─ PostgreSQL :5432 на master
                                          └─ Redis :6379 на master
```

На обоих узлах приложение распределяется по метке `kubernetes.io/hostname`. При остановке агента на Worker доступной осталась одна реплика из четырёх. Она ответила на все десять проверочных запросов. Оба узла работают на одном Mac, поэтому этот опыт проверяет отказ агента, а не отказ физического хоста.

### Развёртывание

Команды выполняются в `solutions/assist-py`. Нужны kubectl с доступом к существующему namespace `ivanovsky`, метки узлов со схемы и StorageClass `local-path`. При первом запуске скопируйте шаблон и заполните оба поля локального Secret. При повторном запуске сохраните действующий пароль БД.

```bash
test -f k8s/app-secret.yaml || (umask 077 && cp examples/app-secret.example.yaml k8s/app-secret.yaml)
nano k8s/app-secret.yaml
git check-ignore k8s/app-secret.yaml
kubectl -n ivanovsky apply -f k8s/
kubectl -n ivanovsky rollout status deployment/ivanovsky-assistant
kubectl -n ivanovsky get pods -o wide
kubectl -n ivanovsky get svc,pvc
```

### Проверка

```bash
curl -fsS http://192.168.3.113:30021/health
curl -fsS http://192.168.3.114:30021/
curl -fsS http://192.168.3.113:30021/weather/Moscow
curl -fsS http://192.168.3.114:30021/weather/Moscow
curl -fsS -H 'Content-Type: application/json' -d '{"text":"ЛР6 ivanovsky"}' http://192.168.3.113:30021/notes
curl -fsS http://192.168.3.114:30021/notes
```

При пустом кэше первый ответ содержит `source=api`, следующий в пределах TTL — `source=cache`. Для доступа по NodePort Ingress не требуется.

### Сборка и обновление

После push в `lab-6` или `main` GitHub Actions устанавливает зависимости и проверяет синтаксис через compileall. После успешной проверки Buildx публикует образы для linux/amd64 и linux/arm64 в GHCR. Выкатка в кластер выполняется вручную. В примере указан проверенный тег версии 1.1. Для следующей версии подставьте тег из успешного запуска CI.

```bash
TAG=sha-9b6c2f7
kubectl -n ivanovsky set image deployment/ivanovsky-assistant assistant=ghcr.io/st1verka/course-cont-orch-app:$TAG
kubectl -n ivanovsky rollout status deployment/ivanovsky-assistant
curl -fsS http://192.168.3.113:30021/
```

### Откат и синхронизация с Git

```bash
kubectl -n ivanovsky rollout history deployment/ivanovsky-assistant
kubectl -n ivanovsky rollout undo deployment/ivanovsky-assistant
kubectl -n ivanovsky rollout status deployment/ivanovsky-assistant
curl -fsS http://192.168.3.113:30021/
```

Откат меняет состояние Deployment. Перед следующим apply проверьте тег в [манифесте](k8s/app-deployment.yaml). Для закрепления выбранной версии измените поле image контейнера `assistant`, зафиксируйте файл отдельным коммитом и примените его. В лабораторной после отката на `sha-36a25cf` повторно применён `sha-9b6c2f7`.

```bash
kubectl -n ivanovsky apply -f k8s/
kubectl -n ivanovsky rollout status deployment/ivanovsky-assistant
git show HEAD:solutions/assist-py/k8s/app-deployment.yaml | grep ghcr.io
kubectl -n ivanovsky get deploy ivanovsky-assistant -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

## Предыдущие лабораторные работы

Ниже сохранены параметры и команды ранних версий проекта. Для кластера ЛР №6 используйте раздел выше.

Персональный ассистент на FastAPI для лабораторных работ по Docker и Kubernetes.

Автор: Ивановский Роман Евгеньевич
ИСУ: 466021
Группа: К3320
Персональный префикс: ivanovsky
Персональный порт: 5451

Исходное приложение: https://github.com/FilBTi/assist-py

## Как собрать

Базовый образ:

    docker build -t ivanovsky-assistant:v1 .

Финальный образ:

    docker build -t ivanovsky-assistant:final -f Dockerfile.optimized .

## Как запустить

Введите учебный секрет и нажмите Enter (ввод скрыт):

    read -s APP_SECRET
    export APP_SECRET

Создайте контейнер:

    docker run -d --name ivanovsky-assistant-final -p 5451:5451 -e APP_OWNER=ivanovsky -e APP_SECRET ivanovsky-assistant:final

Если контейнер уже существует и остановлен:

    docker start ivanovsky-assistant-final

## Переменные окружения

| Переменная | Назначение | Значение |
| --- | --- | --- |
| APP_OWNER | Владелец приложения | ivanovsky |
| APP_SECRET | Учебный ключ секретного эндпоинта | Передаётся при запуске |
| PORT | Порт приложения внутри контейнера | 5451 |

PORT задан в Dockerfile. При изменении порта нужно изменить и проброс порта.
Секрет не записывается в Dockerfile. Файл .env исключён из Git и контекста сборки.

## Как проверить

    curl http://localhost:5451/
    curl http://localhost:5451/me
    curl http://localhost:5451/health
    curl -X POST http://localhost:5451/notes -H "Content-Type: application/json" -d '{"text":"ЛР2: сборка образа"}'
    curl http://localhost:5451/notes
    curl "http://localhost:5451/secret/${APP_SECRET}"

Проверка здоровья контейнера:

    docker ps --filter "name=ivanovsky-assistant-final" --format "table {{.Names}}\t{{.Status}}"

Ожидаемый статус: (healthy).
Заметки хранятся в памяти и теряются при перезапуске приложения.

## Результаты лабораторной работы №2

Размеры по столбцу DISK USAGE команды docker images:

| Тег | Вариант | Размер |
| --- | --- | --- |
| v1 | Базовая сборка | 313 МБ |
| v2 | Установка зависимостей без кеша pip | 287 МБ |
| ms | Multi-stage с виртуальным окружением | 307 МБ |
| v3 | Базовая сборка с .dockerignore | 313 МБ |
| final | Multi-stage с curl и HEALTHCHECK | 327 МБ |

Размеры округлены Docker.
Отключение кеша pip уменьшило размер на 26 МБ.
Вариант ms оказался на 20 МБ больше v2 из-за переноса отдельного виртуального окружения.
Установка curl добавила около 20 МБ относительно ms.

Отдельное копирование requirements.txt позволяет использовать кеш установки зависимостей при изменении только кода приложения.

.dockerignore исключает служебные файлы из контекста сборки.
Размер v3 совпал с v1, поскольку Dockerfile копирует только requirements.txt и app/.

Healthcheck проверяет /health каждые 30 секунд.
Таймаут: 5 секунд, стартовый период: 10 секунд, число неудач: 3.
Вместо curl можно использовать стандартный модуль Python urllib.request.

Текущий Dockerfile.optimized соответствует final.
Образы v2 и ms были собраны на промежуточных этапах.

## Тегирование

    docker tag ivanovsky-assistant:final ivanovsky-assistant:1.0.0
    docker tag ivanovsky-assistant:final ivanovsky-assistant:$(date +%Y%m%d)

Теги final, 1.0.0 и дата сборки ссылаются на один итоговый образ.

## Хранение данных

В лабораторной работе № 3 я подключил PostgreSQL к приложению на FastAPI. При заданной переменной `DATABASE_URL` приложение сохраняет заметки в базе данных, а эндпоинт `/health` проверяет доступность PostgreSQL.

Для хранения файлов базы данных я создал именованный том `ivanovsky-pgdata` и подключил его к каталогу `/var/lib/postgresql/data` внутри контейнера. На первом этапе я опубликовал порт PostgreSQL на хосте как `5451`. Ассистент обращается к базе `ivanovsky21` по адресу `host.docker.internal:5451` и принимает HTTP-запросы на порту `8021`.

Перед запуском необходимо задать и экспортировать переменные `POSTGRES_PASSWORD` и `APP_SECRET`. Команды выполняются из каталога `solutions/assist-py`.

```bash
docker volume create ivanovsky-pgdata

docker run -d --name ivanovsky-postgres \
  -e POSTGRES_USER=user_21 -e POSTGRES_PASSWORD -e POSTGRES_DB=ivanovsky21 \
  -v ivanovsky-pgdata:/var/lib/postgresql/data -p 5451:5432 postgres:15

docker build -f Dockerfile.optimized -t ivanovsky-assistant:v3 .

docker run -d --name ivanovsky-assistant -p 8021:8021 \
  -e PORT=8021 -e APP_OWNER=ivanovsky -e APP_SECRET \
  -e DATABASE_URL="postgresql://user_21:${POSTGRES_PASSWORD}@host.docker.internal:5451/ivanovsky21" \
  ivanovsky-assistant:v3
```

Для проверки я отправил четыре HTTP-запроса. Главная страница вернула приветствие, а `/health` подтвердил подключение к PostgreSQL. Затем я создал заметку «ЛР3: данные в БД» запросом `POST /notes` и проверил её наличие в ответе `GET /notes`.

[Скриншот проверки](../reports/lab-3/images/step-1-5.png)
### Проверка сохранности данных

Я остановил и удалил контейнер ассистента, затем заново создал его из того же образа. Контейнер PostgreSQL с томом `ivanovsky-pgdata` продолжал работать. Запрос `GET /notes` вернул заметку «ЛР3: данные в БД», созданную до пересоздания ассистента.

[Скриншот проверки](../reports/lab-3/images/step-2-4.png)

### Подключение файла конфигурации

Я подключил каталог `config` с хоста к `/app/config` в контейнере в режиме только для чтения. Командой `docker exec` я проверил содержимое `app.conf`. После изменения `maintenance_mode` на хосте и перезапуска контейнера файл внутри контейнера содержал новое значение `true`. Образ я не пересобирал.

[Скриншот проверки](../reports/lab-3/images/step-3-3.png)

### Пользовательская сеть Docker

Я создал сеть `ivanovsky-backend` и подключил к ней PostgreSQL и ассистента. Порт PostgreSQL не опубликован на хосте. Ассистент обращается к базе по имени контейнера `ivanovsky-postgres` и порту `5432`. Для HTTP-запросов к ассистенту на хосте опубликован порт `8021`.

Команды ниже используют ранее созданный том `ivanovsky-pgdata` и переменные окружения `POSTGRES_PASSWORD` и `APP_SECRET`. Ассистент запускается после того, как `pg_isready` подтвердит готовность базы.

```bash
docker network create ivanovsky-backend

docker run -d --name ivanovsky-postgres \
  --network ivanovsky-backend \
  -e POSTGRES_USER=user_21 -e POSTGRES_PASSWORD -e POSTGRES_DB=ivanovsky21 \
  -v ivanovsky-pgdata:/var/lib/postgresql/data postgres:15

docker exec ivanovsky-postgres \
  pg_isready -h 127.0.0.1 -U user_21 -d ivanovsky21

docker run -d --name ivanovsky-assistant \
  --network ivanovsky-backend -p 8021:8021 \
  -e PORT=8021 -e APP_OWNER=ivanovsky -e APP_SECRET \
  -e DATABASE_URL="postgresql://user_21:${POSTGRES_PASSWORD}@ivanovsky-postgres:5432/ivanovsky21" \
  -v "$PWD/config:/app/config:ro" \
  ivanovsky-assistant:v3
```

Я проверил разрешение имени `ivanovsky-postgres` из двух контейнеров Alpine. Вне сети `ivanovsky-backend` имя не разрешилось. Внутри сети я получил два ответа на `ping` без потерь. Запрос `GET /notes` вернул заметку, созданную до переноса, и новую заметку «ЛР3: сеть работает!».

- [Проверка вне сети](../reports/lab-3/images/step-4-4-outside.png)
- [Проверка внутри сети](../reports/lab-3/images/step-4-4-inside.png)

## Docker Compose

В ЛР №4 я объединил ассистента FastAPI, PostgreSQL и Redis в один стек. Ассистент запускается после успешных проверок готовности PostgreSQL и Redis. PostgreSQL хранит заметки в томе `ivanovsky-pgdata`. Redis кэширует ответы о погоде на 120 секунд, а эндпоинт `/cache/stats` показывает список городов в кэше. Все сервисы подключены к сети `ivanovsky-backend`.

На хосте используются порты `8021` для FastAPI, `5451` для PostgreSQL и `6391` для Redis. Порты опубликованы на `127.0.0.1`.

Перед первым запуском нужно создать `.env` по образцу `.env.example`, указать учебный ключ и пароль PostgreSQL, а также подготовить внешний том и сеть.

```bash
cp -n .env.example .env
docker volume create ivanovsky-pgdata
docker network inspect ivanovsky-backend >/dev/null 2>&1 ||
  docker network create ivanovsky-backend
```

После заполнения `.env` стек запускается командой `docker compose up -d --build`.

Для запуска трёх реплик я использовал `docker-compose.scale.yml`. Docker назначает каждой реплике отдельный порт на хосте. Все три реплики используют общий Redis-кэш.

```bash
docker compose down &&
docker compose -f docker-compose.yml -f docker-compose.scale.yml \
  up -d --build --wait --scale app=3

docker compose -f docker-compose.yml -f docker-compose.scale.yml ps
```

Возврат к одному экземпляру на порту `8021`:

```bash
docker compose -f docker-compose.yml -f docker-compose.scale.yml down &&
docker compose up -d --wait
```

## Kubernetes

Ветка `lab-5`. Все команды выполняются из `solutions/assist-py` в macOS с Docker Desktop, Minikube, kubectl и Python 3. Для проверки погоды кластеру нужен выход в интернет. [Отчёт и исходники](../reports/lab-5/).

### 1. Запуск и сборка

В этой ветке проверка `/health` требует обе зависимости. Для запуска всего приложения используйте Kubernetes или Compose с PostgreSQL и Redis. Инструкции выше для одиночного контейнера относятся к ранним версиям.

```bash
minikube start --driver=docker --cpus=4 --memory=4096
kubectl config use-context minikube
kubectl get nodes
docker build -t ivanovsky-assistant:lab5-v2 -f Dockerfile.optimized .
minikube image load ivanovsky-assistant:lab5-v2
minikube image ls | grep ivanovsky
```

### 2. Секреты и хранилище

Для первой установки создайте локальный Secret. Команда не заменяет существующий файл. Введите учебный ключ по методичке. Пароль генерируется один раз. Для существующего тома используйте исходный пароль PostgreSQL.

```bash
python3 - <<'PY'
import os, getpass, secrets, json
from pathlib import Path
p = Path("k8s/app-secret.yaml")
if not p.exists():
    key = getpass.getpass("APP_SECRET: ")
    if not key:
        raise SystemExit("Пустой ключ")
    template = Path("examples/app-secret.example.yaml").read_text()
    data = template.replace('"replace-me"', json.dumps(key), 1)
    data = data.replace('POSTGRES_PASSWORD: "replace-me"', 'POSTGRES_PASSWORD: "' + secrets.token_hex(16) + '"')
    with os.fdopen(os.open(p, os.O_CREAT | os.O_EXCL | os.O_WRONLY, 0o600), "w") as f:
        f.write(data)
PY
git check-ignore k8s/app-secret.yaml
kubectl apply -f k8s/app-secret.yaml
kubectl apply -f k8s/postgres-pvc.yaml
kubectl apply -f k8s/postgres-service.yaml -f k8s/redis-service.yaml
kubectl apply -f k8s/postgres-deployment.yaml -f k8s/redis-deployment.yaml
kubectl rollout status deployment/ivanovsky-postgres --timeout=180s
kubectl rollout status deployment/ivanovsky-redis --timeout=180s
kubectl get pvc
```

Убедитесь, что PVC получил статус `Bound`. Не применяйте весь каталог через `kubectl apply -f k8s/`. Шаблон Secret содержит заглушки и имеет то же имя ресурса.

### 3. FastAPI

```bash
kubectl apply -f k8s/app-configmap.yaml -f k8s/app-service.yaml
kubectl apply -f k8s/app-deployment.yaml
kubectl rollout status deployment/ivanovsky-assistant --timeout=180s
kubectl get all
kubectl logs deployment/ivanovsky-assistant --tail=10
kubectl describe pod -l app=ivanovsky-assistant | grep -E 'Liveness:|Readiness:|Ready +True'
kubectl port-forward service/ivanovsky-assistant 5451:5451
```

Оставьте проброс порта открытым. В другом терминале выполните команды ниже. После замены пода FastAPI запустите проброс повторно. Для доступа через NodePort можно также выполнить `minikube service ivanovsky-assistant --url` и использовать выданный адрес.

### 4. Проверка API

```bash
APP_URL=http://127.0.0.1:5451
kubectl get pods
for route in / /health /weather/London /weather/London /cache/stats; do
  curl -fsS "$APP_URL$route" | python3 -m json.tool --no-ensure-ascii
done
curl -fsS -H 'Content-Type: application/json' -d '{"text":"Lab 5"}' "$APP_URL/notes"
curl -fsS "$APP_URL/notes"
kubectl exec deployment/ivanovsky-postgres -- psql -U user_21 -d ivanovsky21 -c 'SELECT * FROM notes ORDER BY id;'
```

Сверьте `hostname` с именем пода, `database` со значением `connected`, а `redis` со значением `true`. Для нового города источник меняется с `api` на `cache`. Если запись уже есть, выберите другой город или дождитесь истечения TTL в 120 секунд. Swagger UI доступен по адресу http://127.0.0.1:5451/docs.

Для проверки сохранности данных перезапустите только PostgreSQL. База кратковременно станет недоступна. После смены пода проверьте прежний том и текст заметки.

```bash
kubectl get pods,pvc
kubectl rollout restart deployment/ivanovsky-postgres
kubectl rollout status deployment/ivanovsky-postgres --timeout=180s
kubectl get pods,pvc
curl -fsS "$APP_URL/notes"
```

### 5. Ingress и остановка

```bash
minikube addons enable ingress
kubectl rollout status -n ingress-nginx deployment/ingress-nginx-controller --timeout=300s
kubectl apply -f k8s/app-ingress.yaml
kubectl get ingress
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8085:80
```

В другом терминале направьте запрос через контроллер с нужным именем хоста.

```bash
curl -fsS --resolve ivanovsky.local:8085:127.0.0.1 http://ivanovsky.local:8085/health
```

Завершите пробросы клавишами Ctrl+C. Команда `minikube stop` остановит кластер. Для продолжения выполните `minikube start`, проверьте поды и запустите проброс заново.
