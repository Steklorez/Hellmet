# Hellmet

**Русский** | [English below](#english)

Hellmet — драйвер, который позволяет использовать шлем **Samsung Gear VR SM-R324** на телефонах **не от Samsung** (Pixel, vivo и других Android-устройствах). Для работы шлема на Samsung нужен фирменный набор программ Samsung/Oculus; Hellmet заменяет его собственной реализацией.

> Проект независимый и неофициальный. Не связан с Samsung, Meta или Oculus.

## Что работает

- VR-оболочка (лаунчер) с играми, программами и настройками.
- Отслеживание поворота головы с низкой задержкой.
- Тачпад шлема, кнопки «Назад» и «Домой», боковые клавиши громкости.
- Старые VR-игры на Oculus Mobile SDK (VrApi) и VR-видеоплееры, например SKYBOX.
- Обычные 2D-приложения на «большом экране».
- Контроллер Gear VR (подключается по Bluetooth LE из настроек).
- Геймпады.
- Настройка линз и размера картинки, тестовая сцена для проверки шлема.

## Требования

- Шлем Samsung Gear VR SM-R324 и телефон с USB-C и поддержкой USB OTG (режим хоста).
- 64-битные телефоны запускают 64-битные игры. Старые 32-битные игры требуют телефона с поддержкой 32-бит (например, Android 13 и ниже) либо специальной настройки с root-доступом.
- Современный Android (на Android 14+ система показывает предупреждения о старых приложениях; драйвер закрывает их автоматически внутри шлема).

## Установка

1. Скачайте APK из раздела [Releases](../../releases) и установите на телефон (разрешите установку из неизвестных источников; на некоторых телефонах установщик просит подтвердить «Я понимаю…» и «Продолжить установку»).
2. Откройте настройки специальных возможностей и включите службу **HeadsetKeys** (она нужна для кнопок шлема и закрытия системных окон).
3. Вставьте телефон в шлем. При первом подключении разрешите доступ к USB-устройству.
4. Для проверки на столе, без надетого шлема, датчик приближения между линзами нужно закрыть (например, скотчем): пока он открыт, шлем «молчит» — тачпад и кнопки не работают. В обычном использовании ничего заклеивать не нужно.
5. Для первичной настройки откройте в оболочке «Настройки» и запустите «Тест и настройка шлема».

## Проверено на

- Google Pixel 7
- Google Pixel 8 Pro
- vivo iQOO Neo3

Совместимость с другими телефонами не гарантируется.

## Известные ограничения

- На не-Samsung экранах картинка держится дольше (полная персистентность), поэтому при движении головы возможно ощущение «резиновой» задержки. Samsung в режиме шлема использует стробирование экрана, на других матрицах этого нет.
- Из ~70 проверенных игр примерно 60 показывают VR-картинку; часть из них требует геймпад, интернет/серверы, данные игры или PC-стриминг.
- Около 10 игр не работают: в основном используют очень старый встроенный VR-движок, у части не хватает файлов данных. Результаты зависят от телефона.
- Старые игры не работают на 64-битных телефонах без 32-битной поддержки.
- Серверы Oculus Gear VR недоступны: покупки и онлайн-функции игр, зависящие от них, не работают.
- Некоторые телефоны отключают OTG через какое-то время простоя или после перезагрузки — тогда шлем не виден.

## FAQ

**Нужен ли root?** Нет, для 64-битных игр и оболочки он не нужен. Root нужен только для запуска 32-битных игр на телефонах без их поддержки.

**Тачпад и кнопки не реагируют.** Проверьте, что включена служба HeadsetKeys и что датчик приближения между линзами закрыт (голова во шлеме).

**Шлем не определяется после перезагрузки.** Проверьте, что включён режим OTG, и переподключите шлем.

**Откуда брать игры?** Hellmet игры не содержит и не предоставляет.

## Законность

Используйте только с играми и приложениями, которые у вас есть на законных основаниях. Пиратский контент не предоставляется и не поддерживается. Репозиторий не содержит файлов Samsung или Oculus.

## Отказ от ответственности

Hellmet не связан с Samsung, Meta или Oculus; все названия принадлежат их владельцам. Программа предоставляется «как есть», без гарантий. Используйте на свой риск.

## Поддержать проект

Если проект оказался полезен, можно поддержать разработку:

- ЮMoney (карта или кошелёк): https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button
- Boosty: https://boosty.to/steklorez
- Ko-fi: https://ko-fi.com/I3I0273OYI

## Releases

Готовые сборки — на странице [Releases](../../releases).

---

<a id="english"></a>
## English

**Hellmet** is a driver that makes the **Samsung Gear VR SM-R324** headset work on **non-Samsung Android phones** (Pixel, vivo and others), replacing the Samsung/Oculus software stack with an independent implementation.

**Works:** VR shell/launcher, low-latency head tracking, touchpad plus Back/Home/volume keys, old Oculus Mobile SDK VR games and video players (e.g. SKYBOX), 2D apps on a big screen, Gear VR Controller, gamepads, lens/picture setup and a headset test scene.

**Requirements:** USB-C phone with OTG. 64-bit phones run 64-bit games; old 32-bit games need a phone with 32-bit support (e.g. Android 13 or lower) or a rooted setup.

**Install:** download the APK from [Releases](../../releases), install it, enable the accessibility service "HeadsetKeys", allow USB access on first insert. The proximity sensor between the lenses must be covered only for desk tests (without wearing the headset).

**Tested on:** Pixel 7, Pixel 8 Pro, vivo iQOO Neo3.

**Limits:** non-Samsung panels have full persistence (no strobing), so head motion can feel "rubbery"; roughly 60 of ~70 tested games show a VR picture, about 10 do not work; Oculus servers are gone, so online/store features do not work.

**Legal:** use only with games you own; no pirated content is provided or supported. Not affiliated with Samsung, Meta or Oculus. Provided as is, no warranty.

**Support the project:** see the links in the Russian section above (YooMoney, Boosty, Ko-fi).
