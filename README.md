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

# 4. Prueba de carga para el HPA (3 generadores de tráfico)
for i in 1 2 3; do
  kubectl run load-generator-$i -n webapp --image=busybox:1.36 --restart=Never --labels=rol=carga -- \
    /bin/sh -c "while true; do wget -q -O- http://webapp-service >/dev/null; done"
done
kubectl get hpa -n webapp -w

# 5. Quitar la carga: el HPA vuelve a 2 réplicas
kubectl delete pod -n webapp -l rol=carga
```

## Flujo GitOps

1. Se modifica un manifiesto en `manifests/` y se hace `git push`.
2. Argo CD detecta el nuevo commit (sondea cada ~3 min o con *Refresh*).
3. Con **Automated Sync** + `selfHeal` + `prune` aplica los cambios al clúster sin intervención manual.

> `ignoreDifferences` en `/spec/replicas` evita que Argo CD pelee con el HPA por el número de réplicas.

---

## Evidencias de la ejecución

Clúster local **k3s v1.35** (Colima), **Argo CD v3.6.4**, **Metrics Server v0.8.0**.
Todas las capturas están en [`docs/capturas/`](docs/capturas/) y son la salida real
de los comandos o de la interfaz web de Argo CD.

### 1. Argo CD y la aplicación

| Paso | Resultado | Captura |
|---|---|---|
| Argo CD instalado | 7 Pods `Running` en `argocd`; `kubectl top nodes` responde, o sea que Metrics Server funciona | [01](docs/capturas/01-argocd-instalado.png) |
| Crear la aplicación | `kubectl apply -f argocd/application.yml` crea `webapp` | [02](docs/capturas/02-crear-application.png) |
| Primera sincronización | `Synced` y `Healthy`: Deployment 2/2, Service NodePort `80:30080`, HPA `cpu: 2%/50%` con mín. 2 y máx. 5 | [03](docs/capturas/03-app-sincronizada.png) |
| Origen y política | `repoURL` de este repo, ruta `manifests`, rama `main`; `automated` con `prune` y `selfHeal` | [04](docs/capturas/04-sync-policy.png) |
| Acceso | `curl` al NodePort 30080 devuelve *Welcome to nginx!* | [05](docs/capturas/05-acceso-nodeport.png) |

| Aplicación en Argo CD | Árbol de recursos |
|---|---|
| ![](docs/capturas/06-ui-aplicaciones.png) | ![](docs/capturas/07-ui-arbol-recursos.png) |

### 2. GitOps: un `git push` cambia el clúster

| Paso | Resultado | Captura |
|---|---|---|
| Cambio en Git | Commit `c2c445a`: `nginx:1.28-alpine` → `nginx:1.30.8-alpine` en `manifests/deployment.yml` | [08](docs/capturas/08-git-push-cambio.png) |
| Sincronización automática | Argo CD pasa a la revisión `c2c445a`; ReplicaSet nuevo con la imagen 1.30.8 y el anterior en 0 | [09](docs/capturas/09-sync-automatico.png) |
| Interfaz | `Sync OK to c2c445a`; historial con las dos revisiones, ambas *Initiated by: automated sync policy* | [10](docs/capturas/10-ui-sync-nuevo-commit.png), [11](docs/capturas/11-ui-historial.png) |

![Sincronización del nuevo commit](docs/capturas/10-ui-sync-nuevo-commit.png)

### 3. Escalado automático con el HPA

| Paso | Resultado | Captura |
|---|---|---|
| Carga | 3 generadores `load-generator-*`: CPU al **85 %** del pedido (objetivo 50 %) | [12](docs/capturas/12-hpa-escala-a-5.png) |
| Escala hacia arriba | `SuccessfulRescale · New size: 5`; Deployment 5/5 | [12](docs/capturas/12-hpa-escala-a-5.png), [13](docs/capturas/13-ui-cinco-replicas.png) |
| Escala hacia abajo | Sin carga, `SuccessfulRescale · New size: 2 · All metrics below target` | [14](docs/capturas/14-hpa-reduce-a-2.png) |

Los eventos `FailedGetResourceMetric` que aparecen antes del escalado son normales:
ocurren mientras los Pods recién creados todavía no tienen métricas.

| 5 réplicas en Argo CD | Vuelta a 2 réplicas |
|---|---|
| ![](docs/capturas/13-ui-cinco-replicas.png) | ![](docs/capturas/14-hpa-reduce-a-2.png) |

### 4. Self-heal

Se borra a mano el Service `webapp-service`. A los 8 segundos Argo CD ya lo recreó
(`initiatedBy: automated`), porque el estado deseado es el que está en Git
([15](docs/capturas/15-self-heal.png)).

![Self-heal](docs/capturas/15-self-heal.png)

## Conclusiones

- Git es la **fuente de verdad**: el clúster se cambió solo con `git push`, sin `kubectl apply` de los manifiestos.
- **Automated Sync** con `selfHeal` y `prune` corrige los cambios manuales y elimina lo que se borra del repo.
- El **HPA** escala de 2 a 5 réplicas con carga y vuelve a 2 sin ella; `ignoreDifferences` evita que Argo CD le pelee el número de réplicas.
