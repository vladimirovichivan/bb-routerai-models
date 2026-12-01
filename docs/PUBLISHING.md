# Публикация плагина

Маркетплейс BB Community больше не принимает новые записи через pull request.
Плагин публикует себя сам из своего GitHub-репозитория или npm-пакета: мейнтейнер
добавляет тему `bb-plugin`, ставит релизный тег, и краулер подхватывает запись.
Очереди ревью нет.

Источник истины — <https://getbb.app/marketplace/publish> и
[get-bb/marketplace](https://github.com/get-bb/marketplace#get-listed). Проверяйте
их перед релизом: контракт `bbMarketplace` и правила скриншотов могут меняться.

## 0. Что должно быть в репозитории до публикации

- `package.json` с `name`, `version`, `license`, `repository`, `engines`.
- `bbMarketplace` в `package.json` (см. §2).
- `README.md` (русский, основной) и `README.en.md` (английский), `LICENSE`,
  `CHANGELOG.md`.
- `PLUGIN_OVERVIEW.md` — длинное описание для страницы в магазине
  (≤ 4000 символов, только `##`-заголовки, ссылки только абсолютные `https`,
  без HTML, картинок и таблиц).
- Скриншоты: PNG/JPEG/WebP, ≥ 1200 px по ширине, ≤ 2 МиБ, до шести файлов,
  с реальным содержимым.
- `.gitignore` без `dist/`, `node_modules/`, `.env`, логов.
- Зелёные `npm test`, `npx tsc --noEmit`, `bb plugin build`.
- Ни ключа, ни личных путей, ни имён машин, ни id проектов.

Проверить историю перед публикацией:

```bash
git log -p | rg -i 'api[_-]?key|bearer|secret|token'
rg -i 'D:\\|C:\\Users|@[a-z0-9.-]+\.(ru|com)' --glob '!package-lock.json'
```

## 1. Репозиторий на GitHub

Репозиторий называется `bb-routerai-models`, а имя npm-пакета остаётся
`bb-plugin-routerai-managed-profile`: из него bb выводит id плагина
`routerai-managed-profile` (снимает префикс `bb-plugin-`). Id менять нельзя — он
уже сохранён в тредах и в хранилище.

```bash
git remote add origin git@github.com:<owner>/bb-routerai-models.git
git push -u origin main
```

Опт-ин в маркетплейс — тема `bb-plugin` у публичного репозитория:

```bash
gh repo edit <owner>/bb-routerai-models --add-topic bb-plugin
```

Релиз — аннотированный тег `vX.Y.Z`; краулер читает самый новый стабильный тег,
а не ветку `main`:

```bash
git tag -a v0.0.4 -m "Release v0.0.4"
git push origin v0.0.4
```

Тег без `v` не индексируется. Форки и архивные репозитории пропускаются.

Установка у пользователя:

```bash
bb plugin install git:https://github.com/<owner>/bb-routerai-models@>=0.0.2
```

## 2. Запись в каталоге BB Community

Всё, что показывает маркетплейс, берётся из релиза: `package.json` и
`PLUGIN_OVERVIEW.md` рядом с ним. `bb` игнорирует `bbMarketplace` при загрузке
плагина, это только данные каталога.

```json
{
  "bbMarketplace": {
    "category": "agents-and-providers",
    "secondaryCategories": ["token-usage-and-limits"],
    "screenshots": ["./screenshots/routerai-managed-profile/panel.png"]
  }
}
```

- `bb.name`, `bb.description`, `bb.branding.icon` — название, однострочный хук и
  иконка (имя иконки bb или относительный `.svg` ≤ 256 КБ).
- `category` — id из `marketplace.base.json`; до трёх `secondaryCategories`.
  Неизвестный ключ в `bbMarketplace` — ошибка.
- `keywords` становятся тегами: kebab-case, до 32 символов, до 10 штук.
- `screenshots` — до шести относительных путей, ≥ 1200 px по ширине,
  ≤ 2 МиБ каждый.
- `PLUGIN_OVERVIEW.md` — до 4000 символов; файл, нарушающий правила, просто
  не попадает в запись.

Проверка локально (в новых bb):

```bash
bb plugin publish --check
```

Команда не пушит, не ставит теги и не публикует.

## 3. Проверка и обновления

Вердикт краулера по каждому источнику (и причина, если плагин не попал в
каталог) лежит в
<https://getbb.app/marketplace/index/v1/report.json>. Обновление занимает
обычно до 30 минут, иногда несколько часов.

- Новый совместимый релиз — просто новый тег `vX.Y.Z`; запись обновится сама.
- Запись и установка не автоматические: каталог показывает плагин, установку и
  обновление запускает пользователь.
- Старые записи, добавленные через PR, продолжают работать. Релиз из того же
  репозитория заменяет такую запись; категория, иконка, скриншоты и овервью
  переносятся, только если в релизе их нет.
