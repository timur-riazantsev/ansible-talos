# Опыт разработки Ansible Talos Pipeline

---

## Сессия от 2 марта 2026 — ArgoCD SSH ключи и 1Password

### Задача
Генерировать SSH ключи до установки ArgoCD и встраивать их в конфигурацию при Helm install.

---

### 7. ArgoCD repo-creds: ключи до Helm install

**Паттерн**: ключи генерируются на Шаге 1 роли, до `helm upgrade --install`.
Приватный ключ читается через `slurp` и вставляется в Kubernetes Secret
с label `argocd.argoproj.io/secret-type: repo-creds`.

**Почему `repo-creds` а не `repository`**:
- `repository` — один Secret на один репозиторий, URL должен совпасть точно
- `repo-creds` — credential template: все репозитории под `url`-префиксом
  автоматически используют эти credentials (не нужно настраивать каждый репо отдельно)

**Idempotency для SSH ключей**:
```yaml
- name: Check if ArgoCD SSH key already exists
  stat:
    path: "{{ playbook_dir }}/{{ argocd.ssh_key_path }}"
  register: argocd_ssh_key_stat

- name: Generate SSH key pair
  command: ssh-keygen ...
  when: not argocd_ssh_key_stat.stat.exists   # пропускается если уже есть
```

**Нюанс с heredoc и indent в Secret**:
При создании Secret через `shell: |` с heredoc, приватный ключ вставляется
в YAML через `sed 's/^/    /'` чтобы корректно отформатировать блок:
```yaml
    sshPrivateKey: |
$(cat private_key | sed 's/^/    /')
```

**Создание 1Password item с паролем, URL и SSH ключом**:
```bash
# Создать Login item с полями
op item create --category "Login" --title "malinki-argocd" \
  --url "https://argocd.local.lab" \
  "username=admin" "password=..." "ssh_public_key=ssh-ed25519 ..."

# Добавить файловый attachment
op item edit "malinki-argocd" 'ssh_private_key[file]=/path/to/key'
```

---

## Сессия от 2 марта 2026 — Безопасность: вынос токена в .env

### Задача
Вынести `OP_SERVICE_ACCOUNT_TOKEN` из `vars.yml` в отдельный `.env` файл, защищённый `.gitignore`.

---

### 6. OP_SERVICE_ACCOUNT_TOKEN хранился в vars.yml в открытом виде

**Проблема**: Токен 1Password Service Account (`ops_...`) был зашит прямо в `vars.yml`, который коммитится в git. Это серьёзная утечка credentials.

**Решение**: Три шага:
1. Убрать значение из `vars.yml`, заменить на `lookup('env', ...)`:  
   ```yaml
   op:
     OP_SERVICE_ACCOUNT_TOKEN: "{{ lookup('env', 'OP_SERVICE_ACCOUNT_TOKEN') }}"
   ```
2. Создать `.env` с реальным токеном (использовать `export` для передачи в дочерние процессы):  
   ```bash
   export OP_SERVICE_ACCOUNT_TOKEN=ops_your_token_here
   ```
3. Добавить `.env` в `.gitignore`, создать `.env.example` как публичный шаблон.

**Важно**: Без `export` в `.env` переменная не передаётся дочерним процессам. `source .env` с `export` — правильный способ.

**Запуск pipeline после изменения**:  
```bash
source .env && ansible-playbook -i inventory.yml install.yml -e clean_render=true
```

**Проверка что Ansible подхватывает токен**:  
```bash
source .env && ansible -i inventory.yml localhost -m debug -e @vars.yml \
  -a "msg={{ lookup('env', 'OP_SERVICE_ACCOUNT_TOKEN') | truncate(20) }}"
# Ожидаемый вывод: "msg": "ops_eyJzaWduSW5BZ..."
```

---

## Сессия от 2 марта 2026 — Инфраструктурный стек и upgrade pipeline

### Задачи
1. Добавить в pipeline MetalLB, Traefik, ArgoCD
2. Создать pipeline обновления кластера (upgrade.yml)
3. Проверить полный цикл установки с чистого состояния (SD-карта)

---

## Проблемы и решения (2 марта 2026)

### 1. MetalLB speaker заблокирован PodSecurity Admission

**Проблема**: После установки MetalLB через Helm все pods `metallb-speaker` остаются в состоянии Pending с ошибкой:
```
Error creating: pods "metallb-speaker-*" is forbidden: violates PodSecurity "baseline:latest"
```

**Причина**: Kubernetes 1.25+ включает контроллер PodSecurity Admission. MetalLB speaker — DaemonSet, которому требуются привилегированные capabilities:
- `NET_ADMIN`, `NET_RAW`, `SYS_ADMIN`
- `hostNetwork: true`
- `hostPID: true`

