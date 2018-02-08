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