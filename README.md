# Домашнее задание к занятию «Базовые объекты K8S»

## Цель задания

В тестовой среде Kubernetes необходимо развернуть Pod с приложением и подключиться к нему со своего локального компьютера.

## Задание 1. Создать Pod с именем `hello-world`

### Описание

В рамках задания был создан Pod с именем `hello-world` на основе образа `gcr.io/kubernetes-e2e-test-images/echoserver:2.2`.

Манифест:

- [hello-world-pod.yaml](./hello-world-pod.yaml)

Для проверки подключения использовался `kubectl port-forward` с последующим обращением к приложению через браузер или `curl`.

Пример команды:

```bash
kubectl port-forward pod/hello-world 8080:8080
```

### Скриншот результата

![Задание 1](./img/3.png)

## Задание 2. Создать Service и подключить его к Pod

### Описание

В рамках задания был создан Pod `netology-web` и Service `netology-svc`, который направляет трафик на контейнер приложения.

Манифесты:

- [netology-web.yaml](./netology-web.yaml)
- [netology-svc.yaml](./netology-svc.yaml)

Для локальной проверки использовалось подключение к Service через `kubectl port-forward`.

Пример команды:

```bash
kubectl port-forward svc/netology-svc 8080:80
```

### Скриншоты результата

Скриншот вывода команд `kubectl get pods` и `kubectl get svc`:

![kubectl get pods и kubectl get svc](./img/1.png)

Скриншот результата подключения к Service:

![Подключение к Service](./img/2.png)

## Итог

В репозитории присутствуют все необходимые манифесты Kubernetes и скриншоты:

- Pod `hello-world`
- Pod `netology-web`
- Service `netology-svc`
- Подтверждение работы через `kubectl get pods`, `kubectl get svc` и `port-forward`
