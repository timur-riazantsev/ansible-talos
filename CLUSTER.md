# Спецификации и конфигурация хостов кластера

Кластер: **malinki** | Последнее обновление: **2 марта 2026**

---

## Аппаратное обеспечение

### Все ноды (идентичное железо)

| Параметр | Значение |
|----------|----------|
| Платформа | Raspberry Pi 5 |
| Архитектура | ARM64 (aarch64) |
| CPU | 4 ядра (Cortex-A76) |
| RAM | ~8 GiB (8179760 KiB) |
| Хранилище | NVMe SSD 512GB (устройство `/dev/nvme0n1`) |
| Сеть | Ethernet (1 Gbps) |

---

## IP-адресация

| Имя ноды | IP-адрес | Роль | SSH-пользователь |
|----------|----------|------|------------------|
| malinka-cp-1 | 192.168.50.81 | Control Plane | rpi |
| malinka-w-1 | 192.168.50.82 | Worker | rpi |
| malinka-w-2 | 192.168.50.83 | Worker | rpi |

- **Сеть кластера**: 192.168.50.0/24
- **SSH-ключ**: `~/.ssh/malinka` (используется только до прошивки Talos)
- **Talos API**: порт `50000` на каждой ноде
- **Kubernetes API**: `https://192.168.50.81:6443`

---

## Программное обеспечение

### ОС и Kubernetes

| Компонент | Версия |
|-----------|--------|
| Talos OS | v1.11.5-1-gfe840f161 |
| Kubernetes | v1.30.0 |
| Linux Kernel | 6.12.25-talos |
| containerd | 2.1.5 |
| kubelet | v1.30.0 (ghcr.io/siderolabs/kubelet:v1.30.0) |
| kube-apiserver | v1.30.0 (registry.k8s.io/kube-apiserver:v1.30.0) |
| kube-scheduler | v1.30.0 |
| kube-controller-manager | v1.30.0 |

### Оверлей и расширения Talos

| Компонент | Образ |
|-----------|-------|
| Raspberry Pi 5 Overlay | ghcr.io/talos-rpi5/sbc-raspberrypi5:7d04484-v1.11.0-1-g34f19c2 |
| iSCSI Tools | ghcr.io/siderolabs/iscsi-tools:v0.2.0 |
| util-linux Tools | ghcr.io/siderolabs/util-linux-tools:2.41.2 |

### Кастомный installer Docker image

```
mozartua/talos-installer:v1.11.5-1
```

Собирается в Stage 1 пайплайна: Talos upstream + оверлей RPi5 + расширения.

---

## Конфигурация Talos

### Общее для всех нод

```yaml
version: v1alpha1
debug: false
persist: true
machine:
  kubelet:
    defaultRuntimeSeccompProfileEnabled: true
    disableManifestsDirectory: true
  install:
    disk: /dev/nvme0n1
    wipe: false                    # при bootstrap wipe не нужен — talhelper делает чистую установку
  features:
    rbac: true
    stableHostname: true           # hostname не меняется при перезагрузке
    apidCheckExtKeyUsage: true
    diskQuotaSupport: true
    kubePrism:
      enabled: true
      port: 7445                   # in-cluster kube-apiserver proxy для worker нод
    hostDNS:
      enabled: true
      forwardKubeDNSToHost: true   # DNS запросы с хоста идут через CoreDNS
```

### Control Plane (malinka-cp-1)

**Специфичные параметры:**

```yaml
machine:
  type: controlplane
  nodeLabels:
    node.kubernetes.io/exclude-from-external-load-balancers: ""

cluster:
  allowSchedulingOnControlPlanes: true   # CP нода также принимает workload pods
  controlPlane:
    endpoint: https://192.168.50.81:6443
  clusterName: malinki
  network:
    cni:
      name: none                   # CNI устанавливается вручную через Helm (Cilium)
    dnsDomain: cluster.local
    podSubnets:
      - 10.244.0.0/16
    serviceSubnets:
      - 10.96.0.0/12
  proxy:
    disabled: true                 # kube-proxy отключён — Cilium заменяет его
```

**PodSecurity Admission конфигурация (apiServer):**

```yaml
admissionControl:
  - name: PodSecurity
    configuration:
      defaults:
        enforce: baseline          # Блокирует privileged pods по умолчанию
        enforce-version: latest
        audit: restricted
        warn: restricted
      exemptions:
        namespaces:
          - kube-system            # kube-system освобождён от ограничений
```

