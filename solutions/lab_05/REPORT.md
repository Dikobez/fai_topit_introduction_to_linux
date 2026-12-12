# ПРАКТИЧЕСКАЯ РАБОТА №5

# Основы контейнеризации в Linux: Docker

# **Цель работы**

Получить практические навыки работы с Docker: установить Docker Engine, запускать контейнеры и управлять ими, понять различие образа и контейнера, собрать собственный образ из Dockerfile, подключить к контейнерам хранилище и сеть, развернуть связку WordPress + MySQL. Завершить сквозной проект курса: доработать скрипт инвентаризации так, чтобы он обнаруживал Docker и описывал его состояние.

> **Дисклеймер.** В работе используются намеренно простые подходы к настройке: пароли передаются в явном виде, всё запускается от root. Это допустимо только в учебной среде. Как делать надёжно, будет рассматриваться в следующих курсах.

### **Часть 1. Установка и проверка Docker**

#### 1.  Сделайте снимок состояния виртуальной машины.

#### 2.  Проверьте проброс портов VirtualBox (SSH 2221 - 22) и подключитесь к ВМ по SSH с основного компьютера.
#### 3.  Установите Docker Engine из официального репозитория по инструкции https://docs.docker.com/engine/install/debian/ (раздел «Install using the apt repository»). Установите пакеты docker-ce, docker-ce-cli, containerd.io, docker-buildx-plugin, docker-compose-plugin.
#### 4.  Проверьте службу: systemctl status docker.
<img width="817" height="312" alt="image" src="https://github.com/user-attachments/assets/f92e3799-0967-491a-9c9e-6fda29445f0c" />

#### 5.  Проверьте работу Docker запуском тестового контейнера: docker run hello-world. Прочитайте вывод и объясните, какие шаги выполнил Docker.
клиент docker обращается к демону dockerd, демон не находит образ hello-world локально, скачивает его с реестра Docker Hub (docker pull), создаёт контейнер поверх слоёв образа, запускает его — контейнер печатает приветствие и завершает работу.

#### 6.  Выведите версию клиента и сервера (docker version) и сводную информацию (docker system info). Найдите версию Docker Engine, драйвер хранения (Storage Driver) и количество образов и контейнеров. Сохраните вывод для отчёта.


### **Часть 2. Первые контейнеры**

#### 1.  Скачайте образы nginx и ubuntu (docker pull). Выведите список образов (docker images) и обратите внимание на размеры и теги.
```
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest   8c1bdbe92e92       25.9kB         9.49kB   U    
nginx:latest         de707b1306d4        255MB         69.8MB        
ubuntu:latest        a8417def3fc3        163MB         45.9MB 
```

#### 2.  Создайте контейнер из образа nginx (docker create --name web1 nginx) и убедитесь, что он создан, но не запущен (docker ps и docker ps -a). Запустите его (docker start web1) и остановите (docker stop web1).
<img width="1193" height="470" alt="image" src="https://github.com/user-attachments/assets/f6b2622d-fdfd-4cea-9f72-fe590948169a" />

#### 3.  Запустите контейнеры разными способами:
   * в фоне: docker run -d --name web2 nginx;
   * интерактивно: docker run -it --name u1 ubuntu bash (выход — exit);
   * одноразово: docker run --rm ubuntu echo "Hello, Docker!" и убедитесь, что контейнер удалился;
   * с ограничением ресурсов: docker run -d --name web3 --memory=256m --cpus=0.5 nginx.
   <img width="1202" height="311" alt="image" src="https://github.com/user-attachments/assets/ae297955-b57e-4913-85a2-426e1cf37b92" />

#### 4.  Для контейнера web2 выведите логи (`docker logs web2`) и список процессов контейнера (`docker top web2`). Запишите PID главного процесса nginx (master process). Найдите тот же процесс на хосте: `ps -ef | grep '[n]ginx'`. Сравните PID в обоих выводах. Определите PID через Docker: `docker inspect -f '{{.State.Pid}}' web2`. Выведите соответствие номеров: `grep NSpid /proc/<PID>/status`, где `<PID>` — найденный номер. Постройте цепочку родителей: `pstree -sp <PID>`. Объясните, почему один и тот же процесс имеет два PID (на хосте и внутри контейнера) и почему он виден на хосте.
<img width="1650" height="812" alt="image" src="https://github.com/user-attachments/assets/88401fb2-b631-4cba-a16b-d9215e0a7e91" />