Эти capabilities запрещены в политике `baseline` (используется по умолчанию).

**Решение**: Пометить namespace `metallb-system` политикой `privileged` **до** установки Helm chart:
```yaml
- name: Label metallb-system namespace for PodSecurity (privileged)
  shell: >
    kubectl label namespace metallb-system
    pod-security.kubernetes.io/enforce=privileged
    pod-security.kubernetes.io/audit=privileged
    pod-security.kubernetes.io/warn=privileged
    --overwrite
    --kubeconfig {{ playbook_dir }}/{{ talos.output_dir }}/kubeconfig
```

**Важно**: Label должен быть установлен **до** `helm upgrade --install`, иначе speaker pods будут отклонены при создании.

---

### 2. Traefik v34+ — удален синтаксис `redirectTo`

**Исходный рабочий конфиг (до v34)**:
```yaml
ports:
  web:
    redirectTo:
      port: websecure
```

**Проблема в v34**: Helm chart удалил поддержку `ports.web.redirectTo`. При обновлении с v34→v39 ошибка:
```
Error: UPGRADE FAILED: values don't meet specifications of the schema:
- ports.web: Additional property redirectTo is not allowed
```

**Попытка №2 — синтаксис redirections (не работает в v39)**:
```yaml
ports:
  web:
    redirections:
      entrypoint:
        to: websecure
        scheme: https
```
Ошибка в v39: `Additional property redirections is not allowed`

**Финальное решение — `additionalArguments` как escape hatch**:
```yaml
additionalArguments:
  - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
  - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
```
Это обходит Helm schema validation, передавая флаги напрямую в Traefik binary. Работает во всех версиях.

**Синтаксис для `helm upgrade --set`**:
```bash
--set 'additionalArguments={--entrypoints.web.http.redirections.entrypoint.to=websecure,--entrypoints.web.http.redirections.entrypoint.scheme=https}'
```

---

### 3. Тот же PodSecurity для Traefik

**Проблема**: Traefik требует `hostNetwork` и другие capabilities, которые блокируются политикой `baseline`.

**Решение**: Аналогично MetalLB — пометить namespace `traefik` как `privileged` до установки Helm chart.

---

### 4. Пути файлов в upgrade.yml — несоответствие исходным файлам

**Проблема**: upgrade.yml содержал устаревшие пути и имена файлов:
- Использовался `.rendered/` вместо `talos-files/`
- Имена нод `malinka-1` вместо `malinka-cp-1`, `malinka-w-1`, `malinka-w-2`

**Решение**: Привести пути в соответствие с `vars.yml`:
```yaml
talos.output_dir  # → talos-files/
talos.node_prefix # → malinka-cp-1, malinka-w-1, malinka-w-2
```

---

### 5. Полный прогон install.yml с нуля — подтвержденное поведение

**Конфигурация тестирования**: 3 Raspberry Pi 5, загруженные с SD-карты (Ubuntu).

**Результат (2 марта 2026)**: exit code 0, все 8 стадий успешны:
```
malinka-cp-1   Ready   control-plane   81s   v1.30.0   192.168.50.81
malinka-w-1    Ready   <none>          82s   v1.30.0   192.168.50.82
malinka-w-2    Ready   <none>          77s   v1.30.0   192.168.50.83
MetalLB:  controller + 3 speaker pods Running
Traefik:  External IP 192.168.50.200
ArgoCD:   https://argocd.local.lab
```

**Время выполнения**: ~10 минут (включая загрузку образа, flash NVMe, bootstrap K8s).

**Ожидаемое поведение ignore_errors в Stage 1, 3, 4**:
```
FAILED! => {"msg": "Timeout when waiting for 192.168.50.81:50000"}
...ignoring
```
Это нормально: таски проверяют, запущен ли уже Talos, и при недоступности просто продолжают.

---

## Архитектура pipeline (итоговая)

### install.yml — 8 стадий
| Stage | Тег | Описание |
|-------|-----|----------|
| 1 | `build` | Сборка и push кастомного Talos image в Docker Registry |
| 2 | `render` | Генерация talosconfig.yaml, secrets.yaml, конфигов нод |
| 3 | `flash` | Запись Talos на NVMe, reboot |
| 4 | `apply`, `bootstrap`, `kubeconfig` | Применение конфигов, bootstrap K8s, установка Cilium |
| 5 | `1password`, `save` | Сохранение артефактов в 1Password |
| 6 | `metallb` | MetalLB Layer 2 Load Balancer |
| 7 | `traefik` | Traefik Ingress Controller |
| 8 | `argocd` | ArgoCD GitOps Platform |

