# Cleaner GP free — Pine raw RU+EN, 24.12.2026

## Билд и provenance

- Флейвор: **Google Play free**, release, `com.novax.cleaner`, **2.3.2+4033**.
- Базовый commit: **`0842f60`** (Pine UI, 10 экранов).
- Фактический AAB собран из текущего worktree: `0842f60` + незакоммиченные нативные исправления Р-5 + замена launcher-иконки Р-3. Одним commit-хэшем это состояние не описывается.
- Новый AAB: `C:\dev\releases\RELEASE_Cleaner_STAGE3_v2.3.2+4033_2026-12-24\NOVAX_Cleaner_STAGE3_play.aab`.
- **MD5: `5818431fbfc01571454d5d08ee29b641`**; размер **50 987 443 байта**. Прежний `0a8ec6b2…` — superseded.
- `md5sum -c MD5.txt`: play и RuStore control — OK. Контрольный RuStore не использовался.
- ZIP валиден; AD_ID/ad markers = 0. Реклама и рекламная заглушка на кадрах отсутствуют: AdStub скрыт.

## Устройство и raw-формат

- Samsung **SM-A525F (A52)**, Android 14, **1080×2400**, светлая тема, `font_scale=1.0`.
- Локали: отдельный RU прогон и отдельный EN прогон. EN системный picker получен после применения `en-US` и одного reboot; данные/SAF grant сохранились.
- Все изображения — исходный **adb screencap без кропа и постобработки**. Статус-бар очищен штатным System UI demo mode, затем demo выключен.

## Кадры RU+EN

| Сцена | RU | EN | Что подтверждено |
|---|---|---|---|
| 01 Main | `01_main_ru.png` | `01_main_en.png` | Pine Home: реальная ёмкость, папки и кнопка «Проверить папки» / Check folders. |
| 02 Scan scope | `02_scope_ru.png` | `02_scope_en.png` | Область проверки: тестовая папка выбрана, старая QA-папка Р-5 исключена без отзыва её grant. |
| 02b System picker | `02b_scope_system_ru.png` | `02b_scope_system_en.png` | Настоящий Android DocumentsUI: только нейтральные файлы, `USE THIS FOLDER`. |
| 03 Results | `03_results_ru.png` | `03_results_en.png` | 4 файла: дубликаты 2×48 КБ, large 12 МБ, temp 4 КБ. Рекламы/рамки AdStub нет. |
| 04 Duplicates | `04_duplicates_ru.png` | `04_duplicates_en.png` | Выбрана только `NOVAX_dup_copy.bin`; активна «Проверить выбор» / Review selection. |
| 05 Trash | `05_trash_ru.png` | `05_trash_en.png` | Та же копия в NovaxTrash, кнопка «Восстановить» / Restore. |
| 05b Restored | `05b_restored_ru.png` | `05b_restored_en.png` | «Файл восстановлен» / File restored, корзина пуста. |
| 06 Settings | `06_settings_ru.png` | `06_settings_en.png` | Папки, корзина 0 после restore, Privacy, Support, версия 2.3.2. Без Premium/Restore. |

Дополнительно:

- `icon_512.png` — новый мастер-значок из `NOVAX-Cleaner-Play/Play/icon_512.png`.
- `icon_appinfo_en.png` — фактическая новая иконка в App info после установки нового AAB. Личный launcher/обои не включался.

## Фактический SAF/restore QA

1. Выбрана только отдельная папка `/sdcard/Documents/NovaxPineStage5` через `ACTION_OPEN_DOCUMENT_TREE` и подтверждён grant.
2. Скан только этой папки; `NOVAX_control.txt` не попал ни в одну категорию. Другая QA-папка Р-5 оставлена исключённой и не сканировалась.
3. Выбрана только одна копия дубликата, затем `Move to trash`. Остальные файлы не выбирались и не удалялись.
4. Файл появился в `NovaxTrash`, затем восстановлен кнопкой Restore в исходную папку.
5. После restore `md5` обеих копий совпал: **`96824adeb783f9c0d3ba7fd2b8eb2fcd`**. Источник в корзине отсутствует (`TRASH_EMPTY`).
6. Посторонние файлы не затронуты: `NOVAX_dup_original.bin`, large, temp и control остались на месте.

Success Screen с `30 days` и permanent delete в витрину не включались.

## Проверка кадров

- **16/16** сценарных PNG просмотрены глазами; `icon_512.png` и `icon_appinfo_en.png` также проверены визуально.
- Все кадры уникальны по SHA-256, исходный размер 1080×2400.
- По UIAutomator dump каждой сцены: цены/`$`/`₽`, trial, `no ads`, Streak Freeze, Weekly Challenge, Premium, Advertisement — **0 совпадений**.
- Установленный release после замены иконки: `versionCode=4033`, `versionName=2.3.2`, `lastUpdateTime=2026-12-24 20:50:44`.

## Возврат устройства

- `/sdcard/Documents/NovaxPineStage5` удалена целиком; другие папки и данные не изменялись.
- Системная локаль возвращена в `ru-RU,en-US`, per-app override очищен `[]`, demo mode выключен (`sysui_demo_allowed=null`).
- На A52 оставлен текущий release 4033 с новой иконкой.
