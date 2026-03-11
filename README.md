# Talos Kubernetes - Автоматизированный пайплайн развертывания

Этот репозиторий содержит Ansible-пайплайн для автоматизированного развертывания кластера Kubernetes на базе [Talos Linux](https://www.talos.dev/) с полным стеком инфраструктуры (MetalLB, Traefik, ArgoCD).

Особенность данного пайплайна заключается в том, что он берет «чистые» сервера с загруженной по умолчанию ОС (например, Ubuntu с SD-карты), собирает кастомный образ Talos, генерирует конфигурации, стирает NVMe диски, прошивает на них Talos, перезагружает хосты и автоматически собирает их в готовый к работе Kubernetes кластер с инфраструктурой для GitOps.

## Оглавление
- [Требования](#требования)
- [Структура проекта](#структура-проекта)
- [Настройка конфигурации](#настройка-конфигурации)
- [Этапы работы пайплайна (Stages)](#этапы-работы-пайплайна-stages)
- [Использование](#использование)
- [Обновление кластера](#обновление-кластера)
- [Интеграция с 1Password](#интеграция-с-1password)
- [Артефакты](#артефакты)
- [Дополнительная документация](#дополнительная-документация)

---

## Требования

### На локальной машине (где запускается Ansible):
*   **Ansible** (для оркестрации)
*   **talosctl** (утилита управления Talos)
*   **kubectl** (утилита управления Kubernetes)
*   **talhelper** v3.1.5+ (утилита для генерации конфигураций Talos)
*   **Helm** v3.19.0+ (для развертывания инфраструктурных компонентов)
*   **1Password CLI** (опционально, для безопасного хранения секретов)

### На целевых нодах:
*   Первоначальная загрузка в любую Linux ОС (например, Ubuntu) с доступом по **SSH**.
*   Наличие NVMe накопителя, определяемого как `/dev/nvme0n1` (ВНИМАНИЕ: данные на нем будут уничтожены).
*   Доступ в интернет.

---

## Структура проекта

```text
talos/
├── install.yml                 # Полная установка кластера и инфраструктуры
├── upgrade.yml                 # Обновление Talos OS и инфраструктуры
├── shutdown.yml                # Graceful shutdown всех нод кластера
├── inventory.yml               # Инвентарь кластера (IP адреса и роли)
├── vars.yml                    # Глобальные переменные (версии, 1Password)
├── README.md                   # Эта документация
├── EXPERIENCE.md               # Опыт интеграции и решения проблем
└── roles/
    ├── talos_build/            # Роль: Сборка кастомного образа Talos
    ├── talos_render/           # Роль: Генерация конфигураций (talhelper)
    ├── talos_flash/            # Роль: Запись Talos на диски
    ├── talos_apply/            # Роль: Применение конфигов, Bootstrap, проверка K8s
    ├── talos_1password/        # Роль: Сохранение артефактов в 1Password
    ├── talos_metallb/          # Роль: MetalLB Load Balancer (Layer 2)
    ├── talos_traefik/          # Роль: Traefik Ingress Controller
    ├── talos_argocd/           # Роль: ArgoCD GitOps Platform
    └── talos_shutdown/         # Роль: Graceful shutdown нод через talosctl
```

---

## Настройка конфигурации

Все настройки кластера осуществляются через два файла: `inventory.yml` и `vars.yml`.

### 1. Инвентарь (`inventory.yml`)
Ноды должны быть организованы в иерархическую структуру `cluster`, разбитую на `control_plane` и `worker`. **Имена нод генерируются динамически** на основе их порядка в списке (index).

```yaml
all:
  children:
    cluster:
      children:
        control_plane:
          hosts:
            192.168.50.81:  # Станет -cp-1
        worker:
          hosts:
            192.168.50.82:  # Станет -w-1
            192.168.50.83:  # Станет -w-2
```
*Плейбук будет ожидать SSH доступ по этим IP для прошивки и использовать эти же IP для Talos API.*

### 2. Переменные (`vars.yml`)
Все настройки хранятся в `vars.yml`. Секреты вынесены в `.env` файл:
*   `cluster_name` и `node_prefix`: Используются для генерации hostname (например, `malinka-cp-1`).
*   `control_plane_ip`: Endpoint для Kubernetes API и Talos.
*   Данные реестра (Registry) загружаются из 1Password через `OP_SERVICE_ACCOUNT_TOKEN`.
*   Токен 1Password хранится в `.env` (не коммитится в git).

---

## Этапы работы пайплайна (Stages)

Плейбук `install.yml` разбит на 8 логических этапов. У каждого этапа есть свои теги (`tags`), что позволяет запускать их по отдельности.

### Stage 1: Build and Push Talos Installer Image (`talos_build`)
*Теги: `build`*
* Подключается по SSH к Control Plane ноде (используя её как билд-сервер).
* Собирает кастомный Docker-образ установщика Talos (с нужными системными расширениями).
* Пушит собранный образ в ваш Docker Registry.

### Stage 2: Render Talos Configs (`talos_render`)
*Теги: `render`, `clean`, `config`, `secrets`*
* Выполняется **локально**.
* Динамически генерирует файл `talosconfig.yaml` с помощью шаблонизатора (Jinja2), учитывая количество `control_plane` и `worker` нод из инвентаря. 
* Генерирует секреты кластера (`talhelper gensecret`).
* Выполняет рендеринг машинных конфигураций в папку `talos-files` (`talhelper genconfig`).

### Stage 3: Flash Talos onto NVMe (`talos_flash`)
*Теги: `flash`*
* Подключается ко всем нодам кластера по SSH (в старую ОС).
* Скачивает RAW-образ ОС Talos.
* Распаковывает образ и с помощью утилиты `dd` **напрямую записывает его на `/dev/nvme0n1`**.
* Асинхронно отправляет команду `reboot`. Сервера перезагружаются уже в Talos.

### Stage 4: Apply Configurations & Bootstrap (`talos_apply`)
*Теги: `apply`, `bootstrap`, `kubeconfig`*
* Выполняется **локально**. Ожидает, пока на всех нодах (по их IP) поднимется API Talos (порт 50000).
* Динамически применяет конфигурации к Control Plane (`-cp-1.yaml`) и Worker нодам (`-w-1.yaml`, `-w-2.yaml` и т.д.) через `talosctl apply-config`.
* Инициирует `talosctl bootstrap` на Control Plane.
* Скачивает `kubeconfig` в директорию `talos-files`.
* Ожидает регистрации всех нод в кластере и перехода их в статус `Ready` с помощью `kubectl wait`.

### Stage 5: Save Artifacts to 1Password (`talos_1password`)
*Теги: `1password`, `save`*
* Выполняется **локально** (требует `OP_SERVICE_ACCOUNT_TOKEN`).
* Создает единый item в 1Password с названием `{cluster_name}-secrets`.
* Сохраняет три критических файла как attachments внутри item:
  - `secrets.yaml` — корневые секреты кластера
  - `talosconfig` — конфиг для talosctl
  - `kubeconfig` — конфиг для kubectl
* Обеспечивает безопасное хранение и синхронизацию через облако 1Password.

### Stage 6: Install MetalLB Load Balancer (`talos_metallb`)
*Теги: `metallb`*
* Выполняется **локально**.
* Устанавливает MetalLB v0.15.3 через Helm в namespace `metallb-system`.
* Настраивает namespace с PodSecurity policy `privileged` (требуется для speaker DaemonSet).
* Создает IPAddressPool и L2Advertisement для Layer 2 режима.
* IP-пул настраивается в `vars.yml` (например, 192.168.50.200-210).

### Stage 7: Install Traefik Ingress Controller (`talos_traefik`)
*Теги: `traefik`*
* Выполняется **локально**.
* Устанавливает Traefik v39.0.2 (app v3.6.8) через Helm в namespace `traefik`.
* Настраивает namespace с PodSecurity policy `privileged`.
* Автоматически получает внешний IP из MetalLB (LoadBalancer type).
* Настраивает HTTP→HTTPS редирект через `additionalArguments`.
* Ожидает назначения LoadBalancer IP и выводит его.

### Stage 8: Install ArgoCD GitOps Platform (`talos_argocd`)
*Теги: `argocd`*
* Выполняется **локально**.
* Устанавливает ArgoCD v9.4.6 (app v3.3.2) через Helm в namespace `argocd`.
* Настраивает ArgoCD с `--insecure` флагом (TLS termination на Traefik).
* Создает Traefik Ingress для домена из `vars.yml` (например, argocd.local.lab).
* Выводит начальный пароль администратора из `argocd-initial-admin-secret`.
* Требует DNS-запись или `/etc/hosts` для домена → MetalLB IP.

---

## Использование

### Полный запуск с нуля (Стирание и установка)
```bash
ansible-playbook -i inventory.yml install.yml
```

### Установка с пересозданием конфигураций
Если вы изменили переменные и хотите заново сгенерировать сертификаты и манифесты:
```bash
ansible-playbook -i inventory.yml install.yml -e clean_render=true
```

### Завершение прерванной установки
Если сервера уже прошиты на NVMe и загрузились в Talos (SSH недоступен, доступен только API 50000):
```bash
ansible-playbook -i inventory.yml install.yml --tags apply,bootstrap,kubeconfig
```

### Установка только инфраструктурного стека
Если кластер Talos уже настроен, но нужно установить MetalLB, Traefik и ArgoCD:
```bash
ansible-playbook -i inventory.yml install.yml --tags metallb,traefik,argocd
```

### Перегенерация конфигов "с чистого листа"
Если вы изменили переменные и хотите заново сгенерировать сертификаты и манифесты:
```bash
ansible-playbook -i inventory.yml install.yml --tags render -e clean_render=true
```

---

## Обновление кластера

Для обновления Talos OS и всего инфраструктурного стека используется отдельный плейбук `upgrade.yml`.

### Обновление всего стека
```bash
ansible-playbook -i inventory.yml upgrade.yml
```

Этот плейбук выполняет следующие этапы:

**Stage 1: Upgrade Talos OS** (`--tags talos`)
- Собирает новый образ с обновленной версией Talos
- Пушит образ в Docker Registry
- Рендерит обновленные конфигурации
- Применяет конфигурации без перезагрузки (`--mode=no-reboot`)
- Выполняет staged upgrade на всех нодах (`talosctl upgrade`)

**Stage 2: Upgrade MetalLB** (`--tags metallb`)
- Обновляет Helm chart MetalLB до версии из `vars.yml`
- Пересоздает IPAddressPool и L2Advertisement
- Ожидает готовности всех speaker pods

**Stage 3: Upgrade Traefik** (`--tags traefik`)
- Обновляет Helm chart Traefik до версии из `vars.yml`
- Применяет актуальную конфигурацию с HTTP→HTTPS редиректом
- Проверяет назначение LoadBalancer IP

**Stage 4: Upgrade ArgoCD** (`--tags argocd`)
- Обновляет Helm chart ArgoCD до версии из `vars.yml`
- Применяет Ingress конфигурацию
- Ожидает готовности всех pods ArgoCD

### Обновление отдельных компонентов

Обновить только Talos OS:
```bash
ansible-playbook -i inventory.yml upgrade.yml --tags talos
```

Обновить только MetalLB:
```bash
ansible-playbook -i inventory.yml upgrade.yml --tags metallb
```

Обновить только Traefik:
```bash
ansible-playbook -i inventory.yml upgrade.yml --tags traefik
```

Обновить только ArgoCD:
```bash
ansible-playbook -i inventory.yml upgrade.yml --tags argocd
```

### Обновление версий компонентов

Все версии настраиваются в `vars.yml`:
```yaml
talos:
  version: "v1.11.5"
  
metallb:
  chart_version: "0.15.3"
  
traefik:
  chart_version: "39.0.2"
  
argocd:
  chart_version: "9.4.6"
```

Для обновления:
1. Обновите версии в `vars.yml`
2. Запустите `ansible-playbook -i inventory.yml upgrade.yml`

---

## Интеграция с 1Password

Пайплайн поддерживает интеграцию с 1Password для безопасного хранения секретов.

### Настройка

1. **Установите 1Password CLI**: https://developer.1password.com/docs/cli/get-started/

2. **Создайте Service Account** в 1Password и получите токен

3. **Создайте `.env` из шаблона и вставьте токен**:
   ```bash
   cp .env.example .env
   # Отредактируйте .env, вставьте реальный токен:
   export OP_SERVICE_ACCOUNT_TOKEN=ops_your_token_here
   ```
   > `.env` добавлен в `.gitignore` и **никогда не попадает в git**.

4. **Перед запуском плейбука выполните `source .env`**:
   ```bash
   source .env && ansible-playbook -i inventory.yml install.yml
   ```

5. **Создайте необходимые items в 1Password**:
   - `Ansible Docker Registry` (или другое имя) — с полями `username` и `credential` (PAT)
   - `malinka` (или другое имя SSH-ключа) — SSH_KEY item
   - Vault должен называться `infra` (или измените в `vars.yml`)

### Что сохраняется автоматически

После успешного развертывания кластера, **Stage 5** автоматически создает один единый item в 1Password с именем `{cluster_name}-secrets` (например, `malinki-secrets`), содержащий три файловых attachment:

- **secrets.yaml** — корневые секреты кластера
- **talosconfig** — конфиг для talosctl  
- **kubeconfig** — конфиг для kubectl

Это обеспечивает:
- Централизованное хранение всех критических артефактов в одном месте
- Легкий доступ к зашифрованным секретам через 1Password vault
- Резервное копирование и синхронизацию через облако 1Password

### Запуск только сохранения в 1Password
```bash
ansible-playbook -i inventory.yml install.yml --tags 1password
```

### Восстановление артефактов из 1Password
```bash
op item get "malinki-secrets" --vault infra --reveal  # Просмотр содержимого
op read "op://infra/malinki-secrets/kubeconfig" > kubeconfig.yml  # Скачивание конкретного файла
```

## Артефакты

Все результаты генерации и ключи доступа автоматически сохраняются в папку (настраивается в `vars.yml`, по умолчанию локально):
`talos-files/`

Здесь вы найдете:
1. `secrets.yaml` — Рутовый секрет для кластера (Сохраните в безопасном месте!).
2. `talosconfig` — Файл конфигурации для утилиты `talosctl`.
3. `kubeconfig` — Конфиг для управления кластером через `kubectl`.
4. `*.yaml` — Машинные конфигурации для каждой конкретной ноды (`malinki-malinka-cp-1.yaml`, `malinki-malinka-w-1.yaml` и т.д.).

### Работа с кластером

Для работы с созданным кластером с вашей локальной машины используйте скачанный конфиг:
```bash
export KUBECONFIG=$(pwd)/talos-files/kubeconfig
kubectl get nodes -o wide
```

### Доступ к сервисам

После полной установки доступны следующие сервисы:

**Kubernetes API**:
```bash
kubectl cluster-info
```

**Traefik Dashboard** (через port-forward):
```bash
kubectl port-forward -n traefik $(kubectl get pods -n traefik -l app.kubernetes.io/name=traefik -o name) 9000:9000
# Открыть http://localhost:9000/dashboard/
```

**ArgoCD Web UI**:
- URL: `https://argocd.local.lab` (или домен из `vars.yml`)
- Логин: `admin`
- Пароль: Получить командой:
  ```bash
  kubectl -n argocd get secret argocd-initial-admin-secret \
    --kubeconfig talos-files/kubeconfig \
    -o jsonpath="{.data.password}" | base64 -d && echo
  ```

**MetalLB LoadBalancer IP**:
```bash
kubectl get svc -n traefik
# External IP будет из диапазона metallb.ip_pool_* (например, 192.168.50.200)
```

### Проверка статуса компонентов

```bash
# Статус нод Kubernetes
kubectl get nodes

# Статус MetalLB
kubectl get pods -n metallb-system
kubectl get ipaddresspool,l2advertisement -n metallb-system

# Статус Traefik
kubectl get pods,svc -n traefik

# Статус ArgoCD
kubectl get pods -n argocd
```

---

## Важные замечания

### PodSecurity Admission
Начиная с Kubernetes 1.25, включен контроллер PodSecurity Admission. MetalLB speaker и Traefik требуют привилегированных capabilities (NET_ADMIN, NET_RAW, SYS_ADMIN, hostNetwork). Пайплайн автоматически настраивает namespace labels:
```yaml
pod-security.kubernetes.io/enforce: privileged
```

### Traefik HTTP→HTTPS редирект
В Traefik v39 изменилась схема конфигурации. Пайплайн использует `additionalArguments` для настройки редиректа:
```yaml
--entrypoints.web.http.redirections.entrypoint.to=websecure
--entrypoints.web.http.redirections.entrypoint.scheme=https
```

### DNS настройка для ArgoCD
Для доступа к ArgoCD Web UI необходимо настроить DNS-запись или `/etc/hosts`:
```bash
# В /etc/hosts или на DNS-сервере
192.168.50.200  argocd.local.lab
```
Где `192.168.50.200` — это IP из MetalLB pool, назначенный Traefik LoadBalancer.

---

## Дополнительная документация

| Файл | Содержание |
|------|-----------|
| [CLUSTER.md](CLUSTER.md) | Спецификации хостов, конфигурация Talos, сетевая архитектура, нюансы RPi5 |
| [VERSIONS.md](VERSIONS.md) | Версии всех компонентов, история обновлений |
| [EXPERIENCE.md](EXPERIENCE.md) | Решения проблем, уроки, отладочные команды |