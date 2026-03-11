Использование чистых манифестов напрямую из официального репозитория Rancher дает полный прозрачный контроль над тем, что ставится в кластер. К тому же, такой файл удобнее положить в ваш локальный репозиторий Gogs для истории и версионирования.

Поскольку файловая система Talos доступна только для чтения, нам нужно скачать оригинальный манифест и изменить в нем всего одну строчку — путь, по которому provisioner будет создавать папки, перенаправив его на ваш NVMe-раздел persistent-data.
Шаг 1. Скачивание официального манифеста

Загрузите актуальный файл конфигурации с GitHub-репозитория Rancher:
Bash

wget https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml

Шаг 2. Редактирование путей (Специфика Talos)

Откройте скачанный файл в текстовом редакторе:
Bash

nano local-path-storage.yaml

Вам нужно найти ресурс ConfigMap с именем local-path-config (обычно он находится ближе к началу файла). Внутри него есть JSON-конфигурация config.json.

Найдите массив paths и замените стандартный путь /opt/local-path-provisioner на путь к вашему NVMe-тому:

Было:
JSON

      "nodePathMap":[
      {
        "node":"DEFAULT_PATH_FOR_NON_LISTED_NODES",
        "paths":["/opt/local-path-provisioner"]
      }
      ]

Стало:
JSON

      "nodePathMap":[
      {
        "node":"DEFAULT_PATH_FOR_NON_LISTED_NODES",
        "paths":["/var/mnt/persistent-data/local-path-provisioner"]
      }
      ]

Сохраните изменения и закройте файл.
Шаг 3. Применение манифеста в кластер

Запустите установку всех компонентов (Namespace, ServiceAccount, RoleBindings, Deployment и StorageClass):
Bash

kubectl apply -f local-path-storage.yaml

Шаг 4. Назначение StorageClass по умолчанию

Официальный манифест создает класс local-path, но не делает его классом по умолчанию. Чтобы базы данных и сервисы автоматически получали место на NVMe, выполните патч:
Bash

kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

Шаг 5. Проверка статуса

Убедитесь, что под контроллера успешно запустился:
Bash

kubectl get pods -n local-path-storage

И проверьте, что StorageClass отмечен как дефолтный:
Bash

kubectl get sc

(В выводе должно быть local-path (default)).