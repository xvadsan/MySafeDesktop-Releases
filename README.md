# MySafe Desktop — Releases

Публичный репозиторий установочных сборок десктопного приложения **MySafe**.

Здесь не хранится исходный код: готовые установщики и контрольные суммы публикуются в разделе [Releases](../../releases).

## Скачать последнюю версию

| Платформа | Установщик |
| --- | --- |
| macOS (Apple Silicon, arm64) | [MySafe-macOS-arm64.dmg](../../releases/latest/download/MySafe-macOS-arm64.dmg) |
| Windows (x64) | [MySafe-Windows-x64.msi](../../releases/latest/download/MySafe-Windows-x64.msi) |
| Контрольные суммы | [SHA256SUMS.txt](../../releases/latest/download/SHA256SUMS.txt) |

Ссылки `releases/latest/download/...` всегда ведут на файлы последнего релиза.

## Проверка контрольной суммы

macOS / Linux:

```bash
shasum -a 256 MySafe-macOS-arm64.dmg
```

Windows (PowerShell):

```powershell
Get-FileHash .\MySafe-Windows-x64.msi -Algorithm SHA256
```

Сравните полученный хеш со значением для соответствующего файла в `SHA256SUMS.txt` из того же релиза.

## Установка

- **macOS**: откройте `.dmg`, перетащите `MySafe` в папку `Applications`.
- **Windows**: запустите `.msi` и следуйте инструкциям установщика.

## Версии

Актуальный релиз: **9.9.6**.

Предыдущие версии доступны на странице [Releases](../../releases). Имена файлов в каждом релизе одинаковые, поэтому прямая ссылка на последнюю версию не меняется.
