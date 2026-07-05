# Деплой на сервер

Образ собирается в GitHub Actions и лежит в GHCR:
`ghcr.io/vwinterdev/vlada-physics:latest`

На сервере ничего не собираем — только тянем образ и запускаем за Traefik.

## Структура на сервере

```
├── main-traefic/          # прокси Traefik (создаёт сеть traefik)
│   ├── docker-compose.yml
│   ├── traefik.yml
│   └── dynamic/site.yml    # маршрут /test-1 -> vlada-physics
└── vlada/
    └── docker-compose.yml  # тянет образ из GHCR
```

## 1. Разовая подготовка

Если пакет в GHCR **private** — залогиниться (PAT со scope `read:packages`):

```bash
echo <PAT> | docker login ghcr.io -u vwinterdev --password-stdin
```

Если пакет **public** — шаг пропустить.

## 2. Первый запуск

Порядок важен: Traefik поднимаем первым — он создаёт docker-сеть `traefik`,
к которой цепляется сайт.

```bash
# прокси + сеть
cd main-traefic
docker compose up -d

# сайт (сделает docker pull образа из GHCR)
cd ../vlada
docker compose up -d
```

Проверка:
- сайт → `http://<сервер>/test-1/`
- дашборд Traefik → `http://<сервер>:8080` (dev; в проде закрыть)

## 3. Обновление сайта (новый образ вышел в GHCR)

```bash
cd vlada
docker compose pull      # тянет свежий latest
docker compose up -d      # пересоздаёт контейнер
docker image prune -f     # (опц.) чистит старые слои
```

`pull_policy: always` в compose гарантирует, что берётся свежий `latest`.

## 4. Логи / диагностика

```bash
docker compose logs -f            # из нужного каталога
docker ps                          # статус контейнеров
docker network inspect traefik     # кто в сети прокси
```

## Заметки

- Traefik держит вход (`:80`), сайт наружу порт не публикует — только сеть `traefik`.
- Прод-домен и TLS настраиваются лейблами в `vlada/docker-compose.yml`
  (`Host(...)`, `certresolver`) — под dev-прокси с маршрутом `/test-1` они не задействованы.
- Хочешь авто-обновление образа без рук — добавить Watchtower.
