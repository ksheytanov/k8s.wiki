# Lab 1.1 - Installing minikube

Navigate to the [Getting Started page](https://minikube.sigs.k8s.io/docs/start/) on official minikube site.

**IMPORTANT**: Do not hurry to start minikube. We would need to switch to the docker runtime driver. To do so run:

```
minikube start --driver=docker
```

To make docker the default driver run

```
minikube config set driver docker
```

> Taken from the [official docker driver docs.](https://minikube.sigs.k8s.io/docs/drivers/docker/)

List minikube addons:
```
minikube addons list
```

Enable the kubernetes dashboard addon:
```
minikube addons enable dashboard
```

Enable metrics server addon:
```
minikube addons enable metrics-server
```

Open local minikube dashboard by running:
```
minikube dashboard
```
Look around in the Dashboard. Navigate to the kube-system namespace to view the system pods running kubernetes services.

# Lab 2.1 - Run your first workload

