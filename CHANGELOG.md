# Changelog / Список изменений

## 0.17.1 beta — 2027-01-01
- Open Saber и Open Saber Plus с Joy-Con: мечи больше не задраны вверх, они смотрят туда же, куда джойстик. В меню Hellmet поверх игры (держать Home) появился «Наклон контроллеров» с кнопками − и +, для каждой игры запоминается свой
- Home на Joy-Con в игре: один раз – выход в Hellmet, ещё раз – обратно в игру; дважды – сцена прямо перед вами; держать – меню Hellmet. В играх для Quest L + R выравнивает только джойстики
- Игра, из которой вышли, ждёт на главной странице: «Продолжить» или «Закрыть». Открыта только одна игра, новая закрывает прежнюю
- Игры для Quest: B больше не открывает меню Hellmet, плюс и минус – меню самой игры; в Open Saber они ставят паузу. Quake3Quest не зависает при возвращении
- Стики Joy-Con: если стик в покое стоит чуть в стороне, Hellmet это учитывает
- Движение по комнате: после потери камеры рост возвращается сам (проверено на компьютере, в шлеме ещё нет)
- Наклон, новые нажатия Home и правило одной игры проверены на Pixel 7 на столе с имитацией джойстиков, с настоящими Joy-Con в шлеме ещё нет
- Joy-Con передают только поворот рук: в игры с луком и похожие с ними играть нельзя

*Open Saber and Open Saber Plus with Joy-Con: the sabers no longer tilt upwards, they point where the controller points. New in the Hellmet menu over a game (hold Home): Controller tilt with − and +, remembered for each game. Joy-Con Home in a game: once = out to Hellmet, once more = back into the game; twice = the scene straight ahead; held = Hellmet's menu. In Quest games L + R straightens the controllers only. The game you left waits on the home page with Resume and Close; only one game stays open, a new one closes the first. Quest games: B no longer opens Hellmet's menu, plus and minus are the game's own menu and pause Open Saber; Quake3Quest no longer hangs when you return. A Joy-Con stick that rests a little off its middle is allowed for. Room movement: your height comes back by itself after the camera lost its place (checked on a PC, not in the headset yet). The tilt, the new Home button and the one-game rule were checked on a Pixel 7 on the desk with simulated controllers, not with real Joy-Con in the headset yet. Joy-Con give only the rotation of the hands: bow games and the like are not playable with them.*

## 0.17 beta — 2027-01-01
- Движение по комнате (проба): в играх для Quest видны шаги, наклоны и приседания, за местом головы следит камера телефона через Google ARCore. Включается только после вашего «Да». Проверено только на Pixel 7; телефон греется сильнее, возможны небольшие рывки
- Joy-Con: короткий урок при первом подключении; Hellmet учится на сбросах луча и поправляет увод. Home в игре: коротко – выход в Hellmet, держать – игра прямо
- Игры для Quest (проба): многие бесплатные игры на VrApi и OpenXR (Unity, Unreal, Godot) показывают картинку на Pixel 7, около 90 кадров в секунду. Проверено на столе, не в шлеме; некоторым нужна VR-копия, некоторые не запускаются; отслеживания рук нет
- После обновления окно один раз рассказывает, что нового и как поддержать проект; добавились GitHub Sponsors и itch.io
- Ровнее кадры, когда телефон не успевает; на паузе без шлема телефон может заснуть; служба кнопок шлема включается снова после сбоя
- Android 17: движение Joy-Con через подключение показа программ, с настоящими Joy-Con не проверено

*Room movement (experimental): Quest games follow your steps, leaning and crouching, the phone's camera tracks your head through Google ARCore. Off until you say yes. Checked on a Pixel 7 only; the phone gets warmer and slight jerks are possible. Joy-Con: a short first lesson; Hellmet learns from your ray resets and corrects the drift; Home in a game: short = out to Hellmet, held = the game straight ahead. Quest games (experimental): many free ones with VrApi or OpenXR (Unity, Unreal, Godot) show their picture on a Pixel 7 at about 90 frames a second; checked on the desk, not in the headset; some need a VR copy, some do not start; no hand tracking. After the update a window shows once what is new and how to support the project; GitHub Sponsors and itch.io were added. Steadier frames when the phone cannot keep up; the phone may sleep on pause with the headset off; the headset buttons service comes back after a crash. Android 17: movement of Joy-Con through the big screen connection, not checked with real Joy-Con.*

