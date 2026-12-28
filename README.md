<div align="center">

<img src="assets/icon.png" width="128" alt="MySafe">

<h1>MySafe Desktop</h1>

Локальное хранилище паролей, карточек, документов, заметок и файлов для macOS и Windows.

<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/xvadsan/MySafeDesktop-Releases?style=flat-square&label=release" alt="Последний релиз"></a>
<img src="https://img.shields.io/badge/macOS-arm64-1f6feb?style=flat-square" alt="macOS arm64">
<img src="https://img.shields.io/badge/Windows-x64-1f6feb?style=flat-square" alt="Windows x64">
<a href="../../releases"><img src="https://img.shields.io/github/downloads/xvadsan/MySafeDesktop-Releases/total?style=flat-square&label=downloads" alt="Скачивания"></a>

</div>

<p align="center">
  <img src="assets/screenshot.png" alt="Главное окно MySafe Desktop" width="800">
</p>

## Скачать последнюю версию

| Платформа | Установщик | Portable |
| --- | --- | --- |
| macOS (Apple Silicon, arm64) | [MySafe-macOS-arm64.dmg](../../releases/latest/download/MySafe-macOS-arm64.dmg) | [MySafe-macOS-arm64-portable.zip](../../releases/latest/download/MySafe-macOS-arm64-portable.zip) |
| Windows (x64) | [MySafe-Windows-x64.msi](../../releases/latest/download/MySafe-Windows-x64.msi) | [MySafe-Windows-x64-portable.zip](../../releases/latest/download/MySafe-Windows-x64-portable.zip) |
| Контрольные суммы | [SHA256SUMS.txt](../../releases/latest/download/SHA256SUMS.txt) | |

Предыдущие версии и список изменений — на странице [Releases](../../releases).

## Установка

- **macOS (установщик)**: откройте `.dmg`, перетащите `MySafe` в папку `Applications`.
- **Windows (установщик)**: запустите `.msi` и следуйте инструкциям установщика; после установки появятся ярлыки MySafe на рабочем столе и в меню «Пуск».
- **macOS portable**: распакуйте `MySafe-macOS-arm64-portable.zip` и откройте `MySafe.app`; при желании перетащите его в `Applications`.
- **Windows portable**: распакуйте `MySafe-Windows-x64-portable.zip` и запустите `MySafe\MySafe.exe`; установка не требуется.

## Мобильная версия

| Магазин | Приложение |
| --- | --- |
| Google Play | [My Safe: documents, passwords](https://play.google.com/store/apps/details?id=ru.devrobots.privateCard) |
| RuStore | [Мой Сейф: документы и пароли](https://www.rustore.ru/catalog/app/ru.devrobots.privateCard) |
| AppGallery | [Мой Сейф](https://appgallery.huawei.com/#/app/C118646417) |

## Ссылки

- **Сайт**: [mysafeapp.ru](https://mysafeapp.ru/)
- **4PDA (Android)**: [Мой Сейф (ex.Private Card)](https://4pda.to/forum/index.php?showtopic=1044749)
- **4PDA (ПК)**: [Мой Сейф для ПК](https://4pda.to/forum/index.php?showtopic=1132217#entry146622983)

<details>
<summary>Проверка контрольной суммы</summary>

macOS / Linux:

```bash
shasum -a 256 MySafe-macOS-arm64.dmg MySafe-macOS-arm64-portable.zip
```

Windows (PowerShell):

```powershell
Get-FileHash .\MySafe-Windows-x64.msi -Algorithm SHA256
Get-FileHash .\MySafe-Windows-x64-portable.zip -Algorithm SHA256
```

Сравните полученный хеш со значением для соответствующего файла в `SHA256SUMS.txt` из того же релиза.

</details>