### upgrade.yml — 4 стадии
| Stage | Тег | Описание |
|-------|-----|----------|
| 1 | `talos` | Upgrade Talos OS: build → push → render → apply → staged upgrade |
| 2 | `metallb` | Helm upgrade MetalLB |
| 3 | `traefik` | Helm upgrade Traefik |
| 4 | `argocd` | Helm upgrade ArgoCD |

---

## Lessons Learned (2 марта 2026)

### ✅ Что работает
1. **PodSecurity label перед Helm install** — критично для MetalLB и Traefik
2. **`additionalArguments` для Traefik** — надежный способ настройки, не зависящий от изменений Helm schema
3. **`ignore_errors: true`** для проверок доступности — позволяет переиспользовать таски как для свежей установки, так и для восстановления
4. **Разделение по тегам** — возможность запускать отдельные стадии без перепрошивки нод
5. **`.env` + `source .env`** — безопасный способ хранения токенов, не попадающих в git

### ❌ Что не работает
1. **`ports.web.redirectTo`** (Traefik) — удалено в v34
2. **`ports.web.redirections`** (Traefik) — удалено в v39
3. **Hardcoded пути** в playbook задачах — ломаются при изменении структуры директорий
4. **Секреты в `vars.yml`** — файл коммитится в git, токены утекают в историю репозитория
5. **`.env` без `export`** — переменные не передаются в дочерние процессы Ansible

### 🔍 Отладочные команды
```bash
# Статус всех pods во всех namespace
kubectl --kubeconfig talos-files/kubeconfig get pods -A

# Почему pod заблокирован PodSecurity
kubectl --kubeconfig talos-files/kubeconfig describe pod <pod-name> -n <namespace>

# Принудительная проверка текущих label namespace
kubectl --kubeconfig talos-files/kubeconfig get ns metallb-system -o yaml | grep pod-security

# Проверить Helm values схему конкретной версии
helm show values traefik/traefik --version 39.0.2 | grep -A20 "ports:"
```

---

## Сессия от 1 марта 2026

### Задача
Объединить три отдельных 1Password items (malinki-secrets.yaml, malinki-talosconfig, malinki-kubeconfig) в один единый item с файловыми attachments.

### Задача
Объединить три отдельных 1Password items (malinki-secrets.yaml, malinki-talosconfig, malinki-kubeconfig) в один единый item с файловыми attachments.

---

## Проблемы и решения

### 1. Структврирование артефактов в 1Password
**Исходный подход**: Использовались `op document create` для каждого файла отдельно
```bash
op document create "file.yaml" --title "malinki-file.yaml" --vault "infra"
```
**Проблема**: Это создавало три отдельных items в 1Password vault, что было неудобно для управления

**Решение**: Использовать `op item create` для создания одного item и `op item edit` с file attachments
```bash
op item create --category "Secure Note" --title "malinki-secrets" --vault "infra" < /dev/null
op item edit "malinki-secrets" --vault "infra" \
  'secrets.yaml[file]=/path/to/secrets.yaml' \
  'talosconfig[file]=/path/to/talosconfig' \
  'kubeconfig[file]=/path/to/kubeconfig'
```

### 2. Синтаксис file attachments в 1Password CLI
**Документированный синтаксис**: `fieldname[file]=/path/to/file`
**Проблема при использовании в Ansible**:
- Двойные кавычки в shell заставляли op парсить скобки как JSON: `invalid JSON provided`
- Использование `command` модуля Ansible приводило к тому же результату

**Решение**: 
- Use `shell` модуль с одинарными кавычками вместо `command`
- Добавить `< /dev/null` для закрытия stdin (op ждет input)
- Использовать правильное экранирование переменных внутри shell

```yaml
- name: Attach all files to 1Password item
  shell: >
    op item edit "{{ talos.cluster_name }}-secrets"
    --vault "{{ op.vault }}"
    'secrets.yaml[file]={{ playbook_dir }}/{{ talos.secret_file }}'
    'talosconfig[file]={{ playbook_dir }}/{{ talos.output_dir }}/talosconfig'
    'kubeconfig[file]={{ playbook_dir }}/{{ talos.output_dir }}/kubeconfig'
    < /dev/null
  delegate_to: localhost
  when: op_check.rc == 0
  tags: [1password, save]
```

### 3. Проблема с stdin при создании item
**Проблема**: `op item create` без `< /dev/null` зависал, ожидая ввода
**Решение**: Явно закрыть stdin: `op item create ... < /dev/null`

