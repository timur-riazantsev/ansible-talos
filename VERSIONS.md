# Версии компонентов инфраструктуры

Этот документ содержит информацию о текущих версиях всех компонентов кластера.

Последнее обновление: **2 марта 2026**

---

## Talos Linux

| Компонент | Версия | Описание |
|-----------|--------|----------|
| Talos OS | v1.11.5 | Иммутабельная операционная система для Kubernetes |
| Kubernetes | v1.30.0 | Версия K8s, включенная в Talos v1.11.5 |
| Talos Imager | v1.11.5-1-gfe840f161 | Инструмент для сборки кастомных образов |
| Talos Installer | v1.11.5-1 | Tag для Docker образа installer |
| talhelper | v3.1.5 | Утилита для генерации конфигураций Talos |

### Оверлеи и расширения

| Компонент | Образ | Версия |
|-----------|-------|--------|
| Raspberry Pi 5 Overlay | ghcr.io/talos-rpi5/sbc-raspberrypi5 | 7d04484-v1.11.0-1-g34f19c2 |
| iSCSI Tools | ghcr.io/siderolabs/iscsi-tools | v0.2.0 |
| util-linux Tools | ghcr.io/siderolabs/util-linux-tools | 2.41.2 |

---

## CNI (Container Network Interface)

| Компонент | Версия | Режим |
|-----------|--------|-------|
| Cilium | 1.16.1 | kube-proxy replacement enabled |

---

## Инфраструктурный стек

### MetalLB (Load Balancer)

| Компонент | Версия | Helm Chart |
|-----------|--------|------------|
| MetalLB | 0.15.3 | metallb/metallb:0.15.3 |

**Конфигурация**:
- Режим: Layer 2 (L2Advertisement)
- IP Pool: 192.168.50.200 - 192.168.50.210
- Namespace: metallb-system
- PodSecurity: privileged (требуется для speaker DaemonSet)

**Компоненты**:
- metallb-controller: 1 replica
- metallb-speaker: DaemonSet на всех нодах (3 pods)

### Traefik (Ingress Controller)

| Компонент | Версия | Helm Chart |
|-----------|--------|------------|
| Traefik | v3.6.8 | traefik/traefik:39.0.2 |

**Конфигурация**:
- Service Type: LoadBalancer
- External IP: 192.168.50.200 (из MetalLB pool)
- Entrypoints:
  - web (HTTP): 80 → redirect to websecure
  - websecure (HTTPS): 443
- Namespace: traefik
- PodSecurity: privileged

### ArgoCD (GitOps Platform)

| Компонент | Версия | Helm Chart |
|-----------|--------|------------|
| ArgoCD | v3.3.2 | argo/argo-cd:9.4.6 |

**Конфигурация**:
- Domain: argocd.local.lab (настраивается в vars.yml)
- Access: https://argocd.local.lab (через Traefik Ingress)
- Namespace: argocd
- Режим: --insecure (TLS termination на Traefik)
- Логин: admin
- Пароль: Хранится в secret `argocd-initial-admin-secret`

**Компоненты**:
- argocd-application-controller: 1 pod
- argocd-applicationset-controller: 1 pod
- argocd-dex-server: 1 pod
- argocd-notifications-controller: 1 pod
- argocd-redis: 1 pod
- argocd-repo-server: 1 pod
- argocd-server: 1 pod

---

## Инструменты управления

| Инструмент | Версия | Назначение |
|------------|--------|------------|
| Helm | v3.19.0+ | Управление Helm charts |
| kubectl | Compatible with K8s v1.30.0 | Управление Kubernetes |
| talosctl | Compatible with Talos v1.11.5 | Управление Talos |
| Ansible | 2.x+ | Оркестрация развертывания |

---

## История обновлений

### 2 марта 2026 (2)
- ✅ Вынесен `OP_SERVICE_ACCOUNT_TOKEN` из `vars.yml` в `.env` файл
- ✅ `.env` добавлен в `.gitignore` — токен больше не попадает в git
- ✅ Создан `.env.example` как шаблон для новых разработчиков
- ✅ Подтверждён полный прогон `install.yml -e clean_render=true` (exit 0, ~10 мин)

### 2 марта 2026 (1)
- ✅ Обновлен Talos OS до v1.11.5
- ✅ Обновлен MetalLB до 0.15.3 (было 0.14.3)
- ✅ Обновлен Traefik до 39.0.2 / v3.6.8 (было 34.0.0)
  - Исправлена конфигурация редиректов для v39 через additionalArguments
- ✅ Обновлен ArgoCD до 9.4.6 / v3.3.2 (было 7.8.23)
- ✅ Добавлена поддержка полного обновления через upgrade.yml
- ✅ Исправлены PodSecurity labels для MetalLB и Traefik

### 1 марта 2026
- ✅ Интеграция с 1Password для безопасного хранения секретов
- ✅ Добавлена роль talos_1password
- ✅ Реорганизация хранения артефактов (единый item с attachments)

---

## Проверка версий

### Версии компонентов в кластере

```bash
# Версия Kubernetes
kubectl version --short

# Версии нод Talos
talosctl --talosconfig talos-files/talosconfig version --nodes 192.168.50.81,192.168.50.82,192.168.50.83

# Версия Cilium
kubectl -n kube-system get daemonset cilium -o jsonpath='{.spec.template.spec.containers[0].image}'

# Версия MetalLB
helm list -n metallb-system

# Версия Traefik
helm list -n traefik

# Версия ArgoCD
helm list -n argocd
```

### Поиск доступных обновлений

```bash
# Обновить Helm репозитории
helm repo update

# Проверить доступные версии MetalLB
helm search repo metallb/metallb --versions | head -5

# Проверить доступные версии Traefik
helm search repo traefik/traefik --versions | head -5

# Проверить доступные версии ArgoCD
helm search repo argo/argo-cd --versions | head -5
```

---

## Поддерживаемые платформы

### Аппаратное обеспечение
- ✅ Raspberry Pi 5 (ARM64, 8GB RAM)
- ✅ NVMe SSD (512GB+)
- ⚠️ Другие ARM64 платформы (требуется проверка оверлея)
- ❓ AMD64/x86_64 (требуется изменение оверлея и образа)

### Сетевые требования
- Локальная сеть 192.168.50.0/24 (настраивается)
- Доступ в интернет для загрузки образов
- DNS или /etc/hosts для ArgoCD domain
- Свободный диапазон IP для MetalLB pool

---

## Ссылки на документацию

- [Talos Linux Documentation](https://www.talos.dev/)
- [MetalLB Documentation](https://metallb.universe.tf/)
- [Traefik Documentation](https://doc.traefik.io/traefik/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Cilium Documentation](https://docs.cilium.io/)
