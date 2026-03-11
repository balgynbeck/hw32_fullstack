# Project Boards API

NestJS REST API с Prisma ORM для управления досками задач (аналог Trello).

## Технологии

- **NestJS** — серверный фреймворк
- **Prisma ORM** — работа с базой данных
- **PostgreSQL** — база данных
- **class-validator** — валидация DTO

## Структура базы данных

### Board
| Поле | Тип | Описание |
|------|-----|----------|
| id | Int (PK) | Auto Increment |
| title | String | Название доски |
| createdAt | DateTime | Дата создания |
| tasks | Task[] | Связь One-to-Many |

### User
| Поле | Тип | Описание |
|------|-----|----------|
| id | Int (PK) | Auto Increment |
| name | String | Имя пользователя |
| email | String (unique) | Email |
| tasks | Task[] | Связь One-to-Many |

### Task
| Поле | Тип | Описание |
|------|-----|----------|
| id | Int (PK) | Auto Increment |
| title | String | Заголовок |
| description | String? | Описание (опционально) |
| status | Enum | `todo` / `in_progress` / `done` |
| boardId | Int (FK) | Ссылка на Board |
| userId | Int (FK) | Ссылка на User |
| createdAt | DateTime | Дата создания |

## Установка и запуск

```bash
# Установка зависимостей
npm install

# Настройка .env
cp .env.example .env
# Укажите DATABASE_URL=postgresql://user:password@localhost:5432/boards_db

# Применение миграций
npx prisma migrate deploy

# Запуск в режиме разработки
npm run start:dev
```

## API Endpoints

### Users — `/users`
| Метод | URL | Описание |
|-------|-----|----------|
| POST | /users | Создать пользователя |
| GET | /users | Получить всех пользователей |
| GET | /users/:id | Получить пользователя по id |
| PATCH | /users/:id | Обновить пользователя |
| DELETE | /users/:id | Удалить пользователя |

### Boards — `/boards`
| Метод | URL | Описание |
|-------|-----|----------|
| POST | /boards | Создать доску |
| GET | /boards | Получить все доски |
| GET | /boards/:id | Получить доску по id |
| PATCH | /boards/:id | Обновить доску |
| DELETE | /boards/:id | Удалить доску |

### Tasks — `/tasks`
| Метод | URL | Описание |
|-------|-----|----------|
| POST | /tasks | Создать задачу |
| GET | /tasks | Получить все задачи |
| GET | /tasks/:id | Получить задачу по id |
| PATCH | /tasks/:id | Обновить задачу |
| DELETE | /tasks/:id | Удалить задачу |

## Примеры запросов

### Создать пользователя
```json
POST /users
{
  "name": "Иван Иванов",
  "email": "ivan@example.com"
}
```

### Создать доску
```json
POST /boards
{
  "title": "Моя первая доска"
}
```

### Создать задачу
```json
POST /tasks
{
  "title": "Реализовать авторизацию",
  "description": "JWT + Passport",
  "status": "todo",
  "boardId": 1,
  "userId": 1
}
```
