# Самостоятельная работа №6

## 1. Титульная информация
| Поле | Значение |
|---|---|
| Дисциплина | Введение в frontend разработку |
| Номер работы | Самостоятельная работа №6 |
| Тема работы | Анимации и трансформации |
| Студент | ФИО: Марьевская Диана Дмитриевна  |
| Группа | ПИЖ-б-о-26-1 |
| Вариант | №15 · Уровень: базовый / средний / продвинутый |
| Преподаватель | Новикова Е.Н. |
| Дата сдачи | 30.12.26 |

---

## 2. Цель работы

Освоить механизмы анимации и трансформации элементов в CSS:
научиться создавать покадровые анимации с помощью директивы @keyframes
и свойств animation-name, animation-duration, animation-iteration-count;
применять функции трансформации translate(), scale(), rotate(), skew();
использовать свойство transition для плавного изменения свойств; разработать
интерактивные карточки с анимациями при наведении для интерфейса бизнесприложения. Закрепить навыки оформления CSS-кода в соответствии со
стилевыми стандартами и размещения проекта в удалённом репозитории
(GitVerse, GitFlic).

---

## 3. Задание и предметная область варианта

| Уровень | Предметная область | Что реализовано |
|---|---|---|
| Базовый | Дашборд выполнения плана продаж | Карточки менеджеров, анимация показателя при наведении. Одна `@keyframes` с явными `animation-name`, `animation-duration`, `animation-iteration-count`; две и более функций `transform`; `transition` для двух и более свойств; интерактивная карточка с анимацией при наведении. |
| Средний | Корпоративный портал обучения (LMS) | Карточки курсов с анимацией прогресса. Два и более наборов `@keyframes` (бесконечный и однократный с `animation-fill-mode`); все четыре функции `transform`; `transition` с функцией времени и задержкой; разные эффекты `:hover` и `:focus-visible`; учёт `prefers-reduced-motion`. |
| Продвинутый | Корпоративная LMS-платформа | Карточки учебных программ с анимацией завершения и аттестации. Три и более наборов `@keyframes`, включая многошаговую 0–50–100%; сложные цепочки `transform` с `transform-origin`; `transition` для нескольких свойств с разными параметрами; комбинированный отклик карточки (transform + тень + цвет + псевдоэлемент); управление через селекторы состояний и CSS-переменные; обязательный `prefers-reduced-motion`. |

---

## 4. Реализованные анимации

| Имя @keyframes | Анимируемые свойства | Длительность | Число повторов | Назначение | Уровень |
|---|---|---|---|---|---|
| `pulse-plan` | `transform: scale`, `color` | 2s | infinite | Пульсация общего показателя выполнения плана | Базовый |
| `pulse-badge` | `transform: scale`, `opacity` | 1.6s | infinite | Пульсация бейджа активного курса | Средний |
| `card-appear` | `transform: translateY`, `scale`, `opacity` | 0.6s | 1 (`fill-mode: both`) | Появление карточки курса | Средний |
| `progress-fill` | `transform: scaleX`, `transform-origin` | 1s | 1 (`fill-mode: forwards`) | Заполнение полосы прогресса | Средний |
| `completion-glow` | `transform: scale`, `rotate`, `box-shadow` (кадры 0–50–100%) | 1.8s | 1 (`fill-mode: forwards`) | Многошаговая подсветка завершённой программы | Продвинутый |
| `certification-pulse` | `transform: scale`, `opacity` | 1.6s | infinite | Пульсация статуса ожидания аттестации | Продвинутый |
| `progress-fill` (LMS) | `transform: scaleX`, `transform-origin: left center` | 1.1s | 1 (`fill-mode: forwards`) | Заполнение прогресса программы | Продвинутый |
| `card-appear` (LMS) | `transform: translateY`, `scale`, `opacity` | 0.6s | 1 (`fill-mode: both`) | Появление карточки программы | Продвинутый |

---

## 5. Реализованные трансформации

