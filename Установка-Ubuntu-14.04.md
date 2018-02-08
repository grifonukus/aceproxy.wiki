# Установка Ubuntu 14.04

### Установка движка AceStream

Для начала ставим версию из репозитория, а уж потом обновляем её до актуальной 3.1.16 простой заменой файлов (делается для того, чтобы работал плагин torrentfilms, на версии из репозитория плагин сыпит ошибки).

**Добавляем репозиторий** <br/>
`sudo deb http://repo.acestream.org/ubuntu/ trusty main`  <br/>

**Добавляем ключ** <br/>
`wget -O - http://repo.acestream.org/keys/acestream.public.key | apt-key add -`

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

**Создаём каталог _acestreamengine_ в домашней директории /home/_you_user_**  
(либы движок будет искать в ней)  
`mkdir /home/you_user/acestreamengine`  

**Скачиваем дистриб AceStream**  
`wget "http://dl.acestream.org/linux/acestream_3.1.16_ubuntu_14.04_x86_64.tar.gz"`  

**Извлекаем**
``