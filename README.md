# Лабораторная работа №8. WireGuard с разграничением доступа

Вариант №5. Ansible развёртывает WireGuard и правила nftables на трёх узлах Ubuntu Server 24.04 LTS.

| Узел | Host-only IP | VPN IP |
| --- | --- | --- |
| ansible-ctl | 192.168.56.10 | нет |
| wg-gateway | 192.168.56.102 | 10.50.0.1 |
| wg-node1 | 192.168.56.103 | 10.50.0.2 |
| wg-node2 | 192.168.56.104 | 10.50.0.3 |

## Воспроизведение стенда

1. Создайте четыре ВМ в VirtualBox. Подключите их к одной сети Host-only для SSH и к NAT для загрузки пакетов. На управляемых узлах включите OpenSSH и настройте доступ по SSH-ключу с управляющего узла. Проверьте адреса и пользователей в `inventory/hosts.yml`. Пользователям на узлах нужен доступ к `sudo`.
2. Установите на управляющей ВМ Ansible и `wireguard-tools`. Из корня проекта выполните `ansible-galaxy collection install -r requirements.yml -p ./collections`.
3. Сгенерируйте по одной паре ключей WireGuard для каждого узла (`wg genkey`, `wg pubkey`). Создайте собственный зашифрованный файл командой `ansible-vault create inventory/group_vars/all/vault.yml`. Имена шести переменных указаны в `inventory/group_vars/all/main.yml`: по `private_key` и `public_key` для `gateway`, `node1` и `node2`. Используйте только свои ключи. Рабочий Vault и пароль в Git не добавляйте.
4. Примените роль: `ansible-playbook playbooks/site.yml --ask-vault-pass -K`. Введите пароль Vault и пароль sudo по соответствующим запросам.
5. Для проверки запустите на wg-node2 тестовые HTTP-сервисы на 8080 и 8081, привязанные к 10.50.0.3. С wg-node1 должен отвечать только 8080. Для проверки смены правила установите `wireguard_allowed_tcp_port: 8081` в `inventory/group_vars/all/main.yml`, повторите playbook и убедитесь, что 8081 отвечает, а 8080 недоступен. Управляющий SSH по Host-only должен сохраниться.

Повторное применение playbook без изменений должно завершиться с `changed=0` на всех трёх узлах.
