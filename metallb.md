Спецификация конфигурации: Настройка MetalLB (Layer 2) для Bare-Metal Kubernetes кластера
1. Контекст окружения и целевая архитектура

    Инфраструктура: 3 узла Raspberry Pi 5 (архитектура ARM64).

    Операционная система: Talos Linux (иммутабельная ОС, отсутствие пакетного менеджера, управление исключительно через API/манифесты).

    Оркестратор: Kubernetes.

    Цель: Обеспечить единую точку входа (IP-адрес) для сервисов кластера, независимую от того, на какой конкретно ноде запущен под приложения.

    Решение: Установка и настройка балансировщика нагрузки MetalLB в режиме Layer 2 (L2).

В режиме L2 один из узлов кластера берет на себя ответственность за выделенный IP-адрес и анонсирует его в локальную сеть через ARP-запросы. В случае падения узла, другой узел мгновенно перехватывает IP-адрес, обеспечивая высокую доступность (High Availability) эндпоинта.
2. Предварительные требования (Prerequisites)

Перед выполнением деплоя необходимо определить пул свободных IP-адресов в локальной сети (L2-домене), к которой подключены узлы Raspberry Pi.

    Требование к пулу: Адреса не должны пересекаться с диапазоном, который выдает локальный DHCP-сервер (роутер).

    Переменные для замены: Агенту необходимо запросить или определить переменные {{START_IP}} и {{END_IP}} (например, 192.168.1.240-192.168.1.250).

3. Этапы реализации (Execution Steps)
Шаг 1: Развертывание базовых манифестов MetalLB

Поскольку используется Talos Linux, установка производится путем применения официальных манифестов MetalLB. Манифесты автоматически учитывают Pod Security Admission (требуется для hostNetwork и NET_ADMIN привилегий). Образы поддерживают ARM64 «из коробки».

Действие: Выполнить применение манифеста версии v0.14.3 (или актуальной стабильной).
Bash

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.3/config/manifests/metallb-native.yaml

Шаг 2: Верификация развертывания контроллера

Действие: Дождаться перехода всех подов MetalLB в состояние Running.
Bash

kubectl get pods -n metallb-system --watch

Критерий успешности: Наличие 1 пода controller и 3 подов speaker (по одному на каждый узел Raspberry Pi).
Шаг 3: Настройка пула IP-адресов и L2 анонсирования (CRD)

Создание конфигурации маршрутизации через Custom Resource Definitions (CRD), которые устанавливаются вместе с MetalLB.

Действие: Сгенерировать и применить следующий YAML-манифест, предварительно подставив значения {{START_IP}}-{{END_IP}}.
YAML

---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: rpi-cluster-pool
  namespace: metallb-system
spec:
  # TODO: Агенту необходимо заменить плейсхолдеры на реальный свободный диапазон сети
  addresses:
  - {{START_IP}}-{{END_IP}} 
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: rpi-cluster-l2-adv
  namespace: metallb-system
spec:
  ipAddressPools:
  - rpi-cluster-pool

Применение манифеста:
Bash

kubectl apply -f <имя_файла_конфигурации>.yaml

4. Проверка работоспособности (Validation)

Для проверки корректности настройки MetalLB необходимо создать тестовый сервис с типом LoadBalancer.

Действие: Развернуть тестовый NGINX и выставить его наружу.
YAML

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: test-nginx
  template:
    metadata:
      labels:
        app: test-nginx
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: test-nginx-svc
spec:
  selector:
    app: test-nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer

Ожидаемый результат:
При выполнении команды kubectl get svc test-nginx-svc поле EXTERNAL-IP должно сменить статус с <pending> на реальный IP-адрес из указанного ранее пула rpi-cluster-pool. Доступ к этому IP-адресу по HTTP (порт 80) из локальной сети должен возвращать стартовую страницу NGINX.
5. Дальнейшие шаги (Next Steps для архитектуры)

Для достижения финальной цели (маршрутизация множества сервисов через один эндпоинт без привязки к портам) следующим этапом инфраструктурного кода должна стать установка Ingress Controller (например, Ingress-Nginx или Traefik).
Сервис Ingress Controller'а получит IP-адрес от MetalLB, после чего трафик будет маршрутизироваться на основе доменных имен (HTTP Host headers) или путей.