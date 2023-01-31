В этой статье описан опыт использования KDevelop 5.6.1 в Linux Mint 20.3 Cinnamon.

## Качаем KDevelop

В репозиториях ОС устаревшая версия KDevelop, поэтому качаем IDE с [сайта](https://www.kdevelop.org/download).
Установка не требуется, просто качаем AppImage-файл, кидаем его в какую-нибудь папку вроде `~/programs`, разрешаем запуск файла и запускаем.

## Сброс настроек

Удалить файлы:
* `~/.config/kdeveloprc` (настройки)
* `~/.local/share/kdevelop` (данные сессии)

Источник: <https://forum.kde.org/viewtopic.php?f=218&t=140451>.

## Если крэшится

В какой-то момент у меня программа начала вылетать при нажатии пункта меню `Project` > `Open/Import Project...` и удаление файлов настроек не помогало. Обошёл проблему так:

1) Запустил программу в терминале, чтобы увидеть сообщение об ошибке:
```
(AppRun.wrapped:20408): Pango-ERROR **: 20:33:36.695: Harfbuzz version too old (1.7.5)
```
2) Нагуглил суть проблемы: <https://bugs.kde.org/show_bug.cgi?id=430982>
3) Распаковал пакет командой `./KDevelop-5.6.1-x86_64.AppImage --appimage-extract`
4) Удалил файлы `libharfbuzz.so` и `libharfbuzz.so.0` в папке `squashfs-root/usr/lib`
5) Установил `sudo apt-get install -y libharfbuzz-dev`
6) Теперь вместо пакета `KDevelop-5.6.1-x86_64.AppImage` нужно запускать `squashfs-root/AppRun`, а сам пакет можно удалить
