# Привет! Я Пётр

Студент СПбГЭТУ «ЛЭТИ» (направление «Информатика и вычислительная техника», кафедра САПР). Пишу код на разных уровнях: от работы с памятью и алгоритмов на C++ до REST API на Java/Spring Boot и браузерных приложений на JavaScript.

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)](#-java--spring-boot)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)](#-java--spring-boot)
[![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)](#-c)
[![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)](#-c-1)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](#-javascript)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](#-python)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)](#-java--spring-boot)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](#-htmlcss)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](#-htmlcss)
[![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)](https://github.com/Kutepow-Petr)

---

## 💻 Мои навыки

| Направление | Что делал на практике |
|---|---|
| **Frontend** | Семантическая вёрстка по макетам Figma, Flexbox и Grid, адаптив, Canvas API, ООП на чистом JavaScript |
| **Backend** | REST API на Spring Boot: аутентификация и роли (Spring Security, BCrypt), слои Controller → Service → Repository, DTO и валидация, PostgreSQL (в том числе хранимые функции), unit-тесты на JUnit 5 и Mockito |
| **Python и боты** | Telegram-бот с базой данных, внешним API и графиками |
| **Десктоп** | Приложения Windows Forms на C#: анимация, GDI+, собственные деревья данных |
| **Алгоритмы и C++** | Сжатие данных без потерь (RLE, BWT, MTF, LZ-семейство, Хаффман), кодек JPEG по стандарту ITU-T81, самописные структуры данных, работа с указателями и памятью. Без внешних библиотек |
| **Инженерная база** | Цифровая обработка сигналов, схемотехника, виртуальные приборы (Julia, Multisim, LabVIEW) |
| **Инструменты** | Git и GitHub, IntelliJ IDEA, Visual Studio, VS Code, WebStorm, Postman, Maven, CMake |
| **Английский** | Читаю техническую документацию, перевожу технические тексты |

---

## 📂 Работы по стекам

### JavaScript

**[web-photo-editor](https://github.com/Kutepow-Petr/web-photo-editor)** — фоторедактор в браузере на Canvas API без зависимостей: 25+ фильтров, свёртки, хромакей, удаление фона методом K-Means, undo/redo.

**[2048-dynamic](https://github.com/Kutepow-Petr/2048-dynamic)** — игра 2048 с динамически растущим полем (2×2 → 3×3 → …). DOM, ООП, анимации через CSS-переменные.

`JavaScript` `Canvas API` `DOM` `ООП` `CSS-переменные`

### HTML/CSS

Лендинги по макетам Figma: семантическая вёрстка, Flexbox и Grid, адаптив, локальные шрифты.

- **[ono-tebe-nado-ad](https://github.com/Kutepow-Petr/ono-tebe-nado-ad)** — промо-сайт аукциона вещей. Кастомная типографика, слои и оверлеи, [демо на GitHub Pages](https://kutepow-petr.github.io/ono-tebe-nado-ad/).
- **[kropp-fitness-club-ad](https://github.com/Kutepow-Petr/kropp-fitness-club-ad)** — сайт фитнес-клуба: 4 контрольные точки адаптива, флюидная типографика через `clamp()`, [демо на GitHub Pages](https://kutepow-petr.github.io/kropp-fitness-club-ad/). *В разработке: готовы основные секции.*
- **[posmotri-v-okno-ad](https://github.com/Kutepow-Petr/posmotri-v-okno-ad)** — одностраничный сайт (HTML, CSS, JavaScript).

`HTML5` `CSS3` `Flexbox` `CSS Grid` `Figma` `GitHub Pages`

### Java / Spring Boot

**[car-rental-service](https://github.com/Kutepow-Petr/car-rental-service)** — RESTful-сервис для проката автомобилей: регистрация, поиск свободных машин, бронирование, оплата и контроль возврата.
- Сессионная аутентификация на Spring Security, пароли хешируются BCrypt, роли `CLIENT` и `ADMIN`.
- Защита от двойного бронирования: пересечение дат проверяется на уровне БД.
- Гибкий поиск по фильтрам через хранимую функцию PostgreSQL, журнал изменений в таблице `audit_logs`.
- Сущности отделены от API через DTO и мапперы, входные данные проверяются через Jakarta Validation.
- 58 unit-тестов (JUnit 5 + Mockito) покрывают все 6 сервисов.

`Java 17` `Spring Boot` `Spring Security` `Hibernate` `PostgreSQL` `Maven` `JUnit 5` `Mockito` `Postman`

### Python

**[tg-kbzu-bot](https://github.com/Kutepow-Petr/tg-kbzu-bot)** — Telegram-бот для дневника питания. Считает норму КБЖУ по формуле Миффлина — Сан Жеора, добавляет продукты тремя способами (вручную, из локальной базы SQLite, через Open Food Facts API), строит дневную и месячную статистику с графиками Matplotlib.

`Python 3.10` `pyTelegramBotAPI` `SQLite` `Matplotlib` `REST API`

### C#

**[winforms-practice](https://github.com/Kutepow-Petr/winforms-practice)** — два приложения Windows Forms (.NET): анимация фигуры по заданной траектории и пошаговая отрисовка фрактала через обход собственного дерева в ширину (BFS) с отдельным окном самого дерева.

`C#` `.NET` `Windows Forms` `GDI+` `Visual Studio`

### C++

**[jpeg-codec](https://github.com/Kutepow-Petr/jpeg-codec)** — кодек JPEG с нуля по стандарту ITU-T81: RGB → YCbCr, субдискретизация, DCT (базовый и быстрый вариант), квантование, зигзаг-обход, RLE и кодирование Хаффмана, затем обратное восстановление. Исследовал, как параметр качества влияет на степень сжатия на разных типах изображений.

**[lossless-data-compression](https://github.com/Kutepow-Petr/lossless-data-compression)** — 9 компрессоров без потерь на основе RLE, BWT, MTF, LZSS, LZW и Хаффмана. Только стандартная библиотека, сборка через CMake. Подобрал оптимальные размеры словаря и буфера и сравнил коэффициенты сжатия на текстовых, бинарных и графических данных.

`C++17` `CMake` `STL` `Visual Studio`

### Инженерные дисциплины

**[engineering-labs](https://github.com/Kutepow-Petr/engineering-labs)** — лабораторные и курсовые работы вуза:
- **Схемотехника (NI Multisim):** двухкаскадный усилитель (K = 1500), мультивибратор, триггер Шмитта и компараторы, счётчики с семисегментным индикатором.
- **Цифровая обработка сигналов (Julia):** АЦП, КИХ-фильтры с разными окнами, преобразование Фурье.
- **Виртуальные приборы (LabVIEW):** решатели ОДУ, трёхполосный эквалайзер, фильтр аудиосигнала.

---

## 📫 Контакты

- Telegram: [@kutepow_petr](https://t.me/kutepow_petr)
- Email: [kpo09042007@mail.ru](mailto:kpo09042007@mail.ru)