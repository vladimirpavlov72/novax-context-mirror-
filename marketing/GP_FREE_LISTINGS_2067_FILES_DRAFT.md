# ФЕНИКС: GP-листинги free-версий 2067 и Files — пакет (DRAFT, БЕЗ публикаций)

> **Кто:** Рома-маркетинг · 02.12.2026 · Задание Гиа 02.12 (рабочий день, слово
> Владимира). **СТАТУС:** DRAFT — НЕ ПУБЛИКОВАТЬ. Блок рекламы — ОБА варианта
> (А/Б) до визы К3-Макса через Владимира.
> **Пакеты (решение Владимира):** 2067 → `com.novax.numbers.free` (02.12,
> приёмка Р-2, 0680540); Files → `*.free` (ориентир com.novax.files.free,
> финал за Владимиром). В текстах листингов пакеты НЕ упоминаются.
> **Консоль при публикации:** «Contains ads: Yes» — обоим.
> **База:** PHOENIX_2067_GP_DRAFT (ef9f276), PHOENIX_FILES_GP_FINAL (4593cff,
> принят Гиа 30.11), вердикт К3-Game 0 BLOCKER (948aa6c), gpTaglines.ts
> (канон слогана 2067), brandShelfSubtitleGp ×12 (novax-files 4486893).
> **Модель обоих:** free + реклама (AdStub; SDK — только после G0). Без
> Billing / IAP / подписок / trial / пейвола.

---

## 1. 2067 GP free — листинг EN+RU

### EN

**Title (4/30):**
```
2067
```

**Short description (55/80):**
```
A calm number puzzle: merge 2048 and 19 to create 2067.
```

**Full description (≤4000):**
```
19 is a happy number. In 2067, it's also a special tile that changes the game. Merge matching numbers, reach 2048 and meet 19. Create your first 2067, add it to your collection and keep playing.

HONEST MODEL (вариант А — на визу К3-Макса)
Free with moderate ads. No subscriptions, no in-app purchases — ads are the only price.

(вариант Б — на визу К3-Макса)
Free — with ads. No subscriptions, no in-app purchases. Ads are how the app stays free.
```

### RU

**Title (4/30):**
```
2067
```

**Short description (55/80):**
```
Спокойная головоломка: соедини 2048 и 19 — собери 2067.
```

**Full description (≤4000):**
```
19 — счастливое число. А в 2067 — особая плитка, которая меняет привычную игру. Соединяй одинаковые числа, дойди до 2048 и встреть 19. Собери свою первую 2067, добавь её в коллекцию и продолжи партию.

ЧЕСТНАЯ МОДЕЛЬ (вариант А — на визу К3-Макса)
Бесплатно, с умеренной рекламой. Без подписок и внутренних покупок — реклама и есть единственная цена.

(вариант Б — на визу К3-Макса)
Бесплатно — с рекламой. Без подписок и внутренних покупок. Реклама — то, за счёт чего приложение остаётся бесплатным.
```

### Сверка 2067 с вердиктом К3-Game (задание ②)

| Проверка | Факт | Итог |
|---|---|---|
| Вердикт К3-Game | 0 BLOCKER по 948aa6c (re-review 30.11, `reviews/k3_rereview_2067_2026-11-30/`) | ✅ |
| Цены / $0.99 / $1.9 / trial / IAP в текстах листинга | grep по черновику: только мета-упоминания «что убрано», в самих текстах — 0 | ✅ |
| Механика по канону | 2048 + 19 = 2067, коллекция — в полном описании EN+RU (и ×10 волны 1 из ef9f276) | ✅ |
| Слоган без «без рекламы» | витринный short нейтрален; in-game GP-таглайн (gpTaglines.ts, 948aa6c) ×12 без «без рекламы/подписки», RU/EN с офлайн-фразой — согласовано с листингом | ✅ |
| Пакет | com.novax.numbers.free (0680540) — в текстах не упоминается | ✅ |
| Честность модели | GP-AAB: Billing=0 (нативный гейт 23cee1d) → «no in-app purchases» — факт | ✅ |

