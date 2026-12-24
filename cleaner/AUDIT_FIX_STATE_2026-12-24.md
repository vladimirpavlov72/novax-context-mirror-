# Cleaner GP free — состояние после аудит-фиксов, ночь 24.12.2026

## Статус

**Код и бинарный кандидат готовы к независимой приёмке, но выпуск НЕ разрешён.**
Финальный кандидат не устанавливался и не проходил живой QA. Нет commit/push,
бампа версии, консоли или публикации. Package ID, ключи и versionCode не менялись.

ТЗ: `cleaner/NOVAX_Cleaner_GP_Audit_TZ_2026-12-24.md` (прочитано полностью).

## Исходники

- Repo: `C:/dev/apps/novax-cleaner`, ветка `master`, HEAD `0842f60`.
- Это НЕ одноcommit-состояние: HEAD + ранее незакоммиченные нативные/QA-фиксы,
  launcher-иконка Р-3 + текущие аудит-правки Р-5.
- Worktree содержит много изменённых/новых файлов. Не делать reset/clean/checkout;
  чужие и прежние изменения сохранять.
- Play source snapshot зафиксирован в
  `releases/RELEASE_Cleaner_AUDIT_FIX_v2.3.2+4033_2026-12-24/play_source_manifest.json`.
- Play собирается только через `build_play_release.sh`: свежий изолированный
  workspace, Play-only pubspec до генерации плагинов, явный
  `--flavor play --target lib/main_play.dart`, gen-l10n, AAB + same-state APK.
- `GeneratedPluginRegistrant` не редактировался вручную.

## Что реализовано

### P0 — целостность

- Общий `VerifiedTransferEngine` для moveToTrash/restore:
  copy → close → повторное открытие source+destination → число байтов + SHA-256 →
  повторная freshness/access проверка → delete source → проверка результата.
- `FileTransferJournal` в `noBackupFilesDir`: fsync + atomic rename, этапы операции,
  восстановление после остановки процесса; неизвестные файлы не удаляются.
- Structured V2 API: `completed/failed/incomplete`, actual URI/name, verified bytes,
  SHA-256, sourcePresent/sourceDeleted/deleteReturned/recoveryRequired.
- Восстановление в фактическую вложенную исходную папку; конфликт имён сохраняет
  оба файла. Pending/partial и NovaxTrash/descendants исключены из поиска.
- `deleteDocumentV2`: tree + documentId + size + mtime + подтверждение удаления;
  нет автоматического permanent delete после неудачного перемещения.
- Каноническая идентичность SAF = authority + documentId; parent/nested aliases
  одного документа не считаются разными копиями.
- `CleanPlan`: один immutable snapshot для подтверждений/исполнения, полный
  preflight до первого изменения, повторная проверка перед каждым действием,
  защита через все категории, сериализация/double-run guard, moved/deleted/skipped/
  unknown по каждому файлу. Объём корзины не считается освобождённым.

### P1 — GP изоляция и UI/права

- В GP package graph исключены Flutter RuStore pay/review/update, WorkManager,
  notifications, share, permission/device/path plugins; RuStore graph сохранён.
- Shared bootstrap не импортирует RuStore/reminder/free-limit/concrete Home.
  RuStore передаёт эти инициализации из `main_rustore.dart` без смены модели.
- `SafScanService` отделён от legacy full-storage `ScanService`.
- Полный `StorageStatsPlugin.kt` сохранён только в RuStore source set; Play имеет
  отдельный StatFs-only plugin без All-files/usage API.
- Premium/legacy success/30-day/reminder/share контур исключён из Play AOT.
- Папки используют DISPLAY_NAME + fallback, без content:// в Pine; сохранённые и
  включённые папки различимы; `Total storage` / `Всего`; есть factual Trash states.
- В Play manifest нет INTERNET, broad storage/media/usage, billing, ads, boot,
  foreground/shortService. AndroidX dynamic-receiver protection сохранена.

## Автоматические проверки

- `flutter test`: **46/46** на `C:/dev/flutter_gp/bin/flutter`.
- Нативный JVM fake-provider/transfer suite: **18/18**; оба направления, truncated
  write, same-size byte flip, close failure, no space, revoked access, delete=false,
  interruption до/после verify/delete, zero bytes, nested restore, collisions,
  stale facts, overwrite rejection, durable journal reload. Лог независимого
  повторного прогона: `C:/dev/tmp/cleaner_native_verify_r5/results.txt`.
