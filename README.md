# Настройка SSH-доступа к GitHub

Практическая работа от 5 декабря 2026 года. Среда — macOS. [Учебный репозиторий](https://github.com/sly00hatter/github-ssh-practice).

## 1. SSH-клиент и ключевая пара

Проверка версий показала, что OpenSSH и Git уже установлены.

```text
$ ssh -V
OpenSSH_10.5p1, LibreSSL 3.3.6
$ git --version
git version 2.55.0
```

Для практики создан отдельный ключ ED25519. При генерации задана парольная фраза.

```bash
ssh-keygen -t ed25519 -C "github-ssh-practice" -f ~/.ssh/id_ed25519_github_practice
ssh-keygen -lf ~/.ssh/id_ed25519_github_practice.pub
ssh-keygen -y -P '' -f ~/.ssh/id_ed25519_github_practice >/dev/null
```

Публичный ключ сохранён в `~/.ssh/id_ed25519_github_practice.pub`. Отпечаток ключа — `SHA256:/zlceFmMMdIoliDX/Yl0Ndrm4P90RGtiJBVt8YlvE1g`. Права на приватный файл — `600`. Попытка открыть его с пустой парольной фразой завершилась сообщением `incorrect passphrase supplied to decrypt private key`.

## 2. Добавление публичного ключа в GitHub

Публичный ключ зарегистрирован в **Settings → SSH and GPG keys → New SSH key** как **Authentication Key** с названием **MacBook — SSH practice**. Отпечаток в GitHub совпал с локальным.

![GitHub подтвердил добавление ключа MacBook — SSH practice](evidence/github-key-added.jpg)

## 3. Проверка подключения

Ключ загружен в `ssh-agent`. Парольная фраза введена при выполнении `ssh-add`.

```bash
eval "$(/usr/bin/ssh-agent -s)"
/usr/bin/ssh-add ~/.ssh/id_ed25519_github_practice
ssh -F /dev/null -o IdentitiesOnly=yes -o HostKeyAlgorithms=ssh-ed25519 \
  -i ~/.ssh/id_ed25519_github_practice -T git@github.com
```

При первом подключении отпечаток сервера сверен с [документацией GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints), после чего ключ сервера добавлен в `known_hosts`. SSH-аутентификация прошла без повторного ввода парольной фразы. Вывод команды:

```text
Hi sly00hatter! You've successfully authenticated, but GitHub does not provide shell access.
```

## 4. Клонирование, коммит и отправка по SSH

Для клонирования и отправки Git использовал SSH с учебным ключом. Параметр `BatchMode=yes` отключил интерактивные запросы SSH, а `IdentitiesOnly=yes` ограничил выбор указанным ключом.

```bash
export GIT_SSH_COMMAND='/usr/bin/ssh -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes -o HostKeyAlgorithms=ssh-ed25519 -i ~/.ssh/id_ed25519_github_practice'
git clone git@github.com:sly00hatter/github-ssh-practice.git
cd github-ssh-practice
git remote -v
git add README.md evidence/github-key-added.jpg
git commit -m "Document GitHub SSH practice"
git push origin main
```

SSH-адрес `origin` — `git@github.com:sly00hatter/github-ssh-practice.git`. Коммит `7998414` отправлен в ветку `main` без интерактивного ввода. Ниже фактический вывод.

```text
$ git clone git@github.com:sly00hatter/github-ssh-practice.git
Cloning into '/tmp/github-ssh-practice.edQuPfqq/github-ssh-practice'...

$ git push origin main
To github.com:sly00hatter/github-ssh-practice.git
   63692f5..7998414  main -> main
```
