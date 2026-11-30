# Kubernetes NodePort Service and External Application Access

## Step-01: Verify Application Deployment

```bash
kubectl get deployment rushiapp
kubectl get pods -l app=rushiapp -o wide
```

Complete the Deployment lab before proceeding.

## Step-02: Create NodePort Service YAML

```bash
vi service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: rushiapp-service
spec:
  type: NodePort
  selector:
    app: rushiapp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl apply -f service.yaml
```

## Step-03: Verify Service

```bash
kubectl get svc rushiapp-service
kubectl describe svc rushiapp-service
kubectl get endpointslices -l kubernetes.io/service-name=rushiapp-service
```

| Field | Value | Purpose |
|---|---|---|
| port | 80 | Service port |
| targetPort | 80 | Application port |
| nodePort | 30080 | Node access port |
| selector | app: rushiapp | Selects application Pods |

Default NodePort range: 30000–32767.

## Step-04: Access Application from Outside the Cluster

### Step-04.1: Identify Worker Public IP

```bash
kubectl get nodes -o wide
```

Alternatively, check AWS Console → EC2 → Instances → Worker node → Public IPv4 address.

### Step-04.2: Configure Worker Security Group

Open EC2 → Security Groups → Worker security group → Edit inbound rules.

| Type | Port | Source |
|---|---|---|
| Custom TCP | 30080 | My IP (/32) |

### Step-04.3: Access Application

Replace WORKER_PUBLIC_IP with the actual public IP.

```text
http://WORKER_PUBLIC_IP:30080
```

```bash
curl http://WORKER_PUBLIC_IP:30080
```

Traffic flow: Browser → Worker public IP:30080 → NodePort forwarding → Ready application Pod:80.

Direct internet access requires a public worker IP, internet routing and permitted security group/network ACL rules. If workers are private, use an appropriate load balancer or test locally with port forwarding.

```bash
kubectl port-forward service/rushiapp-service 8080:80
```

Run port forwarding on the machine where you will access localhost:8080.

## Step-05: Cleanup

```bash
kubectl delete -f service.yaml
kubectl delete -f ../02-Deployment-and-Replicas/deployment.yaml
kubectl get all
```

Remove the temporary security group inbound rule. This does not delete the cluster.

## Author

Rushi – Lead DevOps & Cloud Engineer

RushiInfotech – DevOps & Cloud Technologies
