# Вход через Google — как включить

В `game.html` встроен вход через **Google Identity Services** (ID-токен,
публичный OAuth-клиент). Сайт статический, поэтому `Client Secret` не нужен и
нигде не хранится: браузер получает подписанный Google ID-токен и сам проверяет
его подпись по публичным ключам Google.

В текущей версии `GOOGLE_LOGIN.clientId` уже заполнен (проект `Anicard`,
OAuth-клиент `Anicard Web`, Authorized JavaScript origin
`https://macai228.github.io`). Если значение удалить или указать неверно,
кнопка «Войти через Google» показывает подсказку с краткой инструкцией, а вход
по имени и паролю продолжает работать как раньше.

## Пошаговая настройка

1. Откройте [Google Cloud Console](https://console.cloud.google.com/) под своим
   Google-аккаунтом и создайте проект (или выберите существующий), например
   `Anicard`.
2. В разделе **APIs & Services → OAuth consent screen** настройте экран
   согласия:
   - **User type**: `External` (или `Internal`, если сайт только для
     пользователей вашей Google Workspace);
   - **App name**: `Anicard`;
   - **User support email** и **Developer contact information** — ваш email;
   - дополнительные scopes не нужны: базовых `openid`, `email`, `profile`
     достаточно;
   - если приложение остаётся в статусе **Testing**, добавьте email
     тестировщиков в **Test users** или переведите приложение в
     **In production**, иначе обычные пользователи получат `access_blocked`.
3. Перейдите в **APIs & Services → Credentials → Create credentials → OAuth
   client ID**.
4. Выберите тип приложения **Web application**, название — `Anicard Web`.
5. Заполните поля:
   - **Authorized JavaScript origins**: `https://macai228.github.io`
     (только origin, без пути и завершающего слеша);
   - **Authorized redirect URIs** можно оставить пустым — вход по ID-токену
     через Google Identity Services не использует redirect. При желании можно
     добавить `https://macai228.github.io/anicard/game.html`.
   - для локальной проверки по HTTP при желании добавьте
     `http://127.0.0.1:8765` и `http://localhost:8765` в JavaScript origins
     (локальная тестовая копия `Anicard-Test`).
6. Нажмите **Create**. Скопируйте **Client ID** — он выглядит как
   `123456789012-abcdefghijklmnopqrstuvwxyz123456.apps.googleusercontent.com`.
   **Client Secret не нужен**, не вставляйте его в сайт.
7. В `game.html` найдите константу:

   ```js
   const GOOGLE_LOGIN = {
     clientId: ''
   };
   ```

   и впишите Client ID:

   ```js
   const GOOGLE_LOGIN = {
     clientId: '123456789012-abcdefghijklmnopqrstuvwxyz123456.apps.googleusercontent.com'
   };
   ```

8. Поднимите номер кэша в `sw.js` (сейчас `anicard-v30`) и опубликуйте
   `game.html`, `admin.html`, `sw.js` и этот файл. На сайте обновите страницу.

> Если Google выдаёт ошибку `origin_mismatch` / `redirect_uri_mismatch`,
> проверьте, что `Authorized JavaScript origins` содержит ровно
> `https://macai228.github.io` (без `/anicard` и без `/game.html`), а страница
> открыта по HTTPS.

## Что происходит при входе

- На экране входа нажмите **«Войти через Google»** (в настроенном варианте
  показывается стандартная кнопка Google).
- Сайт лениво загружает `https://accounts.google.com/gsi/client` и вызывает
  `google.accounts.id.initialize({ client_id, callback, ux_mode: 'popup' })`,
  затем `google.accounts.id.renderButton(...)`.
- После выбора аккаунта Google возвращает `credential` — подписанный JWT
  (ID-токен). Поле `clientId` должно совпадать с Client ID приложения.
- Браузер проверяет подпись JWT (RS256) по публичным ключам
  `https://www.googleapis.com/oauth2/v3/certs` через Web Crypto, затем
  проверяет `iss` (`accounts.google.com`), `aud` = Client ID, `azp` (если есть),
  `exp`/`iat` и `sub`. Ключи кэшируются в памяти с учётом `Cache-Control`.
- Из ID-токена берутся `sub` (постоянный идентификатор аккаунта Google),
  `email` и `name`/`given_name`. ID-токен не сохраняется.
- Если профиля на устройстве нет — создаётся профиль с именем из имени
  Google (до 24 символов), пароль не задаётся.
- Если уже есть локальный профиль — сайт попросит подтвердить привязку Google
  к нему. После привязки работают оба способа входа: пароль и Google. Если
  профиль уже привязан к другому аккаунту Google — вход отклоняется.
- Профиль с привязкой Google без пароля при следующем открытии попросит войти
  через Google.

## Что сохраняется в браузере

- В `localStorage` (`anima-cards-profile-v1`) — только признак привязки:
  `oauth: { provider: 'google', id, login, linkedAt }`. Здесь `id` — claim
  `sub`, `login` — email. ID-токен, access token и Client Secret не
  сохраняются.
- Пароль профиля (если задан) хранится в виде хэша SHA-256 с солью.

## Возможные ошибки

- `Не удалось загрузить вход через Google: не удалось загрузить Google
  Identity Services…` — браузер не смог открыть `accounts.google.com/gsi/client`.
  Проверьте доступность сервисов Google в сети игрока.
- `не удалось получить ключи подписи Google…` — недоступен
  `www.googleapis.com/oauth2/v3/certs`; вход невозможен без проверки подписи.
- `origin_mismatch` / `redirect_uri_mismatch` в окне Google — не совпадает
  Authorized JavaScript origin (нужно `https://macai228.github.io`).
- `access_blocked` — приложение в статусе Testing, а email пользователя не
  добавлен в Test users; добавьте тестировщиков или опубликуйте приложение.
- `подпись ID-токена Google не прошла проверку`, `ID-токен выдан для другого
  приложения Google`, `срок действия истёк` — попробуйте войти заново; проверьте,
  что в `GOOGLE_LOGIN.clientId` указан Client ID именно этого приложения.
- Если кнопка пишет «Вход через Google пока не настроен» — `GOOGLE_LOGIN.clientId`
  пуст или не заканчивается на `.apps.googleusercontent.com`.
- Если вход не открывается — разрешите всплывающие окна и cookies для сайта.

## Приватная тестовая копия

В тестовой копии (`macai228/anicard-test`, локальная папка `Anicard-Test`)
действует та же константа `GOOGLE_LOGIN.clientId`. Для локальной проверки
добавьте `http://127.0.0.1:8765` и `http://localhost:8765` в Authorized
JavaScript origins приложения — они уже добавлены в клиент `Anicard Web`.
Тестовая копия не публикуется (GitHub Pages выключен).
