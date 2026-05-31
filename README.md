# Домашнее задание к занятию 4 «Работа с roles»
## Роль Lighthouse

**Выполнил:** Dudnikov-Daniil

##  Навигация

| Репозиторий | Ссылка |
|-------------|--------|
| [vector-role](https://github.com/DudnikovDaniil/vector-role) | Роль Vector |
| [lighthouse-role](https://github.com/DudnikovDaniil/lighthouse-role) | Текущий репозиторий |
| [ansible-playbook](https://github.com/DudnikovDaniil/ansible-playbook) | Основной playbook |

---

[![Ansible](https://img.shields.io/badge/Ansible-2.20+-blue.svg)](https://www.ansible.com/)
[![Nginx](https://img.shields.io/badge/Nginx-1.24-green.svg)](https://nginx.org/)

##  Описание

Роль для установки и настройки **Lighthouse** — веб-интерфейс для мониторинга ClickHouse.

##  Структура роли

![Lighthouse Role Tree](images/lighthouse-role-tree.png)
![Lighthouse Web](images/lighthouse-web.png)

##  Ссылки на файлы роли

| Файл | Описание |
|------|----------|
| [defaults/main.yml](defaults/main.yml) | Переменные по умолчанию |
| [handlers/main.yml](handlers/main.yml) | Обработчики |
| [tasks/main.yml](tasks/main.yml) | Основные задачи |
| [templates/lighthouse.conf.j2](templates/lighthouse.conf.j2) | Конфигурация nginx |

##  Переменные

| Переменная | Значение по умолчанию | Описание |
|------------|----------------------|----------|
| `lighthouse_repo` | `https://github.com/VKCOM/lighthouse.git` | Репозиторий Lighthouse |
| `lighthouse_version` | `master` | Ветка/тег |
| `lighthouse_port` | `8080` | Порт для веб-интерфейса |

##  Использование

```bash
- hosts: all
  become: yes
  roles:
    - lighthouse-role
  vars:
    lighthouse_port: 9090
```

##  Версии

| Тег | Версия |
|-----|--------|
| v1.0.0 | Initial release |