- `flutter analyze`: **0 errors**; остаются прежние warnings/info legacy-кода.
- GP source verifier: 40 reachable Dart files, 6 external packages,
  105 Play-only l10n keys, 1 Android plugin (`shared_preferences`).

Это НЕ замена тестам настоящего DocumentsProvider/устройства.

## Артефакты кандидата

Папка:

`C:/dev/releases/RELEASE_Cleaner_AUDIT_FIX_v2.3.2+4033_2026-12-24/`

| Артефакт | Bytes | MD5 | SHA-256 |
|---|---:|---|---|
| `NOVAX_Cleaner_v2.3.2+4033_play.aab` | 49 120 790 | `eb7db81ec7e1c1cc543d950aab9d85e1` | `9c0d54714509a0abe2f3086df1cc4a519e1fc0daf117a15c91c754767ffdf225` |
| `NOVAX_Cleaner_v2.3.2+4033_play_test.apk` | 49 157 987 | `721691b619a464c8325be14d85ba6ba4` | `36b0cfdb9a24d0b925f808a924f4deaa5f65110b46290a4081fd6c5c07c5684a` |
| `NOVAX_Cleaner_v2.3.2+4033_rustore_control.aab` | 54 687 358 | `c96465a23912b0a92dc3835c8dd5bfb6` | `f19c2c540505e538adc09b3235afd4b496790ac3d29719092034d16c1a8b3f24` |

GP AAB: 433 ZIP entries, CRC OK, 1742 DEX class definitions. RuStore Flutter/core,
Play Billing, AdMob, UMP, WorkManager, notifications, permission/device/share =
**0**. Старые Premium/Upgrade/Restore/forever/limit/30-day/anytime markers =
**0 в каждой из трёх ABI**. Регистратор содержит только SharedPreferences.
Manifest: com.novax.cleaner, 2.3.2+4033, minSdk 26/target 36; только собственное
AndroidX DYNAMIC_RECEIVER permission. 16 КБ alignment включён, но не живой тест.

Подпись AAB/APK: NOVAX, SHA-256
`3dbbf12daf0ad89594517f8cdac42bcb77b42872946ab5210647408331273e24`.
Подробности: `verification/BINARY_AUDIT.json`, manifest/config/registrants/signature.

RuStore control: Pay/Review/Update + core SDK, WorkManager и существующие права
присутствуют. Живой платёж/обновление этой контрольной сборки НЕ проверялись.

## Guard и privacy

- Сырой guard: `BLOCKED`, critical=1/high=3/medium=4 из-за намеренно сохранённого
  RuStore-контура и известных project-wide/legacy находок.
- После обновлённых точных waivers fleet: **READY_WITH_ACTIONS**, critical=0,
  high=0, medium=4, waived=4. Owner actions: Data safety + physical device.
  JSON: `verification/FLEET_GUARD.json`.
- `https://novaxhub.app/privacy-en/` и `/privacy/` доступны. Но тексты пока не
  полностью описывают Cleaner SAF/URI/содержимое/временные копии/NovaxTrash после
  удаления приложения; EN страница также содержит нерелевантные покупки/другие apps.
  Это открытый owner action, НЕ закрытый пункт.

## Завтра, 25.12 — порядок

1. Р-2: независимая приёмка source diff + именно этих AAB/APK, не старых протоколов.
2. Получить отдельные слоты/разрешение: A52 и Android 16 с 16 КБ. Финальный кандидат
  пока нигде не установлен. Проверить clean install/update, холодный старт,
  регистрацию без ошибок, все категории offline, nested restore, collision,
  revoke mid-flow, отмену долгого скана, restart после сбоя, 299/300/301 МиБ и 1 ГиБ.
3. Контролируемый настоящий DocumentsProvider: повторить fault matrix живьём;
  JVM fake-provider 18/18 не выдавать за этот результат.
4. Обновить privacy EN/RU под Cleaner и подготовить фактическую Data safety matrix;
  описать NovaxTrash после удаления приложения.
5. После принятия кода Р-3 переснимает витрину и готовит feature graphic RU+EN;
  Рома — ×10 локализацию новых строк. Затем новый финальный пакет и визы.
6. G0 остаётся блокером для рекламного SDK/ad-релиза. Заливка только по слову
  Владимира; version/package/key не менять без отдельного решения.
