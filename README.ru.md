<p align="center"><img src="assets/hellmet-logo.png" width="520" alt="Hellmet"></p>

<h1 align="center">Hellmet</h1>

[English](README.md) | **Русский**

**Шлем Samsung Gear VR на телефонах не от Samsung: Pixel, iQOO и другие Android-устройства, без фирменного ПО Samsung.**

[![Latest release](https://img.shields.io/github/v/release/Steklorez/Hellmet?include_prereleases)](https://github.com/Steklorez/Hellmet/releases)
[![Downloads](https://img.shields.io/github/downloads/Steklorez/Hellmet/total)](https://github.com/Steklorez/Hellmet/releases)

### [⬇ Скачать Hellmet (APK)](https://github.com/Steklorez/Hellmet/releases)

<p align="center"><img src="assets/overview.png" width="900" alt="Hellmet screenshots"></p>

<p align="center"><sub>Как это работает: установите Hellmet → вставьте телефон в шлем → выбирайте игры взглядом и тачпадом → играйте в VR.</sub></p>

Hellmet — драйвер, который позволяет использовать шлем **Samsung Gear VR SM-R324** на телефонах **не от Samsung** (Pixel, iQOO и других Android-устройствах). Для работы шлема на Samsung нужен фирменный набор программ Samsung/Oculus; Hellmet заменяет его собственной реализацией.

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

1. Скачайте APK из раздела [Releases](https://github.com/Steklorez/Hellmet/releases) и установите на телефон (разрешите установку из неизвестных источников; на некоторых телефонах установщик просит подтвердить «Я понимаю…» и «Продолжить установку»).
2. Откройте настройки специальных возможностей и включите службу **HeadsetKeys** (она нужна для кнопок шлема и закрытия системных окон).
3. Вставьте телефон в шлем. При первом подключении разрешите доступ к USB-устройству.
4. Для проверки на столе, без надетого шлема, датчик приближения между линзами нужно закрыть (например, скотчем): пока он открыт, шлем «молчит» — тачпад и кнопки не работают. В обычном использовании ничего заклеивать не нужно.
5. Для первичной настройки откройте в оболочке «Настройки» и запустите «Тест и настройка шлема».

## Проверено на

- Google Pixel 7
- Google Pixel 8 Pro
- iQOO Neo3

Совместимость с другими телефонами не гарантируется.

## Известные ограничения

- На не-Samsung экранах картинка держится дольше (полная персистентность), поэтому при движении головы возможно ощущение «резиновой» задержки. Samsung в режиме шлема использует стробирование экрана, на других матрицах этого нет.
- Из ~70 проверенных игр примерно 60 показывают VR-картинку; часть из них требует геймпад, интернет/серверы, данные игры или PC-стриминг.
- Около 10 игр не работают: в основном используют очень старый встроенный VR-движок, у части не хватает файлов данных. Результаты зависят от телефона.
- Старые игры не работают на 64-битных телефонах без 32-битной поддержки.
- Серверы Oculus Gear VR недоступны: покупки и онлайн-функции игр, зависящие от них, не работают.
- Некоторые телефоны отключают OTG через какое-то время простоя или после перезагрузки — тогда шлем не виден.

<details>
<summary><b>FAQ</b></summary>

**Нужен ли root?** Нет, для 64-битных игр и оболочки он не нужен. Root нужен только для запуска 32-битных игр на телефонах без их поддержки.

**Тачпад и кнопки не реагируют.** Проверьте, что включена служба HeadsetKeys и что датчик приближения между линзами закрыт (голова во шлеме).

**Шлем не определяется после перезагрузки.** Проверьте, что включён режим OTG, и переподключите шлем.

**Откуда брать игры?** Hellmet игры не содержит и не предоставляет.

</details>

## Законность

Используйте только с играми и приложениями, которые у вас есть на законных основаниях. Пиратский контент не предоставляется и не поддерживается. Репозиторий не содержит файлов Samsung или Oculus.

## Отказ от ответственности

Hellmet не связан с Samsung, Meta или Oculus; все названия принадлежат их владельцам. Программа предоставляется «как есть», без гарантий. Используйте на свой риск.

## Поддержать проект

Hellmet бесплатный и без рекламы. Поблагодарить за развитие проекта можно разовым донатом или подпиской — спасибо!

<table align="center">
<tr>
<td align="center" width="220"><a href="https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button"><img src="assets/qr-yoomoney.png" width="160" alt="ЮMoney QR"></a><br><b>ЮMoney</b><br><sub>картой или кошельком</sub><br><br><a href="https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button"><img src="https://img.shields.io/badge/ЮMoney-Donate-8B3FFD?style=for-the-badge" alt="ЮMoney"></a></td>
<td align="center" width="220"><a href="https://boosty.to/steklorez"><img src="assets/qr-boosty.png" width="160" alt="Boosty QR"></a><br><b>Boosty</b><br><sub>подписка или донат</sub><br><br><a href="https://boosty.to/steklorez"><img src="https://img.shields.io/badge/Boosty-Donate-F15F2C?style=for-the-badge&logo=boosty&logoColor=white" alt="Boosty"></a></td>
<td align="center" width="220"><a href="https://ko-fi.com/I3I0273OYI"><img src="assets/qr-kofi.png" width="160" alt="Ko-fi QR"></a><br><b>Ko-fi</b><br><sub>разовый донат</sub><br><br><a href="https://ko-fi.com/I3I0273OYI"><img src="https://img.shields.io/badge/Ko--fi-Donate-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Ko-fi"></a></td>
</tr>
</table>

<p align="center"><sub>QR удобно отсканировать другим телефоном, кнопка откроет ссылку здесь.</sub></p>
