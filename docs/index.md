---
layout: default
hub: true
---

# Основи Інтернет-технологій
## Web Engineering: від «Hello World» до архітектури

Цей курс для тих, хто хоче розуміти веб-технології на рівні інженера, а не просто знати, як «підключити бібліотеку». Ми будуємо Single Page Application (SPA), розбираючи кожен шар — від пікселя до мережевого пакету.

---

## Навчально-методичний комплект (НМК)

<div class="hub-block" markdown="1">

- [Методологія курсу](methodology.md) — траєкторія модулів, оцінювання, покриття програми
- [Реєстр джерел](sources.md) — офіційні специфікації та посилання [1]…[N]
- [Декларація академічної доброчесності](DISCLAIMER.md) — Закон № 4742-IX, авторська декларація, політика ШІ
- [Пул екзаменаційних питань](exam.md)

</div>

---

## Вступ та філософія

1. [Лекція 0: Маніфест. Інженер проти кодера. Азімов і ШІ](00_manifesto.md)
2. **[Воркшоп 0: Hive Mind Architecture. Технічний бриф курсового проєкту](workshops/hive/n00_HiveMind_Workshop.md)**

---

## Модуль 1: Візуалізація та структура (HTML/CSS)

*Починаємо з того, що бачить користувач. Але дивимось очима браузера.*

3. [Лекція 1: HTML як дерево (DOM). Чому семантика важлива для машин?](01_html_dom.md)
4. [Лекція 2: CSS як система координат. Box Model та Layout](02_css_layout.md)
    * [Практикум (walkthrough): комбінатори та псевдокласи на Wikipedia](workshops/ws_practice_css_selectors_walkthrough.md)
5. **[Воркшоп 1: «Bad UI Battle». Екстремальне вивчення DOM Events та UX](workshops/ws01_bad_ui.md)**

---

## Модуль 2: Логіка та життя (JavaScript Core)

*Оживляємо статичну картинку. Розбираємося, як працює «мозок» сторінки.*

6. [Лекція 3: JavaScript Runtime. Змінні, типи та об'єкти у пам'яті](03_js_core.md)
7. [Лекція 3.5: Vibe Coding Protocol. Неймінг як техніка безпеки при роботі з AI](n04_vibe_coding_protocol.md)

### Браузер, головний потік і продуктивність

*Один блок: спочатку Лекція 4 (Event Loop, рендеринг, Web Workers у контексті рушія V8 і браузера), одразу після неї — Воркшоп 2. Monte Carlo на головному потоці «ламає» UI; перенесення обчислень у Workers показує, як зняти навантаження з однопотокового JS — так краще зчитується модель виконання.*

8. [Лекція 4: Браузер зсередини. Event Loop, Rendering та чому JS «зависає»](04_browser_internals.md)
9. **[Воркшоп 2: Monte Carlo & Main Thread. Як «покласти» браузер математикою](workshops/ws02_monte_carlo.md)**
    *(Демонстрація однопоточності JS та оптимізація через Web Workers)*
10. [Додатково: How Browsers Work. Детальний розбір (HTML + ілюстрації)](how_do_browsers_work/index.html)

### Практика: ігровий цикл та архітектура

*Обов'язковий наступний етап після Monte Carlo: без Game Loop (Pong) важко стабільно зібрати фізику та `requestAnimationFrame` перед курсовим проєктом.*

11. **[Воркшоп 4: Game Loop (Pong). Фізика, колізії та архітектура гри](workshops/ws04_game_loop.md)**
    *(Як працює requestAnimationFrame та ігрова логіка)*

### Бонус / самостійно

*Для математичного треку ці воркшопи можна пропустити: DOM-рефакторинг (Memory Game) та рекурсія / Flood Fill (Minesweeper) залишаються для самостійного поглиблення.*

12. \[Бонус / Самостійно\] **[Воркшоп 3: Memory Game. Рефакторинг Legacy-коду та DOM Optimization](workshops/ws03_dom_optimization.md)**
    *(Боротьба з DOM Thrashing та перехід до CSS Grid)*
13. \[Бонус / Самостійно\] **[Воркшоп 5: Minesweeper. Ітеративна розробка та рекурсія](workshops/ws05_minesweeper.md)**
    *(Реалізація алгоритму Flood Fill та управління станом)*

---

## Модуль 3: Дані та пам'ять (Data Persistence)

*Робимо так, щоб гра пам'ятала нас після перезавантаження.*

### JSON та серіалізація

*Лекція 5 дає базове розуміння формату даних перед фінальними воркшопами.*

14. [Лекція 5: JSON. Мова, якою спілкується світ](05_json_data.md)
15. **[Воркшоп 6: Data Analytics. Збереження історії та експорт (JSON/XML)](workshops/ws06_data_analytics.md)**
    *(Робота з LocalStorage, серіалізація та генерація файлів)*

---

## Модуль 4: Мережа (Networking)

### HTTP і практика зовнішнього API
16. [Лекція 6: Архітектура Інтернету. Модель OSI, TCP/IP та DNS](06_networking_osi.md)
    * [Практикум: Мережевий детектив (IP, ping, curl і кейс на 15 секунд)](p06_network_detective.md)
17. [Лекція 7: HTTP/S та REST. Анатомія запиту](07_http_rest.md)
18. **[Воркшоп 7: Weather API. Робота з реальними даними та fetch()](workshops/ws07_weather_api.md)**
    *(Асинхронність, HTTP-статуси та небезпека зберігання ключів)*

---

## Модуль 5: Безпека та AI

*Міні-проєкти модуля ведуть до курсового «Hive Mind» (див. фінал нижче та Воркшоп 0 на початку курсу).*

19. [Лекція 8: Темна сторона вебу. XSS, CSRF та SQL Injection](08_security.md)
20. **[Воркшоп 8: Auth & Security. Хешування паролів та захист даних](workshops/ws08_auth_security.md)**
    *(Використання Web Crypto API)*
21. **[Воркшоп 9: Game AI. Створення розумного бота](workshops/ws09_game_logic.md)**
    *(Марковські ланцюги та теорія ймовірностей)*

---

## Фінал: курсовий проєкт «Hive Mind»

*Технічний бриф і архітектура курсового — у [Воркшопі 0](workshops/hive/n00_HiveMind_Workshop.md) на початку; тут — логічне завершення траєкторії курсу.*

22. [Лабораторна: Hive Mind Starter — вставка коду та мінімальні правки](workshops/hive/n05_hive_mind_starter_lab.md)
23. **[Імплементація курсового проєкту «Hive Mind»](workshops/hive/n00_HiveMind_Workshop.md)**  
    *Додатково: [налаштування Google Classroom для Hive Mind](workshops/hive/hive_mind_google_classroom_setup.md)*

---

## Інструменти та додаткові матеріали

<div class="hub-block" markdown="1">

- [Налаштування середовища (VS Code, Git)](n01_setup.md)
- [Шпаргалка по Markdown](n02_markdown.md)
- [Git Guide: як не втратити код і здати лабу](n03_git_basics.md)
- [Лабораторна: Hive Mind Starter (n05)](workshops/hive/n05_hive_mind_starter_lab.md)
- [FAQ & Troubleshooting: типові помилки](faq_troubleshooting.md)
- [TODO: план розробки курсу](todo.md)

</div>
