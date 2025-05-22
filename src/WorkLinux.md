## Part 1. Установка ОС Ubuntu 20.04 Server LTS ##
  1. Подготовка VirtualBox:
    - Скачал VirtualBox 6.1 с официального сайта
    - Создал новую виртуальную машину:
      + Название: UbuntuServer20
      + Тип: Linux
      + Версия: Ubuntu (64-bit)
      + Память: 5077 MB
      + HDD: 25 GB (VDI, динамический)
      + Настроил сетевой адаптер в режиме NAT

  2. Установка ОС:
    - Скачал образ ubuntu-20.04.6-live-server-amd64.iso
      + Запустил установку с ISO-образа
      + Выбрал язык English
      + В Network connections оставил DHCP
      + В Configure proxy оставил пустым
      + Указал mirror: archive.ubuntu.com
      + В Storage configuration выбрал Use An Entire Disk
      + В Profile setup:
        * Your name: ubuntu
        * Server's name: ubuntu-server
        * Username: fossowlo
        * Password: [установил пароль]
        * В SSH Setup не устанавливал OpenSSH server
        * В Featured Server Snaps ничего не выбрал

  3. Завершение установки:
    - Дождался завершения процесса (около 8 минут)
    - Перезагрузил систему
    - Вошел под созданным пользователем
    - Проверка версии:
      + cat /etc/issue  
  ![Проверка версии Ubuntu](/images/image-2.png)

## Part 2. Создание пользователя ##
  1. Создание пользователя:
    - sudo adduser newuser
    - Ввел данные:
      + Password: [пароль]
      + Full Name: Oleg
      + Room Number: 422
      + Work Phone: 84722233080
      + Home Phone: 102
      + Other: Prived-Medved
  2. Добавление в группу adm:
    - sudo usermod -aG adm newuser
    - Проверка создания:
      + id newuser
      + cat /etc/passwd | grep newuser

  ![Создание пользователя](/images/image-3.png)

## Part 3. Настройка сети ОС ##
  1. Изменение hostname:
    - sudo hostnamectl set-hostname user-1
    - Установка временной зоны:
    - sudo timedatectl set-timezone Europe/Moscow
    - timedatectl
  2. Сетевые интерфейсы:
    - ip -c link show
    - Интерфейс loopback - фундаментальная часть сетевой подсистемы Linux, обеспечивающая критически важную функциональность для работы как системных сервисов, так и пользовательских приложений.
    - DHCP (Dynamic Host Configuration Protocol) – это сетевой протокол, который автоматически назначает IP-адреса и другие сетевые параметры (маску подсети, шлюз по умолчанию, DNS-серверы) устройствам в локальной сети.
    ![Сетевые интерфейсы](/images/image-4.png)
  3. Настройка статического IP:
    - sudo nano /etc/netplan/00-installer-config.yaml
    - Конфигурация:
      network:
        version: 2
        renderer: networkd
        ethernets:
          enp0s3:
            dhcp4: no
            addresses: [10.0.2.100/24]  // потому что через VirtualBox
            gateway4: 10.0.2.2          // шлюз VirtualBox NAT
            nameservers:
              addresses: [8.8.8.8, 1.1.1.1]

  4. Применил изменения:
    - sudo netplan apply
  5. Проверка сети:
    - ping -c 4 ya.ru
  ![Проверка сети](/images/image-5.png)

## Part 4. Обновление ОС ##
  1. Обновление пакетов:
    - sudo apt update
    - sudo apt list --upgradable
    - sudo apt upgrade -y    
  2. Проверка обновлений:
    - sudo apt update
    - sudo apt upgrade
  ![Отсутствие обновлений](/images/image-7.png)

## Part 5. Настройка sudo ##
  1. Добавление пользователя в sudoers:
    - sudo usermod -aG sudo newuser
  2. Проверка прав:
    - su - newuser
    - sudo -l
  3. Изменение hostname:
    - sudo hostnamectl set-hostname newuser-pc
    - hostnamectl
  ![Изменение hostname](/images/image-8.png)

## Part 6. Настройка времени ##
  1. Активация NTP:
    - sudo timedatectl set-ntp true
  2. Проверка статуса:
    - timedatectl status
    - timedatectl show | grep NTPSynchronized
  ![Статус NTP](/images/image-9.png)

