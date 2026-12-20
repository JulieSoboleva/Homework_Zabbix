# Домашнее задание к занятию "Мониторинг. Zabbix" — Соболева Юля

Стенд: 3 ВМ в Yandex Compute Cloud (Debian 11): `zabbix-server` + `agent-linux` + `windows-host` (для задания со звёздочкой).
Минимальная конфигурация: 2 vCPU, 2 ГБ RAM (server) / 1 ГБ RAM (агенты), HDD 10 ГБ, прерываемая.

---

### Задание 1

Установлен Zabbix Server 6.0 с веб-интерфейсом на базе PostgreSQL и Apache.

**Команды установки:**

```bash
# 1. Обновление системы и установка PostgreSQL
sudo apt update && sudo apt upgrade -y
sudo apt install postgresql -y

# 2. Подключение официального репозитория Zabbix 6.0 для Debian 11
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update

# 3. Установка компонентов Zabbix Server + Frontend + Apache + агент
sudo apt install zabbix-server-pgsql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y

# 4. Создание пользователя и базы данных PostgreSQL для Zabbix
sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix

# 5. Импорт начальной схемы БД
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

# 6. Настройка Zabbix Server (DBHost, DBName, DBUser, DBPassword)
sudo nano /etc/zabbix/zabbix_server.conf
# DBHost=localhost
# DBName=zabbix
# DBUser=zabbix
# DBPassword=<пароль>

# 7. Запуск и автозагрузка служб
sudo systemctl start zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2

# 8. Настройка часового пояса PHP (опционально)
sudo nano /etc/apache2/conf-enabled/zabbix.conf
# php_value date.timezone Europe/Moscow
sudo systemctl restart apache2

```

**Скриншот авторизации в админке:**

![Задание 1 — авторизация в админке](img/img1.png)

---

### Задание 2

Установлен Zabbix Agent на два хоста: `zabbix-server` (локально) и `agent-linux` (удалённая ВМ).

**Команды на `agent-linux`:**

```bash
# 1. Подключение репозитория Zabbix (та же версия, что на сервере)
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update

# 2. Установка агента
sudo apt install zabbix-agent -y

# 3. Настройка: указать IP Zabbix Server в параметре Server
sudo nano /etc/zabbix/zabbix_agentd.conf
# Server=<IP_Zabbix_Server>
# ServerActive=<IP_Zabbix_Server>
# Hostname=agent-linux

# 4. Запуск и автозагрузка
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
```

**Команды на `zabbix-server` (для локального агента):**
```bash
# Агент уже установлен вместе с сервером, осталось указать Server=127.0.0.1
sudo nano /etc/zabbix/zabbix_agentd.conf
# Server=127.0.0.1
# ServerActive=127.0.0.1
# Hostname=zabbix-server
sudo systemctl restart zabbix-agent
```

**Добавление хостов в веб-интерфейсе:**

1. Перейти в **Configuration > Hosts**.
2. Нажать **Create host**.
3. Для `zabbix-server`: Interface → Agent → IP 127.0.0.1, Template → Linux by Zabbix agent.
4. Для `agent-linux`: Interface → Agent → IP <внешний IP agent-linux>, Template → Linux by Zabbix agent.
5. Сохранить.

**Скриншот раздела Configuration > Hosts:**

![Задание 2 — раздел Hosts](img/img2.png)


**Скриншот лога zabbix agent (на agent-linux):**
```bash
sudo tail -f /var/log/zabbix/zabbix_agentd.log
```

![Задание 2 — лог агента](img/img3.png)

**Скриншот раздела Monitoring > Latest data:**

![Задание 2 — раздель Latest data](img/img4.png)

---