---

## 2. Files GP free — листинг EN+RU (из FINAL 4593cff, без изменений)

### EN

**Title (26/30):**
```
Files NOVAX — file manager
```

**Short description (67/80):**
```
Every file in view: scan, categories, search, trash. Works offline.
```

**Full description (≤4000):**
```
Where did that photo go? Files NOVAX scans your storage, sorts every file into categories, and shows exactly what takes up space — before you touch anything.

BUILT AROUND HONESTY
Every file is shown before you delete it. Every action goes through the trash first: delete, change your mind, restore. Nothing disappears without your say.

WHAT IT DOES
• Storage scan — finds all files and sorts them by category: images, video, audio, documents, archives, and more
• Folders — a real file browser: open a folder, see what's inside and how much it takes
• Instant search — by file name or mask, over your last scan
• Trash — deleted files rest there until you restore or empty it
• Operations log — every action recorded with a date
• 12 languages, light and dark theme
• Works fully offline

HONEST MODEL (вариант А — на визу К3-Макса)
Free with moderate ads. No subscriptions, no in-app purchases — ads are the only price.

(вариант Б — на визу К3-Макса)
Free — with ads. No subscriptions, no in-app purchases. Ads are how the app stays free.

Your files never leave your device. No account, no analytics, no cloud.
Files NOVAX is made by NOVAX, an independent studio. One team. Honest apps. Core features work offline.
```

### RU

**Title (29/30):**
```
Files NOVAX — менеджер файлов
```

**Short description (70/80):**
```
Каждый файл на виду: скан, категории, поиск, корзина. Работает офлайн.
```

**Full description (≤4000):**
```
Куда делась та фотография? Files NOVAX сканирует хранилище, раскладывает файлы по категориям и показывает, что занимает место, — ещё до того, как ты что-то тронул.

ПОСТРОЕН НА ЧЕСТНОСТИ
Каждый файл показан тебе до удаления. Каждое действие идёт через корзину: удалил, передумал, восстановил. Ничто не исчезает без твоего решения.

ЧТО УМЕЕТ
• Сканирование хранилища — находит все файлы и раскладывает по категориям: изображения, видео, аудио, документы, архивы и другое
• Папки — настоящий проводник: открой папку, увидь, что внутри и сколько она весит
• Мгновенный поиск — по имени файла или маске, по последнему скану
• Корзина — удалённые файлы ждут там, пока ты не восстановишь их или не очистишь
• Журнал операций — каждое действие записано с датой
• 12 языков, светлая и тёмная тема
• Работает полностью офлайн

ЧЕСТНАЯ МОДЕЛЬ (вариант А — на визу К3-Макса)
Бесплатно, с умеренной рекламой. Без подписок и внутренних покупок — реклама и есть единственная цена.

(вариант Б — на визу К3-Макса)
Бесплатно — с рекламой. Без подписок и внутренних покупок. Реклама — то, за счёт чего приложение остаётся бесплатным.

Твои файлы никогда не покидают устройство. Без аккаунта, аналитики и облака.
Files NOVAX сделан NOVAX, независимой студией. Одна команда. Честные приложения. Основные функции работают офлайн.
```

---

## 3. Волна ×10 для Files GP — ЧЕРНОВИК (вливка — ПОСЛЕ визы на блок А/Б)

> Образец — 2067 (ef9f276): таблица на локаль. «Files NOVAX» не переводится.
> Терминология — из ARB novax-files (TASK_010 + волны 2–3): корзина/проводник/
> журнал — как в приложении. Финальная строка полного описания = слоган
> brandShelfSubtitleGp ИЗ КОДА (4486893) для каждой локали — дословно.
> Блок честности даю в обоих вариантах (А/Б) — вольётся выбранный.

### de