| Элемент | Функции transform | Состояние |
|---|---|---|
| `.plan-value` | `scale(1)` → `scale(1.08)` → `scale(1)` | `@keyframes pulse-plan` (анимация) |
| `.manager-card` | `translateY(-6px) scale(1.03)` | `:hover` |
| `.manager-card .avatar` | `rotate(-10deg)` | `:hover` (карточки) |
| `.manager-card .percent` | `scale(1.15)` | `:hover` (карточки) |
| `.course-card` | `translateY(-6px) rotate(-1deg)` | `:hover` |
| `.course-card` | `skewX(-2deg)` | `:focus-visible` |
| `.course-card .progress-bar` | `scaleX(0)` → `scaleX(1)` | `@keyframes progress-fill` (событие загрузки) |
| `.course-card .percent` | `scale(1.1)` | `:hover` |
| `.program-card` | `translateY(-8px) scale(1.02) rotate(-0.6deg)` | `:hover` |
| `.program-card` | `translateY(-4px) skewX(-2deg)` | `:focus-visible` |
| `.program-card::before` | `scaleX(0.2)` → `scaleX(1)`, `transform-origin: left center` | `:hover` |
| `.program-card .progress-bar` | `scaleX(0)` → `scaleX(1)`, `transform-origin: left center` | `@keyframes progress-fill` |
| `.program-card.completed` | `scale(1) rotate(0deg)` → `scale(1.04) rotate(1deg)` → `scale(1) rotate(0deg)` | `@keyframes completion-glow` (кадры 0–50–100%) |
| `.program-card .status.pending-cert` | `scale(1)` → `scale(1.12)` → `scale(1)` | `@keyframes certification-pulse` (infinite) |
| `.program-card .percent` | `scale(1.12)` | `:hover` |
| `.program-card .cert-btn` | `translateY(-2px) scale(1.04)` | `:hover` |

---

## 6. Использованные transition

| Элемент | Свойства | Длительность | Функция времени | Задержка | Уровень |
|---|---|---|---|---|---|
| `.manager-card` | `transform`, `box-shadow`, `border-color` | 0.35s | ease | 0s | Базовый |
| `.manager-card .avatar` | `transform` | 0.35s | ease | 0s | Базовый |
| `.manager-card .percent` | `color`, `transform` | 0.3s | ease | 0s | Базовый |
| `.progress-bar` | `width`, `background-color` | 0.5s / 0.3s | ease | 0s | Базовый |
| `#lms-header nav a` | `color` | 0.2s | ease | 0s | Средний |
| `.course-card` | `transform`, `box-shadow`, `border-color` | 0.35s / 0.35s / 0.25s | `cubic-bezier(0.22, 0.61, 0.36, 1)`, ease, linear | 0.05s / 0.05s / 0s | Средний |
| `.course-card .percent` | `color`, `transform` | 0.3s | ease / `cubic-bezier(0.22, 0.61, 0.36, 1)` | 0.1s | Средний |
| `.program-card` | `transform`, `box-shadow`, `border-color`, `background-color` | 0.45s / 0.45s / 0.25s / 0.45s | `cubic-bezier(0.34, 1.56, 0.64, 1)`, `cubic-bezier(0.22, 0.61, 0.36, 1)`, linear, ease | 0.05s / 0.05s / 0s / 0s | Продвинутый |
| `.program-card::before` | `transform` | 0.45s | `cubic-bezier(0.22, 0.61, 0.36, 1)` | 0s | Продвинутый |
| `.program-card .progress-bar` | `background-color` | 0.25s | ease | 0s | Продвинутый |
| `.program-card .percent` | `color`, `transform` | 0.25s / 0.45s | ease / `cubic-bezier(0.34, 1.56, 0.64, 1)` | 0.08s | Продвинутый |
| `.program-card .cert-btn` | `background-color`, `transform` | 0.25s | ease / `cubic-bezier(0.22, 0.61, 0.36, 1)` | 0s | Продвинутый |

---

## 7. Интерактивные карточки: эффекты при наведении и фокусе

### Базовый уровень — `.manager-card`
- **`:hover`** — карточка приподнимается (`translateY(-6px)`) и увеличивается (`scale(1.03)`), тень углубляется, рамка становится синей; аватар поворачивается (`rotate(-10deg)`), показатель увеличивается (`scale(1.15)`) и меняет цвет.
- **`:focus-visible`** — не реализован (базовый уровень этого не требует).

