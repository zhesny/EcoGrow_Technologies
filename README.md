<div align="center">

<img src="assets/images/EcoGrow_Tech_Preview.png" alt="EcoGrow Technologies" width="100%">

# EcoGrow Technologies

**Автоматический полив и микроклимат для домашних растений.**

![FastAPI](https://img.shields.io/badge/backend-FastAPI-009688?logo=fastapi&logoColor=white)
![ESP32](https://img.shields.io/badge/hardware-ESP32-E7352C?logo=espressif&logoColor=white)
![Python](https://img.shields.io/badge/python-3.12%2B-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-yellow)

</div>

---

## О проекте

EcoGrow — это семейство устройств и веб-платформа для автоматического полива
комнатных растений. Система измеряет влажность почвы, температуру, влажность
воздуха и давление, включает насосы по необходимости и показывает состояние
растений в личном кабинете.

Проект вырос из простой задачи — помочь бабушке с комнатными растениями.
Сегодня это три модели устройств, собственные печатные платы, прошивка для
ESP32, 3D-корпуса и полноценная веб-панель с историей и уведомлениями.

**Главный принцип:** полив работает по влажности почвы, а не по таймеру.
Система продолжает управлять растениями локально, даже если интернет пропал.

---

## Что уже работает

- Веб-панель: регистрация, вход, мастер первоначальной настройки.
- Мультипользовательский режим и изоляция данных между аккаунтами.
- До шести независимых контуров полива на одну систему.
- Ручной и автоматический полив по показаниям датчиков влажности.
- Расписание, ночной режим и защита от нежелательного полива.
- Климат: температура, влажность воздуха, давление.
- Фитолампа и адресная LED-лента WS2812B.
- История показаний, графики и журнал событий.
- Telegram-уведомления и управление.
- Адаптивный интерфейс, PWA и Android-приложение.
- Собственный HTTP/JSON-протокол обмена с ESP32.

---

## Системы

| Модель | Контуров | Назначение |
|---|---:|---|
| **EcoGrow Mini** | 1 | Компактная система для одного растения |
| **EcoGrow Classic** | 3 | Настольная система для трёх растений |
| **EcoGrow Windowsill** | 6 | Длинная система для подоконника |

У каждой системы — собственные датчики влажности, насосы и управление.
Микроклимат и фитолампа общие на устройство.

---

## Веб-панель

<p align="center">
  <img src="assets/images/web-presentation.png" alt="Публичная страница EcoGrow" width="100%">
  <br>
  <em>Публичная страница проекта: возможности, системы и история разработки.</em>
</p>

<p align="center">
  <img src="assets/images/web-login.png" alt="Вход в личный кабинет EcoGrow" width="78%">
  <br>
  <em>Личный кабинет: вход, регистрация и управление системами.</em>
</p>

---

## Железо

**Контроллер:** ESP32-WROOM-32.

**Плата v1.2:**
- 6 выходов на электроклапаны/помпы через ULN2003.
- Разъёмы для датчиков влажности почвы.
- DHT11 — температура и влажность воздуха.
- BMP280 — атмосферное давление.
- WS2812B — фитолампа и подсветка.
- Собственная разводка, кнопки RESET/BOOT и программатор.

<p align="center">
  <img src="assets/images/PCB_Preview_1.png" alt="Печатная плата EcoGrow, вид спереди" width="49%">
  <img src="assets/images/PCB_Preview_2.png" alt="Печатная плата EcoGrow, вид сзади" width="49%">
</p>

<p align="center">
  <img src="assets/images/pcb-photo.jpg" alt="Собранная плата EcoGrow" width="70%">
  <br>
  <em>Собранная плата EcoGrow v1.2 с ESP32 и ULN2003.</em>
</p>

---

## Фотографии проекта

<p align="center">
  <img src="assets/images/prototype.jpg" alt="Прототип EcoGrow Classic" width="49%">
  <img src="assets/images/classic.jpg" alt="EcoGrow Classic" width="49%">
</p>

<p align="center">
  <img src="assets/images/windowsill.png" alt="EcoGrow Windowsill" width="49%">
  <img src="assets/images/3d_model.png" alt="3D-модель корпуса EcoGrow" width="49%">
</p>

---

## Архитектура

```mermaid
flowchart LR
    S[Датчики влажности] --> ESP[ESP32]
    ESP -->|HTTP/JSON| API[FastAPI]
    API --> DB[(SQLite / PostgreSQL)]
    API --> WEB[Веб-панель]
    API --> TG[Telegram]
    WEB --> USER[Пользователь]
```

- **Устройство:** ESP32 опрашивает датчики, управляет насосами и лентой.
- **Связь:** HTTP/JSON по локальной сети.
- **Сервер:** FastAPI, SQLAlchemy, Alembic, SQLite или PostgreSQL.
- **Интерфейс:** Jinja2, htmx, Chart.js, PWA.
- **Уведомления:** Telegram-бот.

---

## Дорожная карта

- [x] Архитектура системы и выбор компонентов.
- [x] Первый рабочий прототип.
- [x] Собственная печатная плата v1.2.
- [x] Веб-панель и личный кабинет.
- [x] История, графики и журнал событий.
- [x] Telegram-уведомления.
- [x] Android-приложение.
- [ ] Финальная отладка прошивки на всех моделях.
- [ ] Серийные корпуса и документация для сборки.
- [ ] Публикация исходного кода и API.

---

## Контакты

- **Telegram:** [@Zhesny](https://t.me/Zhesny)
- **Email:** zhenya.kupchenya@mail.ru

---

<div align="center">
  <sub>EcoGrow Technologies — растения поливают себя сами.</sub>
</div>