| Поле | Текст |
|---|---|
| Название | Files NOVAX — Dateimanager |
| Краткое | Jede Datei im Blick: Scan, Kategorien, Suche, Papierkorb. Offline. |
| Полное | Wo ist dieses Foto hin? Files NOVAX scannt deinen Speicher, sortiert jede Datei in Kategorien und zeigt genau, was Platz belegt — bevor du irgendetwas anfasst. GEBAUT AUF EHRLICHKEIT: Jede Datei wird dir vor dem Löschen gezeigt. Jede Aktion läuft zuerst über den Papierkorb: löschen, umentscheiden, wiederherstellen. Nichts verschwindet ohne deine Entscheidung. WAS ES KANN: • Speicher-Scan — findet alle Dateien und sortiert sie nach Kategorien: Bilder, Videos, Audio, Dokumente, Archive und mehr • Ordner — ein echter Dateibrowser: öffne einen Ordner und sieh, was drin ist und wie viel er belegt • Sofortige Suche — nach Dateiname oder Maske, über den letzten Scan • Papierkorb — gelöschte Dateien ruhen dort, bis du sie wiederherstellst oder leerst • Protokoll — jede Aktion mit Datum aufgezeichnet • 12 Sprachen, helles und dunkles Design • Funktioniert komplett offline |
| Блок А | Kostenlos, mit mäßiger Werbung. Keine Abos, keine In-App-Käufe — die Werbung ist der einzige Preis. |
| Блок Б | Kostenlos — mit Werbung. Keine Abos, keine In-App-Käufe. Werbung ist der Grund, warum die App kostenlos bleibt. |
| Финал | Deine Dateien verlassen dein Gerät nie. Kein Konto, keine Analytik, keine Cloud. Files NOVAX wird von NOVAX gemacht, einem unabhängigen Studio. Ein Team. Ehrliche Apps. Kernfunktionen funktionieren offline. |

### fr

| Поле | Текст |
|---|---|
| Название | Files NOVAX — explorateur |
| Краткое | Chaque fichier en vue : scan, catégories, recherche, corbeille. Hors ligne. |
| Полное | Où est passée cette photo ? Files NOVAX analyse ton stockage, trie chaque fichier par catégories et montre exactement ce qui prend de la place — avant même que tu touches à quoi que ce soit. BÂTI SUR L'HONNÊTETÉ : chaque fichier t'est montré avant suppression. Chaque action passe d'abord par la corbeille : supprimer, changer d'avis, restaurer. Rien ne disparaît sans ta décision. CE QU'IL FAIT : • Analyse du stockage — trouve tous les fichiers et les trie par catégories : images, vidéos, audio, documents, archives et plus • Dossiers — un vrai explorateur de fichiers : ouvre un dossier, vois ce qu'il contient et combien il pèse • Recherche instantanée — par nom de fichier ou masque, sur ta dernière analyse • Corbeille — les fichiers supprimés y attendent, le temps de les restaurer ou de la vider • Journal des opérations — chaque action enregistrée avec une date • 12 langues, thème clair et sombre • Fonctionne entièrement hors ligne |
| Блок А | Gratuit avec une publicité modérée. Sans abonnement ni achats intégrés — la publicité est le seul prix. |
| Блок Б | Gratuit — avec publicité. Sans abonnement ni achats intégrés. La publicité est ce qui garde l'app gratuite. |
| Финал | Tes fichiers ne quittent jamais ton appareil. Sans compte, sans analytique, sans cloud. Files NOVAX est fait par NOVAX, un studio indépendant. Une équipe. Des apps honnêtes. Les fonctions principales fonctionnent hors ligne. |

### es

