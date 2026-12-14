# Лабораторная работа №5: Запуск сайта в контейнере

## Цель работы

Научиться создавать Docker-образы с помощью Dockerfile, настраивать веб-сервер Apache HTTP Server, PHP (mod_php) и систему управления базами данных MariaDB. Также освоить работу с монтируемыми томами Docker и научиться запускать сайт WordPress в контейнере.

## Задание

Создать Dockerfile для сборки образа контейнера, содержащего Apache HTTP Server, PHP (mod_php) и MariaDB. Настроить хранение базы данных MariaDB в монтируемом томе, обеспечить доступ к веб-серверу через порт 8000 и установить сайт WordPress.

## Выполнение работы

### 1. Создание структуры проекта

Был создан репозиторий `containers05`, после чего в нём подготовлена следующая структура каталогов:

```text
containers05/
│
├── Dockerfile
├── README.md
│
└── files/
    ├── apache2/
    │   ├── 000-default.conf
    │   └── apache2.conf
    │
    ├── php/
    │   └── php.ini
    │
    ├── mariadb/
    │   └── 50-server.cnf
    │
    ├── supervisor/
    │   └── supervisord.conf
    │
    └── wp-config.php
```

Папка `files` предназначена для хранения конфигурационных файлов Apache, PHP, MariaDB, Supervisor и WordPress.

### 2. Создание первоначального Dockerfile

В корне проекта был создан файл `Dockerfile` со следующим содержимым:

```dockerfile
FROM debian:latest

RUN apt-get update && \
    apt-get install -y apache2 php libapache2-mod-php php-mysql mariadb-server && \
    apt-get clean
```

**Назначение инструкций:**

- `FROM debian:latest` — определяет базовый образ Debian.
- `RUN` — выполняет команды во время сборки образа.
- `apt-get update` — обновляет информацию о доступных пакетах.
- `apt-get install` — устанавливает Apache, PHP, модуль PHP для Apache, драйвер PHP для MySQL и MariaDB.
- `apt-get clean` — очищает локальный кэш загруженных пакетов.

### 3. Сборка первоначального образа

Для сборки образа была использована команда:

```bash
docker build -t apache2-php-mariadb .
```

**Назначение:**

- `docker build` — выполняет сборку Docker-образа.
- `-t apache2-php-mariadb` — задаёт имя создаваемого образа.
- `.` — указывает текущую директорию в качестве контекста сборки.

### 4. Создание и запуск контейнера

Для создания контейнера и запуска его в фоновом режиме была выполнена команда:

```bash
docker run -d -it --name apache2-php-mariadb apache2-php-mariadb bash
```

**Назначение параметров:**

- `-d` — запускает контейнер в фоновом режиме.
- `-i` — сохраняет возможность интерактивного взаимодействия.
- `-t` — выделяет псевдотерминал.
- `--name` — задаёт имя контейнера.
- `apache2-php-mariadb` — имя используемого образа.
- `bash` — запускает командную оболочку Bash.

### 5. Извлечение конфигурационных файлов

Для получения конфигурационных файлов из контейнера использовалась команда `docker cp`.

Она позволяет копировать файлы между файловой системой компьютера и контейнера.

Выполнены следующие команды:

```bash
docker cp apache2-php-mariadb:/etc/apache2/sites-available/000-default.conf files/apache2/

docker cp apache2-php-mariadb:/etc/apache2/apache2.conf files/apache2/

docker cp apache2-php-mariadb:/etc/php/8.4/apache2/php.ini files/php/

docker cp apache2-php-mariadb:/etc/mysql/mariadb.conf.d/50-server.cnf files/mariadb/
```

В результате конфигурационные файлы Apache, PHP и MariaDB были скопированы в соответствующие каталоги проекта.

После извлечения файлов первоначальный контейнер был остановлен и удалён:

```bash
docker stop apache2-php-mariadb
docker rm apache2-php-mariadb
```

### 6. Настройка конфигурационных файлов Apache

В файле `files/apache2/000-default.conf` были выполнены следующие изменения:

1. Добавлена директива:

```apache
ServerName localhost
```