Процесс имеет 2 PID, потому что один ему дает система в Docker (внутренний, только для своих) и один внешний - во всей системе ему дает ядро. 

Процесс виден на хосте, потому что:
* у контейнера нет своего ядра и все процессы выполняются ядром ВМ
* дочерний namespace не видит родительский, но родительский видит все процессы дочерних команд (односторонняя изоляция)

#### 5.  Выполните команду внутри работающего контейнера: docker exec web2 ls / и откройте интерактивную оболочку (docker exec -it web2 bash).
<img width="481" height="538" alt="image" src="https://github.com/user-attachments/assets/fe9c0217-4237-438b-b700-71617a764eac" />


#### 6.  Выведите статистику использования ресурсов контейнерами (docker stats --no-stream) и свойства контейнера web3 (docker inspect web3): найдите IP-адрес и ограничения памяти.
```
CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O         BLOCK I/O         PIDS
2c17d5cbae01   web3      0.00%     5.27MiB / 256MiB      2.06%     1.22kB / 126B   2.08MB / 12.3kB   3
b068f4447a63   web2      0.00%     5.293MiB / 967.2MiB   0.55%     1.73kB / 126B   2.49MB / 16.4kB   3
```

```
00:50:35 root ~ $ docker inspect web3 | grep -E '"IPAddress"|"Memory"|"NanoCpus"'  | tee -a
 report_lab5.txt
            "Memory": 268435456,
            "NanoCpus": 500000000,
                    "IPAddress": "172.17.0.3",
```

#### 7.  Уборка. Прочитайте раздел «Массовая очистка и меры предосторожности». Выполните hostname и docker ps -a, убедитесь, что вы на своей учебной ВМ и все контейнеры — ваши. Затем удалите все контейнеры командой docker rm -f $(docker ps -aq). Проверьте результат (docker ps -a).
<img width="1121" height="372" alt="image" src="https://github.com/user-attachments/assets/9f3168ab-0509-4132-94eb-31253a3eaa9e" />

#### 8.  Задание. Снова создайте два-три контейнера (например, docker run -d nginx). Напишите **однострочник** (одну строку в оболочке), который запрашивает ввод строки I AM SURE и только при точном совпадении удаляет все контейнеры; при любом другом вводе выводит «CANCELED» и ничего не удаляет. Проверьте оба случая: с неверным вводом и с верным. Проверьте также, что однострочник не выдаёт ошибку, когда контейнеров нет. Сохраните однострочник для отчёта.
<img width="1775" height="417" alt="image" src="https://github.com/user-attachments/assets/47b4dc05-2698-4235-94a5-c57f3f7933af" />

```
read -rp "input I AM SURE to delete all the containers: " ans; if [ "$ans" = "I AM SURE" ]; then ids=$(docker ps -aq); [ -n "$ids" ] && docker rm -f $ids; else echo "CANCELED"; fi
```

#### Чек-лист
Отличие docker create от docker run - первый только создает контейнериз образа (состояние Created)? но не запускает его. Второй же сощдает контейнер и сразу запускает (up).

### **Часть 3. Образ и контейнер: commit и Dockerfile**

Сначала вы убедитесь, что изменения в контейнере не меняют образ, и зафиксируете их командой commit. Затем соберёте тот же образ из Dockerfile и сравните результаты.

#### 1.  Запустите контейнер ubuntu в фоне (docker run -dit --name base ubuntu). Войдите в него (docker exec -it base bash), установите nano (apt-get update && apt-get install -y nano) и выйдите (exit). Контейнер оставьте работать.
<img width="808" height="65" alt="image" src="https://github.com/user-attachments/assets/43933da1-269d-4a54-aaa5-7e4bca0176de" />

#### 2.  Выведите изменения контейнера относительно образа: docker diff base. Найдите среди них /usr/bin/nano и объясните значение букв A, C, D. Сохраните вывод (первые 20 строк).
<img width="750" height="462" alt="image" src="https://github.com/user-attachments/assets/b636f00b-48dd-44cc-a3f5-51800fdbd4ad" />

#### 3.  Запустите **новый** контейнер из исходного образа и проверьте, есть ли в нём nano: docker run --rm ubuntu which nano. Объясните результат: изменился ли образ ubuntu?
<img width="680" height="45" alt="image" src="https://github.com/user-attachments/assets/c73fef36-a333-4f98-9a5b-2d3fd9fb1176" />