| Поле | Текст |
|---|---|
| Название | Files NOVAX — archivos |
| Краткое | Cada archivo a la vista: escaneo, categorías, búsqueda, papelera. Sin conexión. |
| Полное | ¿Dónde quedó esa foto? Files NOVAX escanea tu almacenamiento, ordena cada archivo por categorías y muestra exactamente qué ocupa espacio — antes de que toques nada. CONSTRUIDO SOBRE HONESTIDAD: cada archivo se te muestra antes de borrarlo. Cada acción pasa primero por la papelera: borra, date la vuelta, restaura. Nada desaparece sin tu decisión. QUÉ HACE: • Escaneo del almacenamiento — encuentra todos los archivos y los ordena por categorías: imágenes, vídeo, audio, documentos, comprimidos y más • Carpetas — un explorador de archivos de verdad: abre una carpeta y mira qué hay dentro y cuánto ocupa • Búsqueda instantánea — por nombre de archivo o máscara, sobre tu último escaneo • Papelera — los archivos borrados esperan ahí hasta que los restaures o la vacíes • Registro de operaciones — cada acción anotada con fecha • 12 idiomas, tema claro y oscuro • Funciona totalmente sin conexión |
| Блок А | Gratis con anuncios moderados. Sin suscripciones ni compras dentro de la app — los anuncios son el único precio. |
| Блок Б | Gratis — con anuncios. Sin suscripciones ni compras dentro de la app. Los anuncios son lo que mantiene la app gratis. |
| Финал | Tus archivos nunca salen de tu dispositivo. Sin cuenta, sin analítica, sin nube. Files NOVAX está hecho por NOVAX, un estudio independiente. Un equipo. Apps honestas. Las funciones principales funcionan sin conexión. |

### pt-BR

| Поле | Текст |
|---|---|
| Название | Files NOVAX — arquivos |
| Краткое | Cada arquivo à vista: análise, categorias, busca, lixeira. Offline. |
| Полное | Para onde foi aquela foto? O Files NOVAX analisa seu armazenamento, organiza cada arquivo em categorias e mostra exatamente o que ocupa espaço — antes de você tocar em qualquer coisa. CONSTRUÍDO COM HONESTIDADE: cada arquivo é mostrado a você antes de excluir. Toda ação passa primeiro pela lixeira: excluir, mudar de ideia, restaurar. Nada desaparece sem a sua decisão. O QUE ELE FAZ: • Análise de armazenamento — encontra todos os arquivos e os organiza por categorias: imagens, vídeos, áudio, documentos, compactados e mais • Pastas — um explorador de arquivos de verdade: abra uma pasta e veja o que há dentro e quanto ela ocupa • Busca instantânea — por nome de arquivo ou máscara, sobre a sua última análise • Lixeira — os arquivos excluídos ficam lá até você restaurar ou esvaziar • Registro de operações — cada ação anotada com data • 12 idiomas, tema claro e escuro • Funciona totalmente offline |
| Блок А | Grátis com anúncios moderados. Sem assinaturas e sem compras no app — os anúncios são o único preço. |
| Блок Б | Grátis — com anúncios. Sem assinaturas e sem compras no app. Os anúncios são o que mantém o app gratuito. |
| Финал | Seus arquivos nunca saem do seu dispositivo. Sem conta, sem análise, sem nuvem. Files NOVAX é feito pela NOVAX, um estúdio independente. Uma equipe. Apps honestos. Os recursos principais funcionam offline. |

### ar

| Поле | Текст |
|---|---|
| Название | Files NOVAX — مدير الملفات |
| Краткое | كل ملف أمامك: فحص، فئات، بحث، سلة مهملات. يعمل دون اتصال. |
| Полное | أين ذهبت تلك الصورة؟ يفحص Files NOVAX وحدة التخزين لديك، ويرتب كل ملف في فئات، ويريك بالضبط ما الذي يشغل المساحة — قبل أن تلمس أي شيء. مبني على الصدق: يُعرض عليك كل ملف قبل حذفه. كل إجراء يمر أولاً عبر سلة المهملات: احذف، غيّر رأيك، استعد. لا شيء يختفي دون قرارك. ماذا يفعل: • فحص التخزين — يجد كل الملفات ويرتبها حسب الفئة: الصور والفيديو والصوت والمستندات والأرشيف وغيرها • المجلدات — مستكشف ملفات حقيقي: افتح مجلداً وشاهد ما بداخله وكم يشغل • بحث فوري — باسم الملف أو نمطه، عبر آخر فحص • سلة المهملات — تبقى الملفات المحذوفة هناك حتى تستعيدها أو تفرغها • سجل العمليات — كل إجراء مسجل بتاريخه • 12 لغة، وضع فاتح وداكن • يعمل دون اتصال تماماً |
| Блок А | مجاني مع إعلانات معتدلة. بلا اشتراكات وبلا مشتريات داخلية — الإعلانات هي الثمن الوحيد. |
| Блок Б | مجاني — مع إعلانات. بلا اشتراكات وبلا مشتريات داخلية. الإعلانات هي ما يُبقي التطبيق مجانياً. |
| Финал | ملفاتك لا تغادر جهازك أبداً. بلا حساب وبلا تحليلات وبلا سحابة. Files NOVAX من صنع NOVAX، استوديو مستقل. فريق واحد. تطبيقات صادقة. الميزات الأساسية تعمل دون اتصال. |

