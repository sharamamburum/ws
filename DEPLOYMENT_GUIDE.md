# Руководство по развертыванию сайта CS2 Skills

## Обзор
Этот сайт создан для изучения навыков Counter-Strike 2 и оптимизирован для бесплатного хостинга. Сайт легковесный, адаптивный и работает на всех устройствах.

## Структура файлов
```
cs2-skills-website/
├── index.html          # Главная страница
├── styles.css          # Стили CSS
├── script.js           # JavaScript функциональность
└── DEPLOYMENT_GUIDE.md # Это руководство
```

## Способы развертывания

### 1. GitHub Pages (Рекомендуется)

#### Шаг 1: Создание репозитория
1. Зайдите на [GitHub.com](https://github.com)
2. Нажмите "New repository"
3. Назовите репозиторий (например: `cs2-skills-website`)
4. Выберите "Public"
5. НЕ добавляйте README, .gitignore или лицензию
6. Нажмите "Create repository"

#### Шаг 2: Загрузка файлов
1. Скачайте и установите [Git](https://git-scm.com/downloads)
2. Откройте командную строку/терминал
3. Выполните команды:

```bash
# Клонируйте репозиторий
git clone https://github.com/ВАШ_ПОЛЬЗОВАТЕЛЬ/cs2-skills-website.git
cd cs2-skills-website

# Скопируйте файлы сайта в папку репозитория
# (index.html, styles.css, script.js)

# Добавьте файлы в Git
git add .
git commit -m "Initial commit: CS2 Skills website"
git push origin main
```

#### Шаг 3: Включение GitHub Pages
1. Зайдите в настройки репозитория (Settings)
2. Прокрутите до раздела "Pages"
3. В "Source" выберите "Deploy from a branch"
4. Выберите ветку "main"
5. Нажмите "Save"
6. Ваш сайт будет доступен по адресу: `https://ВАШ_ПОЛЬЗОВАТЕЛЬ.github.io/cs2-skills-website`

### 2. Netlify

#### Способ 1: Drag & Drop
1. Зайдите на [Netlify.com](https://netlify.com)
2. Зарегистрируйтесь или войдите
3. Перетащите папку с файлами сайта в область "Deploy manually"
4. Сайт будет автоматически развернут

#### Способ 2: GitHub интеграция
1. Подключите GitHub аккаунт к Netlify
2. Выберите репозиторий с сайтом
3. Настройки развертывания оставьте по умолчанию
4. Нажмите "Deploy site"

### 3. Vercel

1. Зайдите на [Vercel.com](https://vercel.com)
2. Зарегистрируйтесь через GitHub
3. Нажмите "New Project"
4. Импортируйте репозиторий с сайтом
5. Нажмите "Deploy"

### 4. Surge.sh

1. Установите Node.js с [nodejs.org](https://nodejs.org)
2. Установите Surge:
```bash
npm install -g surge
```
3. В папке с сайтом выполните:
```bash
surge
```
4. Следуйте инструкциям для создания домена

### 5. Firebase Hosting

1. Установите Firebase CLI:
```bash
npm install -g firebase-tools
```
2. Войдите в аккаунт:
```bash
firebase login
```
3. Инициализируйте проект:
```bash
firebase init hosting
```
4. Разверните сайт:
```bash
firebase deploy
```

## Оптимизация для продакшена

### Сжатие файлов
Для лучшей производительности сожмите файлы:

#### HTML
- Удалите лишние пробелы и переносы строк
- Используйте онлайн-инструменты типа HTML Minifier

#### CSS
- Удалите комментарии и лишние пробелы
- Используйте CSS Minifier

#### JavaScript
- Минифицируйте код с помощью JS Minifier

### Кэширование
Добавьте в `.htaccess` (для Apache) или настройте кэширование в хостинге:

```apache
# Кэширование статических файлов
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
</IfModule>
```

## Проверка работоспособности

### Локальное тестирование
1. Откройте `index.html` в браузере
2. Проверьте все ссылки и функциональность
3. Протестируйте на разных размерах экрана

### Онлайн тестирование
1. Проверьте сайт на [PageSpeed Insights](https://pagespeed.web.dev/)
2. Протестируйте адаптивность на [Responsive Design Checker](https://responsivedesignchecker.com/)
3. Проверьте доступность на [WAVE](https://wave.webaim.org/)

## Дополнительные возможности

### Добавление домена
1. Купите домен (например, на Namecheap, GoDaddy)
2. Настройте DNS записи:
   - Для GitHub Pages: добавьте CNAME запись
   - Для Netlify: используйте Netlify DNS

### SSL сертификат
Большинство современных хостингов предоставляют бесплатные SSL сертификаты автоматически.

### Аналитика
Добавьте Google Analytics:
1. Создайте аккаунт в Google Analytics
2. Добавьте код отслеживания в `<head>` секцию HTML

### SEO оптимизация
1. Добавьте мета-теги в `<head>`
2. Создайте sitemap.xml
3. Добавьте robots.txt

## Решение проблем

### Сайт не загружается
- Проверьте правильность URL
- Убедитесь, что файлы загружены корректно
- Проверьте консоль браузера на ошибки

### Стили не применяются
- Проверьте пути к CSS файлам
- Убедитесь, что файл styles.css существует
- Проверьте синтаксис CSS

### JavaScript не работает
- Проверьте консоль браузера на ошибки
- Убедитесь, что файл script.js загружен
- Проверьте синтаксис JavaScript

## Поддержка браузеров
Сайт поддерживает:
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Мобильные браузеры

## Производительность
- Размер HTML: ~15KB
- Размер CSS: ~12KB
- Размер JS: ~8KB
- Общий размер: ~35KB (очень легковесный!)

## Заключение
Этот сайт оптимизирован для быстрой загрузки и отлично работает на всех устройствах. Выберите любой из предложенных способов развертывания в зависимости от ваших предпочтений.

**Рекомендация**: Начните с GitHub Pages - это самый простой и надежный способ для статических сайтов.
