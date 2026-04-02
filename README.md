# AR-проект для GitHub Pages

В проекте уже подготовлена статическая страница по примеру из главы `3.2` курсовой:

- на ПК GLB-модель открывается прямо на странице;
- на телефоне появляется кнопка `Открыть в AR`, которая запускает просмотр через камеру на поддерживаемом устройстве;
- если AR не поддерживается, страница продолжает работать как обычный 3D-просмотр.

## Структура проекта

```text
Ar_rezn/
├─ index.html
├─ model/
│  └─ fox.glb
├─ README.md
├─ Антонов М.М КУРСОВАЯ.docx
└─ Лиса.glb
```

Рабочая модель для сайта лежит в `model/fox.glb`. Исходный файл `Лиса.glb` оставлен в корне без изменений.

## Как открыть локально

Не открывайте `index.html` двойным кликом через `file://`, потому что AR и загрузка модулей в браузере могут работать некорректно. Запустите простой локальный сервер:

```powershell
cd D:\Ar_rezn
py -m http.server 8000
```

После этого откройте:

```text
http://localhost:8000
```

## Как разместить на GitHub Pages

### Вариант 1. Если репозиторий ещё не создан

1. Создайте новый публичный репозиторий на GitHub.
2. Откройте терминал в папке проекта `D:\Ar_rezn`.
3. Выполните команды:

```powershell
git init
git add .
git commit -m "Initial AR project"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Замените `USERNAME` и `REPOSITORY` на свои значения.

### Вариант 2. Если репозиторий уже есть

```powershell
cd D:\Ar_rezn
git add .
git commit -m "Add GitHub Pages AR site"
git push
```

## Как включить GitHub Pages

1. Откройте репозиторий на GitHub.
2. Перейдите в `Settings`.
3. Откройте раздел `Pages`.
4. В блоке `Build and deployment` выберите:
   `Source` -> `Deploy from a branch`
5. Выберите:
   `Branch` -> `main`
   `Folder` -> `/ (root)`
6. Нажмите `Save`.
7. Подождите 1-3 минуты, пока GitHub опубликует сайт.

После публикации ссылка обычно будет такой:

```text
https://USERNAME.github.io/REPOSITORY/
```

Если репозиторий называется `USERNAME.github.io`, тогда сайт будет открываться по адресу:

```text
https://USERNAME.github.io/
```

## Что важно для AR

- `GitHub Pages` автоматически даёт `HTTPS`, а он нужен для AR-режима.
- На ПК будет обычный 3D-просмотр, а не камера. Это нормальное поведение.
- На телефоне камера не может открываться автоматически сразу при загрузке страницы: браузеры требуют явное действие пользователя. Поэтому AR запускается по кнопке.
- На Android чаще всего нужен `Chrome` и установленный сервис `Google Play Services for AR`.
- На iPhone/iPad AR обычно открывается через `Quick Look` в Safari.

## Как заменить модель

1. Подготовьте новую модель в формате `GLB`.
2. Замените файл `model/fox.glb`.
3. Если хотите, поменяйте подписи в `index.html`.
4. Закоммитьте изменения и снова отправьте их на GitHub.

## Краткая логика реализации

В `index.html` подключён компонент `@google/model-viewer` из CDN. Основные атрибуты:

- `src="./model/fox.glb"`: путь к модели;
- `camera-controls`: вращение и масштабирование;
- `auto-rotate`: автоматическое вращение для демонстрации;
- `ar`: включает AR;
- `ar-modes="webxr scene-viewer quick-look"`: подбор режима AR под устройство.

## Полезные официальные ссылки

- `<model-viewer>`: https://modelviewer.dev/
- AR c `<model-viewer>` от Google: https://developers.google.com/ar/develop/webxr/model-viewer
