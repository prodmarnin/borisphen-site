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
- `nginx.conf` — конфиг nginx на VPS: HTTP 80, HTTPS только на `127.0.0.1:10443` (REALITY fallback).
- `CNAME`, `.nojekyll` — для GitHub Pages (`borisphen.ru`).
- `CREDITS.txt` — атрибуция шрифтов и фотографий (Unsplash License).

## Деплой

**Основной хостинг — GitHub Pages** (репозиторий `prodmarnin/borisphen-site`,
ветка `main`, кастомный домен `borisphen.ru`). Причина: IP основного VPS
(`82.41.102.79`, OVH) режется провайдером/ТСПУ, а IP-диапазоны Cloudflare
зоны (`104.21/172.67`) сильно троттлятся; GitHub Pages (`185.199.108–111.153`)
доступны с домашнего ISP напрямую и быстро.

DNS в Cloudflare (`borisphen.ru`):
- `A @` → `185.199.108.153`, `.109.153`, `.110.153`, `.111.153` (DNS only);
- `CNAME www` → `prodmarnin.github.io` (DNS only, редирект на apex);
- `a1`/`a2` → `82.41.102.79` (DNS only, REALITY SNI и VPN-адреса);
- `leg2`/`sub` → tunnel `leg2-vps` (Proxied).
- `CNAME`-файл в корне репозитория и `.nojekyll` обязательны для Pages.

Обновление сайта:

```sh
git add -A && git commit -m 'feat: ...' && git push origin main
```

GitHub Pages пересобирается автоматически. Для REALITY-fallback на VPS файлы
дублируются в `/var/www/borisphen.ru`:

```sh
rsync -av --delete --exclude nginx.conf --exclude .git --exclude CNAME --exclude .nojekyll ./ root@82.41.102.79:/var/www/borisphen.ru/
# на VPS: chown -R root:root /var/www/borisphen.ru && nginx -t && systemctl reload nginx
```

VPS `82.41.102.79`: сайт в `/var/www/borisphen.ru`, конфиг — `/etc/nginx/sites-available/borisphen.ru`
(симлинк в `sites-enabled`; HTTPS только на `127.0.0.1:10443`). Сертификат
Let's Encrypt для `borisphen.ru` продлевается через `/root/.acme.sh/acme.sh`
по **DNS-01** (`Le_Webroot='dns_cf'`, `CF_Token`/`CF_Zone_ID` в
`/root/.acme.sh/account.conf`, права 600; cron-автопродление, reload nginx) —
HTTP-01 больше не подходит, т.к. apex указывает на GitHub Pages. Сертификат
установлен в `/etc/nginx/ssl/borisphen.ru/{fullchain.pem,privkey.pem}`.
Сертификаты `a1`/`a2` продлеваются как раньше (webroot).

## Связка с Xray REALITY

Nginx слушает только `127.0.0.1:10443` (порт 443/8443/9443 заняты Xray).
Три REALITY-inbound'а основного VPS (443 TCP Vision, 8443 XHTTP, 9443 gRPC)
используют `target = 127.0.0.1:10443` и `serverNames = ["borisphen.ru"]`;
у XHTTP-инбаунда `host = borisphen.ru`. Обычный браузер с SNI `borisphen.ru`
получает сайт и валидный сертификат Let's Encrypt, а VPN-клиенты проходят REALITY.

## Проверка

```sh
dig +short A borisphen.ru                 # 185.199.108–111.153 (GitHub Pages)
curl -I http://borisphen.ru/              # 301 → https://borisphen.ru/
curl -I https://borisphen.ru/             # HTTP/2 200 (GitHub Pages)
curl -sS https://borisphen.ru/ | grep -o '<title>[^<]*'
curl -I http://www.borisphen.ru/          # 301 → https://borisphen.ru/
```

Локальная проверка на VPS без внешнего DNS (REALITY-fallback):

```sh
curl --cacert /etc/nginx/ssl/borisphen.ru/fullchain.pem \
  --resolve borisphen.ru:10443:127.0.0.1 https://borisphen.ru:10443/ -o /dev/null -w '%{http_code}\n'
```

## Лицензии

Шрифты — SIL Open Font License 1.1 (тексты в `assets/fonts/OFL-*.txt`).
Фотографии — Unsplash License (список в `CREDITS.txt`).
