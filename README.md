[![Telegram](https://img.shields.io/badge/Telegram-@fan__world__me-2CA5E0?style=flat-square&logo=telegram)](https://t.me/fan_world_me)   [![Discord](https://img.shields.io/badge/Discord-fan__world__me-5865F2?style=flat-square&logo=discord)](https://discord.com/users/1040301536036786248)   [![GitHub](https://img.shields.io/badge/GitHub-fan--world--me-181717?style=flat-square&logo=github)](https://github.com/fan-world-me)   [![Portfolio](https://img.shields.io/badge/Portfolio-fan--world--me.github.io-00e5ff?style=flat-square&logo=githubpages&logoColor=white)](https://fan-world-me.github.io/)

```
███████╗██╗  ██╗████████╗███████╗██████╗  █████╗      ██████╗ ██╗     ██╗   ██╗ ██████╗ ██╗███╗   ██╗███████╗
██╔════╝╚██╗██╔╝╚══██╔══╝██╔════╝██╔══██╗██╔══██╗     ██╔══██╗██║     ██║   ██║██╔════╝ ██║████╗  ██║██╔════╝
█████╗   ╚███╔╝    ██║   █████╗  ██████╔╝███████║     ██████╔╝██║     ██║   ██║██║  ███╗██║██╔██╗ ██║███████╗
██╔══╝   ██╔██╗    ██║   ██╔══╝  ██╔══██╗██╔══██║     ██╔═══╝ ██║     ██║   ██║██║   ██║██║██║╚██╗██║╚════██║
███████╗██╔╝ ██╗   ██║   ███████╗██║  ██║██║  ██║     ██║     ███████╗╚██████╔╝╚██████╔╝██║██║ ╚████║███████║
╚══════╝╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝     ╚═╝     ╚══════╝ ╚═════╝  ╚═════╝ ╚═╝╚═╝  ╚═══╝╚══════╝
   ExteraGram & AyuGram Plugins — Curated collection of 50+ plugins for Android Telegram clients
```

Curated, tested, and high-performance collection of plugins for **[ExteraGram](https://t.me/ExteraGram)** and **[AyuGram](https://t.me/AyuGramChannel)** Android Telegram clients. Everything from privacy shields and AI assistants to fluid typing animations, Rust-powered audio DSP, and OSINT integrations.

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://www.android.com/)
[![ExteraGram](https://img.shields.io/badge/ExteraGram-v11.12%2B-2AABEE?style=flat-square&logo=telegram&logoColor=white)](https://t.me/ExteraGram)
[![AyuGram](https://img.shields.io/badge/AyuGram-v11.12%2B-6C5CE7?style=flat-square&logo=telegram&logoColor=white)](https://t.me/AyuGramChannel)
[![Plugins Count](https://img.shields.io/badge/Plugins-52%20Active-00e5ff?style=flat-square)](./plugins/)
[![Python SDK](https://img.shields.io/badge/Python-SDK_v2-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square)](LICENSE)

> [!NOTE]
> Все плагины проверены на актуальных сборках ExteraGram и AyuGram (Android 10–16). Если плагин требует стороннюю зависимость (например, **ZwyLib** или **DEX-модуль**), это явно указано в описании.

---

### 🌟 Ключевые возможности

- 🛡️ **Приватность & Защита** — снятие флага `FLAG_SECURE` (скриншоты в секретных чатах), скрытие рекламы/спонсоров прокси, очистка ссылок от трекеров и подмена номера.
- 🤖 **AI & Интеллект** — встроенный AI-ассистент с распознаванием изображений (`.img`), транскрипция голосовых через Groq Whisper + LLaMA и OSINT-поиск Sherlock по 300+ сервисам.
- 🎨 **Интерфейс & Визуал** — живые анимации набора текста (v11.0 DEX Core), неоновое Ambilight-свечение (Media Glow), MonoColor UI и вкладка плагинов в нижнем баре.
- 💬 **Сообщения & Чаты** — снятие лимита на пересылку 100 сообщений, умная отправка по факту прочтения (Smart Sender), выборочный мут в ЛС и чистка чатов.
- 🎵 **Медиа & Аудио DSP** — изменение голоса на нативном движке Rust DSP, синхронизированные тексты песен в плеере (Comfort Lyrics++) и кастомная камера.
- 🧰 **Утилиты & Экспорт** — встроенный просмотрщик офисных документов (PDF/Office), конвертер криптовалют и Stars, экспорт переписки в HTML и интеграция со Steam.

---

### 🧩 Стек технологий и архитектура

**Клиенты Telegram**  
![ExteraGram](https://img.shields.io/badge/ExteraGram-Client-2AABEE?style=flat-square&logo=telegram&logoColor=white)
![AyuGram](https://img.shields.io/badge/AyuGram-Client-6C5CE7?style=flat-square&logo=telegram&logoColor=white)

**Среда исполнения**  
![Python](https://img.shields.io/badge/Python-Client_Plugin_SDK-3776AB?style=flat-square&logo=python&logoColor=white)
![DEX](https://img.shields.io/badge/DEX-Dynamic_Bytecode_Loading-FFA000?style=flat-square&logo=android&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-Native_Audio_DSP-DEA584?style=flat-square&logo=rust&logoColor=white)

**Внешние API & Интеграции**  
![Groq](https://img.shields.io/badge/Groq-Whisper_%2B_LLaMA-F55036?style=flat-square)
![Binance](https://img.shields.io/badge/Binance-Market_API-F0B90B?style=flat-square&logo=binance&logoColor=black)
![Steam](https://img.shields.io/badge/Steam-Rich_Presence-171A21?style=flat-square&logo=steam&logoColor=white)
![Sherlock](https://img.shields.io/badge/Sherlock-OSINT_Engine-00C853?style=flat-square)

---

### 📦 Установка и настройка

```
[Выбор плагина в репозитории] ──► [Скачивание .plugin файла]
                                              │
                                              ▼
                               [Настройки ExteraGram / AyuGram]
                                              │
                                              ▼
                                     [Раздел «Плагины»]
                                              │
                                              ▼
                                    [«Добавить плагин»]
                                              │
                                              ▼
                                  [Готово! Плагин активен]
```

#### Пошаговая инструкция:

1. Скачайте нужный файл `.plugin` из папки [`plugins/`](./plugins/) в память смартфона.
2. В **ExteraGram** или **AyuGram** откройте **Настройки** → **Плагины** (или перейдите во вкладку на нижней панели, если установлен [Plugins Tab](plugins/plugstonav.plugin)).
3. Нажмите кнопку **«Добавить плагин»** (иконка `+` или файл-менеджер) и выберите скачанный `.plugin` файл.
4. Включите переключатель напротив добавленного плагина. При необходимости настройте параметры в меню конфигурации плагина.

> [!TIP]
> Для плагинов, зависящих от библиотек (например, [ClearURLs](plugins/clearURLs.plugin) или [NoForwardLimit](plugins/zwyNoForwardLimit.plugin)), сначала установите [ZwyLib](plugins/zwylib.plugin).

---

### 🗂️ Каталог плагинов (52)

#### 🛡️ Безопасность и Приватность

| Плагин | Версия | Автор | Описание | Триггер / Использование |
|---|:---:|---|---|---|
| [AdBlock](plugins/AdBlock.plugin) | `1.1.1` | `@kvucoPlugins` | Блокировка рекламы и спонсированных постов в каналах Telegram (с фиксом вылетов `checkPromoInfoInt`) | Автоматически |
| [Remove Flag Secure (RFS)](plugins/RFS.plugin) | `1.1` | `@kvucoplugins` | Снятие запрета `FLAG_SECURE` — позволяет делать скриншоты в секретных чатах и каналах с защитой контента | Автоматически |
| [Hide Proxy Sponsor](plugins/hide_proxy_sponsor.plugin) | `1.0.0` | `@RnPlugins` | Скрывает рекламный закрепленный канал-спонсор MTProto-прокси в шапке списка диалогов | Автоматически |
| [Profile Number](plugins/number_in_profile_randomizer_rn.plugin) | `1.7.5` | `Reworked for AyuGram` | Скрывает или подменяет реальный номер телефона в профиле на кастомный/рандомный | В профиле |
| [ClearURLs](plugins/clearURLs.plugin) | `1.0.6` | `@zwylair` | Очистка ссылок от трекинговых меток (`utm_*`, `fbclid`, `gclid`). Требует ZwyLib ≥ 2.0.0 | При отправке ссылок |
| [Paranoia](plugins/paranoia.plugin) | `1.2.0` | `@scorpiovn_sc` | Защита от случайной отправки опечаток в командах (`.`, `/`, `!`) в виде обычных сообщений в чат | При наборе команд |
| [Mute Person](plugins/mute_person.plugin) | `2.0` | `@van1lLove` | Точечное отключение уведомлений от конкретного человека в группах и супергруппах | Профиль участника |
| [Мут в ЛС](plugins/mute_ls.plugin) | `1.1` | `@shit_plugins` | Полный мут собеседника в личке: автоматическое мгновенное удаление входящих сообщений от него | Настройки диалога |
| [Plugin Verifier](plugins/plugin_verifier.plugin) | `2.4.8` | `@JasonVurhyz` | Статический анализ безопасности плагинов: проверка Java Reflection, подозрительных сетевых вызовов и токенов | При установке плагинов |

---

#### 🤖 AI и Интеллектуальные ассистенты

| Плагин | Версия | Автор | Описание | Триггер / Использование |
|---|:---:|---|---|---|
| [AI Assistant](plugins/ai_assistant_by_mihailkotovski.plugin) | `4.0.0` | `@mishabotov & @mihailkotovski` | Встроенный AI-ассистент с распознаванием картинок (`.img`), чатом и мониторингом расхода токенов | `.ai <запрос>`, `.img <запрос>` |
| [n0transcriber](plugins/n0transcriber.plugin) | `1.1.0` | `@n0white` | Транскрипция голосовых сообщений любой длины через Groq Whisper с суммаризацией через LLaMA | Кнопка у войса |
| [Sherlock Menu Integration](plugins/sherlock_menu_integration.plugin) | `1.4.0` | `@UseLabBot` | Мгновенный OSINT-поиск аккаунтов по никнейму в 300+ социальных сетях через профиль пользователя | Меню «...» в профиле |

---

#### 🎨 Интерфейс, Темы и Анимации

| Плагин | Версия | Автор | Описание | Триггер / Использование |
|---|:---:|---|---|---|
| [Text Animation](plugins/text_animation.plugin) | `11.0` | `@itskotovski & @mishabotov` | Живой набор текста: плавное появление букв, скольжение, масштаб, вращение, частицы (DEX Core) | При наборе текста |
| [Media Glow](plugins/media_glow.plugin) | `1.3` | `@itskotovski & @mishabotov` | Эффект фонового Ambilight-свечения по краям полноэкранных фотографий и видео | Просмотрщик медиа |
| [MonoColor UI](plugins/monocolorui.plugin) | `1.7` | `@limeplug` | Монохромный интерфейс: перекрашивает элементы, аватарки и плашки под единый системный тон | Настройки оформления |
| [Anti-Spoiler](plugins/anti_spoiler.plugin) | `2.0 [dex]` | `@mihailkotovski & @mishabotov` | Автоматически раскрывает скрытые текстовые и медиа-спойлеры без необходимости нажимать на них | Автоматически в чатах |
| [Plugins Tab](plugins/plugstonav.plugin) | `1.3.1` | `@limeplug` | Добавляет отдельный пункт «Плагины» прямо в нижнюю панель навигации Telegram (Bottom Bar) | Нижняя панель |
| [Read All](plugins/readall.plugin) | `1.0` | `@kvucoplugins` | Кнопка моментальной отметки всех чатов и каналов как прочитанных в боковом меню (Drawer) | Боковое меню |
| [No Call Confirmation](plugins/NoCallConfirmation.plugin) | `1.0.0` | `@bleizix` | Отключает навязчивое всплывающее окно подтверждения перед началом аудио-/видеозванка | Клик по звонку |

---

#### 💬 Чаты и Сообщения

| Плагин | Версия | Автор | Описание | Триггер / Использование |
|---|:---:|---|---|---|
| [NoForwardLimit](plugins/zwyNoForwardLimit.plugin) | `2.0.3` | `@zwylair` | Снимает лимит Telegram на одновременную пересылку и удаление максимум 100 сообщений. Требует ZwyLib | Автоматически (>100 сообщений) |
| [Forward Pro](plugins/forward_pro.plugin) | `1.0.15` | `@chestertech & @useful_plugins` | Расширенная пересылка: выбор профиля-отправителя и гибкая фильтрация цитат прямо в шторке | Меню пересылки |
| [Forwards](plugins/forwards.plugin) | `1.2` | `@PESSDES_Plugins` | Отображает детальный счетчик количества пересылок под сообщениями в каналах и чатах | Виджет сообщения |
| [Smart Sender](plugins/smart_sender.plugin) | `4.0` | `@van1lLove` | Отправка по факту прочтения: сообщение вылетает ровно в миллисекунду прочтения собеседником предыдущего | Меню предпросмотра отправки |
| [Chat Cleaner](plugins/dchat_cleaner.plugin) | `1.0.0` | `@ArThirtyFour \| @KangelPlugins` | Массовое удаление сообщений чата за выбранный временной интервал или конкретную дату | Меню действий чата |
| [Own Messages Deleter](plugins/msgsDeleter.plugin) | `1.0.0` | `@bleizix` | Пакетное удаление всех собственных сообщений в любом диалоге, группе или супергруппе | Меню чата |
| [Spam Collapse](plugins/spam_collapse.plugin) | `1.0` | `@dekma0091 && @DefinitelyNotDekma` | Автоматически сворачивает флуд, одинаковые стикеры и повторяющиеся спам-сообщения | Автоматически |
| [Mirror](plugins/mirror.plugin) | `1.0.5` | `@kvucoPlugins` | Автоматическое зеркалирование / пересылка сообщений между выбранными чатами и каналами | Настройки зеркалирования |
| [DateTimer](plugins/date_timer_rn.plugin) | `1.0.1` | `@RnPlugins` | Динамическая вставка даты, времени и таймера обратного отсчета в текст сообщений | Шаблоны `{date}`, `{time}` |
| [Log Quote](plugins/log_quote.plugin) | `1.1` | `@Vernyak6` | Кнопка в панели ввода для моментального оборачивания набранного текста в сворачиваемую цитату | Поле ввода |
| [FileText](plugins/send_file_text.plugin) | `1.0.2` | `@RnPlugins` | Добавляет пункт «Отправить файлом» по долгому нажатию кнопки отправки (текст уходит как `.txt`) | Долгий тап «Отправить» |
| [Deleted Gift Sender](plugins/deleted_gift_sender.plugin) | `1.2.0` | `@binbash_0` | Позволяет отправлять скрытые, лимитированные и удаленные из каталога подарки Telegram | Каталог подарков |
| [gender-oriented library](plugins/genderlib.plugin) | `1.1.0` | `@jaxbastard & @podyshka1` | Интерактивная база цитат гендерно-ориентационной библиотеки | `.sgl` |
| [Spam Troll](plugins/spam_troll.plugin) | `1.1.0` | `@Xewonsik` | Спам-тролль по командам в чате (версия с матом) | `.troll`, `.stoptroll` |

---

#### 🎵 Медиа, Аудио и DSP

| Плагин | Версия | Автор | Описание | Триггер / Использование |
|---|:---:|---|---|---|
| [Voice Changer (Rust DSP)](plugins/voice_changer_rust.plugin) | `1.0.0` | `@mraniv & @anivdev` | Изменение голоса и звуковых эффектов в голосовых сообщениях через встроенный движок Rust DSP | Панель записи войса |
| [Comfort Lyrics++](plugins/femboy_lyricsPP_plugin.plugin) | `1.6.4` | `@Beefba` | Синхронизированный караоке-текст песен в реальном времени прямо в аудиоплеере | Кнопка текста в плеере |
| [Camera Enhancer (RVCE)](plugins/camera_enhancer.plugin) | `1.0` | `@dekma0091` | Улучшение камеры для видеокругляшей: широкий угол (Wide Angle), HEVC кодек, FPS | Запись кругляшей |
| [Rounder](plugins/rounder.plugin) | `4.0` | `@PESSDES_Plugins` | Конвертирует любое готовое видео из галереи и отправляет его как круглый видеосообщение | Меню отправки видео |
| [ImageFX Ultimate](plugins/image_fx_fork.plugin) | `2.0` | `@anivdev (fork @aprux)` | Графический фоторедактор с каруселью фильтров, пресетов и тонкой коррекцией цветов | Редактор фото |
| [memeframe](plugins/meme_ramka_tiptop.plugin) | `3.3` | `@tiptop_super7` | Золотая рамка для фотографий гениев прямо в чате | `.рамка` в ответ на фото |
| [Song Linker](plugins/songlinker.plugin) | `1.0.2` | `@thrzxd • @kotilnya` | Преобразует ссылки на треки (Spotify, Apple Music, YouTube) в универсальный гипертекст | При отправке музыкальных ссылок |
| [Smart Downloader](plugins/smartdowloader_plugin.plugin) | `1.0 beta` | `@whyfantiq` | Умная быстрая загрузка медиафайлов и видео из внешних источников | По ссылке |

---

#### 🧰 Утилиты, Интеграции и Системное

| Плагин | Версия | Автор | Описание | Триггер / Использование |
|---|:---:|---|---|---|
| [Doc Viewer](plugins/doc_viewer.plugin) | `2.0.0` | `Daxo-Developer && @Daxo_OS` | Просмотр документов внутри приложения: поддержка PDF, DOCX, XLSX, PPTX, ODT | Тап по файлу |
| [Converter 💱](plugins/currency_fiat_crypto.plugin) | `3.3.7` | `@razor_GD` | Конвертер фиата, криптовалют и Telegram Stars с курсами с Binance, Bybit и OKX | Инлайн / меню |
| [Steam](plugins/steam.plugin) | `1.6.0` | `@KangelPlugins & @MGEPlugins` | Интеграция со Steam: отображает текущую запущенную игру, профиль и библиотеку | `.nowsteam`, `.slibrary` |
| [SpeedTest](plugins/speedtest.plugin) | `1.0.0` | `@ArThirtyFour \| @KangelPlugins` | Измерение скорости интернета (Ping, Download, Upload) прямо в клиенте Telegram | `.speedtest` |
| [IP Info](plugins/ipinfo_plugin.plugin) | `23.0.0` | `DeCoded` | Геолокация, ASN, провайдер и сетевые параметры по IP-адресу | `/ip <IP-адрес>` |
| [Msg2HTML](plugins/msg2html.plugin) | `0.1.0` | `@nokirby` | Экспорт истории переписки любого диалога в чистый автономный HTML документ | `.html [N]` |
| [TG LinkKit](plugins/tg_linkkit.plugin) | `1.3.9` | `@qzy_moderator` | Генератор красивых mention, QR-кодов, ссылок и инфо-карточки профиля | Меню профиля |
| [Лист реквизитов](plugins/list_of_rekv.plugin) | `3.0.0` | `@bandaliyev` | Быстрая отправка банковских карт, реквизитов и криптокошельков по символу `$` | `$` в поле ввода |
| [TempSub](plugins/temp_sub.plugin) | `1.5` | `@itNotMax - @MaxExteraPlugins` | Временные подписки на каналы с автоматической отпиской по расписанию/таймеру | Кнопка подписки |
| [Plugin Share](plugins/plugin_share.plugin) | `2.0` | `@itNotMax - @MaxExteraPlugins` | Мгновенно упаковывает и отправляет все установленные плагины в любой чат одним файлом | Меню плагинов |
| [ZwyLib](plugins/zwylib.plugin) | `2.0.10` | `@zwylair` | Ключевая базовая библиотека и runtime-фреймворк для плагинов экосистемы | Библиотека-зависимость |

---

### 🚀 Глубокий разбор ключевых модулей

#### 🎬 Text Animation v11.0 & DEX Core
Плагин **Text Animation** полностью преображает набор текста, добавляя физику движения символов и нативные визуальные эффекты. Начиная с версии 11.0, плагин задействует аппаратное ускорение через нативное DEX-ядро:

- **Эффекты:** Blur (размытие букв при печати), Slide (скольжение), Scale (масштабирование), Rotate (вращение) и Particles (частицы при удалении).
- **Курсор:** Плавное следование каретки за вводом.
- **DEX-ядро:** Автоматически подгружается плагином при первом запуске и кешируется во внутреннем хранилище клиента.

#### 🎙️ Voice Changer (Native Rust DSP)
Плагин **Voice Changer** содержит встроенную скомпилированную библиотеку цифровой обработки сигналов (DSP), написанную на Rust. Это обеспечивает нулевую задержку при изменении питча и наложении эффектов (робот, глубокий бас, эхо, гелий) перед отправкой голосового сообщения.

#### 🛡️ Plugin Verifier
Безопасность превыше всего. **Plugin Verifier** осуществляет локальный аудит кода:
- Сканирует байткод на наличие несанкционированных вызовов Java Reflection (`java.lang.reflect`).
- Обнаруживает скрытые сетевые запросы к неизвестным хостам.
- Проверяет плагин на попытки чтения токенов авторизации или системных файлов.

---

### 🗂️ Структура репозитория

```
extragram_plugins/
├── plugins/                                  # Каталог всех 52 плагинов
│   ├── AdBlock.plugin                        # Блокировщик рекламы v1.1.1
│   ├── ai_assistant_by_mihailkotovski.plugin # AI-ассистент с компьютерным зрением v4.0.0
│   ├── anti_spoiler.plugin                   # Авто-раскрытие спойлеров v2.0
│   ├── camera_enhancer.plugin                # Настройка камеры для кругляшей v1.0
│   ├── clearURLs.plugin                      # Очистка трекинговых ссылок v1.0.6
│   ├── currency_fiat_crypto.plugin           # Конвертер валют и Stars v3.3.7
│   ├── date_timer_rn.plugin                  # Таймер и дата в сообщениях v1.0.1
│   ├── dchat_cleaner.plugin                  # Очистка чатов по дате v1.0.0
│   ├── deleted_gift_sender.plugin            # Отправка удаленных подарков v1.2.0
│   ├── doc_viewer.plugin                     # Просмотрщик документов v2.0.0
│   ├── femboy_lyricsPP_plugin.plugin         # Тексты песен караоке v1.6.4
│   ├── forward_pro.plugin                    # Расширенная пересылка v1.0.15
│   ├── forwards.plugin                       # Счетчик пересылок v1.2
│   ├── genderlib.plugin                      # База цитат v1.1.0
│   ├── hide_proxy_sponsor.plugin             # Скрытие спонсора прокси v1.0.0
│   ├── image_fx_fork.plugin                  # Фоторедактор с фильтрами v2.0
│   ├── ipinfo_plugin.plugin                  # Геолокация и WHOIS по IP v23.0.0
│   ├── list_of_rekv.plugin                   # Быстрые реквизиты v3.0.0
│   ├── log_quote.plugin                      # Сворачиваемые цитаты v1.1
│   ├── media_glow.plugin                     # Подсветка Ambilight v1.3
│   ├── meme_ramka_tiptop.plugin              # Золотая рамка для фото v3.3
│   ├── mirror.plugin                         # Зеркалирование диалогов v1.0.5
│   ├── monocolorui.plugin                    # Монохромный интерфейс v1.7
│   ├── msg2html.plugin                       # Экспорт переписки в HTML v0.1.0
│   ├── msgsDeleter.plugin                    # Удаление своих сообщений v1.0.0
│   ├── mute_ls.plugin                        # Мут входящих в ЛС v1.1
│   ├── mute_person.plugin                    # Выборочный мут в группах v2.0
│   ├── n0transcriber.plugin                  # Whisper-транскрипция войсов v1.1.0
│   ├── NoCallConfirmation.plugin             # Отключение окна подтверждения звонка v1.0.0
│   ├── number_in_profile_randomizer_rn.plugin# Скрытие номера в профиле v1.7.5
│   ├── paranoia.plugin                       # Защита от случайных команд v1.2.0
│   ├── plugin_share.plugin                   # Отправка пака плагинов v2.0
│   ├── plugin_verifier.plugin                # Аудит безопасности плагинов v2.4.8
│   ├── plugstonav.plugin                     # Вкладка плагинов в нижнем баре v1.3.1
│   ├── readall.plugin                        # Прочитать все чаты v1.0
│   ├── RFS.plugin                            # Скриншоты в секретных чатах v1.1
│   ├── rounder.plugin                        # Конвертация в видеокругляши v4.0
│   ├── send_file_text.plugin                 # Отправка текста как файла v1.0.2
│   ├── sherlock_menu_integration.plugin      # OSINT-поиск Sherlock v1.4.0
│   ├── smart_sender.plugin                   # Отправка при прочтении v4.0
│   ├── smartdowloader_plugin.plugin          # Загрузчик медиа v1.0 beta
│   ├── songlinker.plugin                     # Универсальные ссылки на треки v1.0.2
│   ├── spam_collapse.plugin                  # Сворачивание флуда и спама v1.0
│   ├── spam_troll.plugin                     # Спам-тролль v1.1.0
│   ├── speedtest.plugin                      # Тест скорости интернета v1.0.0
│   ├── steam.plugin                          # Статус и игры в Steam v1.6.0
│   ├── temp_sub.plugin                       # Временные подписки v1.5
│   ├── text_animation.plugin                 # Анимации набора текста v11.0
│   ├── tg_linkkit.plugin                     # Меню генерации ссылок и QR v1.3.9
│   ├── voice_changer_rust.plugin             # Изменение голоса (Rust DSP) v1.0.0
│   ├── zwyNoForwardLimit.plugin              # Снятие лимита 100 сообщений v2.0.3
│   └── zwylib.plugin                         # Фреймворк и runtime-библиотека v2.0.10
├── LICENSE                                   # GNU General Public License v3.0
└── README.md                                 # Документация репозитория
```

---

### ❓ Часто задаваемые вопросы (FAQ)

<details>
<summary><b>Что делать, если плагин выдает ошибку о недостающей библиотеке?</b></summary>
Некоторые плагины (например, ClearURLs и NoForwardLimit) созданы на базе фреймворка ZwyLib. Убедитесь, что у вас установлен и включен плагин <a href="plugins/zwylib.plugin">zwylib.plugin</a>.
</details>

<details>
<summary><b>Нужен ли Root-доступ для работы плагинов?</b></summary>
Нет! Все плагины работают исключительно в рамках Python SDK клиентов ExteraGram и AyuGram на уровне приложения. Root-доступ не требуется.
</details>

<details>
<summary><b>Будет ли конфликт, если установить сразу несколько плагинов?</b></summary>
Все плагины изолированы. Однако не рекомендуется одновременно включать плагины, модифицирующие одну и ту же функцию (например, несколько разных кастомных конвертеров видео).
</details>

---

### 📄 Лицензия

Этот репозиторий распространяется под лицензией **GNU General Public License v3.0**.  
Подробнее: [LICENSE](LICENSE)

Авторские права на каждый плагин принадлежат их соответствующим авторам, указанным в заголовке каждого файла и в таблице каталога.

---

Made with 🩵 in Ukraine 🇺🇦

[![Telegram](https://img.shields.io/badge/Telegram-@fan__world__me-2CA5E0?style=flat-square&logo=telegram)](https://t.me/fan_world_me)   [![Discord](https://img.shields.io/badge/Discord-fan__world__me-5865F2?style=flat-square&logo=discord)](https://discord.com/users/1040301536036786248)   [![GitHub](https://img.shields.io/badge/GitHub-fan--world--me-181717?style=flat-square&logo=github)](https://github.com/fan-world-me)   [![Portfolio](https://img.shields.io/badge/Portfolio-fan--world--me.github.io-00e5ff?style=flat-square&logo=githubpages&logoColor=white)](https://fan-world-me.github.io/)
