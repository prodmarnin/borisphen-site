# borisphen-site

Одностраничный сайт кафе-бара «Борисфен» для домена **borisphen.ru**
(Санкт-Петербург, набережная Фонтанки, 24). Статичный сайт на русском языке:
кухня, меню, бар, галерея, афиша и форма брони стола через `mailto:`.

Сайт также служит легитимным HTTPS-наполнением домена для self-steal REALITY:
Xray на основном VPS отдаёт обычным HTTPS-клиентам этот сайт через nginx.

## Структура

- `index.html` — разметка страницы, JSON-LD, встроенный скрипт: мобильное меню, фильтр меню, лайтбокс галереи, форма брони через `mailto:`.
- `assets/css/style.css` — светлая тема, дизайн-токены, типографика, секции, адаптив, motion (Material 3 easing, reduced-motion).
- `assets/fonts/` — локальные шрифты Golos Text и Unbounded (OFL 1.1) + `font.css` (в заголовках используется Golos Text).
- `assets/img/` — WebP-изображения и favicon (источники и лицензии — в `CREDITS.txt`).
- `nginx.conf` — конфиг nginx на VPS: HTTP 80 (ACME + редирект), HTTPS только на `127.0.0.1:10443`.
- `CREDITS.txt` — атрибуция шрифтов и фотографий (Unsplash License).

## Деплой (VPS `82.41.102.79`)

Сайт лежит в `/var/www/borisphen.ru`, конфиг — `/etc/nginx/sites-available/borisphen.ru`
(симлинк в `sites-enabled`). Сертификат Let's Encrypt для `borisphen.ru` выпускается
через `/root/.acme.sh/acme.sh` (webroot `/var/www/borisphen.ru`, cron-автопродление,
после продления — `systemctl reload nginx`) и установлен в
`/etc/nginx/ssl/borisphen.ru/{fullchain.pem,privkey.pem}`.

Обновление файлов сайта:

```sh
rsync -av --delete --exclude nginx.conf ./ root@82.41.102.79:/var/www/borisphen.ru/
# на VPS:
chown -R root:root /var/www/borisphen.ru && find /var/www/borisphen.ru -type d -exec chmod 755 {} + && find /var/www/borisphen.ru -type f -exec chmod 644 {} +
nginx -t && systemctl reload nginx
```

## Связка с Xray REALITY

Nginx слушает только `127.0.0.1:10443` (порт 443/8443/9443 заняты Xray).
Три REALITY-inbound'а основного VPS (443 TCP Vision, 8443 XHTTP, 9443 gRPC)
используют `target = 127.0.0.1:10443` и `serverNames = ["borisphen.ru"]`;
у XHTTP-инбаунда `host = borisphen.ru`. Обычный браузер с SNI `borisphen.ru`
получает сайт и валидный сертификат Let's Encrypt, а VPN-клиенты проходят REALITY.

## Проверка

```sh
curl -I http://borisphen.ru/          # 301 → https://borisphen.ru/
curl -I https://borisphen.ru/         # HTTP/2 200, strict-transport-security
curl -sS https://borisphen.ru/ | grep -o '<title>[^<]*'
```

Локальная проверка на VPS без внешнего DNS:

```sh
curl --cacert /etc/nginx/ssl/borisphen.ru/fullchain.pem \
  --resolve borisphen.ru:10443:127.0.0.1 https://borisphen.ru:10443/ -o /dev/null -w '%{http_code}\n'
```

## Лицензии

Шрифты — SIL Open Font License 1.1 (тексты в `assets/fonts/OFL-*.txt`).
Фотографии — Unsplash License (список в `CREDITS.txt`).
