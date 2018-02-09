# Установка AceStream в Ubuntu 14.04

### Установка движка AceStream

Для начала ставим версию из репозитория, а уж потом обновляем её до актуальной 3.1.16 простой заменой файлов (делается для того, чтобы работал плагин torrentfilms, на версии из репозитория плагин сыпит ошибки).

**Добавляем репозиторий** <br/>
`echo 'deb http://repo.acestream.org/ubuntu/ trusty main' | sudo tee /etc/apt/sources.list.d/acestream.list`  <br/>

**Добавляем ключ** <br/>
`wget -q -O - http://repo.acestream.org/keys/acestream.public.key | sudo apt-key add -`

**Обновляем пакеты и устанавливаем AceStreaam** <br/>
`sudo apt-get update`  <br/>
`sudo apt-get install acestream-engine`

**Смотрим что поставилось** <br/>
`acestreamengine -v` <br/>
`version: 3.0.3 revision: 1355`

**Тянем зависимости для версии 3.1.х** <br/>
`sudo apt-get install python-setuptools`  
`sudo apt-get install python-m2crypto`  
`sudo apt-get install python-apsw`  

**Скачиваем дистриб AceStream**  
`cd /tmp`  
`wget "http://dl.acestream.org/linux/acestream_3.1.16_ubuntu_14.04_x86_64.tar.gz"`  

**Извлекаем и перемещаем в домашнюю директорию, в каталог _acestreamengine_  
 (либы движок будет искать в нём)**  
`tar zxvf acestream_3.1.16_ubuntu_14.04_x86_64.tar.gz`  
`mv /tmp/acestream_3.1.16_ubuntu_14.04_x86_64/ /home/you_user/acestreamengine`  

**Заменяем исполняющий файл AceStream, чтобы запускалась более свежая версия**  
`mv /usr/bin/acestreamengine /usr/bin/acestreamengine.bak ` - сохраним оригинал на всякий  
`ln -s /home/you_user/acestreamengine/acestreamengine /usr/bin/acestreamengine` - кидаем симлинк  

Пробуем запустить `acestreamengine --client-consol`  
Если есть ошибки, чешем репу, думаем "что же пошло ни так..." Исправляем.  

Далее AceStream будет запускать [Supervisor](https://github.com/grifonukus/aceproxy/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-Supervisor)

