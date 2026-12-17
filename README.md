# MAP-APP-PROJECT3-ISA-RMB

# MapApp — Interactive Location Search

MapApp — это веб-приложение для интерактивного поиска мест на карте. Проект использует библиотеку Leaflet.js для рендеринга карт и OpenStreetMap (Nominatim API) для геокодинга, позволяя пользователям находить города, улицы и заведения по всему миру.

* 🎨 **Figma:** https://www.figma.com/design/NRERiS9qhGhoZ8jAJ13EmC/map-app?node-id=0-1&t=LN36lXGityjIU8mk-1
* 📊 **Presentation:** (https://drive.google.com/file/d/16gOkyORtvZEcBoxlusJTGcnJ39SsFIIY/view?usp=drivesdk)

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

## 🚀 Функционал
* **Интерактивная карта:** Плавное масштабирование и перемещение (Tile Layer от CARTO / OpenStreetMap).
* **Поиск мест:** Ввод названия (город, улица, кафе) и получение координат через API.
* **Маркеры и попапы:** Автоматическая установка маркера на найденное место с всплывающим окном названия.
* **Стартовая локация:** Приложение по умолчанию открывается на центре Бишкека.
* **Обработка ошибок:** Уведомления пользователю, если место не найдено или поле ввода пустое.
* **Адаптивность:** Интерфейс корректно отображается на мобильных устройствах и десктопах (Flexbox верстка).

## 🛠️ Технологии
* **HTML5** – семантическая разметка приложения.
* **CSS3** – стилизация интерфейса, адаптивная шапка и полноэкранная карта.
* **JavaScript (ES6+)** – логика взаимодействия:
  * `Fetch API` для запросов к сервису геокодинга.
  * `DOM Manipulation` для управления интерфейсом и сообщениями статуса.
  * `Event Listeners` для обработки кликов и нажатия Enter.
* **Leaflet.js** – легковесная библиотека для работы с интерактивными картами.
* **Nominatim API** – открытый сервис поиска от OpenStreetMap.

## 🔧 Настройка и запуск
1. **Клонировать проект:**
```bash
git clone https://github.com/your-username/map-app.git
```

2. **Перейти в папку проекта:**
```bash
cd map-app
```

3. **Запустить:** Откройте файл `index.html` через локальный сервер (например, расширение **Live Server** в VS Code) или напрямую в браузере.

> **Примечание:** Для работы карты требуется подключение к интернету (для загрузки тайлов и запросов к API). Ключ API (API Key) для базового использования не требуется.

## 🔑 Работа с API
Приложение использует **Nominatim OpenStreetMap API** для преобразования текстовых запросов в координаты.

* **Запрос:** Отправляется GET-запрос с введенным текстом.
* **Параметры:** `format=json` (для получения JSON) и `q=QUERY` (поисковый запрос).
* **Обработка:** Из полученного массива данных берется первый (наиболее релевантный) результат.
* **Визуализация:** Извлекаются `lat` (широта) и `lon` (долгота) для центрирования карты и установки маркера.

**Пример ответа API:**
```json
[
  {
    "place_id": 298436467,
    "licence": "Data © OpenStreetMap contributors, ODbL 1.0. http://osm.org/copyright",
    "lat": "42.8765615",
    "lon": "74.5884393",
    "display_name": "Бишкек, Ленинский район, Бишкек, 720000, Кыргызстан",
    "class": "place",
    "type": "city",
    "importance": 0.6865261628170066,
    "icon": "https://nominatim.openstreetmap.org/ui/mapicons/poi_place_city.p.20.png"
  }
]
```

## 📂 Структура проекта
```text
Map-App/
│
├── index.html      # Разметка, подключение стилей и CDN Leaflet
├── style.css       # Стили интерфейса, карты и адаптивность
├── script.js       # Логика инициализации карты, поиск и работа с API
├── icon.png        # Иконка сайта (favicon)
└── README.md       # Документация проекта
```
