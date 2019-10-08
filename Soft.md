**Содержание**
- [Разработка](#%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0)
  - [Visual Studio Code](#visual-studio-code)
  - [Arduino IDE](#arduino-ide)
- [Файловые менеджеры](#%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2%D1%8B%D0%B5-%D0%BC%D0%B5%D0%BD%D0%B5%D0%B4%D0%B6%D0%B5%D1%80%D1%8B)
  - [Midnight Commander](#midnight-commander)
  - [Double Commander](#double-commander)
  - [Worker](#worker)
  - [Dolphin](#dolphin)
- [Почтовые клиенты](#%D0%BF%D0%BE%D1%87%D1%82%D0%BE%D0%B2%D1%8B%D0%B5-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D1%8B)
  - [Thunderbird](#thunderbird)
- [Браузеры](#%D0%B1%D1%80%D0%B0%D1%83%D0%B7%D0%B5%D1%80%D1%8B)
  - [Firefox](#firefox)
- [FTP-клианты](#ftp-%D0%BA%D0%BB%D0%B8%D0%B0%D0%BD%D1%82%D1%8B)
  - [Filezilla](#filezilla)
- [Медиацентры](#%D0%BC%D0%B5%D0%B4%D0%B8%D0%B0%D1%86%D0%B5%D0%BD%D1%82%D1%80%D1%8B)
  - [OSMC](#osmc)
- [RDP клиенты](#rdp-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D1%8B)
  - [Rdesktop](#rdesktop)
  - [Freerdp](#freerdp)
- [Читалки](#Читалки)
  - [Calibre](#calibre)
  - [FBReader](#fbreader)
  - [Sigil](#sigil)
# Разработка
## Visual Studio Code
Установка:

`wget https://packagecloud.io/headmelted/codebuilds/gpgkey -O - | sudo apt-key add -`

`curl -L https://code.headmelted.com/installers/apt.sh | sudo bash`

Если появляется черный экран:

`sudo apt-get install code-oss=1.29.0-1539702286`

`sudo apt-mark hold code-oss`

Вернуть обратно:

`sudo apt-mark unhold code-oss`

Запуск:

`code-oss`
## Arduino IDE
Установка:

`sudo apt-get install arduino`

Запуск:

`arduino`
# Файловые менеджеры
## Midnight Commander
`sudo apt-get install mc`
## Double Commander
Установка:

`sudo apt-get install doublecmd-gtk`

Запуск:

`Doublecmd`
## Worker

`sudo apt-get install worker`

## Dolphin
Установка:

`sudo apt-get install dolphin`

Запуск:

`dolphin`
# Почтовые клиенты
## Thunderbird
Установка

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install thunderbird`
# Браузеры
## Firefox
`sudo apt-get update`

`sudo apt-get upgrade`

`Sudo apt-get install firefox-esr`
## Vivaldi
Установка:

`https://vivaldi.com`
# FTP-клианты
## Filezilla
Установка:

`sudo apt-get install filezilla`

Запуск:

`filezilla`
# Медиацентры
## OSMC
Отдельный образ
http://osmc.tv

# RDP клиенты
## Rdesktop
Установка:

`sudo apt-get install rdesktop`

Запуск:

`rdesktop <Hostname>`  
`rdesktop <IPAddress>`

## Freerdp
Установка:  

`sudo apt-get install freerdp`  

Запуск:  

`xfreerdp <Hostname>`  
`xfreerdp <IPAddress>`
# Читалки
## Calibre
Установка:

`sudo apt-get install calibre`

Запуск:

`calibre`
## FBREader
Установка:

`sudo apt-get install fbreader`
## Sigil
Установка:

`sudo apt-get install sigil`