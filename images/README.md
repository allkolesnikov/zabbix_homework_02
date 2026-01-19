7# CI/CD. GitLab Runner

**Кolesnikov Aleksandr**  

## Задание 1

### Команды установки Zabbix Server (Debian 11)
sudo apt update
sudo apt upgrade -y

sudo apt install -y postgresql
sudo systemctl enable postgresql
sudo systemctl start postgresql

wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_latest+debian11_all.deb
sudo dpkg -i zabbix-release_latest+debian11_all.deb
sudo apt update

sudo apt install -y zabbix-server-pgsql zabbix-frontend-php zabbix-sql-scripts zabbix-agent

sudo apt install -y apache2
sudo systemctl enable apache2
sudo systemctl start apache2

sudo -u postgres psql <<'SQL'
DROP DATABASE IF EXISTS zabbix;
DROP USER IF EXISTS zabbix;
CREATE USER zabbix WITH PASSWORD 'zabbix';
CREATE DATABASE zabbix OWNER zabbix;
SQL

export PGPASSWORD='zabbix'
zcat /usr/share/zabbix-server-pgsql/schema.sql.gz | psql -h 127.0.0.1 -U zabbix -d zabbix
zcat /usr/share/zabbix-server-pgsql/images.sql.gz | psql -h 127.0.0.1 -U zabbix -d zabbix
zcat /usr/share/zabbix-server-pgsql/data.sql.gz   | psql -h 127.0.0.1 -U zabbix -d zabbix

sudo nano /etc/zabbix/zabbix_server.conf

sudo systemctl enable zabbix-server zabbix-agent
sudo systemctl restart zabbix-server zabbix-agent



## Скриншот авторизации в админке GitLab
![Admin login](images/Admin_aut.png)

## Скриншот проекта
![Project](images/zab.png)


## Задание 2



### 1. Configuration → Hosts

Скриншот раздела **Configuration → Hosts**, где видно, что оба агента добавлены и доступны.

![Configuration Hosts](images/hosts.png)

---

### 2. Лог Zabbix Agent

Скриншот лога `zabbix-agent`, подтверждающий, что агент запущен и работает с Zabbix Server.

![Zabbix Agent Log](images/log.png)

---

### 3. Monitoring → Latest data

Скриншот раздела **Monitoring → Latest data**, где видны поступающие метрики (CPU) от агентов.

![Latest Data](images/CPU.png)

### Установка Zabbix Agent
sudo apt install -y zabbix-agent

### Редактирование конфигурации агента
sudo nano /etc/zabbix/zabbix_agentd.conf

### Основные параметры в конфиге
Server=<IP_ZABBIX_SERVER>
ServerActive=<IP_ZABBIX_SERVER>
Hostname=Agent-1 / Agent-2

### Перезапуск и добавление в автозапуск
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent

### Проверка статуса агента
sudo systemctl status zabbix-agent --no-pager

### Проверка доступности агента локально
zabbix_get -s 127.0.0.1 -k agent.ping

### Проверка агента с Zabbix Server
zabbix_get -s <IP_АГЕНТА> -k agent.ping

### Проверка, что агент слушает порт 10050
sudo ss -lntp | grep 10050

### Просмотр логов агента
sudo tail -n 20 /var/log/zabbix/zabbix_agentd.log