## 0.16.7 beta — 2026-12-30
- Joy-Con: сабли и лучи меньше уводит в сторону. Hellmet учитывает прогрев датчика в руке и учится на сбросах луча, отдельно для каждого джойстика
- Журнал на телефоне не больше 3 МБ

## 0.16.6 beta — 2026-12-29
- Направление «вперёд» меньше уползает: Hellmet замеряет ошибку датчика шлема
- Телефон нагрелся и игра не успевает: ровные 60 кадров в секунду вместо скачущих
- Контроллер Gear VR можно отключить прямо в игре
- Joy-Con: показания реже пропадают, сброс луча быстрее и точнее. Меч в Beat Saber всё ещё может уйти в сторону через пару минут, причину ищем
- Ссылка на itch.io на странице Hellmet в телефоне

## 0.16.5 beta — 2026-12-29
- Bluetooth-джойстики не отстают: в шлеме Hellmet не даёт телефону надолго перевести связь с ними в экономный режим
- Joy-Con в Beat Saber: плюс или минус ставит игру на паузу

## 0.16.4 beta — 2026-12-29
- Сенсорная панель DualShock 4 работает как тачпад шлема: в меню, фильмах и играх под тачпад
- Касание этой панели больше не принимается за датчик «шлем сняли»

## 0.16.3 beta — 2026-12-29
- Вопрос про анонимную статистику понятнее: видно, что отправляется и чего там нет
- Остальное как в 0.16.2

## 0.16.2 beta — 2026-12-29
- Joy-Con в играх для Gear VR и Go: оба вместе работают как один геймпад. Раньше игры их кнопок не видели (Minecraft, Pinball FX2 VR)
- Joy-Con без задержки, если телефон в Bluetooth называется «Nintendo»: Hellmet предложит переименовать, старое имя можно вернуть
- Луч Joy-Con сразу смотрит туда же, куда джойстик, меньше уплывает, сброс не задирает его вверх
- Плеер: перемотка в фильмах 4K HEVC заметно быстрее
- Режим геймпада проверен только на столе

## 0.16.1 beta — 2026-12-28
- Меню больше не замирает, когда шлем подключают при включённом Joy-Con или геймпаде с гироскопом: причина найдена и убрана
- Joy-Con: рука меньше отстаёт и меньше уплывает, когда прерывается связь по Bluetooth. Перед первой игрой положите оба на стол секунд на 10
- Сброс луча: кнопки можно выбрать для каждого вида джойстика, у Joy-Con сначала L + R. Beat Saber: после сброса сабля должна смотреть прямо
- Проверено на столе и на записях движений, в игре ещё нет

*The menu no longer freezes when the headset is plugged in with a Joy-Con or a gyroscope gamepad switched on: the cause has been found and removed. Joy-Con: the hand lags and drifts less when the Bluetooth link breaks up; put both on a table for about 10 seconds before the first game. Ray reset: choose the buttons for each kind of controller, Joy-Con start with L + R. Beat Saber: the sabre should point straight ahead after a reset. Checked on the desk and on recordings of movement, not in a game yet.*

## 0.16 beta — 2026-12-28
- Joy-Con как две руки в играх для Quest, вместе со стиками; DualShock 4 как указка; два контроллера сразу
- ALVR Client, отдельное приложение по желанию: игры SteamVR с компьютера
- «Файлы»: медиасерверы домашней сети (DLNA)
- Плеер: русские субтитры в кодировке Windows внутри mkv читаются. Браузер: перемотку видео можно тянуть лучом
- Меню: убрана вероятная причина зависания на несколько секунд после игры

*Joy-Con as two hands in Quest games, sticks included; DualShock 4 as a pointer; two controllers at once. ALVR Client, a separate optional app: SteamVR games from your PC. Files: media servers of the home network (DLNA). Player: Russian subtitles in a Windows encoding inside mkv files are readable. Browser: a video's time line can be dragged with the ray. Menu: a likely cause of hanging for some seconds after a game is removed.*

## 0.15.2 beta — 2026-12-28
- Без кабеля: картинка больше не должна сама поворачиваться после получаса игры. Скорее всего, датчик телефона начинает ошибаться от нагрева; теперь Hellmet это поправляет
- Подгонка линз: нажатие на контроллере Gear VR снова переключает глаз
- Minecraft для Gear VR: геймпад работает как обычный геймпад, касание экрана переключает вид

