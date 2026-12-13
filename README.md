# Лабораторная работа 2 - Ansible + Caddy

## Задача:

На целевом сервере установить Ansible и вебсервер Caddy и поделать с ними штуки

## Содержимое репозитория

Хотя в работе не было сказано, что к отчету надо прилагать какие-то файлы, было решено приложить парочку важных солидности ради:

- `screenshots/` - говорят что изображения стоит хранить отдельной папкой, слабо понимаю, зачем, но пусть будет
- `Caddyfile.j2` - шаблон конфигурации Caddy с переменными, которые потом заполняет Ansible, чтобы родить HTTP-ответ с нашим сайтом
- `index.html` - файл с сайтом
- `main.yml` - шаги (команды) для воспроизведения плейбуком (playbook) - то есть все, что нужно сделать Ansible-у, чтобы задеплоить наше творчество (сайт)

## Ход работы

### Подготовка: Получение ВМ, установка и настройка Caddy и Ansible

После получения доступа к ВМ и установки Ansible мы пробуем выполнить команду записи в текстовый файл:

![Скриншот 1](screenshots/img1)

Как видно, файл был создан, и его содержимое совпадает с заданным в команде. После этого другой командйо файл был удалён.

Для более сложных инструкций нужно создать Ansible Playbook. Для этого мы создали папку roles и в ней роль caddy_deploy. В файле `roles/caddy_deploy/tasks/main.yml` описаны шаги выполнения.

```yml
---
# tasks file for caddy_deploy

- name: Install prerequisites
  apt:
    pkg:
    - debian-keyring
    - debian-archive-keyring
    - apt-transport-https
    - curl

- name: Add key for Caddy repo
  apt_key:
    url: https://dl.cloudsmith.io/public/caddy/stable/gpg.key
    state: present
    keyring: /usr/share/keyrings/caddy-stable-archive-keyring.gpg

- name: add Caddy repo
  apt_repository:
    repo: "deb [signed-by=/usr/share/keyrings/caddy-stable-archive-keyring.gpg] https://dl.cloudsmith.io/public/caddy/stable/deb/debian any-version main"
    state: present
    filename: caddy-stable

- name: add Caddy src repo
  apt_repository:
    repo: "deb-src [signed-by=/usr/share/keyrings/caddy-stable-archive-keyring.gpg] https://dl.cloudsmith.io/public/caddy/stable/deb/debian any-version main"
    state: present
    filename: caddy-stable

- name: Install Caddy webserver
  apt:
    name: caddy
    update_cache: yes
    state: present

- name: Create config file
  template:
    src: templates/Caddyfile.j2 # Откуда берем
    dest: /etc/caddy/Caddyfile # Куда кладем

- name: Install custom index page
  ansible.builtin.copy:
    src: index.html
    dest: /usr/share/caddy/index.html
    owner: caddy
    group: caddy
    mode: '0644'

- name: Reload with new config
  service:
    name: caddy
    state: reloaded
```

Запуск плейбука:

![Скриншот 2](https://github.com/user-attachments/assets/e030ddd3-7f91-4e71-a7cd-c658ff6a9b77)

### Задание 1: Переписать пример с созданием и удалением файла на плейбук формат

Для задания была создана роль `file_playbook`.

```yml
- name: Create file with content
  ansible.builtin.copy:
    dest: $HOME/test.txt
    content: |
      Hello from Ansible!
    mode: '0644'

- name: Add line to file
  ansible.builtin.lineinfile:
    path: $HOME/test.txt
    line: "NEW LINE"
    state: present
    create: true

- name: Delete file
  ansible.builtin.file:
    path: $HOME/test.txt
    state: absent

```

Запуск плейбука:

![Скриншот 3](screenshots/img2)

### Задание 2: “Расширить” конфиг вебсервера Caddy любым функционалом по желанию

Выбрано было добавить несколько заголовков и перенаправление запроса на примере веселого сайтик index.html

Для этого особых команд не требуется, просто открываем и дописываем / создаем (в случае .html) файлы:

```
root@psmy:~# nano /root/roles/caddy_deploy/files/index.html
root@psmy:~# nano /root/roles/caddy_deploy/tasks/main.yml
root@psmy:~# nano /root/roles/caddy_deploy/templates/Caddyfile.j2
```
Для реализации перенаправления (оно может быть полезно, например, когда мы заменяем старую версию сайта на новую в пределах компании и запросы со старой версии, на которую еще могут попадать пользователи, мы можем перенаправлять на новую автоматически) нужно довить в Caddyfile.j2 строку:

```
redir /old / permanent
```

То есть запрос на страницу /old будет переведен на просто страницу / - есть вероятность, что пользователь этого даже не заметит. Более скрытно можно было бы переписывать запрос:

```
rewrite /old / 
```

То есть обрабатывать запрос к странице /old как запрос к / . Обычно это менее заметно пользователю, но так как у нас страничка маленькая и грузится быстро, особой разницы нет, а вставлять в код обе версии нет смысла.

Для создания заголовков в тот же Caddyfile.j2 добавляем:

```
header {
	X-Content-Type-Options "nosniff"
	Referrer-Policy "strict-origin-when-cross-origin"
}
```

Мы добавили два заголовка, не сказать чтобы жизненно необходимые учебному сайту, но присутствующие в подавляющем большинстве сайтов нормальных - первый запрещает браузеру «угадывать» тип файла по его содержимому (так называемый MIME-sniffing) и заставляет строго верить заголовку Content-Type от сервера (при условии, что он их предоставляет, это убережет пользователя от скачивания замаскированных под картинки или иные безопасные файлы исполняемых файлов с вирусами или чем еще), а второй управляет тем, какой адрес текущей страницы браузер передаёт в заголовке Referer при переходе по ссылке или запросе ресурсов (таким образом при нашей настройке например внешний сайт видит, откуда пришёл трафик, но не получает чувствительные части URL (например, токены или ID документов). Убедиться, что эти заголовки есть, можем через F12 открыть режим разработчика на нашей странице, перейти во вкладку сеть и, перезапустив сайт, открыть документ нашей страницы и посмотреть вкладку Заголовки:

![Заголовки](screenshots/headers.png)

Как видим, у ответа действительно появились заголовки, которые мы создали

Ну и покажем вид созданного сайтика:

![Страница1](screenshots/page1.png)

![Страница2](screenshots/page2.png)

## Вывод

Мы узнали очередной способ хостить сайты, конкретно этот хорош надежностью и воспроизводимостью и быстротой поднятия
