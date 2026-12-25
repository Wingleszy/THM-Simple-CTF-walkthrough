# 💻 Simple CTF - TryHackMe Writeup
## 📋 Информация о машине
- **Название:** Simple CTF
- **Платформа:** TryHackMe
- **Уровень сложности:** Easy
- **Дата прохождения:** 26 декабря 2026
- **Цель:** Получить доступ к системе через уязвимость SQL Injection в CMS и повысить привилегии до root
## 🔍 Разведка (Reconnaissance)

### 1. Подключение и сканирование портов

Подключаемся к VPN TryHackMe. Запускаем Nmap для определения открытых сервисов:

```
nmap -sC -sV -Pn 10.48.164.157
```

Результаты показывают три открытых порта:

- 21/tcp — vsftpd 3.0.3 (FTP, разрешен анонимный вход, но листинг директорий не работает)
- 80/tcp — Apache httpd 2.4.18 (HTTP)
- 2222/tcp — OpenSSH 7.2p2 Ubuntu (SSH на нестандартном порту)

**Ответы на вопросы комнаты:**
- **How many services are running under port 1000?** 2 (FTP на 21 и HTTP на 80)
- **What is running on the higher port?** SSH (на порту 2222)

![Nmap Scan](img/2.png)

![Nmap Scan](img/3.png)
### 2. Поиск скрытых директорий

Используем Gobuster для поиска скрытых путей на веб-сервере:

```
gobuster dir -u http://10.48.164.157/ -w /usr/share/wordlists/dirb/common.txt
```

Сканирование обнаруживает директорию `/simple/`, которая ведет к установке CMS.

![Nmap Scan](img/4.png)
## 🔎 Перечисление (Enumeration)

### 3. Анализ CMS Made Simple

Переходим на `http://10.48.164.157/simple/`. В футере страницы видим, что сайт работает на **CMS Made Simple 2.2.8**.

Ищем эксплойты для этой версии. Находим уязвимость **CVE-2019-9053** — SQL Injection в модуле News, позволяющая извлечь хеши паролей и другую информацию из базы данных.

**Ответы на вопросы комнаты:**

- **What's the CVE you're using against the application?** CVE-2019-9053
- **To what kind of vulnerability is the application vulnerable?** SQLI

![Nmap Scan](img/5.png)

![Nmap Scan](img/6.png)
### 4. Эксплуатация SQL Injection

Скачиваем готовый эксплойт для CVE-2019-9053 с GitHub. Запускаем его с опцией `--crack` для автоматического подбора пароля по словарю:

```
python3 exploit.py -u http://10.48.164.157/simple/ --crack -w /usr/share/seclists/Passwords/Common-Credentials/10k-most-common.txt
```

Скрипт успешно извлекает данные и взламывает хеш:
- Username: `mitch`
- Email: `admin@admin.com`
- Password: `secret`

**Ответ на вопрос комнаты:**
- **What's the password?** `secret`

![Nmap Scan](img/7.png)

![Nmap Scan](img/8.png)
## 🚪 Первоначальный доступ (Initial Access)

### 5. Подключение по SSH

Используем найденные учетные данные для входа по SSH на нестандартный порт 2222:

```
ssh mitch@10.48.164.157 -p 2222
```

**Ответ на вопрос комнаты:**
- **Where can you login with the details obtained?** SSH

После успешного входа проверяем домашнюю директорию и читаем первый флаг:

```
ls
cat user.txt
```

Флаг: **G00d job, keep up!**

**Ответ на вопрос комнаты:**
- **What's the user flag?** `G00d job, keep up!`

![Nmap Scan](img/9.png)
### 6. Анализ системы

Проверяем наличие других пользователей в системе:

```
ls /home
```

Видим двух пользователей: `mitch` и `sunbath`.

**Ответ на вопрос комнаты:**
- **Is there any other user in the home directory? What's its name?** `sunbath`

![Nmap Scan](img/10.png)
## ⬆️ Повышение привилегий (Privilege Escalation)

### 7. Поиск векторов повышения привилегий

Проверяем права sudo для текущего пользователя:

```
sudo -l
```

Результат показывает критическую уязвимость: пользователь `mitch` может выполнять **`/usr/bin/vim`** от имени root без пароля.

**Ответ на вопрос комнаты:**
- **What can you leverage to spawn a privileged shell?** `vim`

![Nmap Scan](img/10.png)
### 8. Эксплуатация Vim для получения root

Используем vim для выполнения команд от имени root. Запускаем vim с опцией выполнения shell-команды:

```
sudo vim -c ':!/bin/bash'
```

Это открывает оболочку root. Проверяем права и читаем финальный флаг:

```
whoami
cd /root
ls
cat root.txt
```

Флаг: **W3ll d0n3. You made it!**

**Ответ на вопрос комнаты:**
- **What's the root flag?** `W3ll d0n3. You made it!`

![Nmap Scan](img/11.png)
## 🏁 Заключение

Машина Simple CTF демонстрирует классическую цепочку атак на устаревшую CMS с последующей эксплуатацией misconfigured sudo.

Цепочка атаки:

1. Обнаружение скрытой директории `/simple/` через Gobuster
2. Идентификация CMS Made Simple 2.2.8
3. Эксплуатация SQL Injection (CVE-2019-9053) для извлечения и взлома хеша пароля
4. Получение доступа по SSH на нестандартном порту
5. Обнаружение возможности выполнения vim от имени root через sudo
6. Использование vim для получения root-оболочки

Ключевые ошибки конфигурации:

- Использование устаревшей версии CMS с известными уязвимостями
- Предоставление пользователю права выполнять vim через sudo без пароля, что позволяет легко обойти ограничения и получить root

### 📚 Ключевые навыки:

- **Web Reconnaissance**: Поиск скрытых директорий и идентификация CMS.
- **SQL Injection**: Эксплуатация CVE-2019-9053 для извлечения учетных данных.
- **Password Cracking**: Автоматический подбор паролей по словарю.
- **SSH Access**: Подключение к сервисам на нестандартных портах.
- **Sudo Misconfiguration**: Использование разрешенных бинарников (vim) для повышения привилегий.