Она задаёт имя сервера Apache.

2. Изменён параметр `ServerAdmin`, в котором указывается адрес электронной почты администратора сервера.

3. После строки `DocumentRoot /var/www/html` добавлена директива:

```apache
DirectoryIndex index.php index.html
```

Она определяет порядок поиска главного файла при обращении к директории сайта. Сначала Apache ищет `index.php`, затем `index.html`.

В конце файла `files/apache2/apache2.conf` добавлена строка:

```apache
ServerName localhost
```

Она задаёт глобальное имя сервера и позволяет избежать предупреждения об отсутствии `ServerName`.

### 7. Настройка конфигурационного файла PHP

В файле `files/php/php.ini` были изменены следующие параметры:

```ini
error_log = /var/log/php_errors.log

memory_limit = 128M
upload_max_filesize = 128M
post_max_size = 128M
max_execution_time = 120
```

**Назначение параметров:**

- `error_log` — задаёт путь к файлу, в который записываются ошибки PHP.
- `memory_limit` — ограничивает объём памяти, доступной одному PHP-скрипту.
- `upload_max_filesize` — определяет максимальный размер загружаемого файла.
- `post_max_size` — устанавливает максимальный размер данных, передаваемых методом POST.
- `max_execution_time` — определяет максимальное время выполнения PHP-скрипта в секундах.

### 8. Настройка MariaDB

В файле `files/mariadb/50-server.cnf` была найдена строка:

```ini
#log_error = /var/log/mysql/error.log
```

Символ `#` был удалён:

```ini
log_error = /var/log/mysql/error.log
```

Таким образом, была включена запись ошибок MariaDB в указанный файл журнала.

### 9. Создание конфигурации Supervisor

В каталоге `files/supervisor` был создан файл `supervisord.conf`.

Его содержимое:

```ini
[supervisord]
nodaemon=true
logfile=/dev/null
user=root

# apache2
[program:apache2]
command=/usr/sbin/apache2ctl -D FOREGROUND
autostart=true
autorestart=true
startretries=3
stderr_logfile=/proc/self/fd/2
user=root

# mariadb
[program:mariadb]
command=/usr/sbin/mariadbd --user=mysql
autostart=true
autorestart=true
startretries=3
stderr_logfile=/proc/self/fd/2
user=mysql
```

**Назначение:** Supervisor используется для управления несколькими процессами внутри одного контейнера.

В данном случае он отвечает за запуск и контроль Apache и MariaDB.

Основные параметры:

- `nodaemon=true` — запускает Supervisor на переднем плане.
- `autostart=true` — автоматически запускает указанный процесс.
- `autorestart=true` — перезапускает процесс при его неожиданном завершении.
- `startretries=3` — задаёт количество попыток запуска процесса.
- `stderr_logfile` — определяет место перенаправления сообщений об ошибках.

### 10. Дополнение Dockerfile

В Dockerfile были добавлены инструкции для подключения томов, установки Supervisor, копирования WordPress и конфигурационных файлов.

Подключение томов:

```dockerfile
VOLUME /var/lib/mysql
VOLUME /var/log
```

Они определяют каталоги, для которых Docker может использовать отдельные тома.

Установка Supervisor была добавлена в инструкцию установки пакетов:

```dockerfile
supervisor
```

Добавление файлов WordPress:

```dockerfile
ADD https://wordpress.org/latest.tar.gz /var/www/html/
```

Данная инструкция загружает архив WordPress в каталог веб-сервера.

Копирование конфигурационных файлов:

```dockerfile
COPY files/apache2/000-default.conf /etc/apache2/sites-available/000-default.conf
COPY files/apache2/apache2.conf /etc/apache2/apache2.conf

COPY files/php/php.ini /etc/php/8.2/apache2/php.ini

COPY files/mariadb/50-server.cnf /etc/mysql/mariadb.conf.d/50-server.cnf

COPY files/supervisor/supervisord.conf /etc/supervisor/supervisord.conf
```

Создание каталога для сокета MariaDB и настройка прав:

```dockerfile
RUN mkdir /var/run/mysqld && chown mysql:mysql /var/run/mysqld
```

