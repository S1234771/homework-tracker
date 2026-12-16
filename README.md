# Дневник заданий

Сайт-трекер домашних заданий в стиле школьной тетради в клетку: предметы, задания с дедлайнами и статусами, избранное, вложения (файлы, фото, ссылки), поиск, календарь, статистика, светлая и тёмная тема. Вход через Google, данные каждого пользователя хранятся в Firebase Firestore.

## Запуск

```
npm install
npm run dev
```

Нужен [Node.js](https://nodejs.org) 18 или новее. Ключи Firebase лежат в `src/firebase.js`.

## Публикация

Сайт собирается и публикуется на GitHub Pages автоматически при каждом пуше в ветку `main` (файл `.github/workflows/deploy.yml`). Вручную: `npm run deploy`.

В `vite.config.js` поле `base` должно совпадать с названием репозитория (`/homework-tracker/`).

## Оформление

- Шрифты: Unbounded (заголовки), Onest (текст), Caveat (рукописные подписи), подключаются из Google Fonts в `index.html`.
- Все цвета темы лежат в `lightVars` и `darkVars` в конце `src/App.jsx`, стили в константе `CSS` там же.
- Анимации отключаются, если в системе включено «уменьшить движение».

## Безопасность

В Firestore → Rules разрешите чтение и запись только владельцу документа:

```
match /homework-users/{userId} {
  allow read, write: if request.auth != null && request.auth.uid == userId;
}
```
