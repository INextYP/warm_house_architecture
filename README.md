# warm_house_architecture: сервис умного дома в Kubernetes

Стенд для отработки эксплуатации: сервис управления отоплением на Spring Boot
разворачивается в minikube. Приложение, база, брокер и API-шлюз описаны кодом —
Helm-чартом, Terraform и манифестом OpenAPI для Kusk, — а не собираются руками в
консоли.

В репозитории:

```
smart-home-monolith/   Spring Boot 3.3 приложение (Java 17, JPA, PostgreSQL)
charts/                Helm-чарт: deployment, service, ingress, HPA, PostgreSQL
terraform/             minikube-кластер как код: приложение, Kafka, hello-world для шлюза
api.yaml               OpenAPI с расширениями x-kusk для API Gateway
```

## Что умеет приложение

HTTP API отопительной системы, `http://localhost:8080/api/heating`:

| Метод | Путь | Действие |
| --- | --- | --- |
| GET | `/{id}` | состояние системы отопления |
| PUT | `/{id}` | обновить параметры |
| POST | `/{id}/turn-on` | включить |
| POST | `/{id}/turn-off` | выключить |
| POST | `/{id}/set-temperature` | задать температуру |
| GET | `/{id}/current-temperature` | текущая температура с датчика |

Схема таблиц создаётся из `src/main/resources/init.sql` при старте приложения.

## Стек

Java 17, Spring Boot 3.3, Spring Data JPA, PostgreSQL, Docker, Helm, Terraform,
Kubernetes (minikube), Kusk API Gateway, GitHub Actions.

## Запуск

Нужны `minikube`, `kubectl`, `helm`, `terraform` и `kusk`.

```bash
minikube start
kusk cluster install
cd terraform
terraform init
terraform apply
```

Terraform разворачивает приложение из локального чарта, Kafka (Bitnami) и
`hello-world`, к которому привязан маршрут API-шлюза. Проверка шлюза:

```bash
kusk deploy -i api.yaml
kubectl port-forward svc/kusk-gateway-envoy-fleet -n kusk-system 8080:80
curl localhost:8080/hello
```

Проверка самого приложения:

```bash
kubectl port-forward svc/smart-home-monolith 8080:8080
curl localhost:8080/api/heating/1
```

Если пакет с образом приватный, до `terraform apply` нужен секрет для ghcr:

```bash
kubectl create secret docker-registry ghcr \
  --docker-server=ghcr.io \
  --docker-username=<github_username> \
  --docker-password=<github_token>
```

## CI

`.github/workflows/ci.yaml` собирает образ под `linux/amd64` и `linux/arm64` и
публикует его в `ghcr.io/inextyp/warm_house_architecture:latest`. Чарт ссылается
на тот же образ, поэтому `terraform apply` подхватывает свежую сборку.

## Ограничения

- Terraform настроен только на контекст `minikube`; для облака нужен отдельный
  провайдер и состояние в удалённом бэкенде.
- Пароли базы лежат в `values.yaml` как плейсхолдеры — для реального стенда их
  место в Secret.
- Ingress и HPA в чарте выключены: сценарий проверялся через port-forward.
- Kafka разворачивается, но приложение её пока не использует — это задел под
  асинхронный обмен с датчиками.
