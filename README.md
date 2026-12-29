# PC Detective для Windows 10 и 11 x64

| Версия | Загрузка | Для кого |
|---|---|---|
| [2.0 Alpha 1 · Carbon](https://github.com/TXD0666/PCDetective-Updates/releases/tag/v2.0.0-alpha.1) | [Скачать ZIP](https://github.com/TXD0666/PCDetective-Updates/releases/download/v2.0.0-alpha.1/PCDetective-Windows-x64.zip) | Предварительная версия на Rust с новым интерфейсом, PIXEL, управлением сессиями и диагностикой |
| [1.3.10 · Remaster](https://github.com/TXD0666/PCDetective-Updates/releases/tag/v1.3.10) | [Скачать ZIP](https://github.com/TXD0666/PCDetective-Updates/releases/download/v1.3.10/PCDetective-Windows-x64.zip) | Стабильный канал 1.x и переход на Carbon по желанию |

## Как перейти на Carbon

1. В официальной 1.x с включённым обновлением дождитесь предложения установить 1.3.10 или нажмите «Проверить обновления» в меню значка рядом с часами.
2. После перезапуска 1.3.10 снова выберите «Проверить обновления». Подтвердите установку Carbon или откажитесь, чтобы продолжить работу на 1.x. Установка Alpha 1 требует отдельного согласия даже в автоматическом режиме.
3. Если у вас локальная сборка без обновлений, закройте её через трей. Распакуйте ZIP Carbon в отдельную постоянную папку и запустите `PCDetective.exe`. Для интерфейса нужен драйвер OpenGL. Через несколько секунд окно по умолчанию скрывается в трей. Щелчок по значку открывает его снова.

В Carbon обновления настраиваются в разделе «Настройки → О программе». Для проверки обновлений нужен доступ к GitHub. Аккаунт не требуется.

## Данные и возврат на 1.x

Перед переходом закройте программу и сделайте копии существующих папок данных. Профиль 1.x находится в `%LOCALAPPDATA%\PCDetective`. Carbon хранит свой профиль в `%LOCALAPPDATA%\PCDetective2Carbon`. При первом запуске без настроек Carbon читает часть параметров и пользовательские игры из 1.x. Старая игровая статистика доступна в виде сводки.

Для возврата завершите Carbon через трей. Восстановите файлы программы из нужной копии в `%LOCALAPPDATA%\PCDetective\update-backups` либо распакуйте ZIP версии 1.3.10 в отдельную папку. Сделанные в Carbon записи хранятся отдельно.

## Проверка загрузки

Сборки без цифровой подписи. На странице каждого выпуска опубликован файл `SHA256SUMS.txt`. Сверьте с ним результат команды PowerShell, запущенной в папке загрузки.

```powershell
Get-FileHash .\PCDetective-Windows-x64.zip -Algorithm SHA256
```

Используйте архив **PCDetective-Windows-x64.zip** из раздела **Assets**. Автоматически созданные GitHub архивы Source code не содержат приложение.

---

## Windows x64 downloads

Select the Carbon ZIP above for the Rust preview or Remaster for the stable 1.x channel. Official 1.x clients can update to 1.3.10 and then select **Check for updates** from the tray to opt into Carbon. Local previews without an updater require a manual download. Exit the old app, back up your profile, extract the ZIP and run PCDetective.exe. Carbon uses a separate data folder. Binaries are unsigned. Compare the SHA-256 digest with the file attached to the corresponding release.
