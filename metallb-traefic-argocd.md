Спецификация конфигурации: Инфраструктурный стек (MetalLB + Traefik + ArgoCD)
1. Архитектурный контекст

    Среда: Bare-Metal Kubernetes кластер (Talos Linux) на 3x Raspberry Pi 5 (ARM64).

    MetalLB (Layer 2): Предоставляет единый IP-адрес для входа в кластер из локальной сети.

    Traefik (Ingress Controller): Автоматически получает IP-адрес от MetalLB. Слушает порты 80/443 и распределяет входящий HTTP/HTTPS трафик по внутренним сервисам кластера на основе доменных имен.

    ArgoCD: Устанавливается как внутренний сервис и выставляется наружу через Traefik для доступа к веб-интерфейсу и API.

2. Предварительные требования (Prerequisites)

Агенту необходимо убедиться в наличии следующих компонентов и переменных:

    Установленные helm (v3+) и kubectl.

    Доступ к кластеру (KUBECONFIG настроен, все узлы в статусе Ready).

    {{METALLB_IP_RANGE}} — Пул свободных IP-адресов локальной сети (например, 192.168.1.240-192.168.1.250).

    {{ARGOCD_DOMAIN}} — Локальный или публичный домен для веб-интерфейса ArgoCD (например, argocd.local.lab). Домен должен быть предварительно направлен на любой IP из пула {{METALLB_IP_RANGE}} на уровне DNS-сервера (или файла hosts).

3. Этап 1: Установка MetalLB (Load Balancer)
1.1 Добавление Helm-репозитория и установка чарта
Bash

helm repo add metallb https://metallb.github.io/metallb
helm repo update

kubectl create namespace metallb-system --dry-run=client -o yaml | kubectl apply -f -

helm install metallb metallb/metallb \
  --namespace metallb-system \
  --version 0.14.3 \
  --wait

Важно: Флаг --wait гарантирует регистрацию CRD перед следующим шагом.
1.2 Настройка пула IP-адресов (L2)

Агенту необходимо создать файл metallb-config.yaml, заменив {{METALLB_IP_RANGE}} на целевое значение.
YAML

---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: rpi-cluster-pool
  namespace: metallb-system
spec:
  addresses:
  - {{METALLB_IP_RANGE}} 
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: rpi-cluster-l2-adv
  namespace: metallb-system
spec:
  ipAddressPools:
  - rpi-cluster-pool

Bash

kubectl apply -f metallb-config.yaml

4. Этап 2: Установка Traefik (Ingress Controller)

Traefik по умолчанию создает сервис типа LoadBalancer, который автоматически подхватит IP-адрес от MetalLB.
2.1 Добавление репозитория и установка Traefik
Bash

helm repo add traefik https://helm.traefik.io/traefik
helm repo update

kubectl create namespace traefik --dry-run=client -o yaml | kubectl apply -f -

helm install traefik traefik/traefik \
  --namespace traefik \
  --set ports.web.redirectTo.port=websecure \
  --set ports.websecure.tls.enabled=true \
  --wait

2.2 Верификация эндпоинта

Агент должен выполнить проверку назначения IP-адреса:
Bash

kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

Критерий успеха: Команда возвращает IP-адрес из пула {{METALLB_IP_RANGE}}. Это и есть единая точка входа в кластер.
5. Этап 3: Установка ArgoCD и настройка Ingress

Для корректной работы ArgoCD за Ingress-контроллером, необходимо отключить встроенный TLS на сервере ArgoCD (server.insecure=true), чтобы Traefik мог перенаправлять на него обычный HTTP-трафик.
3.1 Добавление репозитория и установка ArgoCD
Bash

helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -

helm install argocd argo/argo-cd \
  --namespace argocd \
  --set server.extraArgs={--insecure} \
  --wait

3.2 Настройка маршрутизации (Ingress) для ArgoCD

Агенту необходимо создать файл argocd-ingress.yaml, заменив {{ARGOCD_DOMAIN}} на целевой домен.
YAML

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server-ingress
  namespace: argocd
  annotations:
    # Указываем Traefik в качестве обработчика
    kubernetes.io/ingress.class: traefik
    # Опционально: если нужен доступ по gRPC для ArgoCD CLI
    traefik.ingress.kubernetes.io/router.tls: "true"
spec:
  rules:
  - host: {{ARGOCD_DOMAIN}}
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: argocd-server
            port:
              number: 80

Bash

kubectl apply -f argocd-ingress.yaml

3.3 Получение пароля администратора ArgoCD

После установки агенту следует извлечь пароль по умолчанию для пользователя admin, чтобы передать его вам:
Bash

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

6. Финальная проверка работоспособности стека

    Сетевой уровень: Убедиться, что домен {{ARGOCD_DOMAIN}} пингуется и разрешается в IP-адрес балансировщика MetalLB.

    Уровень приложений: Открыть в браузере http://{{ARGOCD_DOMAIN}} (или https, если вы настроили валидные сертификаты). Должна открыться страница авторизации ArgoCD.