Образ `ubuntu` не изменился, поэтому `nano` там и не обнаружилось, это произошло потому что правки мы добавили только в изменяемый слой контейнера `base`.

#### 4.  Зафиксируйте изменения контейнера как образ: docker commit base my_ubuntu_nano. Проверьте образ в docker images и посмотрите историю слоёв (docker image history my_ubuntu_nano): найдите новый верхний слой.
<img width="1201" height="395" alt="image" src="https://github.com/user-attachments/assets/3b29d0b4-6e65-4042-b655-3f3d812a1b14" />

#### 5.  Запустите контейнер из нового образа (docker run --rm my_ubuntu_nano which nano) и убедитесь, что nano есть.
#### 6.  Удалите контейнер base (docker rm -f base) и снова запустите контейнер из my_ubuntu_nano. Объясните, почему nano остался, хотя контейнер удалён.
<img width="572" height="157" alt="image" src="https://github.com/user-attachments/assets/fead0e0b-c2d5-4455-9a30-fc1502b1d6b6" />

nano остался так как commit сохранил изменнения контейнера в слое нового образа, и после удаления base этот образ остался в локальном хранилище.

#### 7.  Опишите те же изменения в Dockerfile (в отдельном пустом каталоге): базовый образ ubuntu:24.04, установка nano и iputils-ping одной инструкцией RUN, команда по умолчанию /bin/bash.
Dockerfile:
```
FROM ubuntu: 24.04

RUN apt-get update && apt-get install -y --no-install-recommends \
        nano \
        iputils-ping \
    && rm -rf /var/lib/apt/lists/*

CMD ["/bin/bash"]
```

<img width="820" height="505" alt="image" src="https://github.com/user-attachments/assets/6fdb0151-acd3-4b5c-99b2-c59dc600d9ed" />

#### 8.  Соберите образ: docker build -t my-ubuntu:1.0 . и запустите контейнер из него. Убедитесь, что nano и ping работают.
<img width="836" height="507" alt="image" src="https://github.com/user-attachments/assets/dfd6113a-3a53-4983-a6d8-1bc47f20616a" />

#### 9.  Сравните образы my_ubuntu_nano и my-ubuntu:1.0: размеры (docker images) и историю слоёв (docker image history). Запишите, чем они различаются и как можно понять, как образ был получен.
<img width="1216" height="507" alt="image" src="https://github.com/user-attachments/assets/8239c526-2f12-47bf-9faf-9cb63f8afcca" />

1. размеры образов, при ручной установке пакте в контейнере для `my_unbuntu_nano:lastest` в слой попал кэш `apt`, а при сборке `my-ubuntu:1.0` кэш был очищен в самой инструкции:
   * mu_ubuntu_nano:lastest - 240 MB
   * my-ubuntu:1.0 - 119 MB 
2. история слоев:
   * `my-ubuntu:1.0` собран через Dockerfile, что и видно в колонке COMMENT, а в CREATED BY видны инструкции из файла сборки
   * `my_unbuntu_nano:lastest` получен через docker commit, поэтому в CREATED BY указана /bin/bash, а COMMENT - пустая

#### 10.  Удалите образ my_ubuntu_nano (docker rmi) и созданные в этой части контейнеры. Образ my-ubuntu:1.0 оставьте: он понадобится в Части 4.
<img width="777" height="260" alt="image" src="https://github.com/user-attachments/assets/af8fd9e3-3054-40c5-a7a4-0dc704ee2495" />

Слой образа vs изменяемый слой контейнера: слои образа неизменны (read-only) и шарятся между контейнерами, а контейнер пишет в свой верхний изменяемый слой

Минусы commit: нет воспроизводимости, в образ попадают временные файлы/кеши apt и лишние следы работы в контейнере, размер обычно больше, чем при сборке из Dockerfile

### **Часть 4. Данные и сеть**

#### 1.  Данные. Запустите контейнер с монтированием каталога хоста: создайте /tmp/realdir с файлом, затем docker run -d --name d1 -v /tmp/realdir:/app ubuntu sleep infinity. Проверьте файл внутри контейнера (docker exec d1 ls /app), создайте файл внутри и убедитесь, что он виден на хосте.
<img width="832" height="327" alt="image" src="https://github.com/user-attachments/assets/00ae1779-ac6b-45c6-97e1-d5395b958270" />

