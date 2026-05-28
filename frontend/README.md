# ADM Home Care — Frontend

React + TypeScript SPA для интернет-магазина товаров для дома (подгузники, влажные салфетки, средства по уходу) с доставкой по Актау, Казахстан.

## Технологии

| Слой | Библиотека |
|------|-----------|
| UI | React 18 + TypeScript |
| Сборка | Vite 5 |
| Маршрутизация | React Router v6 |
| Серверное состояние | TanStack Query v5 |
| Формы | React Hook Form + Zod |
| HTTP | Axios |
| i18n | i18next (RU / KZ / EN) |
| SEO | react-helmet-async |
| Иконки | lucide-react |

## Структура проекта

```
src/
├── api/          # HTTP-клиенты для каждого ресурса (auth, products, orders, …)
├── components/   # Переиспользуемые UI-компоненты и лейаут (Header, Footer, …)
├── context/      # React Context — Auth, Cart
├── hooks/        # Пользовательские хуки (useAuth, useCart, useProducts, …)
├── i18n/         # Конфиг i18next и файлы локализации (ru / kz / en)
├── pages/        # Страницы приложения
│   ├── auth/     # Login, Register, Activate, ForgotPassword, ResetPassword
│   ├── admin/    # AdminLayout, Dashboard, Products, Categories, Banners, Orders, Users, Settings
│   └── …        # Home, Catalog, ProductDetail, Cart, Orders, Profile
├── types/        # TypeScript-интерфейсы
└── utils/        # Вспомогательные функции (apiError, imageUrl)
```

## Переменные окружения

Скопируйте `.env.example` в `.env.local` и заполните:

```env
VITE_API_BASE_URL=http://localhost:8080/api/v1
VITE_SITE_URL=https://yourdomain.kz
```

## Запуск в режиме разработки

```bash
npm install
npm run dev
```

## Скрипты

| Команда | Описание |
|---------|----------|
| `npm run dev` | Дев-сервер на `http://localhost:5173` |
| `npm run build` | TypeScript-компиляция + сборка Vite |
| `npm run preview` | Превью production-сборки |
| `npm run lint` | ESLint |
| `npm run sitemap` | Генерация `sitemap.xml` |

## Docker

### Development

```bash
docker build -f Dockerfile.dev -t adm-front:dev .
docker run -p 80:80 adm-front:dev
```

### Production

```bash
docker build -f Dockerfile.prod \
  --build-arg VITE_API_BASE_URL=https://yourdomain.kz/api/v1 \
  -t adm-front:prod .
docker run -p 80:80 adm-front:prod
```

Nginx в продакшн-образе проксирует `/api/v1/` на бэкенд (`backend:8080`), отдаёт `/uploads/` и обслуживает SPA через `try_files $uri /index.html`.

## Функциональность

### Магазин
- Главная страница с баннер-слайдером, сеткой категорий и каруселью товаров
- Каталог с фильтрацией по категории, поиском и пагинацией
- Страница товара с вариантами и кнопкой «Добавить в корзину»
- Корзина с расчётом стоимости доставки и оформлением заказа
- История заказов с проверкой оплаты через Kaspi QR и отменой

### Аутентификация
- Регистрация и вход по номеру телефона
- Активация аккаунта по SMS-коду
- Восстановление и сброс пароля

### Администрирование
- Управление товарами и вариантами (с привязкой к складу UTP)
- Управление категориями и баннерами
- Список и фильтрация заказов, смена статуса, проверка Kaspi-оплаты
- Поиск и управление правами пользователей
- Системные настройки: мин. сумма заказа, стоимость и порог бесплатной доставки, временны́е окна доставки

### SEO
- `react-helmet-async` — title, description, Open Graph, Twitter Card
- JSON-LD structured data для страниц товаров и главной
- Sitemap и robots.txt