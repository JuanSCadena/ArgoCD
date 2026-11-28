# Despliegue de una aplicación con Argo CD y Kubernetes (GitOps)

Repositorio usado como **fuente de verdad** para desplegar una aplicación web (NGINX) en Kubernetes con **Argo CD**.

## Estructura

```
.
├── manifests/            # Ruta que vigila Argo CD
│   ├── deployment.yml    # 2 réplicas, labels/selectors, requests/limits, puerto 80
│   ├── service.yml       # NodePort 30080 -> targetPort 80
│   └── hpa.yml           # HPA: min 2, max 5, CPU 50 %
└── argocd/
    └── application.yml   # Aplicación de Argo CD con Automated Sync
```

## Requisitos

- Clúster Kubernetes con **Metrics Server** (k3s / Colima lo trae por defecto)
- Argo CD instalado en el namespace `argocd`

## Uso

```bash
# 1. Instalar Argo CD
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 2. Crear la aplicación en Argo CD
kubectl apply -f argocd/application.yml

# 3. Verificar
kubectl get all,hpa -n webapp
curl http://<IP-DEL-NODO>:30080

# 4. Prueba de carga para el HPA
kubectl run load-generator -n webapp --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://webapp-service; done"
kubectl get hpa -n webapp -w
```

## Flujo GitOps

1. Se modifica un manifiesto en `manifests/` y se hace `git push`.
2. Argo CD detecta el nuevo commit (sondea cada ~3 min o con *Refresh*).
3. Con **Automated Sync** + `selfHeal` + `prune` aplica los cambios al clúster sin intervención manual.

> `ignoreDifferences` en `/spec/replicas` evita que Argo CD pelee con el HPA por el número de réplicas.