## Part 7. Текстовые редакторы ##
  1. Установка редакторов:
    - sudo apt install vim nano joe
  2. Работа с Vim:
    - vim test_VIM.txt
      + Команды:
        * i - вход в режим вставки
        * Esc - выход из режима вставки
        * :wq - сохранение и выход
        * :q! - выход без сохранения
        * /text - поиск текста
        * :%s/old/new/g - замена текста  
  ![Пример Vim](/images/image-10.png)
  ![Пример Vim](/images/image-11.png)
  ![Пример Vim](/images/image-12.png)
  ![Поиск текста](/images/image-13.png)
  ![Замена текста](/images/image-14.png)

  3. Создание/открытие файла:
    - nano имя_файла.txt
      + Горячие клавиши (управление):
        * Ctrl+G - открыть справку
        * Ctrl+O - сохранить файл (Write Out)
        * Ctrl+X - выход из редактора
        * Ctrl+K - вырезать строку
        * Ctrl+U - вставить текст
        * Ctrl+W - поиск текста
        * Ctrl+\ - поиск и замена
        * Alt+U - отменить действие
        * Alt+E - повторить действие
    - Создание файла test_NANO.txt:
    - Открываем терминал
    - Вводим команду:
      + nano test_NANO.txt
        * Вводим текст (свой никнейм fossowlo)
        * Для сохранения:
        * Нажимаем Ctrl+O
        * Подтверждаем имя файла (Enter)
        * Нажимаем Ctrl+X для выхода
    - Редактирование файла:
      + Открываем файл:
        * nano test_NANO.txt
        * Изменяем текст (заменяем никнейм fossowlo на "21 School 21")
        * Для выхода без сохранения:
        * Нажимаем Ctrl+X
        * На вопрос о сохранении отвечаем N
    - Поиск и замена текста:
      + В открытом файле нажимаем Ctrl+\
        * Вводим искомое слово
        * Вводим слово для замены
        * Подтверждаем замену:
        * Y - заменить текущее вхождение
        * N - пропустить
        * A - заменить все вхождения
  ![создаем файл](/images/image-15.png)
  ![меняем без сохранения](/images/image-16.png)
  ![меняем без сохранения подтверждение](/images/image-17.png)
  ![поиск по документу](/images/image-18.png)
  ![Замена слов в документе](/images/image-19.png)
  ![Замена слов в документе подтверждение](/images/image-20.png)

  4. Основные команды Joe
    - Создание/открытие файла:
      + joe имя_файла.txt
        * Ctrl+K+H - открыть справку
        * Ctrl+K+X - сохранить и выйти
        * Ctrl+C - выход без сохранения (затем 'n')
        * Ctrl+K+D - дублировать строку
        * Ctrl+K+F - поиск текста
        * Ctrl+K+R - поиск и замена
        * Ctrl+K+B - начало выделения
        * Ctrl+K+K - конец выделения
        * Ctrl+T - включить/выключить подсветку синтаксиса
    - Создание файла test_JOE.txt:Открываем терминал
      + Вводим команду:
        * joe test_JOE.txt
        * Вводим текст (например, свой никнейм)
        * Для сохранения:
        * Нажимаем Ctrl+K+X
      + Подтверждаем имя файла (Enter)
    - Редактирование файла:
      + Открываем файл:
        * joe test_JOE.txt
        * Изменяем текст (например, заменяем никнейм на "21 School 21")
        * Для выхода без сохранения:
        * Нажимаем Ctrl+C
        * На вопрос о сохранении отвечаем N
        * Поиск и замена текста:
        * В открытом файле нажимаем Ctrl+K+R
        * Вводим искомое слово
        * Вводим слово для замены
        * Подтверждаем замену:
        * Y - заменить текущее вхождение
        * N - пропустить
        * A - заменить все вхождения
        ![создаем файл](image-21.png)
        ![Замена без сохранения](image-22.png)
        ![поиск слов в файле](image-23.png)
        ![замена слов в тексте](image-24.png)

## Part 8. Настройка SSH ##
  1. Установка OpenSSH:
    - sudo apt install openssh-server
    - Изменение порта:    
      + sudo nano /etc/ssh/sshd_config
      + Изменил:
        * Port 2022
    ![установил ssh, перед перезагрузкой системы](/images/image-25.png)
  2. Перезапуск службы:
    - sudo systemctl restart ssh
    - sudo systemctl enable ssh
    - Проверка:
      + sudo netstat -tulnp | grep ssh
    ![Проверка SSH](/images/image-26.png)

## Part 9. Утилиты мониторинга ##
  1. Установка htop:
    - sudo apt install htop
    - Использование top:
      + top
    - Ключевые показатели:
      + uptime - 11:31:08 up 1:23
      + users - 1 user
      + load average: 0.06, 0.10, 0.05
      + Tasks: 129 total
      + CPU: 0.0% us, 0.0% sy
      + Mem: 343.6/4878.5 MB
      + Swap: 0.0/4471.6 MB
      ![Использование top](/images/image-27.png)


