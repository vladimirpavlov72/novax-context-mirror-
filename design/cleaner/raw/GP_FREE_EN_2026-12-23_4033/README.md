# Cleaner GP free — новые EN raw, 23.12.2026

## Билд и устройство

- Флейвор: **Google Play free**, release, Р-5. Принятые кадры 01/02/04/05: commit `9e209fd`; новый кадр 03: commit `4f6f4c5`.
- Версия: **2.3.2+4033**; `dumpsys package com.novax.cleaner` после установки и после съёмки: `versionCode=4033`, `versionName=2.3.2`.
- AAB: `C:\dev\releases\RELEASE_Cleaner_GP_FREE_v2.3.2+4033_2026-12-23\NOVAX_Cleaner_GP_free_v2.3.2+4033_play.aab`.
- MD5 исходного AAB для 01/02/04/05: `bdd622aa0a369cd6a0f9cdb3ae825641`; MD5 обновлённого AAB для нового 03: `941d81051327d87d083a815abfda3b62`.
- Установка: bundletool из указанных AAB, подпись NOVAX совпала с установленным release; обновления без сброса данных. Установка фикса 03: `lastUpdateTime=2026-12-23 15:43:07`.
- Устройство: Samsung **SM-A525F (A52)**, Android 14, **1080×2400**, светлая тема, `font_scale=1.0`.
- Во время съёмки: per-app locale **en-US**. Все PNG — полные исходные кадры `adb screencap`, без кропа и постобработки.
- AdStub скрыт: **рекламы и рекламных заглушек на кадрах нет**. Статус-бар очищен штатным System UI demo mode; изображения не редактировались.

## Комплект 5/5

| Файл | Что показано | Билд / язык |
|---|---|---|
| `01_main.png` | Main free: кольцо 63%, 142/226 GB, quick-stats 24.9 KB / 18.9 MB / 33.3 GB; Premium-иконки нет. | release 4033 / en-US |
| `02_scan_results.png` | Scan Complete: итог **34,165 MB Can Be Cleaned**, действия наверху, категории с объёмами; Large Files 33.3 GB, Duplicate Files 1.0 MB; рекламы нет. | release 4033 / en-US |
| `03_clean_confirmation.png` | **Переснят после фикса `4f6f4c5`.** Один тестовый дубликат: `1 file will be moved to trash`; `Will be moved to trash. You can restore it anytime.`; кнопка `Move to trash`; Will free up 1.0 MB. | release 4033 / en-US |
| `04_duplicates.png` | **Замена Clean Success по заданию.** Duplicate Files открыт без Premium/апселла: две нейтральные копии по 1.0 MB, Selected 0 of 2. | release 4033 / en-US |
| `05_large_files.png` | Large Files открыт без Premium/апселла: видимая область содержит только нейтральные `NOVAX_large_*.jpg` по 70.0 MB, Selected 0 of 1008. | release 4033 / en-US |

Пакет для дизайна: **4 принятых кадра + новый 03**. SHA-256 кадров 01/02/04/05 после пересъёмки не изменились; кадр 03 заменён полностью.

**Clean Success намеренно не снят и в комплект не включён:** в release 4033 экран всё ещё содержит `Next clean recommended in 30 days`. Применено разрешённое замещение дубликатами (`04_duplicates.png`).

## Приёмка

- 5/5 PNG просмотрены глазами; размер каждого 1080×2400, SHA-256 различны.
- Каждый PNG побайтовно сверен с просмотренным кандидатом и его UIAutomator dump: сцена и EN-текст подтверждены.
- По UI-текстам пяти финальных кадров: цены/`$`/`₽`, trial, `30 days`, рейтинги, `no ads`, `No subscriptions`, Premium, Advertisement — **0 совпадений**. В новом 03 дополнительно отсутствуют `cannot be undone`, `cannot be recovered` и `Delete Forever`.
- Повторный `dumpsys` подтвердил release 4033; контрольный скан после уборки: `Duplicate Files = 0 B`.
- Для Confirmation была выбрана только одна тестовая копия; после кадра нажат **Cancel**. Clean All и удаление личных файлов не выполнялись.

## Тестовые данные и возврат устройства

- Использованы только созданные файлы в `/sdcard/Pictures/NovaxGP4033`: пара по 1 MiB, один 12 MiB sample и десять уникальных large-файлов по 70 MiB.
- Папка и все тестовые файлы удалены после съёмки; контрольный скан обновил quick-stats.
- Per-app locale возвращена в исходную `[]`; системная `ru-RU,en-US` не менялась. Demo mode выключен, исходное `sysui_demo_allowed=null` восстановлено. Шрифт и тема не менялись.
- Для пересъёмки 03 использована отдельная пара в `/sdcard/Pictures/NovaxGP4033Trash`; она также удалена, повторный контрольный скан: `Duplicate Files = 0 B`.
- На A52 оставлен установленный release **2.3.2+4033** с фиксом `4f6f4c5`.

Урок для следующих съёмок: Success заранее проверять по фактической строке `30 days`; Duplicate/Large снимать на изолированных NOVAX-наборах до любого удаления, чтобы в кадр не попали личные имена файлов.
