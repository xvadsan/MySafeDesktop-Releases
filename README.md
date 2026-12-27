# MySafe Desktop — готовые сборки

Публичный репозиторий установочных и portable-сборок десктопного приложения **MySafe**.

Здесь не хранится исходный код: готовые установщики, portable-сборки и контрольные суммы публикуются в разделе [Releases](../../releases).

## Скачать последнюю версию

| Платформа | Установщик | Portable |
| --- | --- | --- |
| macOS (Apple Silicon, arm64) | [MySafe-macOS-arm64.dmg](../../releases/latest/download/MySafe-macOS-arm64.dmg) | [MySafe-macOS-arm64-portable.zip](../../releases/latest/download/MySafe-macOS-arm64-portable.zip) |
| Windows (x64) | [MySafe-Windows-x64.msi](../../releases/latest/download/MySafe-Windows-x64.msi) | [MySafe-Windows-x64-portable.zip](../../releases/latest/download/MySafe-Windows-x64-portable.zip) |
| Контрольные суммы | [SHA256SUMS.txt](../../releases/latest/download/SHA256SUMS.txt) | |

Ссылки `releases/latest/download/...` всегда ведут на файлы последнего релиза.

## Проверка контрольной суммы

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

## Установка

- **macOS (установщик)**: откройте `.dmg`, перетащите `MySafe` в папку `Applications`.
- **Windows (установщик)**: запустите `.msi` и следуйте инструкциям установщика; после установки появятся ярлыки MySafe на рабочем столе и в меню «Пуск».
- **macOS portable**: распакуйте `MySafe-macOS-arm64-portable.zip` и откройте `MySafe.app`; при желании перетащите его в `Applications`.
- **Windows portable**: распакуйте `MySafe-Windows-x64-portable.zip` и запустите `MySafe\MySafe.exe`; установка не требуется.

## Версии

Актуальный релиз: **9.9.8**.

Предыдущие версии доступны на странице [Releases](../../releases). Имена файлов в каждом релизе одинаковые, поэтому прямая ссылка на последнюю версию не меняется.
