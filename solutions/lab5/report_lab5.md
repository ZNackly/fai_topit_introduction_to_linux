# Практическая работа №5
## Основы контейнеризации в Linux: Docker

**Студент:** Сафин Даниил Рустемович

**Университет:** ИТМО, факультет прикладной информатики

**Дата:** 06.12.2026

---

## Цель работы

Получить практические навыки работы с Docker: установить Docker Engine, запускать контейнеры и управлять ими, понять различие образа и контейнера, собрать собственный образ из Dockerfile, подключить к контейнерам хранилище и сеть, развернуть связку WordPress + MySQL; доработать скрипт инвентаризации до версии v5, чтобы он обнаруживал Docker и описывал его состояние.

**Стенд:** ВМ Debian 13 (VirtualBox, имя хоста `Debian23`), доступ в интернет через NAT, проброс портов `127.0.0.1:2221 → 22` (SSH) и `127.0.0.1:8080 → 8080` (сайт WordPress). Все команды выполняются от root или через `sudo`.

---

## Часть 1. Установка и проверка Docker

**1.1. Снимок состояния ВМ**
Перед началом работы сделан снимок состояния ВМ (откат к нему нужен для проверки скрипта «без Docker» в Части 6).


![Часть 1: снимок ВМ](https://github.com/user-attachments/assets/8ad5e40e-a792-4a19-8d87-fc4fa31502da)

**1.2. Проброс портов и подключение по SSH**


![Часть 1: проброс портов](https://github.com/user-attachments/assets/80908b1e-0ce2-47a3-9fa8-9cd70c686278)



![Часть 1: SSH](https://github.com/user-attachments/assets/c5c9b5e6-10b7-4f97-9bdc-6d4fd12b3901)




**1.3. Тестовый контейнер hello-world**
Команда `docker run hello-world`: контейнер запустился, выведено приветствие «Hello from Docker!» и сообщение о том, что установка работает правильно (при запуске дважды в списке контейнеров появились два остановленных контейнера hello-world со случайными именами `vigorous_vaughan` и `optimistic_shockley`).

![Часть 1: hello-world](images/part1_hello.jpg)

Шаги, которые выполнил Docker (по тексту вывода hello-world):
1. Клиент `docker` обратился к демону `dockerd` через сокет `/var/run/docker.sock`.
2. Демон не нашёл образ `hello-world:latest` локально и скачал его из реестра Docker Hub (`docker pull`).
3. Из образа создан новый контейнер, запущена программа, которая печатает приветствие.
4. Демон передал вывод клиенту, клиент вывел его на экран; программа завершилась, и контейнер остановился (состояние `Exited`).

**1.6. Версии и сводная информация**
`docker version`: клиент и сервер — Docker Engine - Community версии **29.10.1**, API 1.57 (минимальная поддерживаемая 1.40), Go 1.27.4, сборка от 24 ноября 2026, ОС/архитектура linux/amd64.

![Часть 1: docker version](images/part1_version.jpg)

Фрагмент `docker system info`: плагины Buildx v0.39.1 и Compose v5.8.1; сервер — Containers: 1 (Stopped: 1), Images: 1, Server Version 29.10.1, Storage Driver `overlayfs` (driver-type `io.containerd.snapshotter.v1`), Logging Driver `json-file`.

![Часть 1: docker system info](images/part1_info.jpg)

| Параметр | Значение |
|---|---|
| Версия Docker Engine (Server Version) | 29.10.1 |
| Драйвер хранения (Storage Driver) | `overlayfs` (драйвер `io.containerd.snapshotter.v1`: в Docker 29 образы хранятся через containerd image store; в более старых версиях обычно `overlay2`) |
| Число образов | 1 (`hello-world`) |
| Число контейнеров | 1 (остановлен, Stopped: 1) |

**Вывод.** Docker Engine — это демон `dockerd` (с низкоуровневой средой `containerd`), клиент `docker` общается с ним по API через сокет `/var/run/docker.sock`. Доступ к этому сокету равнозначен правам root, поэтому в работе команды выполняются от root или через `sudo`, а пользователь не добавляется в группу `docker`.

---

## Часть 2. Первые контейнеры

**2.1. Образы nginx и ubuntu**
Образы скачаны командами `docker pull nginx` и `docker pull ubuntu` (тег по умолчанию `latest`; в выводе — статус «Downloaded newer image» и дайджест образа).

![Часть 2: docker pull nginx](images/part2_pull_nginx.jpg)
![Часть 2: docker pull ubuntu](images/part2_pull_ubuntu.jpg)

`docker images` (в Docker 29 вместо одного размера показываются два: DISK USAGE — место на диске, CONTENT SIZE — размер сжатого содержимого):

| Образ | ID | DISK USAGE | CONTENT SIZE |
|---|---|---|---|
| `hello-world:latest` | `1e4c05b897a7` | 25,9 кБ | 9,49 кБ |
| `nginx:latest` | `6a3df739b631` | 243 МБ | 66,8 МБ |
| `ubuntu:latest` | `a8417def3fc3` | 163 МБ | 45,9 МБ |

![Часть 2: docker images](images/part2_images.jpg)

**2.2. Жизненный цикл контейнера web1: created → running → exited**
Контейнер создан командой `docker create --name web1 nginx`, запущен `docker start web1`, остановлен `docker stop web1`.

Состояние **Created**: после `docker create --name web1 nginx` контейнер `web1` (ID `255bbd5bec27`) создан, но не запущен: `docker ps` пуст, `docker ps -a` показывает статус `Created` (рядом два остановленных контейнера hello-world).

![Часть 2: created](images/part2_created.jpg)

Состояния **running** и **exited**: после `docker start web1` в `docker ps` статус `Up 9 seconds`, порт `80/tcp`; после `docker stop web1` в `docker ps -a` статус `Exited (0) 5 seconds ago`.

![Часть 2: running и exited](images/part2_start_stop.jpg)

**2.3. Разные способы запуска**
- в фоне: `docker run -d --name web2 nginx`;
- интерактивно: `docker run -it --name u1 ubuntu bash` (выход — `exit`);
- одноразово: `docker run --rm ubuntu echo "Hello, Docker!"` (контейнер удаляется сразу после завершения);
- с ограничением ресурсов: `docker run -d --name web3 --memory=256m --cpus=0.5 nginx`.

Запуск `web2` в фоне (команда вывела полный ID контейнера):

![Часть 2: web2](images/part2_run_web2.jpg)

Интерактивный запуск `u1` (приглашение `root@0fc41f1ac7cb:/#` — внутри контейнера, выход `exit`):

![Часть 2: u1](images/part2_run_u1.jpg)

Одноразовый контейнер с `--rm` (выведено `Hello, Docker!`, контейнер удалился сразу после завершения):

![Часть 2: одноразовый контейнер](images/part2_run_echo.jpg)

Контейнер `web3` с ограничением ресурсов (`--memory=256m --cpus=0.5`):

![Часть 2: web3](images/part2_run_web3.jpg)

Проверка состояний всех контейнеров:

```bash
sudo docker ps -a
```

**2.4. Логи и процессы контейнера web2, PID на хосте и в контейнере**
`docker logs web2`: nginx/1.31.10 запущен (`ready for start up`, `start worker processes`).

![Часть 2: docker logs](images/part2_logs.jpg)

`docker top web2`: главный процесс `nginx: master process nginx -g daemon off;` — PID 5194 (родитель PPID 5171, процесс `containerd-shim`), рабочий процесс `nginx: worker process` — PID 5238 (запущен от пользователя `tss`).

![Часть 2: docker top](images/part2_top.jpg)

Проверка процесса nginx на хосте:

```bash
ps -ef | grep '[n]ginx'
```

`docker inspect -f '{{.State.Pid}}' web2` вывел **5194**:

![Часть 2: docker inspect Pid](images/part2_inspect_pid.jpg)

`grep NSpid /proc/5194/status` вывел `NSpid: 5194 1`: первое число — PID на хосте, второе — PID внутри контейнера.

![Часть 2: NSpid](images/part2_nspid.jpg)

Построение цепочки родительских процессов для nginx:

```bash
sudo pstree -sp 5194
```

| Что | Значение |
|---|---|
| PID главного процесса nginx (master process) по `docker top` и `ps` на хосте | 5194 (по `docker top`; `ps` — в выводе команды выше) |
| PID по `docker inspect -f '{{.State.Pid}}'` | 5194 (совпадает с `docker top`) |
| `NSpid` в `/proc/5194/status` | `5194  1` (PID на хосте и PID `1` внутри контейнера) |
| Цепочка родителей по `pstree -sp` | Точный вывод не сохранён; цепочку можно получить командой выше |

**Объяснение.** Контейнер — обычный процесс общего ядра, запущенный в собственных пространствах имён. У пространства имён PID своя нумерация: внутри контейнера главный процесс nginx имеет PID 1, а хост (корневое пространство имён) видит все процессы и нумерует их по-своему. Поэтому у одного и того же процесса два PID: хостовый и внутри контейнера; поле `NSpid` показывает оба. На хосте процесс виден потому, что контейнер не виртуальная машина: ядро одно, процесс контейнера — такой же процесс, как и остальные, и его можно найти в `ps` и `htop`. `docker top` показывает PID так, как их видит хост, поэтому они совпадают с `ps -ef`.

**2.5. Команды внутри работающего контейнера**
`docker exec web2 ls /` — корневой каталог файловой системы контейнера (`bin`, `boot`, `dev`, `docker-entrypoint.d`, `docker-entrypoint.sh`, `etc`, … `usr`, `var`).

![Часть 2: exec](images/part2_exec.jpg)

Открытие оболочки контейнера и проверка каталога:

```bash
sudo docker exec -it web2 bash
pwd
ls /
exit
```

**2.6. Статистика и свойства web3**
Просмотр статистики контейнеров:

```bash
sudo docker stats --no-stream
```

Получение IP-адреса и ограничений контейнера `web3`:

```bash
sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web3
sudo docker inspect -f 'Memory={{.HostConfig.Memory}} NanoCpus={{.HostConfig.NanoCpus}}' web3
```

| Свойство web3 | Значение |
|---|---|
| IP-адрес | Не сохранён в материалах; определяется командой `docker inspect` выше |
| Ограничение памяти (`Memory`) | `268435456` байт (256 МиБ) |
| Ограничение процессора (`NanoCpus`) | `500000000` (0,5 ядра) |

**2.7. Уборка**
Перед массовым удалением проверено, что команды выполняются на своей учебной ВМ (`hostname` = `Debian23`) и все контейнеры — свои.

Перед очисткой `docker ps -a` показал шесть контейнеров, все свои: `web3` и `web2` (запущены), `u1` и `web1` (остановлены), два остановленных `hello-world`. Команда `docker rm -f $(docker ps -aq)` вывела ID удалённых контейнеров.

![Часть 2: массовая очистка](images/part2_cleanup.jpg)

Повторный `docker ps -a` — список пуст:

![Часть 2: список пуст](images/part2_cleanup_empty.jpg)

**2.8. Однострочник с подтверждением**
Созданы несколько контейнеров (`docker run -d nginx`). Однострочник запрашивает ввод строки `I AM SURE` и только при точном совпадении удаляет все контейнеры; при любом другом вводе выводит `CANCELED`; при пустом списке контейнеров ошибки нет, потому что `xargs -r` не запускает `docker rm`, если аргументов нет:

```bash
read -rp "Type I AM SURE to delete all containers: " a; [ "$a" = "I AM SURE" ] && sudo docker ps -aq | xargs -r sudo docker rm -f || echo "CANCELED"
```

Создано два контейнера (`docker run -d nginx`, имена `wizardly_babbage` и `cranky_perlman`), оба в состоянии `Up`:

![Часть 2: два контейнера для проверки](images/part2_containers_created.jpg)

Проверка двух случаев: при вводе `e` выведено `CANCELED` и ничего не удалено; при вводе `I AM SURE` удалены оба контейнера (команда вывела их ID `53795aa34f17` и `ef3d84252de8`).

![Часть 2: однострочник, неверный и верный ввод](images/part2_oneliner.jpg)

Проверка однострочника при пустом списке контейнеров:

```bash
sudo docker ps -a
read -rp "Type I AM SURE to delete all containers: " a; [ "$a" = "I AM SURE" ] && sudo docker ps -aq | xargs -r sudo docker rm -f || echo "CANCELED"
sudo docker ps -a
```

**Чем `docker create` отличается от `docker run`:** `docker create` только создаёт контейнер (подготавливает слои и конфигурацию) в состоянии `Created`, процесс не запускается; `docker run` — это `docker create` + `docker start` (и, при необходимости, `docker pull`) за одну команду; в интерактивном режиме и без `-d` ещё и подключается к выводу контейнера.

---

## Часть 3. Образ и контейнер: commit и Dockerfile

**3.1. Установка nano в контейнере base**
Запущен контейнер `docker run -dit --name base ubuntu`, в нём выполнено `docker exec -it base bash`, затем `apt-get update && apt-get install -y nano` и `exit`.

Контейнер `base` запущен, выполнен вход (`root@92d20ee6f136:/#`) и начата установка nano.

![Часть 3: установка nano в base](images/part3_base_nano.jpg)

**3.2. `docker diff base`**
`docker diff base | head -20`: изменены (C) каталоги `/etc`, `/root`, `/var`, `/var/log`, `/var/lib/apt/lists`, файлы журналов apt и `dpkg.log`; добавлены (A) `/etc/alternatives/editor`, `/etc/alternatives/pico`, `/etc/nanorc` (конфигурация nano), `/root/.bash_history`, `/var/log/apt/term.log`, `/var/lib/apt/lists/auxfiles`.

![Часть 3: docker diff](images/part3_diff.jpg)

Поиск файлов nano в списке изменений контейнера:

```bash
sudo docker diff base | grep nano
```

Значение букв в выводе `docker diff`: **A** (added) — файл или каталог добавлен в контейнере; **C** (changed) — изменён относительно образа; **D** (deleted) — удалён.

**3.3. Проверка nano в исходном образе**
`docker run --rm ubuntu which nano` не вывел ничего: nano в исходном образе нет (на скриншоте следующего пункта эта команда видна первой строкой).

Образ `ubuntu` не изменился: все изменения контейнера записываются только в его собственный тонкий изменяемый слой, слои образа доступны только для чтения. Новый контейнер из исходного образа получает «чистый» образ без nano.

**3.4. Образ через `docker commit`**
Выполнено `docker commit base my_ubuntu_nano`.

`docker commit base my_ubuntu_nano` создал образ `my_ubuntu_nano:latest` (ID `300810a4ecdc`); `docker images`: 238 МБ (DISK USAGE) и 74,8 МБ (CONTENT SIZE), для сравнения `ubuntu:latest` — 163 МБ и 45,9 МБ.

![Часть 3: commit и docker images](images/part3_commit.jpg)

`docker image history my_ubuntu_nano`: новый верхний слой `300810a4ecdc` (создан командой `/bin/bash`, размер 46,5 МБ) лежит поверх слоёв исходного образа `ubuntu`.

![Часть 3: history образа из commit](images/part3_history_commit.jpg)

**3.5. Проверка nano в образе из commit**
`docker run --rm my_ubuntu_nano which nano` вывел `/usr/bin/nano`: в образе из commit nano есть (скриншот — в пункте 3.6).

**3.6. Удаление контейнера base**
Контейнер удалён (`docker rm -f base`) и из `my_ubuntu_nano` запущен новый.

На скриншоте: проверка `which nano` в `my_ubuntu_nano` (`/usr/bin/nano`), удаление контейнера `docker rm -f base` и повторный запуск — nano на месте.

![Часть 3: base удалён, nano остался](images/part3_base_removed.jpg)

Nano остался, потому что `docker commit` сохранил изменяемый слой контейнера как новый слой образа `my_ubuntu_nano`. Образ существует независимо от контейнера, из которого он создан, поэтому удаление контейнера на него не влияет.

**3.7. Dockerfile**
В отдельном пустом каталоге создан файл `Dockerfile` (базовый образ `ubuntu:24.04`, nano и iputils-ping — одной инструкцией `RUN`, команда по умолчанию `/bin/bash`):

```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y nano iputils-ping && rm -rf /var/lib/apt/lists/*
CMD ["/bin/bash"]
```

Создан каталог `~/my_ubuntu_build` и в нём файл `Dockerfile` (редактор nano):

![Часть 3: каталог и Dockerfile](images/part3_dockerfile.jpg)

Содержимое файла в редакторе (длинная строка `RUN` не поместилась на экран и обрезана):

![Часть 3: содержимое Dockerfile](images/part3_dockerfile_content.jpg)

**3.8. Сборка образа**
`docker build -t my-ubuntu:1.0 .` (точка — контекст сборки, выполняется в каталоге с Dockerfile).

Сборка завершилась успешно (6 из 6 шагов, 13,8 с): базовый образ `ubuntu:24.04` загружен и распакован, инструкция `RUN apt-get update && apt-get install -y nano iputils-ping …` выполнена за 7,9 с, образ экспортирован.

![Часть 3: docker build](images/part3_build.jpg)

Проверка образа: `docker run --rm my-ubuntu:1.0 which nano ping` вывел `/usr/bin/nano` и `/usr/bin/ping` — обе программы установлены.

![Часть 3: проверка nano и ping](images/part3_check_my_ubuntu.jpg)

**3.9. Сравнение образов**
`docker image history` для обоих образов:

![Часть 3: history обоих образов](images/part3_compare.jpg)

Сравнение размеров двух созданных образов:

```bash
sudo docker images | grep -E 'my_ubuntu_nano|my-ubuntu'
```

| | `my_ubuntu_nano` (commit) | `my-ubuntu:1.0` (Dockerfile) |
|---|---|---|
| Размер | 238 МБ (DISK USAGE), 74,8 МБ (CONTENT SIZE); верхний слой — 46,5 МБ | Точный размер не сохранён; его показывает команда `docker images` выше |
| Установлено | nano | nano и ping (iputils-ping) |
| Слои и их происхождение | верхний слой создан командой `commit`, происхождение шагов неизвестно | в `docker image history` виден каждый шаг (`FROM`, `RUN`, `CMD`) |
| Кеш apt | остался в образе (`/var/lib/apt/lists`) | удалён в той же инструкции `RUN` |

Как понять, как образ был получен: у образа из `commit` в истории один верхний слой с командой `/bin/bash` (46,5 МБ) без комментария и без видимых инструкций установки; у образа из Dockerfile в истории видна каждая инструкция: `RUN /bin/sh -c apt-get update && apt-get ins…` (2,45 МБ, комментарий `buildkit.dockerfile.v0`) и `CMD ["/bin/bash"]` (0 Б), а ниже — слои базового образа `ubuntu:24.04`; такой образ можно пересобрать из того же файла.

Размеры образов нельзя сравнивать «в лоб»: `my_ubuntu_nano` собран на базе `ubuntu:latest` (в истории — слои rockcraft), а `my-ubuntu:1.0` — на `ubuntu:24.04`. Но видно главное: в образе из commit добавленный слой (46,5 МБ) намного больше слоя из Dockerfile (2,45 МБ), потому что в него попали кеши apt (`/var/lib/apt/lists`), журналы и `/root/.bash_history` (см. `docker diff`), а в Dockerfile кеш удалён в той же инструкции `RUN`.

**3.10. Уборка**
Удалены образ `my_ubuntu_nano` (`docker rmi`) и созданные в этой части контейнеры. Образ `my-ubuntu:1.0` оставлен для Части 4.

Образ `my_ubuntu_nano` удалён (`Untagged` и `Deleted`). Контейнеров не осталось, поэтому `docker rm -f $(docker ps -aq)` вывела штатное сообщение `docker 'rm' requires at least 1 argument` — именно поэтому в однострочнике из Части 2 используется `xargs -r`.

![Часть 3: уборка](images/part3_cleanup.jpg)

**Слой образа и изменяемый слой контейнера:** слои образа неизменяемы и общие для всех контейнеров этого образа; контейнер получает поверх них свой тонкий слой для записи. Он живёт вместе с контейнером и пропадает при его удалении, если не сохранён через `commit`.

**Недостатки образа из commit** (подробнее — в ответе на вопрос 4): невоспроизводимость, лишнее содержимое (кеши, история, пароли), больший размер, нет данных из томов.

---

## Часть 4. Данные и сеть

**4.1. Bind mount**
Создан каталог `/tmp/realdir` с файлом, запущен контейнер: `docker run -d --name d1 -v /tmp/realdir:/app ubuntu sleep infinity`. Файл виден внутри (`docker exec d1 ls /app`); файл, созданный внутри контейнера, виден на хосте.

Создан `/tmp/realdir` с файлом `host.txt`, запущен контейнер `d1`; `docker exec d1 ls /app` показал `host.txt`; созданный внутри контейнера `from_container.txt` виден на хосте (`ls /tmp/realdir`: `from_container.txt host.txt`).

![Часть 4: bind mount](images/part4_bind.jpg)

**4.2. Именованный том**
Создан том `my_data`, контейнер `d2` запущен с `-v my_data:/data`, в томе создан файл `vol_file.txt`. После удаления `d2` создан новый контейнер `d3` с тем же томом; файл сохранился.

Создание тома, подключение к контейнеру `d2`, создание файла и удаление контейнера:

```bash
sudo docker volume create my_data
sudo docker run -d --name d2 -v my_data:/data ubuntu sleep infinity
sudo docker exec d2 touch /data/vol_file.txt
sudo docker rm -f d2
```

![Часть 4: создание именованного тома и запись файла](images/part4_volume_create.jpg)

Проверка сохранности файла в новом контейнере `d3`, а также просмотр тома и его расположения на хосте:

```bash
sudo docker run -d --name d3 -v my_data:/data ubuntu sleep infinity
sudo docker exec d3 ls /data
sudo docker volume ls
sudo docker volume inspect my_data
```

В новом контейнере `d3` снова виден `vol_file.txt`. Точка монтирования тома на хосте — `/var/lib/docker/volumes/my_data/_data`.

![Часть 4: файл сохранился после пересоздания контейнера](images/part4_volume_persist.jpg)

**4.3. Копирование `docker cp`**
Файл скопирован с хоста в контейнер `d1`, затем обратно на хост:

```bash
echo "test copy" > /tmp/test.txt
sudo docker cp /tmp/test.txt d1:/app/test.txt
sudo docker cp d1:/app/test.txt /tmp/test_back.txt
cat /tmp/test_back.txt
```

В результате `cat /tmp/test_back.txt` вывел `test copy`, то есть содержимое файла сохранилось при копировании в обе стороны.

![Часть 4: копирование файла с помощью docker cp](images/part4_docker_cp.jpg)

**4.4. Публикация порта**
Запущен контейнер nginx с публикацией порта 80 контейнера на порт 8080 хоста:

```bash
sudo docker run -d --name web -p 8080:80 nginx
curl -I http://localhost:8080
ss -ltnp | grep 8080
```

`curl -I` вернул `HTTP/1.1 200 OK`, а `ss` показал, что порт `8080` слушает соединения. После проверки контейнер удалён:

```bash
sudo docker rm -f web
```

![Часть 4: проверка опубликованного порта nginx](images/part4_port.jpg)

**4.5. Пользовательская сеть**
Создана сеть `my_network`, в ней запущены контейнеры `u1` и `u2` из образа `my-ubuntu:1.0`. Связь проверена по имени контейнера: `u1` успешно отправил два ping-запроса к `u2`.

Команды создания сети, запуска контейнеров и проверки связи:

```bash
sudo docker network create my_network
sudo docker run -dit --name u1 --network my_network my-ubuntu:1.0
sudo docker run -dit --name u2 --network my_network my-ubuntu:1.0
sudo docker exec u1 ping -c 2 u2
sudo docker network ls
sudo docker network inspect my_network
```

На скриншоте видны успешные ответы `ping` от `u2.my_network` и созданная сеть `my_network`.

![Часть 4: проверка связи контейнеров в пользовательской сети](images/part4_network.jpg)

**4.6. Уборка (по именам, а не массовой командой)**
Удалены контейнеры `d1`, `d3`, `u1`, `u2`, именованный том `my_data` и сеть `my_network`:

```bash
sudo docker rm -f d1 d3 u1 u2
sudo docker volume rm my_data
sudo docker network rm my_network
```

![Часть 4: удаление контейнеров, тома и сети](images/part4_cleanup.jpg)

**Разница между bind mount и именованным томом:** bind mount подключает конкретный каталог хоста по пути, который выбираете вы; удобен для прямого доступа и резервного копирования, но зависит от структуры каталогов хоста. Именованный том создаёт и хранит Docker (`/var/lib/docker/volumes/`); он не привязан к путям хоста и лучше переносится. И в том, и в другом случае данные переживают удаление контейнера.

---

## Часть 5. Практика: WordPress и MySQL

Образы: `mysql:8.0` и `wordpress:6.8-php8.3-apache` (теги проверены на Docker Hub; при отсутствии тега взят ближайший с php 8.3).

### Блок А. Запуск с параметрами в командной строке

**А.1–А.3. Образы, сеть и каталоги**
```bash
sudo docker pull mysql:8.0
sudo docker pull wordpress:6.8-php8.3-apache
sudo docker network create wp_net
sudo mkdir -p /wp/db_data /wp/wp_data
```

Проверка образов, сети и каталогов после подготовки:

```bash
sudo docker images
sudo docker network ls
ls -ld /wp/db_data /wp/wp_data
```

![Часть 5: создание сети wp_net и каталогов для данных](images/part5_network_dirs.jpg)

**А.4. Контейнер базы данных**
```bash
sudo docker run -d --name wp_db \
  --network wp_net \
  -v /wp/db_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=wppass \
  mysql:8.0
```

![Часть 5: запуск контейнера wp_db с переменными MYSQL](images/part5_wp_db_run.jpg)

**А.5. Контейнер WordPress**
```bash
sudo docker run -d --name wp_web \
  --network wp_net \
  -p 8080:80 \
  -v /wp/wp_data:/var/www/html/wp-content \
  -e WORDPRESS_DB_HOST=wp_db \
  -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=wppass \
  wordpress:6.8-php8.3-apache
```

Проверка создания и запуска обоих контейнеров:

```bash
sudo docker ps -a --filter name=wp_db
sudo docker ps -a --filter name=wp_web
```

**Смысл ключей в командах запуска:**

| Ключ | Назначение |
|---|---|
| `-d` | запуск в фоновом режиме |
| `--name wp_db` / `wp_web` | имя контейнера; по имени `wp_db` WordPress находит базу данных |
| `--network wp_net` | подключение к пользовательской сети, где работает встроенный DNS (контейнеры обращаются друг к другу по имени) |
| `-v /wp/db_data:/var/lib/mysql` | bind mount: каталог хоста `/wp/db_data` монтируется в каталог данных MySQL, чтобы база пережила удаление контейнера |
| `-v /wp/wp_data:/var/www/html/wp-content` | bind mount для `wp-content` (темы, плагины, загрузки) |
| `-p 8080:80` | публикация порта: порт 80 контейнера доступен на порту 8080 хоста (слева хост, справа контейнер) |
| `-e MYSQL_ROOT_PASSWORD` | пароль пользователя root в MySQL |
| `-e MYSQL_DATABASE` | имя базы, которую создаст образ при первом запуске |
| `-e MYSQL_USER`, `-e MYSQL_PASSWORD` | пользователь БД и его пароль |
| `-e WORDPRESS_DB_HOST=wp_db` | адрес БД — имя контейнера |
| `-e WORDPRESS_DB_NAME`, `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD` | имя БД, пользователь и пароль; совпадают со значениями `MYSQL_*` |

**А.6. Проверка запуска и статистика**
Проверка работающих контейнеров и журналов MySQL:

```bash
sudo docker ps
sudo docker logs --tail 20 wp_db
```

Просмотр статистики двух контейнеров:

```bash
sudo docker stats --no-stream wp_db wp_web
```

**А.7. Проверка сайта**
Проверка HTTP-ответа сайта WordPress:

```bash
curl -I http://localhost:8080
```

Проверка `curl -I` на первом запуске вернула `HTTP/1.1 302 Found` с перенаправлением на `/wp-admin/install.php`. Это подтверждает, что веб-сервер отвечает и WordPress предлагает пройти первоначальную настройку.

![Часть 5: работа контейнеров и HTTP-ответ WordPress до первоначальной настройки](images/part5_ps_curl_initial.jpg)

Первоначальная установка WordPress завершена через браузер. На странице подтверждения отображается созданный пользователь `dsafin`.

![Часть 5: WordPress установлен](images/part5_install_complete.jpg)

После установки создана и опубликована запись «Привет, мир!». Она отображается в административном списке записей и на главной странице сайта.

![Часть 5: опубликованная запись в административной панели](images/part5_posts_admin.jpg)

![Часть 5: опубликованная запись на сайте](images/part5_posts_frontend.jpg)

Дополнительно опубликованные записи проверены через REST API WordPress:

```bash
curl -s "http://localhost:8080/wp-json/wp/v2/posts?per_page=5"
```

### Блок Б. Пересоздание с ограничениями и файлами конфигурации

**Б.1. Снимок ВМ**
Снимок создаётся в VirtualBox на основном компьютере, а не внутри Debian. Если используется командная строка VirtualBox, имя ВМ сначала можно посмотреть, затем создать снимок:

```bash
VBoxManage list vms
VBoxManage snapshot "<имя ВМ из списка>" take "before-lab5-block-B"
```

**Б.2. Удаление контейнеров по именам**
`sudo docker rm -f wp_db wp_web` (каталоги `/wp/...` остаются).

Удаление контейнеров и проверка, что каталоги с данными остались на хосте:

```bash
sudo docker rm -f wp_db wp_web
sudo docker ps -a
ls -la /wp/db_data /wp/wp_data
```

**Б.3. Файлы db.env и wp.env**
Учебные значения совпадают с блоком А. Права ограничены командой `chmod 600 ~/db.env ~/wp.env`.

`db.env`:
```
MYSQL_ROOT_PASSWORD=rootpass
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=wppass
```

![Часть 5: содержимое файла db.env](images/part5_db_env.jpg)

`wp.env`:
```
WORDPRESS_DB_HOST=wp_db
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=wppass
```

![Часть 5: содержимое файла wp.env](images/part5_wp_env.jpg)

Проверка содержимого env-файлов и прав доступа:

```bash
cat ~/db.env ~/wp.env
chmod 600 ~/db.env ~/wp.env
ls -l ~/db.env ~/wp.env
```

На скриншоте у обоих файлов права `-rw-------` (600).

![Часть 5: права доступа к db.env и wp.env](images/part5_env_permissions.jpg)

**Б.4. Запуск через `--env-file` с ограничением ресурсов**
```bash
sudo docker run -d --name wp_db --network wp_net \
  --env-file ~/db.env \
  --memory=512m --cpus=0.5 \
  -v /wp/db_data:/var/lib/mysql \
  mysql:8.0

sudo docker run -d --name wp_web --network wp_net \
  --env-file ~/wp.env \
  --memory=512m --cpus=0.5 \
  -p 8080:80 \
  -v /wp/wp_data:/var/www/html/wp-content \
  wordpress:6.8-php8.3-apache
```

На скриншоте показан повторный запуск обоих контейнеров через `--env-file` с ограничениями `--memory=512m` и `--cpus=0.5`.

![Часть 5: повторный запуск wp_db и wp_web через env-файлы](images/part5_envfile_run.jpg)

После запуска проверяется состояние контейнеров и доступность сайта.

**Б.5. Проверка**
Проверка контейнеров и HTTP-ответа после пересоздания:

```bash
sudo docker ps
curl -I http://localhost:8080
```

Проверка, что ранее созданная запись осталась доступна после пересоздания контейнеров через REST API (само отображение сайта проверяется в браузере):

```bash
curl -s "http://localhost:8080/wp-json/wp/v2/posts?per_page=5"
```

Проверка ограничений памяти и процессора для обоих контейнеров:

```bash
sudo docker inspect -f '{{.Name}} Memory={{.HostConfig.Memory}} NanoCpus={{.HostConfig.NanoCpus}}' wp_db wp_web
sudo docker inspect wp_db | grep -i memory
```

Статистика показывает, что оба контейнера запущены с лимитом 512 MiB. В выводе `docker inspect` для `wp_db` значение `Memory` равно `536870912` байт (512 MiB).

![Часть 5: статистика контейнеров wp_web и wp_db](images/part5_docker_stats.jpg)

![Часть 5: проверка лимита памяти контейнера wp_db](images/part5_inspect_memory.jpg)

**Вывод.** Данные базы и содержимое `wp-content` лежат на хосте в `/wp`, а не в контейнерах, поэтому после удаления и повторного создания контейнеров сайт открывается с теми же данными. Контейнер БД порт наружу не публиковал, поэтому он недоступен из внешней сети (см. вопрос 5).

---

## Часть 6. Раздел «Docker» в скрипте инвентаризации

Скрипт `script_passport_v5.sh` получен копированием `script_passport_v4.sh` и расширением без переписывания с нуля. Сохранены архитектура (сбор данных → отчёт → лог) и функции `check_privileges`, `check_tool`, `write_section`, `log_run`, `usage`, `die`, `cleanup`. В отчёт добавлен раздел «Docker»:
1. Если команды `docker` нет — строка «Docker не установлен», скрипт продолжает работу и завершается с нулевым кодом.
2. Если Docker установлен, проверяется служба (`systemctl is-active docker`); если она не запущена — «Docker установлен, служба не запущена», остальные пункты пропускаются.
3. Версии клиента и сервера (`docker version --format`).
4. Образы: репозиторий, тег, ID, размер (`docker images --format`).
5. Запущенные контейнеры: ID, имя, образ, статус, порты (`docker ps --format`); если их нет — «Запущенных контейнеров нет».

В лог записывается версия формата отчёта **v5**.

**6.1. Код скрипта **

```bash
#!/bin/bash

REPORT_FILE="PASSPORT/inventory.txt"
LOG_FILE="PASSPORT/log/report.log"
TMP_DIR=""

usage() {
    echo "Usage: $0 [output_file]"
    exit 0
}

die() {
    echo "ERROR: $1" >&2
    exit 1
}

check_privileges() {
    if [ "$EUID" -ne 0 ]; then
        die "This script must be run as root (use sudo)."
    fi
}

check_tool() {
    if ! command -v "$1" >/dev/null 2>&1; then
        die "Required tool '$1' is not installed."
    fi
}

write_section() {
    echo "" >> "$REPORT_FILE"
    echo "=== $1 ===" >> "$REPORT_FILE"
}

log_run() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> "$LOG_FILE"
}

cleanup() {
    if [ -n "$TMP_DIR" ] && [ -d "$TMP_DIR" ]; then
        rm -rf "$TMP_DIR"
    fi
}

if [ "$#" -gt 1 ]; then
    die "Too many arguments."
fi

if [ "$#" -eq 1 ]; then
    if [ "$1" = "-h" ] || [ "$1" = "--help" ]; then
        usage
    fi
    REPORT_FILE="$1"
    LOG_FILE="$(dirname "$REPORT_FILE")/log/report.log"
fi

check_privileges
check_tool "hostname"
check_tool "uname"
check_tool "date"
check_tool "lsblk"
check_tool "df"
check_tool "systemctl"
check_tool "mktemp"
check_tool "mkdir"
check_tool "rm"
check_tool "cat"

REPORT_DIR="$(dirname "$REPORT_FILE")"
LOG_DIR="$(dirname "$LOG_FILE")"
mkdir -p "$REPORT_DIR" "$LOG_DIR" "$REPORT_DIR/tmp" || die "Cannot create report directories."

TMP_DIR="$(mktemp -d "$REPORT_DIR/tmp/run.XXXXXX")" || die "Cannot create temporary directory."
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

log_run "Started collecting system passport (format v5)"

# Собираем данные системы во временные файлы.
{
    echo "Hostname: $(hostname)"
    echo "Kernel: $(uname -r)"
} > "$TMP_DIR/system.txt"

lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS > "$TMP_DIR/disks.txt" 2>&1

# Собираем данные LVM, если он используется.
if command -v pvs >/dev/null 2>&1; then
    PVS_LIST="$(pvs --noheadings -o pv_name 2>/dev/null)"
    if [ -n "$PVS_LIST" ]; then
        {
            echo "--- PVS ---"
            pvs
            echo "--- VGS ---"
            vgs
            echo "--- LVS ---"
            lvs
        } > "$TMP_DIR/lvm.txt" 2>&1
    else
        echo "LVM is not used" > "$TMP_DIR/lvm.txt"
    fi
else
    echo "LVM is not used (lvm2 is not installed)" > "$TMP_DIR/lvm.txt"
fi

# Проверяем Docker и собираем его данные.
if ! command -v docker >/dev/null 2>&1; then
    echo "Docker не установлен" > "$TMP_DIR/docker.txt"
else
    DOCKER_STATE="$(systemctl is-active docker 2>/dev/null)"

    if [ "$DOCKER_STATE" != "active" ]; then
        echo "Docker установлен, служба не запущена" > "$TMP_DIR/docker.txt"
    else
        {
            echo "Client version: $(docker version --format '{{.Client.Version}}' 2>/dev/null)"
            echo "Server version: $(docker version --format '{{.Server.Version}}' 2>/dev/null)"
            echo
            echo "--- IMAGES ---"
            docker images --format '{{.Repository}} {{.Tag}} {{.ID}} {{.Size}}'
            echo
            echo "--- CONTAINERS ---"

            if [ -z "$(docker ps -q 2>/dev/null)" ]; then
                echo "Запущенных контейнеров нет"
            else
                docker ps --format '{{.ID}} {{.Names}} {{.Image}} {{.Status}} {{.Ports}}'
            fi
        } > "$TMP_DIR/docker.txt" 2>&1
    fi
fi

df -hT > "$TMP_DIR/filesystems.txt" 2>&1

# Формируем итоговый отчёт.
{
    echo "System Passport v5"
    echo "Generated at: $(date)"
} > "$REPORT_FILE"

write_section "SYSTEM INFO"
cat "$TMP_DIR/system.txt" >> "$REPORT_FILE"

write_section "DISKS"
cat "$TMP_DIR/disks.txt" >> "$REPORT_FILE"

write_section "LVM"
cat "$TMP_DIR/lvm.txt" >> "$REPORT_FILE"

write_section "DOCKER"
cat "$TMP_DIR/docker.txt" >> "$REPORT_FILE"

write_section "FILESYSTEMS"
cat "$TMP_DIR/filesystems.txt" >> "$REPORT_FILE"

log_run "Finished collecting system passport (format v5)"

echo "Done. Report saved to: $REPORT_FILE"
echo "Log saved to: $LOG_FILE"


```

**6.2. Состояние 1: Docker работает с контейнерами (после Части 5)**
Запуск скрипта и проверка кода завершения. Сформированный отчёт затем проверяется в файле, который задан в самом скрипте:

```bash
sudo ./script_passport_v5.sh
echo $?
cat PASSPORT/inventory.txt
```

В сформированном отчёте указаны система `Debian23`, версия ядра, сведения о дисках, файловых системах, LVM и Docker. В разделе Docker отображаются версии клиента и сервера `29.10.1`, список образов и два работающих контейнера `wp_web` и `wp_db`.

![Часть 6: отчёт script_passport_v5 — система и диски](images/part6_passport_system_disks.jpg)

![Часть 6: отчёт script_passport_v5 — файловые системы](images/part6_passport_filesystems.jpg)

![Часть 6: отчёт script_passport_v5 — LVM и Docker](images/part6_passport_lvm_docker.jpg)

Детальный фрагмент раздела Docker: версии клиента и сервера, образы и работающие контейнеры.

![Часть 6: подробный фрагмент раздела Docker](images/part6_passport_docker_detail.jpg)

**6.3. Состояние 2: служба остановлена**
Служба остановлена командой `systemctl stop docker docker.socket`.

Проверка скрипта при остановленной службе Docker:

```bash
sudo systemctl stop docker docker.socket
sudo ./script_passport_v5.sh
echo $?
sudo systemctl start docker docker.socket
```

После проверки служба запущена снова (`systemctl start docker`).

**6.4. Состояние 3: Docker не установлен**
Для проверки выполнен откат к снимку ВМ из Части 1 (до установки Docker).

Проверка скрипта на ВМ без установленного Docker (после отката снимка):

```bash
sudo ./script_passport_v5.sh
echo $?
```

**6.5. Лог и временные файлы**
Проверка записей в логе и очистки временного каталога:

```bash
sudo cat PASSPORT/log/report.log
sudo ls -la PASSPORT/tmp
```

**6.6. Запуск без прав**
Запуск скрипта от обычного пользователя без `sudo`:

```bash
./script_passport_v5.sh
echo $?
```

---

## Ответы на вопросы

**1. Чем контейнер отличается от виртуальной машины? Какие механизмы ядра Linux обеспечивают изоляцию контейнера?**
Виртуальная машина эмулирует аппаратуру и запускает собственное ядро и полную гостевую ОС; контейнер использует ядро хоста и представляет собой изолированный процесс (или группу процессов) с собственной файловой системой. Поэтому контейнер запускается за секунды, занимает мало места и ресурсов, но изоляция слабее (общее ядро), а образ привязан к ядру и архитектуре хоста (Linux-контейнер не запустить на другом ядре). Изоляцию обеспечивают: **пространства имён (namespaces)** — ограничивают то, что процесс «видит» (процессы PID, сеть, точки монтирования, имена хоста, пользователей, IPC); **контрольные группы (cgroups)** — ограничивают ресурсы (процессор, память, ввод-вывод); **слоистая файловая система** (например, OverlayFS) — собирает образ из слоёв и добавляет изменяемый слой контейнера.

**2. Чем образ отличается от контейнера? Что происходит с данными в контейнере при его удалении? Почему nano не появился в исходном образе ubuntu?**
Образ — неизменяемый шаблон: набор слоёв только для чтения (файловая система приложения и его зависимости), идентифицируется репозиторием и тегом. Контейнер — запущенный (или остановленный) экземпляр образа: слои образа плюс собственный тонкий изменяемый слой для записи; из одного образа можно запустить сколько угодно независимых контейнеров. При удалении контейнера его изменяемый слой удаляется, а вместе с ним пропадают все изменения внутри контейнера; данные во внешнем хранилище (bind mount, именованные тома) остаются. Nano не появился в исходном образе `ubuntu`, потому что установка выполнялась в изменяемом слое контейнера `base`: слои образа доступны только для чтения, поэтому образ остался прежним, и новый контейнер из `ubuntu` nano не содержит (`docker run --rm ubuntu which nano` ничего не выводит).

**3. Что делает `docker commit` и что показывает `docker diff`? Какой слой контейнера попадает в новый образ, а что — нет?**
`docker commit` фиксирует изменяемый слой работающего или остановленного контейнера как новый слой образа: получается «фотография» состояния контейнера. `docker diff` показывает, какие файлы контейнер добавил (A), изменил (C) или удалил (D) относительно образа. В новый образ попадает изменяемый (верхний) слой контейнера поверх слоёв исходного образа. Не попадает содержимое смонтированных томов и каталогов (bind mount и именованных томов): оно хранится вне контейнера.

**4. Чем образ, созданный через commit, хуже образа из Dockerfile? Назовите не менее трёх причин и скажите, в каких случаях commit всё же уместен.**
- *Невоспроизводимость:* неизвестно, из каких шагов получился образ, и их нельзя повторить; Dockerfile — это «рецепт», который виден, хранится в системе контроля версий и собирается на любой машине.
- *Лишнее содержимое:* в образ попадает всё, что было в контейнере, — кеши менеджера пакетов, история оболочки, временные файлы, введённые пароли (в `docker diff` это видно: `/root/.bash_history`, `/var/lib/apt/lists/…`); в Dockerfile кеш можно удалить в той же инструкции `RUN`.
- *Размер:* образ получается больше необходимого.
- *Невозможность проверки и аудита:* содержимое образа нельзя проверить по тексту, как Dockerfile; нет слоёв с понятными инструкциями.
- *Тома не попадают в образ*, что может ввести в заблуждение о составе образа.
`commit` уместен для экспериментов и отладки (быстро сохранить состояние контейнера, например, чтобы потом разобраться в проблеме), для разовых «фотографий» состояния и для обучения — чтобы увидеть связь образа и контейнера, как в этой работе.

**5. Был ли контейнер MySQL доступен из внешней сети? Почему?**
Нет. Контейнер `wp_db` запускался без ключа `-p`, поэтому порт 3306 на хосте не публиковался. Контейнер доступен только из сети `wp_net`, то есть контейнеру `wp_web`, который обращается к нему по имени `wp_db`. Это правильно с точки зрения безопасности: наружу открыт только веб-сервер (порт 8080), а база данных снаружи недоступна.

**6. Почему сайт после пересоздания контейнеров в блоке Б остался доступным и с теми же данными?**
Контейнеры — временные, а данные хранятся вне них, на хосте: база данных MySQL — в каталоге `/wp/db_data` (смонтирован в `/var/lib/mysql`), содержимое `wp-content` — в `/wp/wp_data`. При удалении контейнеров эти каталоги остались, а новые контейнеры были запущены с теми же монтированиями, той же сетью и теми же параметрами подключения (в `db.env` и `wp.env` те же значения, что и в блоке А), поэтому MySQL нашёл готовую базу, а WordPress — прежние настройки и записи.

**7. Как в Docker автоматически запускать контейнеры при старте системы без docker-compose?**
Добавить политику перезапуска при запуске контейнера: `docker run -d --restart unless-stopped …` (для уже созданного контейнера — `docker update --restart unless-stopped имя`). Контейнер будет запускаться после перезагрузки хоста (при условии, что служба `docker` включена: `systemctl enable docker`) и перезапускаться при сбоях, кроме случая ручной остановки. Другие варианты: `--restart always` (запускает контейнер и после ручной остановки при перезапуске демона) и `--restart on-failure[:N]` (только при ненулевом коде завершения).

**8. Как поставить конкретную версию образа и почему тег `latest` нежелателен в учебных и производственных конфигурациях?**
Указать нужный тег при загрузке и запуске: `docker pull mysql:8.0`, `docker run … wordpress:6.8-php8.3-apache` (для максимальной точности — по дайджесту `образ@sha256:…`). Тег `latest` означает «последняя версия» и со временем меняется: повторная загрузка или пересоздание контейнера может неожиданно поставить другую (в том числе несовместимую) версию, например новую мажорную версию БД с изменённым форматом данных; поведение перестаёт быть воспроизводимым, а найти причину сбоя сложнее. Конкретный тег гарантирует, что на разных машинах и в разное время используется одна и та же версия.

**9. Как в Linux посмотреть строку запуска процесса (команду и её ключи), в том числе процесса контейнера?**
- `ps -ef` или `ps -o pid,args -p <PID>` — столбец с командой и аргументами;
- `cat /proc/<PID>/cmdline | tr '\0' ' '` — аргументы разделены нулевыми байтами (так «сырую» строку видит ядро);
- `pgrep -a имя` — PID и командная строка;
- для процесса контейнера — те же команды с хостовым PID (его показывают `docker top` и `docker inspect -f '{{.State.Pid}}' имя`), а также `docker top имя` и `docker inspect -f '{{.Path}} {{.Args}}' имя` (команда и аргументы, с которыми запущен контейнер).

**10. В чём преимущество передачи параметров через файл (`--env-file`) по сравнению с ключами `-e` в командной строке?**
Пароли не попадают в историю команд оболочки (`history`) и в список процессов (`ps` показывает строку запуска `docker run … -e …`); файл можно хранить отдельно от команд и защитить правами (`chmod 600`); конфигурацию удобно менять и использовать повторно (одним файлом можно запускать контейнер многократно), команда запуска получается короче и читаемее. Но файл всё равно остаётся секретом: его нельзя публиковать и добавлять в систему контроля версий.

**11. Чем опасна команда `docker rm -f $(docker ps -aq)`? Зачем в однострочнике нужен запрос подтверждения и что происходит с данными в bind mount после такой очистки?**
Команда не спрашивает подтверждения и не различает контейнеры: удаляет **все** контейнеры на машине (запущенные и остановленные), в том числе чужие и «боевые» службы, при этом работающие контейнеры останавливаются принудительно (SIGKILL, без корректного завершения), а изменения внутри контейнеров (в их изменяемом слое) пропадают безвозвратно. Запрос подтверждения (`I AM SURE`) защищает от случайного запуска (опечатка, история команд, не та машина); при любом другом вводе ничего не удаляется (`CANCELED`). Данные в каталогах bind mount (например, `/wp/db_data`) и в именованных томах остаются на хосте — они не входят в контейнер; но сами контейнеры, которые их использовали, придётся создавать заново. Анонимные тома удаляются только с ключом `-v`, который здесь не используется.

**12. Как ваш скрипт определяет, что Docker установлен и работает? Что покажет скрипт, если служба остановлена?**
Установленность Docker скрипт определяет проверкой наличия команды (`command -v docker`): если её нет, в разделе «Docker» пишется «Docker не установлен», скрипт продолжает работу и завершается с кодом 0. Работу службы он определяет командой `systemctl is-active docker`: если ответ `active`, выводятся версии клиента и сервера (`docker version --format`), список образов (`docker images --format`) и запущенные контейнеры (`docker ps --format`, а при их отсутствии — «Запущенных контейнеров нет»). Если служба остановлена, в разделе выводится «Docker установлен, служба не запущена», остальные пункты пропускаются, а скрипт завершается без ошибки. *(Сверьте формулировки с вашей реализацией и при необходимости поправьте.)*
