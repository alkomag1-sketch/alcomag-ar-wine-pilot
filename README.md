# Alcomag AR Wine Pilot — 3D Профиль вкуса (700+ грн)

Рабочий прототип WebAR-некхенгера для реального вина СТМ из каталога Alcomag:
- **Позиция:** *Chateau Pontet Barrail Medoc Cru Bourgeois Червоне 0.75 л* (`Франція, Бордо`, `Maison Bouey`, `13,5%`)
- **Цена (из выгрузки `stm_catalog_profiles_20261216.json`):** `749 ₴` *(обычная `865 ₴`)*
- **Ссылка на сайт (HTTP 200 проверена):** [alcomag.ua](https://alcomag.ua/ua/chateau-pontet-barrail-medoc-cru-bourgeois-krasnoe-0-75-l/?utm_source=ar_necktag&utm_medium=offline_store&utm_campaign=wine_700plus_pilot) *(с UTM `ar_necktag / offline_store / wine_700plus_pilot`)*

## Состав папки

| Файл | Назначение |
| :--- | :--- |
| `index.html` | Статический WebAR-клиент (`MindAR 1.2.5` + `Three.js 0.160.0`) с двумя режимами: **Live AR** и **3D Прев'ю (`?demo=1`)** + кнопка **3D Радар / 3D Стовпчики** + переход на `alcomag.ua`. |
| `wine_config.json` | Структурированная карточка вина, 5-осевой профиль вкуса (`Тіло 5/5`, `Таніни 5/5`, `Кислотність 3/5`, `Солодкість 1/5`, `Дуб 4/5`), ароматы, температура `18 °C`, гастропары и UTM-ссылка. |
| `marker.png` | Контрастный макет маркера (`1024×1400 px`) с асимметричными метками для стабильного трекинга. |
| `targets.mind` | Скомпилированный трекинг-файл MindAR (генерируется скриптом `build_assets.py`). |
| `printable_neck_tag.html` | Лист A4 с 2 бирками-некхенгерами (`65 × 142 мм`, вырез Ø `38 мм`) и режимом показа маркера на мониторе. |
| `build_assets.py` | Генератор `marker.png` (Pillow) и локальный компилятор `targets.mind` (Playwright + MindAR Compiler). |

## Быстрый запуск на ПК (без HTTPS)

```powershell
cd "g:\Second Brain\projects\alcomag\ar_wine_pilot"
C:\Users\ТехноРай\AppData\Local\Programs\Python\Python312\python.exe -X utf8 -m http.server 8787
```

1. **Интерактивное 3D-прев'ю (мышью/тачем крутить бирку и голограмму):**
   `http://localhost:8787/?demo=1`
2. **Тест AR с веб-камеры ПК:**
   `http://localhost:8787/` *(откройте `printable_neck_tag.html` на телефоне или распечатайте на бумаге)*
3. **Макет некхенгера для печати (A4, масштаб 100%, матовый картон 200–300 г/м²):**
   `http://localhost:8787/printable_neck_tag.html`

## Запуск на смартфоне (нужен HTTPS)

Мобильные браузеры (Safari iOS / Chrome Android) блокируют доступ к камере на обычном `http://`. Бесплатные варианты публикации этой папки за 2 минуты:
- **Cloudflare Pages / Netlify Drop / Vercel:** загрузить папку `ar_wine_pilot/` целиком как статический сайт.
- **GitHub Pages:** положить содержимое в отдельный репозиторий и включить Pages.
- **Локальный тест по кабелю/туннелю:** `cloudflared tunnel --url http://localhost:8787` (выдаст временный HTTPS-адрес).

После открытия HTTPS-ссылки на телефоне нажмите «Показати маркер на екран» в `printable_neck_tag.html` на мониторе (или распечатайте лист A4) и наведите камеру смартфона — справа от бирки появится парящий 3D-профиль вкуса с кнопкой перехода на `alcomag.ua`.

## Пересборка маркера

Если измените `wine_config.json` или дизайн в `build_assets.py`:

```powershell
C:\Users\ТехноРай\AppData\Local\Programs\Python\Python312\python.exe -X utf8 "g:\Second Brain\projects\alcomag\ar_wine_pilot\build_assets.py"
```