<img width="807" height="172" alt="image" src="https://github.com/user-attachments/assets/f4a654a5-d75d-4766-a12a-8452942fb6a4" />


#### 2.  Том. Создайте именованный том (docker volume create my_data), запустите контейнер d2 с ним (-v my_data:/data), создайте файл в /data, удалите контейнер и запустите новый с тем же томом. Убедитесь, что файл сохранился. Выведите docker volume ls и docker volume inspect my_data (найдите путь на хосте).
<img width="957" height="705" alt="image" src="https://github.com/user-attachments/assets/c2823dba-4c6d-4faf-85a7-2f61ea90a3ab" />


#### 3.  Копирование. Скопируйте файл с хоста в контейнер и обратно командой docker cp.
<img width="722" height="156" alt="image" src="https://github.com/user-attachments/assets/d52755f4-5008-4411-9b8f-26892fd81a4c" />


#### 4.  Публикация порта. Запустите nginx с публикацией порта: docker run -d --name web -p 8080:80 nginx. Проверьте доступность с ВМ (curl http://localhost:8080) и порт в ss -ltnp. Остановите и удалите контейнер.
<img width="905" height="417" alt="image" src="https://github.com/user-attachments/assets/4ef60a9f-4122-4a03-b6f0-b6244e11d891" />


#### 5.  Сеть. Создайте сеть my_network (docker network create). Запустите два контейнера u1 и u2 из образа my-ubuntu:1.0 в этой сети (docker run -dit --name u1 --network my_network my-ubuntu:1.0). Из контейнера u1 проверьте связь с u2 по имени (docker exec u1 ping -c 2 u2). Выведите docker network ls и docker network inspect my_network.
<img width="1138" height="583" alt="image" src="https://github.com/user-attachments/assets/ce660956-897d-40f8-b350-15d4d1c49509" />


#### 6.  Удалите контейнеры, том и сеть, созданные в этой части (по именам, а не массовой командой, если на ВМ остались другие нужные контейнеры).
<img width="767" height="200" alt="image" src="https://github.com/user-attachments/assets/1a5e7dd1-c548-4d99-a6ce-ad88f2d3dbc7" />


Разница между bind mount и именованным томом: bind mount привязывает конкретный путь хоста (удобно для прямого доступа и бэкапов с хоста, но путь зависит от файловой системы хоста), а именованный том создаётся и управляется Docker в /var/lib/docker/volumes/ (переносимее и не привязан к каталогам хоста)

### **Часть 5. Практика: WordPress и MySQL**

Задача — запустить сайт WordPress с базой данных MySQL в двух контейнерах. Версии образов: mysql:8.0 и wordpress:6.8-php8.3-apache (проверьте наличие тега на странице образа в Docker Hub; при необходимости возьмите ближайший доступный тег с php 8.3).

#### Блок А. Запуск с параметрами в командной строке

#### 1.  Скачайте образы mysql:8.0 и wordpress:6.8-php8.3-apache.

#### 2.  Создайте сеть wp_net.

#### 3.  Создайте на хосте каталоги /wp/db_data и /wp/wp_data.

#### 4.  Запустите контейнер БД wp_db так, чтобы:
   * он был подключён к сети wp_net;
   * каталог /wp/db_data монтировался в /var/lib/mysql;
   * переменными были заданы пароль root, имя БД, имя пользователя и его пароль (MYSQL_ROOT_PASSWORD, MYSQL_DATABASE, MYSQL_USER, MYSQL_PASSWORD).
<img width="1777" height="137" alt="image" src="https://github.com/user-attachments/assets/663a6ee1-e3ec-4fb2-adaf-d861eaed375f" />


#### 5.  Запустите контейнер wp_web так, чтобы:
   * он был подключён к сети wp_net;
   * порт 80 контейнера был опубликован на порт 8080 хоста;
   * каталог /wp/wp_data монтировался в /var/www/html/wp-content;
   * переменными были заданы адрес БД (WORDPRESS_DB_HOST — имя контейнера wp_db), имя БД, пользователь и пароль (WORDPRESS_DB_NAME, WORDPRESS_DB_USER, WORDPRESS_DB_PASSWORD), совпадающие с пунктом 4.
<img width="1772" height="161" alt="image" src="https://github.com/user-attachments/assets/cde02bf7-b3b4-4176-a3a3-dd6cb4cdbae5" />

   
#### 6.  Убедитесь, что контейнеры запущены (docker ps), при проблемах — прочитайте логи (docker logs). Выведите статистику ресурсов (docker stats --no-stream).

