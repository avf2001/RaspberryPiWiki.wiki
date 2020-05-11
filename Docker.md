# Установка
Выполнить скрипт
```shell
curl -sSL https://get.docker.com/ | sh
```
Добавить пользователя pi в группу docker
```shell
sudo usermod -aG docker pi
```
# Полезный образ
https://registry.hub.docker.com/r/michaelmiklis/rpi-monitor

Установка
```shell
docker run --device=/dev/vchiq --device=/dev/vcsm --volume=/opt/vc:/opt/vc --volume=/boot:/boot --volume=/sys:/dockerhost/sys:ro --volume=/etc:/dockerhost/etc:ro --volume=/proc:/dockerhost/proc:ro --volume=/usr/lib:/dockerhost/usr/lib:ro -p=8888:8888 --name="rpi-monitor" -d  michaelmiklis/rpi-monitor:latest
```
http://localhost:8888