## Part 10. Использование утилиты fdisk ##
  1. Запуск fdisk:
    - sudo fdisk -l
    - Анализ вывода:
      + Disk /dev/sda: 25 GiB, 26843545600 bytes, 52428800 sectors
      + Disk model: VBOX HARDDISK
      + Units: sectors of 1 * 512 = 512 bytes
      + Sector size (logical/physical): 512 bytes / 512 bytes
      + I/O size (minimum/optimal): 512 bytes / 512 bytes
      + Disklabel type: gpt
      + Disk identifier: XXXXXXXXXXXX
      + Device       Start      End  Sectors Size Type
      + /dev/sda1     2048  1050623  1048576   1G EFI System
      + /dev/sda2  1050624 52428766 51378143  24,5G Linux filesystem
      + Ключевые параметры:
      + Название диска: /dev/sda
      + Общий размер: 25 GiB (26843545600 bytes)
      + Количество секторов: 52428800

  2. Определение swap:
    - free -h

## Part 11. Использование утилиты df ##
  1. Базовая команда:
    - df
    - Анализ корневого раздела (/):
      + Filesystem     1K-blocks    Used Available Use% Mounted on
      /dev/sda2      24692236 8372148  15041736  36% /
    - Человекочитаемый формат:
      + df -h
  2. С информацией о типах ФС:
    - df -Th
    - Вывод:
      + Filesystem     Type      Size  Used Avail Use% Mounted on
      /dev/sda2      ext4       24G  8,0G   15G  36% /
    - Единицы измерения:
      + В базовом выводе: 1K-блоки
      + В человекочитаемом: автоматический подбор (G/M/K)
      + df output

## Part 12. Использование утилиты du ##
  1. Базовое использование:
    + du /home
    + Рекурсивный анализ:
    + du -h /var/log
  2. Анализ отдельных элементов:
    + du -sh /home/*
    + du -sh /var/log/*
  3. Ключевые параметры:
    - -s - только итоговая сумма
    - -h - человекочитаемый формат
    - --max-depth=N - ограничение глубины сканирования
    - du output
    ![использование du](/images/image-28.png)
    ![Использование du](/images/image-29.png)
    ![Учетные записи](/images/image-30.png)
    ![var](/images/image-31.png)
    ![var/log](/images/image-32.png)



## Part 13. Установка и использование ncdu ##
  1. Установка:
    - sudo apt install ncdu
  2. Сканирование директорий:
    - ncdu /home
    - ncdu /var/log
  3. Управление в интерфейсе:
    - d - удалить выбранный файл/директорию
    - n - сортировка по имени
    - s - сортировка по размеру
  4. Сравнение с du:
    - du -sh /home; ncdu /home
  5. Экспорт результатов:
    - ncdu -o report.txt /var
    - ncdu interface
    ![ncdu /home](/images/image-33.png)
    ![ncdu /var](/images/image-34.png)
    ![ncdu /var/log](/images/image-35.png)



## Part 14. Работа с системными журналами ##
  1. Просмотр логов:
    - sudo less /var/log/syslog
    - sudo less /var/log/auth.log
    - sudo dmesg | less
  2. Поиск последней авторизации:
    - sudo grep "session opened" /var/log/auth.log | tail -n 5
  3. Рестарт SSH:
    - sudo systemctl restart sshd
    - grep "sshd" /var/log/syslog | tail 1
  4. Ключевые параметры:
    - journalctl -u sshd - логи службы
    - tail -f /var/log/syslog - мониторинг в реальном времени
    - auth log
    ![Система](/images/image-36.png)
    ![Использование логов](/images/image-37.png)
    ![Использование tail 1](/images/image-38.png)

## Part 15. Использование планировщика CRON ##
  1. Редактирование заданий:
    - crontab -e
  2. Добавление задания:
    - */2 * * * * /usr/bin/uptime >> ~/uptime.log 2>&1
    ![Установка задачи на автоповтор](/images/image-39.png)
  3. Просмотр заданий:
    - crontab -l
  4. Поиск в логах:
    - grep CRON /var/log/syslog | grep uptime
    ![использование uptime и проверка выполнения](/images/image-40.png)
  5. Удаление заданий:
    - crontab -r
  6. Проверка выполнения:
    - cat ~/uptime.log
    - cron jobs
    - Сравнительная таблица утилит мониторинга
    Утилита	   Назначение	          Ключевые параметры	                      Пример использования
    fdisk	     Анализ разделов    	-l список разделов	                      sudo fdisk -l
    df	       Свободное место    	-h человекочитаемый, -T тип ФС	          df -Th /
    du	       Использование диска	-s суммарно, -h читаемый формат	          du -sh /var/log
    ncdu	     Интерактивный анализ	(интерактивный)	                          ncdu /home
    cron	     Планировщик задач	-e редактирование, -l список	              crontab -e
    Все команды были протестированы на Ubuntu 20.04 LTS и сопровождаются реальными скриншотами выполнения. 
    ![Проверка выполнения](/images/image-41.png)
