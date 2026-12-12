# TestPro: система онлайн-тестирования

Веб-приложение для создания тестов и прохождения их с автоматической проверкой. Клиент на React (Vite), сервер на Node.js (Express) и MongoDB.

## Возможности

- Регистрация и вход, JWT-авторизация, две роли: `student` и `admin`.
- Создание, редактирование и удаление тестов и вопросов.
- Вопросы с одним или несколькими правильными ответами, у каждого вопроса свои баллы.
- Публикация теста (активация) через `PATCH /tests/:id/activate`.
- Прохождение теста: старт попытки, отправка ответов, автоматический подсчёт баллов на сервере.
- История попыток и страница результата.
- Профиль пользователя.

## Стек

- **Frontend:** React 19, React Router 7, Vite, CSS
- **Backend:** Node.js, Express 5, Mongoose
- **База данных:** MongoDB
- **Безопасность:** bcryptjs (хэширование паролей), jsonwebtoken (JWT), CORS

## Структура

```
TestPro/
├── client/   # React-приложение (страницы, компоненты, стили)
└── server/   # Express API: routes, models, middlewares, utils
```

## API

| Метод | Путь | Что делает |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | регистрация и вход |
| PUT | `/auth/update` | обновление профиля |
| GET | `/profile` | данные текущего пользователя |
| POST, GET | `/tests` | создать тест, получить список |
| GET, PUT, DELETE | `/tests/:id` | получить, изменить, удалить тест |
| PATCH | `/tests/:id/activate` | опубликовать тест |
| POST | `/questions` | добавить вопрос |
| GET | `/questions/:testId` | вопросы теста |
| PUT, DELETE | `/questions/:id` | изменить, удалить вопрос |
| POST | `/attempts/start/:testid` | начать попытку |
| POST | `/attempts/:attemptid/submit` | отправить ответы |
| GET | `/attempts/my-attempts` | мои попытки |
| GET | `/attempts/:attemptId` | результат попытки |

Все маршруты, кроме регистрации и входа, требуют заголовок `Authorization: Bearer <token>`.

## Запуск

Нужны Node.js и MongoDB (локально или MongoDB Atlas).

```bash
git clone https://github.com/sanzhar-developer/TestPro.git
cd TestPro
```

### 1. Сервер

Создай `server/.env`:

```env
MONGODB_URI=mongodb://localhost:27017/testpro
JWT_SECRET=длинная_случайная_строка
# необязательно:
PORT=5000
CLIENT_URL=http://localhost:5173
```

```bash
cd server
npm install
npm start
```

Сервер запустится на http://localhost:5000.

### 2. Клиент

Создай `client/.env`:

```env
VITE_API_URL=http://localhost:5000
```

```bash
cd client
npm install
npm run dev
```

Приложение откроется на http://localhost:5173.

## Автор

Санжар, [sanzhar-developer](https://github.com/sanzhar-developer)
