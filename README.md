Lighthouse Role
=========

Ansible-роль для установки и настройки Lighthouse.

Requirements
------------

- Debian или Ubuntu
- Nginx
- Ansible 2.14+

Role Variables
--------------

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| `lighthouse_archive_url` | `master` | Версия или commit Lighthouse |
| `lighthouse_archive_path` | `/var/www/lighthouse` | Каталог установки |
| `lighthouse_extract_path` | `80` | Порт Nginx |
| `lighthouse_root` | `_` | Имя виртуального хоста |
| `lighthouse_server_name` | `/etc/nginx/sites-available/lighthouse` | Путь к конфигурации |
| `lighthouse_listen_port` | `80`  | Порт, который слушает lighthouse |

Example Playbook
----------------

```yaml
---
- name: Install Lighthouse
  hosts: lighthouse
  become: true

  pre_tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

  roles:
    - role: lighthouse
      lighthouse_listen_port: 80
```

License
-------

MIT

Author Information
------------------

Novoselov Viktor Ivanovich. Currently a student at Netology.
