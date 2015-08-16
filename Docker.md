[Docker](https://www.docker.com/) - система управления легковесными контейнерами на основе LXC ( https://ru.wikipedia.org/wiki/LXC ).

# Установка docker

Для установки докера можно воспользоваться сайтом проекта или установить из репозитория.

Пример установки докера в Ubuntu/debian

```
$ sudo apt-get install lxc docker.io
```

Чтобы каждый раз не использовать `sudo` для запуска докера, можно добавить текущего пользователя к группе docker.

```
$ sudo gpasswd -a `whoami` docker
```

# Базовый пример использования Docker'а

# Предпосылки для использования

# Поиск образов в Docker hub

# Построение образов на основе Dockerfile

# Создание собственных образов

# Оптимизация образов

```
apt-get clean && apt-get purge && rm -rf /var/lib/apt/lists/* /usr/share/doc/* /usr/share/doc-base/* /usr/share/zoneinfo/* /usr/share/locale/* /usr/share/man/*
```

## Ссылки по теме

* http://jonathan.bergknoff.com/journal/building-good-docker-images
* http://blog.tutum.co/2014/10/22/how-to-optimize-your-dockerfile/
* http://www.youtube.com/watch?v=c5GZC3KYtLQ
* https://intercityup.com/blog/downsizing-docker-containers/
* http://www.centurylinklabs.com/optimizing-docker-images/
* http://container-solutions.com/2014/11/6-dockerfile-tips-official-images/
* http://docs.docker.com/articles/dockerfile_best-practices/
* http://jasonwilder.com/blog/2014/08/19/squashing-docker-images/
* https://github.com/jwilder/docker-squash
* http://www.hokstad.com/docker/patterns