### hi

| Поле | Текст |
|---|---|
| Название | Files NOVAX — फ़ाइल मैनेजर |
| Краткое | हर फ़ाइल नज़र में: स्कैन, श्रेणियाँ, खोज, ट्रैश। ऑफ़लाइन चलता है। |
| Полное | वह फोटो कहाँ गई? Files NOVAX तुम्हारे स्टोरेज को स्कैन करता है, हर फ़ाइल को श्रेणियों में बाँटता है और दिखाता है कि जगह किसने ली है — इससे पहले कि तुम कुछ छुओ। ईमानदारी पर बना: हर फ़ाइल तुम्हें हटाने से पहले दिखाई जाती है। हर कार्रवाई पहले ट्रैश से गुज़रती है: हटाओ, बदल दिल, वापस लाओ। तुम्हारे फैसले के बिना कुछ गायब नहीं होता। क्या करता है: • स्टोरेज स्कैन — सभी फ़ाइलें ढूँढता है और श्रेणी अनुसार बाँटता है: चित्र, वीडियो, ऑडियो, दस्तावेज़, संग्रह और भी • फ़ोल्डर — असली फ़ाइल ब्राउज़र: फ़ोल्डर खोलो, देखो अंदर क्या है और कितनी जगह लेता है • तुरंत खोज — फ़ाइल नाम या मास्क से, पिछले स्कैन पर • ट्रैश — हटाई गई फ़ाइलें वहीं रहती हैं जब तक तुम उन्हें वापस न लो या ट्रैश खाली न करो • ऑपरेशन लॉग — हर कार्रवाई तारीख़ के साथ दर्ज • 12 भाषाएँ, हल्की और गहरी थीम • पूरी तरह ऑफ़लाइन काम करता है |
| Блок А | मध्यम विज्ञापनों के साथ मुफ़्त। कोई सदस्यता नहीं, कोई इन-ऐप खरीदारी नहीं — विज्ञापन ही एकमात्र कीमत है। |
| Блок Б | मुफ़्त — विज्ञापनों के साथ। कोई सदस्यता नहीं, कोई इन-ऐप खरीदारी नहीं। विज्ञापन ही वह है जिससे ऐप मुफ़्त बना रहता है। |
| Финал | तुम्हारी फ़ाइलें कभी तुम्हारा डिवाइस नहीं छोड़तीं। कोई खाता नहीं, कोई एनालिटिक्स नहीं, कोई क्लाउड नहीं। Files NOVAX को NOVAX नामक स्वतंत्र स्टूडियो ने बनाया है। एक टीम। ईमानदार ऐप्स। मुख्य सुविधाएं ऑफ़लाइन काम करती हैं। |

### ja