Открытие порта:

```dockerfile
EXPOSE 80
```

Данная инструкция указывает, что контейнер использует порт 80 для HTTP-соединений.

Команда запуска Supervisor:

```dockerfile
CMD ["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/conf.d/supervisord.conf"]
```

Она определяет команду, которая будет выполняться при запуске контейнера.

### 11. Сборка и запуск контейнера

После внесения изменений образ был пересобран:

```bash
docker build -t apache2-php-mariadb .
```

Затем был запущен контейнер с перенаправлением порта 8000 компьютера на порт 80 контейнера:

```bash
docker run -d -p 8000:80 --name apache2-php-mariadb apache2-php-mariadb
```

**Назначение параметров:**

- `-d` — запуск в фоновом режиме.
- `-p 8000:80` — перенаправление порта 8000 хоста на порт 80 контейнера.
- `--name` — имя контейнера.
- Последний аргумент — используемый образ.

Для проверки содержимого веб-директории была выполнена команда:

```bash
docker exec -it apache2-php-mariadb ls -l /var/www/html/
```

Она позволяет выполнить команду `ls` внутри работающего контейнера и проверить наличие файлов WordPress.

Вывод:
```
docker exec -it apache2-php-mariadb ls -l /var/www/html/
total 41100
-rw-r--r-- 1 root root    10703 Dec 14 10:37 index.html
-rw------- 1 root root 42072901 Dec  8 15:25 latest.tar.gz

What's next:
    Try Docker Debug for seamless, persistent debugging tools in any container or image → docker debug apache2-php-mariadb
    Learn more at https://docs.docker.com/go/debug-cli/
```

### 12. Создание базы данных и пользователя MariaDB

Для настройки базы данных была открыта консоль MariaDB внутри контейнера:

```bash
docker exec -it apache2-php-mariadb mysql
```

Далее были выполнены SQL-команды:

```sql
CREATE DATABASE wordpress;

CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'wordpress';

GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';

FLUSH PRIVILEGES;

EXIT;
```

**Назначение команд:**

- `CREATE DATABASE` — создаёт базу данных с именем `wordpress`.
- `CREATE USER` — создаёт пользователя `wordpress` с указанным паролем.
- `GRANT ALL PRIVILEGES` — предоставляет пользователю все привилегии на базу данных `wordpress`.
- `FLUSH PRIVILEGES` — обновляет таблицы привилегий.
- `EXIT` — завершает работу с консолью MariaDB.

### 13. Настройка WordPress

В браузере был открыт адрес:

```text
http://localhost:8000/
```

В процессе первоначальной настройки WordPress были указаны следующие параметры подключения к базе данных:

| Параметр | Значение |
|---|---|
| Имя базы данных | wordpress |
| Имя пользователя | wordpress |
| Пароль | wordpress |
| Адрес сервера | localhost |
| Префикс таблиц | wp_ |

После настройки WordPress был создан файл конфигурации `wp-config.php`.

Его содержимое было сохранено в проекте по следующему пути:

```text
files/wp-config.php
```

### 14. Добавление конфигурации WordPress в Dockerfile

Для копирования конфигурационного файла WordPress в образ была добавлена инструкция:

```dockerfile
COPY files/wp-config.php /var/www/html/wordpress/wp-config.php
```

Она копирует файл конфигурации из проекта в директорию WordPress внутри контейнера.

### 15. Финальная сборка и тестирование

После добавления `wp-config.php` образ был повторно собран:

```bash
docker build -t apache2-php-mariadb .
```

Перед запуском нового контейнера предыдущий контейнер был остановлен и удалён, если он ещё существовал:

```bash
docker stop apache2-php-mariadb
docker rm apache2-php-mariadb
```

Для запуска контейнера с постоянным томом базы данных использовалась команда:

```bash
docker run -d -p 8000:80 --name apache2-php-mariadb -v mariadb_data:/var/lib/mysql apache2-php-mariadb
```

Параметр `-v mariadb_data:/var/lib/mysql` подключает именованный том Docker для хранения данных MariaDB.

