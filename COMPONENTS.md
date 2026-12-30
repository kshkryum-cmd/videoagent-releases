# Компоненты версии 1.0.3

[Главная](README.md) · [Инструкция по установке](START.md) · [Условия](TERMS.txt)

## Установка с интернетом

Оставьте два поля на шаге «Компоненты для видео» пустыми. Установщик сам получит нужные пакеты у поставщиков. Отдельно устанавливать Python или настраивать системный PATH не требуется.

## Установка без сети

Скачайте на другом компьютере **оба** файла из таблицы, перенесите их вместе с установщиком и укажите пути к ним. Оставьте архивы в исходном виде. Если заполнено хотя бы одно поле, установщик переходит в автономный режим и потребует все недостающие архивы. Он сравнит контрольные суммы с ожидаемыми.

| Пакет для Windows x64 | Нужный файл | Размер загрузки |
| --- | --- | --- |
| [FFmpeg и FFprobe от Gyan](https://github.com/GyanD/codexffmpeg/releases/tag/9.0.1) | `ffmpeg-9.0.1-essentials_build.zip` | 111,3 МБ |
| [PyAV на PyPI](https://pypi.org/project/av/18.1.0/#files) | `av-18.1.0-cp311-abi3-win_amd64.whl` | 27,6 МБ |

**SHA-256 архива Gyan**

~~~text
fec81ae03971d9dd4be3ebe02e263bd2ec1d789483f931bdba5f5715e65da2e9
~~~

**SHA-256 пакета PyAV**

~~~text
ea1480b7a8d5405cb5f382b344731bf125fd2c1c6fae3964f6c48595628387ff
~~~

В автономном режиме отложите загрузку Whisper. Когда появится интернет, загрузите модель из настроек редактора. После загрузки распознавание работает локально.

## Проекты, исходные материалы и уведомления

В папке `licenses` установленной программы находятся уведомления сторонних разработчиков, тексты лицензий и указатель `notice-index.json`. Условия Stream Video Agent сохраняют права пользователей по лицензиям соответствующих компонентов.

| Компонент | Материалы |
| --- | --- |
| Node.js 24.18.1 | [Исходники и инструкции сборки](https://github.com/nodejs/node/tree/v24.18.1) · `licenses/node-LICENSE.txt` |
| Python 3.14.6 | [Исходники CPython](https://github.com/python/cpython/tree/v3.14.6) · `programs/python/LICENSE.txt` |
| Библиотеки JavaScript и Python | `licenses/dependencies.txt`, `licenses/Additional-notices.txt`, уведомления и метаданные внутри пакетов |
| FFmpeg и FFprobe | [Проект FFmpeg](https://ffmpeg.org/) · [Исходный код](https://ffmpeg.org/download.html) · [Сборки Gyan](https://www.gyan.dev/ffmpeg/builds/) · [Лицензии](https://ffmpeg.org/legal.html) |
| PyAV 18.1.0 | [Исходный код и сборка](https://github.com/PyAV-Org/PyAV) · [Пакет поставщика](https://pypi.org/project/av/18.1.0/) |
| Whisper Medium | [Модель Systran на Hugging Face](https://huggingface.co/Systran/faster-whisper-medium/tree/08e178d48790749d25932bbc082711ddcfdfbc4f) |

FFmpeg, FFprobe, PyAV с его библиотеками и файлы модели поступают отдельно от установщика. Самостоятельные инструменты FFmpeg и библиотеки внутри PyAV имеют разные версии. В `licenses/Media-components.txt` приведены сведения о каждой поставке. За точными материалами конкретной внешней сборки обращайтесь к её поставщику.

В программе используется программное обеспечение проекта FFmpeg. FFmpeg — товарный знак Фабриса Беллара.