*Without cable: the picture should no longer turn by itself after half an hour of play. Most likely the phone's sensor starts to read wrong when it gets warm; Hellmet now corrects this. Lens fitting: a click on the Gear VR Controller changes the eye again. Minecraft for Gear VR: a gamepad works as a normal gamepad, a tap on the screen switches the view.*

## 0.15.1 beta — 2026-12-27
- Анонимная статистика может считать ещё: режим без кабеля, плеер, браузер, геймпад, контроллер, сколько дней пользуются и сколько было сбоев. Без названий игр, фильмов и сайтов. Только после отдельного согласия; кто от статистики отказался, того не спрашивают

*Anonymous statistics can also count: the no-cable mode, player, browser, gamepad, controller, number of days used and number of crashes. No names of games, films or sites. Only after you agree to it separately; if you refused statistics, you are not asked.*

## 0.15 beta — 2026-12-27
- Режим «Без кабеля»: Hellmet работает на датчиках самого телефона, в Cardboard и похожих коробках или в Gear VR без разъёма. Управление касанием экрана, геймпадом или взглядом
- Подгонка картинки под линзы с геймпада и касаниями; для режима без кабеля своя настройка, та, что для Gear VR, не меняется
- Экраны телефона в стиле меню шлема: «Главная», «Игры», «Настройка»
- Записи о сбоях Hellmet, 20 последних: «Настройка» → «Записи и диагностика» → «Сбои». Сами никуда не отправляются
- Известно: при быстрых переключениях меню дважды зависло на несколько секунд, причина ещё не найдена

*No-cable mode: Hellmet follows your head with the phone's own sensors, in Cardboard and similar viewers or a Gear VR without the plug; control by touch, gamepad or looking. Lens fitting by gamepad and touch, with a separate setting for this mode. The phone screens match the headset menu. Records of Hellmet's own crashes, the last 20, never sent by themselves. Known: when switching quickly, the menu hung for a few seconds twice; the cause is not found yet.*

## 0.14 beta — 2026-12-27
Старые VR-плееры часто не запускаются на новых телефонах: они 32-битные, а телефоны уже только 64-битные. Поэтому в Hellmet теперь всё своё: плеер, файлы и браузер.

- Встроенный плеер: обычные фильмы, 3D, 180° и 360°; почти любые видео, звук и субтитры. Экран плоский или изогнутый, его можно двигать и увеличивать, Hellmet это запоминает
- Вкладка «Файлы»: фильмы с телефона и с компьютера по домашней сети
- 3D-диски (образы .iso) открываются прямо в плеере. Нужен 64-битный телефон с Android 10 или новее
- Экран можно передвинуть: держите палец на тачпаде и поверните голову. Работает в меню, браузере, плеере и программах на большом экране. Долгое «Домой» возвращает всё перед вами
- Вкладки меню теперь слева, одной кнопкой их можно вернуть вниз
- Плеер и «Файлы» полностью управляются геймпадом. В меню «Start» теперь выравнивает экран, быстрое меню открывает «Select»
- «О программе»: версия, проверка обновлений и ссылка на официальную страницу. Открывается нажатием на номер версии или на значок GitHub
- Новое разрешение: доступ ко всем файлам, чтобы видеть фильмы на телефоне. Без него остальное работает
- Приложение стало больше, около 30 МБ: внутри библиотеки плеера
- Использует mpv и FFmpeg (LGPL), исходники: https://github.com/Steklorez/hellmet-media-libs/releases/tag/mpv-0.42.0-ffmpeg-9.1-1

*Many old VR players no longer start on new phones: they are 32-bit, and the phones are 64-bit only. So Hellmet now brings its own player, files and browser. New: a built-in player (2D, 3D, 180° and 360°, nearly any video, sound and subtitle format); a Files tab for films on the phone and on a computer in the home network; 3D disc images (.iso) play directly (64-bit phone, Android 10 or newer). Rest a finger on the touchpad and turn your head to move the screen, hold Home to bring it back. The menu tabs are at the left now, one button moves them down. The player and Files work by gamepad alone; in the menu Start now aligns the view and Select opens the quick menu. An About window with the version and the official download link. New permission: access to all files, to see the films on your phone; the rest works without it. The app has grown to about 30 MB. Uses mpv and FFmpeg (LGPL), sources: https://github.com/Steklorez/hellmet-media-libs/releases/tag/mpv-0.42.0-ffmpeg-9.1-1*