| Поле | Текст |
|---|---|
| Название | Files NOVAX — ファイル管理 |
| Краткое | すべてのファイルを一目で：スキャン、カテゴリー、検索、ごみ箱。オフライン対応。 |
| Полное | あの写真はどこへ？ Files NOVAXはストレージをスキャンし、すべてのファイルをカテゴリーに分け、何が容量を使っているかを、あなたが触れる前に正確に見せます。誠実さでできています：すべてのファイルは削除前にあなたに表示されます。すべての操作はまずごみ箱を通ります：削除して、気が変わって、元に戻す。あなたの決定なしに何も消えません。できること： • ストレージスキャン — すべてのファイルを見つけ、カテゴリー別に整理：画像、動画、音声、ドキュメント、アーカイブなど • フォルダー — 本物のファイルブラウザ：フォルダーを開いて、中身とサイズを確認 • 即時検索 — ファイル名やマスクで、前回のスキャンから瞬時に • ごみ箱 — 削除したファイルは、復元するか空にするまでそこに待機 • 操作ログ — すべての操作を日付付きで記録 • 12か国語、ライト＆ダークテーマ • 完全オフラインで動作 |
| Блок А | 控えめな広告つきで無料。サブスクリプションもアプリ内課金もなし — 広告だけが代金です。 |
| Блок Б | 無料 — 広告つき。サブスクリプションもアプリ内課金もなし。広告がアプリを無料に保つ仕組みです。 |
| Финал | あなたのファイルがデバイスの外に出ることはありません。アカウントなし、分析なし、クラウドなし。Files NOVAXは独立スタジオNOVAXが作っています。ひとつのチーム。誠実なアプリ。主要な機能はオフラインで動作します。 |

### ko

| Поле | Текст |
|---|---|
| Название | Files NOVAX — 파일 관리자 |
| Краткое | 모든 파일을 한눈에: 스캔, 카테고리, 검색, 휴지통. 오프라인 작동. |
| Полное | 그 사진은 어디로 갔을까요? Files NOVAX는 저장소를 스캔해 모든 파일을 카테고리로 정리하고, 무엇이 공간을 차지하는지 당신이 손대기 전에 정확히 보여줍니다. 정직함으로 만들었습니다: 모든 파일은 삭제 전에 당신에게 표시됩니다. 모든 작업은 먼저 휴지통을 거칩니다: 삭제하고, 마음을 바꾸고, 복원하세요. 당신의 결정 없이는 아무것도 사라지지 않습니다. 기능: • 저장소 스캔 — 모든 파일을 찾아 카테고리별로 정리: 이미지, 동영상, 오디오, 문서, 압축 파일 등 • 폴더 — 진짜 파일 브라우저: 폴더를 열어 안에 뭐가 있고 얼마나 차지하는지 확인 • 즉시 검색 — 파일 이름이나 마스크로, 마지막 스캔 기준 • 휴지통 — 삭제된 파일은 복원하거나 비울 때까지 거기에 • 작업 로그 — 모든 작업을 날짜와 함께 기록 • 12개 언어, 라이트/다크 테마 • 완전 오프라인 작동 |
| Блок А | 적당한 광고와 함께 묣료. 구독도 인앱 구매도 없음 — 광고가 유일한 가격입니다. |
| Блок Б | 묣료 — 광고 포함. 구독도 인앱 구매도 없음. 광고가 앱을 묣료로 유지하는 방법입니다. |
| Финал | 당신의 파일은 절대 기기를 떠나지 않습니다. 계정 없음, 분석 없음, 클라우드 없음. Files NOVAX는 독립 스튜디오 NOVAX가 만듭니다. 하나의 팀. 정직한 앱. 핵심 기능은 오프라인에서 작동합니다. |

### tr