> ⚠️ **Важный нюанс**: namespaces `metallb-system` и `traefik` требуют явного label
> `pod-security.kubernetes.io/enforce=privileged` — это делается в ролях Ansible
> до установки Helm charts, иначе speaker/traefik pods будут заблокированы.

**Audit Policy:** уровень `Metadata` для всех запросов.

**etcd:**
- Кластер из одной ноды (single control plane)
- CA генерится talhelper автоматически

### Worker ноды (malinka-w-1, malinka-w-2)

**Отличия от Control Plane:**

```yaml
machine:
  type: worker
  # нет nodeLabels
  # нет certSANs (только у CP)

cluster:
  proxy:
    disabled: true                 # kube-proxy также отключён на workers
  discovery:
    enabled: true
    registries:
      kubernetes:
        disabled: true             # service discovery через Kubernetes API отключён
      service: {}                  # используется Talos discovery service
```

---

## Разметка NVMe диска

Для каждой ноды talhelper генерирует конфигурацию разметки диска:

```yaml
# EPHEMERAL — рабочий раздел Talos
kind: VolumeConfig
name: EPHEMERAL
provisioning:
  diskSelector:
    match: disk.transport == "nvme"   # только NVMe диски
  minSize: 50GiB

# PERSISTENT-DATA — пользовательские данные (PVC, local-path)
kind: UserVolumeConfig
name: persistent-data
provisioning:
  diskSelector:
    match: disk.transport == "nvme"
  grow: true                          # занимает всё оставшееся место на диске
```

> Разметка применяется автоматически при первой загрузке Talos с NVMe.

---

## Сетевая архитектура

```
Internet / LAN (192.168.50.0/24)
         │
         ├── 192.168.50.81  malinka-cp-1  (Control Plane + workloads)
         ├── 192.168.50.82  malinka-w-1   (Worker)
         └── 192.168.50.83  malinka-w-2   (Worker)

Kubernetes внутренние сети:
  Pod CIDR:     10.244.0.0/16
  Service CIDR: 10.96.0.0/12

MetalLB LoadBalancer pool:
  192.168.50.200 – 192.168.50.210  (Layer 2, ARP announcement)
  Текущий внешний IP Traefik: 192.168.50.200

kubePrism (in-cluster API proxy):
  Порт 7445 на каждой ноде → 192.168.50.81:6443
```

---

## CNI: Cilium

| Параметр | Значение |
|----------|----------|
| Версия | 1.16.1 |
| Режим | kube-proxy replacement (полная замена kube-proxy) |
| Установка | Helm, Stage 4 пайплайна (внутри talos_apply роли) |
| Namespace | kube-system |

Cilium устанавливается сразу после bootstrap кластера, **до** того как ноды перейдут в Ready — это обязательное условие работы pod networking.

---

## PodSecurity Admission — справочная таблица

| Namespace | enforce | Причина |
|-----------|---------|---------|
| kube-system | privileged (exemption) | Системные компоненты K8s |
| metallb-system | privileged (label) | speaker: NET_ADMIN, NET_RAW, hostNetwork |
| traefik | privileged (label) | Binding на privileged ports, hostNetwork опционально |
| argocd | baseline (default) | Стандартные workloads, не требуют привилегий |
| default | baseline (enforce) | Политика по умолчанию |

---

## Доступ к кластеру

### talosctl

```bash
# Через talosconfig из talos-files/
talosctl --talosconfig talos-files/talosconfig \
  --nodes 192.168.50.81 \
  version

# Все ноды
talosctl --talosconfig talos-files/talosconfig \
  --nodes 192.168.50.81,192.168.50.82,192.168.50.83 \
  get members
```

### kubectl

```bash
export KUBECONFIG=$(pwd)/talos-files/kubeconfig
kubectl get nodes -o wide
```

### SSH (только до прошивки Talos)

```bash
ssh -i ~/.ssh/malinka rpi@192.168.50.81
```

> После прошивки NVMe и загрузки в Talos SSH недоступен — управление только через Talos API.

---

## Bootstrap-последовательность

При установке с нуля (SD-карта → Talos → K8s):

