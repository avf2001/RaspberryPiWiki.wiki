** Содержание **
- [Настройка статического IP-адреса](#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%81%D1%82%D0%B0%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B3%D0%BE-ip-%D0%B0%D0%B4%D1%80%D0%B5%D1%81%D0%B0)
- [Подключение к сетевой папке Windows](#%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA-%D1%81%D0%B5%D1%82%D0%B5%D0%B2%D0%BE%D0%B9-%D0%BF%D0%B0%D0%BF%D0%BA%D0%B5-windows)
# Настройка статического IP-адреса
Выполнить команду

`sudo nano /etc/network/interfaces`

Откроется редактор. Нужно найти строчку

`iface eth0 inet dhcp`

и заменить ее на

`iface eth0 inet static`  
`address 192.168.1.101`  
`netmask 255.255.0.0`  
`network 192.168.0.0`  
`broadcast 192.168.255.255`  
`gateway 192.168.1.1`
# Подключение к сетевой папке Windows
`sudo apt-get install cifs-utils`

`mkdir ~/Network/Folders`

Перезагрузка

`sudo mount.cifs //192.168.0.6/eBooks /home/pi/NetworkFolders/ -o user=UserName,password=Password`