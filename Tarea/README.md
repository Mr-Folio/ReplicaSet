# Tarea - ReplicaSet (`replicaset-tarea4`)

Manifiesto de la tarea: [nginx-rs.yaml](nginx-rs.yaml)

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-tarea4
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - image: iesgn/test_web:latest
          name: contenedor-nginx
```

**Explicación:**
- Define un `ReplicaSet` llamado `replicaset-tarea4` con `3` réplicas usando la imagen `iesgn/test_web:latest` y el selector `app: nginx`.

```bash
kubectl apply -f nginx-rs.yaml
kubectl get all
```
