# Kubernetes Deployment and Replicas Using YAML

## Step-01: Create Deployment YAML

A Deployment manages ReplicaSets, which maintain the desired number of Pods.

```bash
vi deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rushiapp
spec:
  replicas: 4
  selector:
    matchLabels:
      app: rushiapp
  template:
    metadata:
      labels:
        app: rushiapp
    spec:
      containers:
        - name: rushi-container
          image: devopsbyrushi/rushi-app:1.0.0
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f deployment.yaml
```

## Step-02: Verify Deployment

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
kubectl rollout status deployment/rushiapp
```

Expected: four ready replicas, provided the cluster has sufficient resources and the image is available.

## Step-03: Understand Deployment YAML

| Field | Purpose |
|---|---|
| replicas | Desired Pod count |
| selector.matchLabels | Identifies managed Pods |
| template | Pod configuration |
| template.metadata.labels | Must match the selector |

## Step-04: Scale Deployment

Edit deployment.yaml and change replicas to 6.

```bash
vi deployment.yaml
```

```yaml
replicas: 6
```

```bash
kubectl apply -f deployment.yaml
kubectl get pods -o wide
```

Change replicas back to 4 and apply again.

## Step-05: Verify Self-Healing

```bash
kubectl get pods -l app=rushiapp
```

Replace POD_NAME with an actual Pod name.

```bash
kubectl delete pod POD_NAME
kubectl get pods -w
```

The ReplicaSet creates a replacement Pod. Press Ctrl+C to stop watching.

## Step-06: Proceed to NodePort Service

Keep this Deployment running for the next lab. To delete it after completing the service lab, run:

```bash
kubectl delete -f deployment.yaml
```

## Author

Rushi – Lead DevOps & Cloud Engineer

RushiInfotech – DevOps & Cloud Technologies
