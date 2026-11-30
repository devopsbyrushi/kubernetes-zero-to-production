# Kubernetes Pod Creation Using YAML

## Step-01: Verify Kubernetes Cluster

```bash
kubectl get nodes -o wide
kubectl cluster-info
```

## Step-02: Create Pod YAML

A Pod is the smallest deployable unit in Kubernetes.

```bash
vi pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: rushipod
  labels:
    app: rushipod
spec:
  containers:
    - name: rushi-container
      image: devopsbyrushi/rushi-app:1.0.0
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f pod.yaml
```

## Step-03: Verify Pod

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod rushipod
kubectl logs rushipod
```

## Step-04: Understand YAML Fields

| Field | Purpose |
|---|---|
| apiVersion | API version |
| kind | Resource type |
| metadata | Name and labels |
| spec | Desired configuration |
| image | Container image |
| containerPort | Declared application port |

## Step-05: Delete Pod

```bash
kubectl delete -f pod.yaml
kubectl get pods
```

A standalone Pod is not recreated automatically after manual deletion.

## Author

Rushi – Lead DevOps & Cloud Engineer

RushiInfotech – DevOps & Cloud Technologies