1. **SD-карта**: Ubuntu/Raspbian, SSH доступен, NVMe пуст или содержит старые данные
2. **Flash** (Stage 3): `dd` пишет `metal-arm64.raw` на NVMe, нода перезагружается
3. **Talos maintenance mode**: Ноды поднимают Talos API (порт 50000), awaiting config
4. **Apply config** (Stage 4): `talosctl apply-config` посылает конфиг на каждую ноду
5. **Bootstrap** (единожды): `talosctl bootstrap` на CP запускает etcd и kube-apiserver
6. **Kubeconfig**: Скачивается с `talosctl kubeconfig`
7. **Cilium**: Устанавливается через Helm — ноды переходят в Ready
8. **MetalLB, Traefik, ArgoCD**: Stages 6–8

> ⚠️ `talosctl bootstrap` вызывается **только один раз** при создании кластера.
> Повторный вызов на уже работающем кластере не вызывает проблем (idempotent),
> но не нужен.

---

## Особенности платформы Raspberry Pi 5

- **Оверлей обязателен**: Talos не поддерживает RPi5 из коробки — требуется
  `ghcr.io/talos-rpi5/sbc-raspberrypi5` overlay в кастомном installer образе
- **Загрузка с NVMe**: Требует EEPROM настройки для выбора порядка boot (NVMe перед SD)
- **ARM64 архитектура**: Все образы должны быть `linux/arm64` — x86 образы не работают
- **raw_url**: Загружается файл `metal-arm64.raw.zst` (не amd64!)
- **Docker Registry**: Кастомный installer пушится в `mozartua/talos-installer`
  и затем скачивается нодами при установке

---

## ArgoCD: доступ и Git credentials

### Веб-интерфейс

| Параметр | Значение |
|----------|----------|
| URL | https://argocd.local.lab |
| Login | admin |
| Password | Хранится в 1Password item `malinki-argocd` |

Пароль также можно получить командой:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  --kubeconfig talos-files/kubeconfig \
  -o jsonpath="{.data.password}" | base64 -d && echo
```

### SSH ключи для доступа к Git репозиториям

При установке (Stage 8) автоматически генерируется ключевая пара `ed25519`:

| Файл | Назначение |
|------|-----------|
| `talos-files/argocd-repo-key` | Приватный ключ — загружается в ArgoCD как Secret |
| `talos-files/argocd-repo-key.pub` | Публичный ключ — добавить в GitHub как Deploy Key |

Оба файла добавлены в `.gitignore` и **никогда не коммитятся**.

**Идемпотентность**: если ключи уже существуют, генерация пропускается. Для перегенерации:
```bash
rm talos-files/argocd-repo-key talos-files/argocd-repo-key.pub
ansible-playbook -i inventory.yml install.yml --tags argocd
```

### repo-creds Secret в кластере

ArgoCD автоматически применяет ключ ко всем репозиториям под `git_org_url` через
credential template (`argocd.argoproj.io/secret-type: repo-creds`):

```yaml
# Secret: argocd-repo-creds-git (namespace: argocd)
labels:
  argocd.argoproj.io/secret-type: repo-creds
stringData:
  type: git
  url: git@192.168.50.100:mozart   # все репо этой org подхватят ключ автоматически
  sshPrivateKey: |
    -----BEGIN OPENSSH PRIVATE KEY-----
    ...
```

Добавление нового репозитория (`git@192.168.50.100:mozart/my-repo`) не требует
отдельной настройки ключей — ArgoCD сам применит template.

### 1Password item `malinki-argocd`

Создаётся автоматически в Stage 8. Содержит:

| Поле | Значение |
|------|---------|
| url | https://argocd.local.lab |
| username | admin |
| password | начальный пароль admin |
| git_org_url | git@192.168.50.100:mozart |
| ssh_public_key | ed25519 публичный ключ |
| ssh_private_key | файловый attachment приватного ключа |

### Добавление публичного ключа в GitHub

1. Получить публичный ключ:
   ```bash
   cat talos-files/argocd-repo-key.pub
   # или из 1Password:
   op item get "malinki-argocd" --vault infra --field ssh_public_key
   ```
2. GitHub → репозиторий → **Settings → Deploy keys → Add deploy key**
3. Вставить ключ, поставить **Allow write access** если ArgoCD должен писать (обычно нет)
4. ArgoCD автоматически подхватит ключ через repo-creds template
