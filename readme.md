# Лабораторная работа №9: Оптимизация образов Docker

## Цель работы
Целью работы является знакомство с методами оптимизации образов.

## Задание
Сравнить различные методы оптимизации образов: удаление неиспользуемых зависимостей и временных файлов, уменьшение количества слоёв, использование минимального базового образа, перепаковка образа и комбинирование всех подходов.

## Ход работы

**Подготовка окружения и эталонный образ**  
Был создан репозиторий `containers09` и клонирован на локальную машину. В корне проекта размещена директория `site` с файлами веб-приложения. Создан базовый файл `Dockerfile.raw` на основе Ubuntu для последующего сравнения.

```dockerfile
# create from ubuntu image
FROM ubuntu:latest

# update system
RUN apt-get update && apt-get upgrade -y

# install nginx
RUN apt-get install -y nginx

# copy site
COPY site /var/www/html

# expose port 80
EXPOSE 80

# run nginx
CMD ["nginx", "-g", "daemon off;"]
```

Сборка эталонного образа выполнена командой: `docker image build -t mynginx:raw -f Dockerfile.raw .`

![pic](images/image_raw.png)

**Удаление временных файлов и кэша**

Создан файл `Dockerfile.clean`, в который добавлен этап очистки пакетного менеджера и временных директорий сразу после установки зависимостей.

```dockerfile
RUN apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
```

Образ собран командой `docker image build -t mynginx:clean -f Dockerfile.clean .`

![pic](images/image_clean.png)

![pic](images/image_clean_list.png)

**Уменьшение количества слоёв**

В файле `Dockerfile.few` команды обновления, установки и очистки объединены в один слой `RUN` с использованием оператора экранирования `\`. Это сокращает количество промежуточных слоёв в истории образа.

```dockerfile
RUN apt-get update && apt-get upgrade -y && \
    apt-get install -y nginx && \
    apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
```

Сборка выполнена командой `docker image build -t mynginx:few -f Dockerfile.few .`

![pic](images/image_few.png)

![pic](images/image_few_list.png)

**Использование минимального базового образа**

Создан файл `Dockerfile.alpine`, где базовый образ заменён на `alpine:latest`. Используется менеджер пакетов `apk`, что значительно снижает начальный вес системы по сравнению с Ubuntu.

```dockerfile
FROM alpine:latest
RUN apk update && apk upgrade
RUN apk add nginx
COPY site /var/www/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Образ собран: `docker image build -t mynginx:alpine -f Dockerfile.alpine .`

![pic](images/image_alpine.png)

![pic](images/image_alpine_list.png)

**Перепаковка образа**

Выполнена экспортация файловой системы эталонного контейнера и импорт её как нового образа без слоёв Docker. Команда удаляет историю сборки и метаинформацию, оставляя только файловую систему.

```bash
docker container create --name mynginx mynginx:raw
docker container export mynginx | docker image import - mynginx:repack
docker container rm mynginx
```

![pic](images/image_repack.png)

**Комбинирование всех методов**

Создан файл `Dockerfile.min`, объединяющий Alpine, один слой установки с очисткой кэша `apk`. Образ собран как `mynginx:minx`, после чего перепакован в `mynginx:min` для максимального сжатия.

```dockerfile
FROM alpine:latest
RUN apk update && apk upgrade && \
    apk add nginx && \
    rm -rf /var/cache/apk/*
COPY site /var/www/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Выполнены команды сборки и перепаковки:

```bash
docker image build -t mynginx:minx -f Dockerfile.min .
docker container create --name mynginx mynginx:minx
docker container export mynginx | docker image import - mynginx:min
docker container rm mynginx
```

![pic](images/image_min.png)

**Сравнение результатов**

Размеры всех образов проверены командой `docker image list`.

![pic](images/image_list_final.png)

## Ответы на вопросы

**1. Какой метод оптимизации образов вы считаете наиболее эффективным?**  
Использование минимального базового образа оказалось наиболее эффективным методом, сократив размер с 258 МБ до 22, однако комбинированный подход с использованием всех методов показал себя еще лучше, сократив размер образа до 16 МБ.

**2. Почему очистка кэша пакетов в отдельном слое не уменьшает размер образа?**  
Каждый слой в Docker неизменяем и добавляется поверх предыдущего, поэтому файлы, удалённые в отдельном слое, уже зафиксированы в слое установки и продолжают занимать место.

**3. Что такое перепаковка образа?**  
Перепаковка удаляет метаданные сборки и объединяет все изменения в один слой, что может дополнительно уменьшить размер.

## Выводы
В ходе работы были практически применены ключевые методы оптимизации Docker-образов, включая очистку кэша, объединение слоёв, смену базового дистрибутива и перепаковку файловой системы. Сравнительный анализ показал, что комбинирование подходов и использование минимальных образов позволяет сократить размер финального артефакта в десятки раз. Полученные навыки позволяют эффективно управлять дисковым пространством и ускорять развёртывание контейнерных приложений.