### Средний уровень — `.course-card`
- **`:hover`** — `translateY(-6px) rotate(-1deg)`, тень, синяя рамка, процент увеличивается и меняет цвет.
- **`:focus-visible`** — `skewX(-2deg)`, оранжевая обводка (`outline`), оранжевое кольцо тени, доступ с клавиатуры (Tab).

### Продвинутый уровень — `.program-card`
- **`:hover`** — комбинированный отклик: `translateY(-8px) scale(1.02) rotate(-0.6deg)`, тень `--shadow-hover`, синяя рамка, светло-синий фон, псевдоэлемент `::before` растёт `scaleX(0.2) → scaleX(1)` (полоса сверху), процент увеличивается и меняет цвет, прогресс-бар меняет цвет.
- **`:focus-visible`** — `translateY(-4px) skewX(-2deg)`, оранжевая обводка `outline`, оранжевое кольцо тени.
- **Кнопка `.cert-btn`** — при `:hover` `translateY(-2px) scale(1.04)` и смена цвета; при `:focus-visible` оранжевая обводка.
- **Состояния** — `.program-card.completed` запускает `completion-glow`; `.status.pending-cert` — бесконечную `certification-pulse`.

---

## 8. Оценка производительности

### Какие свойства анимируются
Анимируются только **композитные свойства**:
- `transform` (`translateY`, `scale`, `rotate`, `skewX`, `scaleX`);
- `opacity`.

Дополнительно короткими `transition` анимируются `box-shadow`, `background-color`, `border-color`, `color` — они вызывают **перерисовку (paint)**, но не пересчёт геометрии (layout).

### Почему выбран такой набор
- `transform` и `opacity` обрабатываются на GPU в композитном слое — **не вызывают reflow и repaint**, дают плавные 60 fps.
- **Не анимируются** `width`, `height`, `top`, `left`, `margin`, `padding` — они вызывают reflow (пересчёт раскладки) и дороги для производительности.
- Заполнение полосы прогресса сделано через `transform: scaleX` + `transform-origin: left center`, а не через `width` — именно чтобы избежать reflow.
- `box-shadow`, `background-color`, `border-color`, `color` вызывают paint, но не layout; они используются в коротких переходах и не запускаются массово одновременно.

*(Результат: анимации плавные, reflow при наведении отсутствует, paint локализован.)*

---

## 9. Поддержка prefers-reduced-motion

Фрагмент кода (продвинутый уровень):

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
    transition-delay: 0s !important;
  }
}
```

**Описание проверки:**
1. В DevTools → **Rendering** → включить **Emulate CSS media feature prefers-reduced-motion: reduce**.
2. Обновить страницу — анимации `pulse-plan`, `completion-glow`, `certification-pulse`, `progress-fill`, `card-appear` фактически не выполняются (длительность 0.001ms, один повтор), переходы при `:hover`/`:focus-visible` мгновенные.
3. Убедиться, что интерфейс остаётся функциональным: карточки, прогресс, статусы отображаются корректно, просто без движения.
4. В Windows: Параметры → Специальные возможности → Визуальные эффекты → «Уменьшение движения»; в macOS: Системные настройки → Универсальный доступ → Дисплей → «Уменьшить движение». При включении поведение совпадает с эмуляцией DevTools.

---

## 10. Скриншоты

![1](image.png)
![1](image-1.png)
![2](image-2.png)
![2](image-3.png)
![3](image-4.png)
![3](image-5.png)

---

## 11. Вывод

Я смогла освоить механизмы анимации и трансформации элементов в CSS:
научиться создавать покадровые анимации с помощью директивы @keyframes
и свойств animation-name, animation-duration, animation-iteration-count;
применять функции трансформации translate(), scale(), rotate(), skew();
использовать свойство transition для плавного изменения свойств; разработать
интерактивные карточки с анимациями при наведении для интерфейса бизнесприложения. Закрепить навыки оформления CSS-кода в соответствии со
стилевыми стандартами и размещения проекта в удалённом репозитории
(GitVerse, GitFlic).