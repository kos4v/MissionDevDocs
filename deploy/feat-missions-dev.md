# Развёртывание feat/missions → dev.oilcase.ru

## Общая картина

| | Staging | Dev (новый) |
|---|---|---|
| Ветка | `main` | `feat/missions` |
| Docker project | `oilcase-x` | `oilcase-x-dev` |
| API порт | 5005 | 5015 |
| Front порт | 5006 | 5016 |
| AdminPanel порт | 5007 | 5017 |
| Домен Front | `x.stg.oilcase.ru` | `x.dev.oilcase.ru` |
| Домен AdminPanel | `adminpanel.x.stg.oilcase.ru` | `adminpanel.x.dev.oilcase.ru` |
| ASPNETCORE_ENVIRONMENT | `Staging` | `Production` |

Runner везде один: `[W10954]`.

---

## 1. DNS

Добавить A-записи на те же IP что и `stg.oilcase.ru`:

```
x.dev.oilcase.ru            → <server_ip>
adminpanel.x.dev.oilcase.ru → <server_ip>
```

---

## 2. TLS-сертификаты (nginx repo)

Выпустить сертификаты через certbot (по аналогии с generate-certificate.sh):

```
x.dev.oilcase.ru
adminpanel.x.dev.oilcase.ru
```

Положить в nginx/nginx/certs:
```
nginx/nginx/certs/x.dev.oilcase.ru/cert.pem
nginx/nginx/certs/x.dev.oilcase.ru/key.pem
nginx/nginx/certs/adminpanel.x.dev.oilcase.ru/cert.pem
nginx/nginx/certs/adminpanel.x.dev.oilcase.ru/key.pem
```

---

## 3. nginx — новые конфиги сайтов

Файлы уже созданы в репо:
- `nginx/nginx/sites-available/oilcase.ru/x.dev.oilcase.ru.conf`
- `nginx/nginx/sites-available/oilcase.ru/adminpanel.x.dev.oilcase.ru.conf`

После добавления сертификатов перезагрузить nginx:

```bash
docker exec nginx nginx -s reload
```

> tcp_proxy/nginx.conf уже обновлён: `*.dev.oilcase.ru` роутится на upstream `stage` (192.168.0.101).

---

## 4. OilCaseX (backend, GitHub: OilCase/OilCaseX)

Файлы созданы:
- `deploy/docker-compose.dev.yml` — порт 5015, `ASPNETCORE_ENVIRONMENT=Production`
- `.github/workflows/dev.yml` — триггер на `feat/missions`

---

## 5. OilCaseX.Front (GitHub: oilcase/OilCaseX.Front)

Файлы созданы:
- `deploy/docker-compose.dev.yml` — порт 5016
- `.github/workflows/dev.yml` — триггер на `feat/missions`, environment `development`

### GitHub Actions Environment `development`

Создать в GitHub → Settings → Environments → `development`:

| Variable | Value |
|---|---|
| `VITE_API_URL` | `https://x.dev.oilcase.ru/Api/V1` |
| `VITE_BROWSER_URL` | `https://x.dev.oilcase.ru/Views/Browser` |
| `VITE_VIEWER_URL` | `https://3dviewer.x.dev.oilcase.ru` |
| `VITE_ERRHUB_URL` | `https://errhub.oilcase.ru` |
| `VITE_ERRHUB_PROJECT_ID` | `e2ca4c4c-35c1-46be-b6b0-df6a00fc21d4` |

---

## 6. OilCaseX.AdminPanel (GitHub: oilcase/OilCaseX.AdminPanel)

Файлы созданы/изменены:
- `deploy/.env.dev` — `VITE_API_URL=https://adminpanel.x.dev.oilcase.ru/Api/V1`
- `deploy/Dockerfile` — добавлен `ARG BUILD_ENV=production` (stg не затронут)
- `deploy/compose.dev.yaml` — порт 5017, `BUILD_ENV: dev`
- `.github/workflows/dev.yml` — триггер на `feat/missions`

---

## 7. Чеклист выполнения

- [ ] DNS: добавить A-записи `x.dev.oilcase.ru`, `adminpanel.x.dev.oilcase.ru`
- [ ] TLS: выпустить сертификаты для обоих доменов
- [ ] nginx: положить сертификаты в certs/, `docker exec nginx nginx -s reload`
- [ ] GitHub: создать Environment `development` с переменными в репо OilCaseX.Front
- [ ] Все три репо: закоммитить новые файлы в ветку `feat/missions` и запушить
- [ ] Проверить что порты 5015, 5016, 5017 не заняты на сервере

---

## 8. Порядок первого развёртывания

1. DNS + TLS
2. nginx: сертификаты → `docker exec nginx nginx -s reload`
3. GitHub: создать Environment `development`
4. Push в `feat/missions` каждого репо → Actions поднимут контейнеры
5. Проверить:
   - `https://x.dev.oilcase.ru` — фронтенд
   - `https://x.dev.oilcase.ru/Api/V1/` — API
   - `https://adminpanel.x.dev.oilcase.ru` — AdminPanel