## 0.13.1 beta — 2026-12-26
- Браузер, YouTube: видео на весь экран и «Вокруг» больше не закрываются сами, вокруг фильма темно
- Браузер: линия времени в видео слушается касания и движения пальца; страница листается ровно и только в одну сторону, без рывков
- Браузер: картинка меньше отстаёт от головы
- Большой экран больше не остаётся чёрным после того, как телефон засыпал
- Если Hellmet закрылся с ошибкой при открытом большом экране, картинка потом не отстаёт до перезагрузки телефона
- Проба: игры, сделанные для Quest, видят контроллер Gear VR как контроллер Quest. Рука одна, без положения в пространстве

*Browser: YouTube full screen and the surround view no longer close by themselves, the timeline can be tapped and dragged, scrolling is even and keeps to one direction, the picture lags less. The big screen no longer stays black after the phone slept, and a crash of Hellmet with the big screen open no longer leaves a lagging picture until a restart. Experimental: games made for Quest see the Gear VR Controller as a Quest controller (one hand, no position in space).*

## 0.13 beta — 2026-12-25
- Браузер в шлеме: закладки, история, клавиатура, видео 180° и 360°, блокировка рекламы на сайтах по открытым спискам
- Осмотреться, не снимая шлем: дважды «Назад» на главной странице, комната видна через камеру телефона
- Уведомления карточкой в меню, в играх и на большом экране, если дать доступ к уведомлениям
- Клавиатура и набор голосом на большом экране; программы больше не убегают на экран телефона; на линию времени в видео можно просто нажать
- Пауза после снятия шлема включается меньше чем за секунду; точка прячется в фильмах; двойное «Домой» возвращает в Hellmet; программы не копятся в списке недавних
- Исправлено: на Android 16 и новее некоторые старые игры могли внезапно закрыться. VR-копии игр нужно сделать заново
- Hellmet больше не выдаёт открытой игре или программе все разрешения, которые она просит. VR-игре — только файлы и медиа, микрофон и камеру после вашего «да»; обычной программе — ничего, на вопрос Android отвечаете вы. Выданное раньше остаётся, проверьте разрешения в настройках телефона
- Значок в меню, когда вышла новая версия: раз в день Hellmet спрашивает её номер у GitHub, можно выключить. Сердечко «Поддержать» тихо пульсирует
- Если программа с большого экрана закрылась с ошибкой и картинка из-за этого может отставать, Hellmet один раз посоветует перезагрузить телефон
- Новые разрешения: камера, микрофон, доступ к уведомлениям. Hellmet объясняет каждое перед вопросом, без них остальное работает

*A browser in the headset with ad blocking on sites; a view of the room through the phone's camera; notifications as cards; keyboard and voice typing on the big screen; a quicker pause, the dot hides in films, Home twice returns to Hellmet; fixed: some old games could close suddenly on Android 16 and newer (make VR copies again). Hellmet no longer gives an opened game or app every permission it asks for: a VR game gets files and media, microphone and camera only after your yes; an ordinary app gets nothing by itself. Permissions given earlier stay, please look through them. A sign in the menu shows a new version (GitHub is asked once a day, can be switched off). If an app on the big screen closed with an error and the picture may lag because of it, Hellmet advises a restart once. New permissions: camera, microphone, notification access, each explained first and optional.*

## 0.12.1 beta — 2026-12-24
**Исправление безопасности, обновитесь.**
- Hellmet мог нажать «Разрешить» в вопросе о разрешении любого приложения, даже без шлема. Теперь отвечает только в VR и никогда — на вопрос об отладке. Найдено в коде, случаев мы не знаем. Проверьте разрешения приложений в настройках телефона
- Текст уведомлений попадал в журнал Hellmet и в память, доступную другим приложениям. Теперь там только «Новое уведомление», старые тексты из журналов удаляются
- Hellmet больше не включает «Не беспокоить». Если режим остался включённым, выключите его один раз
- Контроллер Gear VR больше не держит связь без шлема и не разряжает телефон