Для проверки работоспособности сайта был открыт адрес:

```text
http://localhost:8000/
```

После успешной настройки должна отображаться главная страница установленного WordPress.

## Ответы на контрольные вопросы

### 1. Какие файлы конфигурации были изменены?

В ходе лабораторной работы были изменены следующие файлы:

- `000-default.conf` — конфигурация виртуального хоста Apache.
- `apache2.conf` — основная конфигурация Apache.
- `php.ini` — конфигурация интерпретатора PHP.
- `50-server.cnf` — конфигурация сервера MariaDB.
- `supervisord.conf` — конфигурация управления процессами Apache и MariaDB.
- `wp-config.php` — конфигурация подключения WordPress к базе данных.

### 2. За что отвечает инструкция DirectoryIndex в файле конфигурации Apache2?

`DirectoryIndex` определяет имена файлов, которые Apache будет искать при обращении пользователя к директории сайта.

В данной лабораторной работе используется:

```apache
DirectoryIndex index.php index.html
```

Это означает, что сначала сервер ищет `index.php`, а если он отсутствует, то `index.html`.

### 3. Зачем нужен файл wp-config.php?

Файл `wp-config.php` содержит основные параметры конфигурации WordPress.

В частности, в нём хранятся параметры подключения к базе данных:

- имя базы данных;
- имя пользователя;
- пароль;
- адрес сервера базы данных;
- префикс таблиц.

Без корректных параметров подключения WordPress не сможет взаимодействовать с MariaDB и получать данные сайта.

### 4. За что отвечает параметр post_max_size в файле конфигурации PHP?

Параметр `post_max_size` определяет максимальный общий размер данных, которые PHP может принять в одном POST-запросе.

В лабораторной работе установлено значение:

```ini
post_max_size = 128M
```

Это позволяет передавать POST-запросы размером до 128 МБ.

Данный параметр важен при загрузке файлов и отправке больших форм. При этом его значение должно учитывать ограничение `upload_max_filesize`.

### 5. Какие недостатки есть в созданном образе контейнера?

На мой взгляд, созданный образ имеет несколько недостатков:

1. **Несколько служб в одном контейнере.** В контейнере одновременно работают Apache и MariaDB. Обычно рекомендуется использовать отдельные контейнеры для каждого сервиса.

2. **Использование последней версии Debian.** Тег `latest` может привести к изменению состава и версий пакетов при повторной сборке образа.

3. **Отсутствие безопасного хранения паролей.** Учётные данные базы данных указаны непосредственно в конфигурации WordPress.

4. **Отсутствие HTTPS.** В текущей конфигурации используется обычное HTTP-соединение без шифрования.

5. **Большой размер образа.** Одновременная установка Apache, PHP, MariaDB и Supervisor увеличивает размер образа.

6. **Недостаточная гибкость.** Обновление одного компонента может потребовать пересборки всего образа.

7. **Ограниченная переносимость конфигурации.** Некоторые параметры и пути привязаны к конкретным версиям установленных пакетов.

8. **Отсутствие отдельной системы резервного копирования.** Монтируемый том сохраняет данные базы при удалении контейнера, но сам по себе не является резервной копией.

## Выводы

В ходе лабораторной работы были получены практические навыки создания Docker-образов с помощью Dockerfile и настройки веб-среды на базе Apache HTTP Server, PHP и MariaDB.

Были изучены способы извлечения и изменения конфигурационных файлов, подключение монтируемых томов, установка WordPress и настройка взаимодействия сайта с базой данных.

Также была рассмотрена работа Supervisor, позволяющего управлять несколькими процессами внутри одного контейнера.

В результате работы был подготовлен контейнер с веб-сервером, интерпретатором PHP и базой данных MariaDB, а также выполнена установка и проверка работоспособности WordPress через браузер.

## Использованные источники

1. [Docker Documentation](https://docs.docker.com/)
2. [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
3. [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
4. [PHP Documentation](https://www.php.net/manual/ru/)
5. [MariaDB Documentation](https://mariadb.com/docs/)
6. [WordPress Documentation](https://wordpress.org/documentation/)