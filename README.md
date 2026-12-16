# PrintHub

Plataforma de microservicios para un servicio de impresión 3D, desplegada en Kubernetes (GKE) con
GitOps, infraestructura como código, despliegues canary gobernados por métricas y recuperación ante
desastres probada. Proyecto del curso Software Avanzado (USAC, 2026).

El estado deseado del clúster vive en un segundo repositorio:
[software-avanzado-gitops](https://github.com/GeoNufio1404/software-avanzado-gitops).

## Arquitectura

```mermaid
flowchart LR
    U["Cliente"] --> G["api-gateway<br/>Node.js"]
    G --> A["auth-service<br/>Node.js"]
    G --> M["materiales-service<br/>FastAPI + GraphQL"]
    G --> F["figuras-service<br/>Node.js + GraphQL"]
    G --> O["ordenes-service<br/>Node.js + GraphQL"]
    A --> DB[("MySQL")]
    O --> F
    F --> M
    O <--> Q{{"RabbitMQ"}}
    F <--> Q
```

```mermaid
flowchart LR
    T["Tag vX.Y.Z"] --> CI["GitHub Actions<br/>build + escaneo Trivy"]
    CI --> R["Artifact Registry"]
    CI -- "Pull Request" --> GO["Repo GitOps"]
    GO --> CD["ArgoCD"] --> K["GKE<br/>canary 20 → 50 → 80 %"]
```

El pipeline nunca accede al clúster: solo publica imágenes y propone el cambio de versión.

## Resultados medidos

| Prueba | Resultado | Evidencia |
|---|---|---|
| Reconstrucción del clúster desde cero | RTO 23 min 18 s (objetivo 45 min), RPO 24 min 31 s (objetivo 1 h) | [Informe de DR](docs/dr/informe-dr.md) |
| Canary con fallo inducido | Revertido sin intervención en 2 min 36 s | [Registro](docs/evidencias/observabilidad/fallo-canary-20261014-112026.log) |
| De la alerta a la causa raíz | Alrededor de 2 minutos con métricas, trazas y registros | [Informe de operación](docs/observabilidad/informe-operacion.md) |

![Tablero de operación en Grafana](docs/observabilidad/dashboards/captura-operacion.png)

## Tecnologías

| Área | Herramientas |
|---|---|
| Servicios | Node.js, Express, FastAPI, GraphQL, MySQL, SQLite, RabbitMQ |
| Plataforma | Docker, Kubernetes (GKE), Helm, ArgoCD, Argo Rollouts |
| Infraestructura y seguridad | Terraform, Kyverno, External Secrets, Workload Identity, Trivy |
| Respaldo y observabilidad | Velero, Prometheus, Grafana, Loki, Tempo, OpenTelemetry |
| CI y pruebas | GitHub Actions, k6 |

## Probarlo en local

Requiere Docker.

```bash
cp .env.example .env    # completar JWT_SECRET y AES_KEY (las instrucciones están en el archivo)
docker compose up -d --build --wait
curl http://localhost:8000/health
```

Levanta los cinco servicios, MySQL y RabbitMQ. La parte de Kubernetes, canary y observabilidad
requiere el despliegue en GCP descrito abajo.

## Despliegue en GCP

`scripts/bootstrap.sh` crea el clúster con Terraform e instala ArgoCD, que levanta el resto desde el
repositorio GitOps. Los identificadores de proyecto y buckets son los del despliegue original y hay
que cambiarlos para usar otra cuenta. Detalle en el [runbook](docs/dr/runbook.md).

## Estructura

```
services/          api-gateway, auth, materiales, figuras, ordenes y cronjobs
infra/terraform/   estado remoto, recursos base, clúster y plataforma
scripts/           bootstrap, pruebas de recuperación y seguimiento de despliegues
tests/carga/       prueba de carga con k6
docs/dr/           recuperación ante desastres
docs/observabilidad/  SLO, alertas, runbooks y tableros
docs/evidencias/   registros con marca de tiempo de cada prueba
```