*Security fix, please update: Hellmet could press "Allow" in the permission question of any app, even without the headset (found in the code, no known case; check your apps' permissions); notification texts went into the log and into memory other apps could read; Do Not Disturb is no longer switched on; the controller no longer stays connected without the headset.*

## 0.12 beta — 2026-12-24
- Сняли шлем — игра, видео и звук ставятся на паузу; надели — продолжаются с того же места. Выключается в настройках
- Анонимная статистика, только с вашего согласия: на каких телефонах работает Hellmet. Hellmet спросит один раз на экране телефона; пока вы не нажали «Отправлять», ничего не отправляется. Что именно отправляется — в README
- Исправлено: YouTube и некоторые другие программы открывались на большом экране чёрными
- Исправлено: старые игры могли считать, что шлем снят, когда он надет, и наоборот
- Убран пустой заголовок на странице Hellmet в телефоне

*Games, videos and sound pause when you take the headset off and go on when you put it back on (can be switched off); anonymous opt-in statistics, nothing is sent until you agree; fixed: YouTube and some other apps stayed black on the big screen, and old games could get the worn / taken-off state the wrong way round.*

## 0.11 beta — 2026-12-23
- Приложение и оболочка на русском и английском, язык можно выбрать в настройках
- Большой экран для обычных программ переделан: своё меню и 3D-фильмы (кадры рядом или друг над другом), настройка запоминается для каждой программы
- Режим «лёжа»: картинка встаёт перед глазами, даже если смотришь в потолок. Кнопка в правом верхнем углу оболочки
- «Выровнять»: меню сразу закрывается, остаётся только отсчёт 3-2-1, потом игра или видео идёт дальше
- «Проверка телефона»: подойдёт ли телефон для шлема. Результатом можно поделиться
- Плавные анимации в оболочке, их можно выключить
- Исправлены Dear Angelica, YouTube VR, EQQO и The Rabbit Hole; игры, выпущенные самой Oculus, теперь видны в списке
- Долгое «Назад» открывает меню и во время набора текста; на iQOO Neo3 «Назад» больше не срабатывает дважды
- Игра, запущенная не из оболочки, больше не должна застревать на 60 Гц
- Исправлено: тачпад мог перестать работать в оболочке

*Russian and English interface; reworked big screen with 3D films; lying-down mode; recentering closes the menu; phone check; shell animations; Dear Angelica, YouTube VR, EQQO and The Rabbit Hole fixed; Back button and touchpad fixes.*

## 0.10 beta — 2026-12-23
- Новая VR-оболочка: главная, игры, программы, настройки, плавная прокрутка, свои звуки
- Меню поверх любой игры (держать «Назад»): снимок, продолжить, выровнять, домой, закрыть, громкость, яркость. «Выровнять» — ровно посередине: посмотри прямо и нажми
- «Назад» и выход из игр: больше нет чёрного экрана, «Вернуться» возвращает в игру
- Картинка стоит точно напротив линз и в тех играх, где раньше была сдвинута; у старых игр вроде Dreadhalls на iQOO Neo3 виден весь правый глаз
- iQOO Neo3: картинка быстрее следует за головой (19 мс вместо 32 на 90 Гц); некоторые старые игры идут вдвое плавнее
- Программы для Oculus Go; для каждой игры можно выбрать «Gear VR» или «Oculus Go»
- Работают InMind (через VR-копию) и When Aliens! Attack!
- Контроллер Gear VR: луч, калибровка и модель руки как у оригинала (экспериментально, с настоящим контроллером ещё не проверено)
- Собственные шрифты, значки и звуки вместо вырезанных файлов Oculus

*New 3D shell and in-game menu; Back and exit fixed; picture centred on the lenses; much lower latency on iQOO Neo3; Oculus Go apps; two old games revived; new controller motion handling (experimental); own fonts, icons and sounds.*

## 0.9.1 beta — 2026-12-22
- Экран телефона больше не гаснет по таймауту, пока он в шлеме (после снятия гаснет через 10 секунд)
- Кнопки громкости контроллера Gear VR работают в играх
- Доработки трекера, датчика надевания, тачпада и предсказания движения головы

*The phone screen stays on in the headset; Gear VR Controller volume works in games; tracker, wear sensor, touchpad and motion prediction updates.*

## 0.9 beta — 2026-12-20
- Первый публичный релиз / first public release