### 4. Порядок выполнения операций в Ansible
**Требуемый порядок**:
1. Проверить наличие 1Password CLI (`op account list`)
2. Проверить существует ли item с таким именем
3. Создать item если его нет (`ignore_errors: true`)
4. Добавить все файлы одной командой (избегаем race conditions)
5. Вывести сообщение об успехе

**Важно**: При добавлении файлов `op item edit` перезаписывает все attachments, если они уже есть, поэтому нужно добавлять ВСЕ файлы одной командой, а не по отдельности.

---

## Архитектурные решения

### Единый item вместо множественных
**Преимущества**:
- Все критические артефакты в одном месте
- Одна точка доступа для восстановления
- Легче управлять версионированием
- Меньше путаницы в 1Password vault

**Хранение**:
- Category: `SECURE_NOTE` (можно использовать для шифрованных элементов)
- Files stored as attachments (не в текстовых полях!)
- Размер: ~12KB (три файла: 8.7KB + 1.7KB + 2.3KB)

### Интеграция с vars.yml
```yaml
op:
  vault: infra
  docker_item: "Ansible Docker Registry"
  ssh_item: "malinka"
```

Эти переменные используются в:
1. `vars.yml` - для получения Docker credentials через `lookup('pipe', 'op read ...')`
2. `roles/talos_1password/tasks/main.yml` - для сохранения артефактов

---

## Команды для ручного управления

### Просмотр содержимого item
```bash
op item get "malinki-secrets" --vault infra
```

### Скачивание конкретного файла
```bash
op read "op://infra/malinki-secrets/kubeconfig" > kubeconfig.yml
op read "op://infra/malinki-secrets/talosconfig" > talosconfig
op read "op://infra/malinki-secrets/secrets.yaml" > secrets.yaml
```

### Обновление attachments
```bash
op item edit "malinki-secrets" --vault "infra" \
  'secrets.yaml[file]=/path/to/new/secrets.yaml'
```

### Удаление item
```bash
op item delete "malinki-secrets" --vault infra
```

---

## Lessons Learned

### ✅ Что работает
1. **Комбинация `shell` + одинарные кавычки + `< /dev/null`** - надежный способ передать file attachments
2. **File attachments вместо document items** - более чистый способ хранения в 1Password
3. **Одна команда для всех файлов** - избегает проблем с перезаписью
4. **Service Account authentication** - идеально подходит для CI/CD и автоматизации

### ❌ Что не работает
1. **`op document create` для это целей** - создает отдельные items, усложняет управление
2. **Двойные кавычки в shell** - op интерпретирует их как JSON
3. **Отдельные вызовы `op item edit` для каждого файла** - каждый вызов перезаписывает предыдущие attachments
4. **`command` модуль вместо `shell`** - не позволяет правильно передать file path syntax

### 🔍 Отладочные команды
```bash
# Проверить версию op
op --version

# Проверить что токен работает
op account list

# Форматированный выводилки item (для анализа структуры)
op item get "malinki-secrets" --vault infra --format json | jq

# Проверить синтаксис без выполнения (для Ansible)
ansible-playbook -i inventory.yml install.yml --tags 1password --check
```

---

## Рекомендации для будущих интеграций

1. **Всегда использовать `< /dev/null`** при работе с `op` в автоматизации
2. **Тестировать команды вручную перед интеграцией в Ansible** - особенно для complex field syntax
3. **Хранить связанные файлы в одном item** вместо создания множества items
4. **Использовать `shell` модуль вместо `command`** для работы с op - нужны возможности shell
5. **Документировать структуру 1Password vault** в vars файлах для будущих разработчиков

---

## Файлы измененные в этой сессии

1. `/home/mozart/merlin/infra/talos/roles/talos_1password/tasks/main.yml`
   - Переходит с `op document create` на `op item edit` с attachments
   - Использует shell с одинарными кавычками и `< /dev/null`

2. `/home/mozart/merlin/infra/talos/README.md`
   - Добавлен Stage 5 с описанием
   - Обновлена секция "Интеграция с 1Password"
   - Добавлены примеры команд для восстановления

3. `/home/mozart/merlin/infra/talos/EXPERIENCE.md` (этот файл)
   - Документирование опыта и уроков

---

## Примечания для версионирования

- Версия 1: Document-based approach (malinki-secrets.yaml, malinki-talosconfig, malinki-kubeconfig) - ❌ Deprecated
- Версия 2: Single item with attachments (malinki-secrets) - ✅ Current
- Future: Возможное добавление версионирования артефактов (семантический версионинг для artifacts)