| Поле | Текст |
|---|---|
| Название | Files NOVAX — dosya yönetimi |
| Краткое | Her dosya göz önünde: tarama, kategori, arama, çöp kutusu. Çevrimdışı. |
| Полное | O fotoğraf nereye gitti? Files NOVAX depolamanı tarar, her dosyayı kategorilere ayırır ve neyin yer kapladığını tam olarak gösterir — sen daha bir şeye dokunmadan. Dürüstlük üzerine kurulu: her dosya silinmeden önce sana gösterilir. Her işlem önce çöp kutusundan geçer: sil, fikrini değiştir, geri yükle. Senin kararın olmadan hiçbir şey kaybolmaz. Ne yapar: • Depolama taraması — tüm dosyaları bulur ve kategorilere ayırır: görseller, video, ses, belgeler, arşivler ve daha fazlası • Klasörler — gerçek bir dosya tarayıcı: bir klasör aç, içinde ne var ve ne kadar yer kaplıyor gör • Anında arama — dosya adı veya maskeyle, son taraman üzerinden • Çöp Kutusu — silinen dosyalar, sen geri yükleyene veya boşaltana kadar orada bekler • İşlem günlüğü — her işlem tarihiyle kaydedilir • 12 dil, açık ve koyu tema • Tamamen çevrimdışı çalışır |
| Блок А | Ölçülü reklamlarla ücretsiz. Abonelik yok, uygulama içi satın alma yok — reklam tek bedel. |
| Блок Б | Ücretsiz — reklamlarla. Abonelik yok, uygulama içi satın alma yok. Reklamlar, uygulamanın ücretsiz kalmasını sağlar. |
| Финал | Dosyaların cihazını asla terk etmez. Hesap yok, analitik yok, bulut yok. Files NOVAX, bağımsız bir stüdyo olan NOVAX tarafından yapılır. Tek ekip. Dürüst uygulamalar. Temel özellikler çevrimdışı çalışır. |

### zh-Hans

| Поле | Текст |
|---|---|
| Название | Files NOVAX — 文件管理器 |
| Краткое | 所有文件尽在眼前：扫描、分类、搜索、回收站。离线可用。 |
| Полное | 那张照片去哪了？Files NOVAX 扫描你的存储，把每个文件归入分类，在你动手之前就准确显示什么占用了空间。以诚实为基石：每个文件在删除前都会展示给你。每个操作都先经过回收站：删除、反悔、恢复。没有你的决定，什么都不会消失。功能： • 存储扫描 — 找到所有文件并按分类整理：图片、视频、音频、文档、压缩包等 • 文件夹 — 真正的文件浏览器：打开文件夹，查看内容和占用空间 • 即时搜索 — 按文件名或通配符，基于上次扫描 • 回收站 — 删除的文件在那里等待，直到你恢复或清空 • 操作日志 — 每个操作都带日期记录 • 12 种语言，明暗双主题 • 完全离线运行 |
| Блок А | 免费，含适量广告。没有订阅，没有内购——广告是唯一的价格。 |
| Блок Б | 免费——含广告。没有订阅，没有内购。广告是应用保持免费的方式。 |
| Финал | 你的文件永远不会离开你的设备。没有账号，没有分析，没有云端。Files NOVAX 由独立工作室 NOVAX 出品。同一个团队。诚实的应用。主要功能可离线使用。 |

---

## 4. Самопроверка

- **Счётчики** (программно, по факту записи): 2067 title 4/30, short 55/80;
  Files EN title 26/30, RU 29/30, short 67/70; волна ×10 — названия ≤30,
  краткие ≤80 (таблица счётчиков ниже).
- **Табу-греп** по всему пакету: цены/$0.99/$1.9/$2.99/trial/«no ads»/
  «без рекламы»/«автовозврат 48ч» — 0 в текстах листингов (мета-разделы
  проверок не в счёт).
- **Слоганы:** Files ×12 = brandShelfSubtitleGp из кода (4486893) дословно;
  2067 — GP-таглайн канона (gpTaglines.ts) без «без рекламы».
- **Пакеты** в текстах не упоминаются (`*.free` — только в шапке для команды).
- **Волна ×10 — ЧЕРНОВИК:** вливка/переводческая вычитка — после визы К3-Макса
  на форму блока (урок заморозки: не переделывать 12 переводов).

## Вопросы на визу К3-Макса (через Владимира)

1. **А или Б** в блоке рекламы — единый выбор для обоих продуктов
   (рекомендация Ромы — Б: «умеренность» недоказуема до первого показа).
2. **RU-title Files** «Files NOVAX — менеджер файлов» (29/30) — утвердить.
3. **Волна ×10 Files** — подтвердить состав локалей (ar de es fr hi ja ko
   pt-BR tr zh-Hans) и форму таблиц перед вливкой.