#### 7.  Проверьте сайт с ВМ (curl -I http://localhost:8080) и из браузера на основном компьютере (http://127.0.0.1:8080). Пройдите первоначальную настройку WordPress и создайте одну запись.
<img width="827" height="517" alt="image" src="https://github.com/user-attachments/assets/6e66a32b-9b39-4e05-859e-b49fdab05a6a" />

ссылка на запись: http://127.0.0.1:8080/?p=5

#### Блок Б. Пересоздание с ограничениями и файлами конфигурации

#### 1.  Сделайте снимок состояния ВМ.

#### 2.  Остановите и удалите оба контейнера по именам (docker rm -f wp_db wp_web). Каталоги /wp/... остаются на месте.
<img width="1052" height="277" alt="image" src="https://github.com/user-attachments/assets/8ae0fe11-2a62-4f40-864c-333f0676c073" />

<img width="1012" height="245" alt="image" src="https://github.com/user-attachments/assets/16b375ea-9acb-4fd9-bdd9-118476ae17c2" />


#### 3.  Создайте файлы db.env и wp.env с переменными (одна строка — одна переменная, без кавычек) и ограничьте права: chmod 600.


#### 4.  Запустите контейнеры заново с теми же сетью и монтированиями, но параметры передавайте через --env-file, а ресурсы ограничьте: для БД --memory=512m --cpus=0.5, для WordPress --memory=512m --cpus=0.5.

#### 5.  Проверьте, что сайт открылся, а запись, созданная в Блоке А, сохранилась. Проверьте ограничения (docker inspect или docker stats).
<img width="752" height="478" alt="image" src="https://github.com/user-attachments/assets/022d2cae-bdb9-4802-935e-7c8646077ecb" />



## **Доработка скрипта инвентаризации**

### **Часть 6. Раздел «Docker» в скрипте инвентаризации**

#### Запуск скрипта в среде без Docker (снимок ВМ до начала выполнения части 1):
<img width="1167" height="305" alt="image" src="https://github.com/user-attachments/assets/ab159734-7ba3-46ce-9ff6-56d882449831" />

#### Запуск скрипта с запущенными контейнерами из части 5:
<img width="1117" height="460" alt="image" src="https://github.com/user-attachments/assets/309b4196-7ef8-49a1-a8cb-3b7131e98815" />


#### Запуск скрипта, когда Docker остановлен:
<img width="948" height="196" alt="image" src="https://github.com/user-attachments/assets/7a464e9b-dd3e-479f-b443-df41ac1bef46" />

<img width="768" height="160" alt="image" src="https://github.com/user-attachments/assets/f1c6cb34-5b21-40fe-9f3e-88e79b54094e" />

*временные файлы удалены*



### **Вопросы и задания**

#### 1.  Чем контейнер отличается от виртуальной машины? Какие механизмы ядра Linux обеспечивают изоляцию контейнера?
#### 2.  Чем образ отличается от контейнера? Что происходит с данными в контейнере при его удалении? Почему nano не появился в исходном образе ubuntu, когда вы установили его в контейнере?
#### 3.  Что делает docker commit и что показывает docker diff? Какой слой контейнера попадает в новый образ, а что в образ не попадает?
#### 4.  Чем образ, созданный через commit, хуже образа из Dockerfile? Назовите не менее трёх причин и скажите, в каких случаях commit всё же уместен.
#### 5.  Был ли контейнер MySQL доступен из внешней сети? Почему?
#### 6.  Почему сайт после пересоздания контейнеров в Блоке Б остался доступным и с теми же данными?
#### 7.  Как в Docker автоматически запускать контейнеры при старте системы без docker-compose?
#### 8.  Как поставить конкретную версию образа и почему тег latest нежелателен в учебных и производственных конфигурациях?
#### 9.  Как в Linux посмотреть строку запуска процесса (команду и её ключи), в том числе процесса контейнера?
#### 10.  В чём преимущество передачи параметров через файл (--env-file) по сравнению с ключами -e в командной строке?
#### 11.  Чем опасна команда docker rm -f $(docker ps -aq)? Зачем в однострочнике нужен запрос подтверждения и что происходит с данными в bind mount после такой очистки?
#### 12.  Как ваш скрипт определяет, что Docker установлен и работает? Что покажет скрипт, если служба остановлена?
