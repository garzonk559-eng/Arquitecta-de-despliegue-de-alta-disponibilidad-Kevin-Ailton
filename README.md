# Catalog Service — Arquitectura de Alta Disponibilidad

## Laboratorio 1.1: Línea base de disponibilidad

### Métricas observadas (`availability-baseline.txt`)
| Métrica | Valor |
| :--- | :--- |
| Solicitudes totales | 200 |
| Respuestas `SUCCESS` (HTTP 200) | 144 (72.00%) |
| Errores simulados (HTTP 500) | 56 (28.00%) |
| Disponibilidad observada | `0.7200` |
| Latencia normal / pico | ~3–6 ms / ~3.00 s |

### Verificación de Salud (Health Checks)
- `GET /health` -> `200 OK` (`status: UP`, `catalog-database-check: UP`)
- `GET /ready` -> `200 OK` (`status: UP`, `catalog-database-check: UP`)
- `GET /live` -> `200 OK` (`status: UP`)

### Interpretación
- **Confiabilidad limitada:** El 28% de las peticiones fallan con `HTTP 500` (`RuntimeException: Database connection timeout` en `CatalogResource.java:49`) al no existir reintentos ni mecanismos de respaldo.
- **Latencia sin acotar:** Las respuestas exitosas bajo congestión alcanzan ~3.00 segundos por ausencia de `@Timeout`.
- **Sin degradación controlada:** No se registran respuestas `DEGRADED_CACHE` al carecer de `@Fallback` y `@CircuitBreaker`.

---

## Laboratorio 1.2: Resiliencia en `catalog-service`

### Patrones implementados (`CatalogResource.java`)
1. `@Timeout(800)`: Cancela consultas congestionadas (>800 ms) evitando bloqueos de 3000 ms.
2. `@Retry(maxRetries = 2, delay = 150)`: Ejecuta hasta 2 reintentos ante fallos transitorios.
3. `@CircuitBreaker(requestVolumeThreshold = 10, failureRatio = 0.7, delay = 5000)`: Abre el circuito tras ≥70% de fallos en una ventana de 10 peticiones y rechaza llamadas durante 5 segundos.
4. `@Fallback(fallbackMethod = "getCatalogFallback")`: Devuelve respuestas `HTTP 200` con estado `DEGRADED_CACHE`.

### Comparativa: Lab 1.1 (Línea base) vs Lab 1.2 (Con resiliencia)
| Métrica | Lab 1.1 (Sin patrones) | Lab 1.2 (Con patrones) | Variación |
| :--- | :---: | :---: | :--- |
| Solicitudes totales | 200 | 200 | Misma carga de prueba |
| HTTP 200 `SUCCESS` | 144 (72.00%) | 20 (10.00%) | -62.00% |
| HTTP 200 `DEGRADED_CACHE` | 0 (0.00%) | 180 (90.00%) | +180 respuestas salvadas por `@Fallback` |
| Errores `HTTP 500` | 56 (28.00%) | 0 (0.00%) | -56 errores expuestos |
| Disponibilidad observada | `0.7200` (72.00%) | `1.0000` (100.00%) | `+0.2800` (`+28.00%`) |
| Latencia promedio (`time_total`) | `0.6493 s` | `0.3677 s` | -43.37% |
| Latencia máxima (`time_total`) | `3.0063 s` | `1.4653 s` | -51.26% |

---

## Laboratorio 1.3: De Docker a Kubernetes Local

### Artefactos y despliegue declarativo
- **Imagen publicada:** `kevingc555/catalog-service:1.0.0`
- **Deployment (`k8s/01-deployment.yaml`):** 1 réplica con `readinessProbe` (`/ready`, cada 5 s) y `livenessProbe` (`/live`, cada 10 s).
- **Service (`k8s/02-service.yaml`):** `ClusterIP` en puerto `8080`.

---

## Laboratorio 2.1: Inspección de Arquitectura y Red Plana en Kubernetes

### Evidencias y recursos validados
- **Control Plane (`kube-system`):** Verificación de `etcd`, `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `kube-proxy`, `coredns` y `kindnet`.
- **Ciclo de vida declarativo (`demo-deployment.yaml`):** Despliegue de 2 réplicas de `kevingc555/catalog-service:1.0.0` y trazabilidad de eventos (`Deployment` → `ReplicaSet` → `Pods`).
- **Red plana CNI:** Comunicación directa punto a punto (`HTTP 200` en `/health`) entre Pods mediante sus IPs `10.244.0.x` sin NAT.

---

## Laboratorio 2.2: Despliegue Multiservicios, Health Probes y Rolling Updates (`unidad-2/`)
- **Microservicios:** `catalog-service` (1 réplica) + `inventory-service` (`kevingc555/inventory-service:1.0.0`, 2 réplicas).
- **Resiliencia:** Sondas `/health/started`, `/health/ready`, `/health/live`, autocuración mediante `ReplicaSet` y actualizaciones sin downtime (`maxSurge: 1`, `maxUnavailable: 0`).

---

## Laboratorio 2.3: Configuración Externa y Autoescalamiento HPA (`unidad-2/`)
- **Externalización:** `ConfigMap` (`inventory-config`) y `Secret` (`inventory-secrets`) inyectados como variables de entorno.
- **Autoescalamiento:** `Metrics Server` + `HorizontalPodAutoscaler` (`inventory-hpa`, escalado de 2 a 6 réplicas al superar 50% de CPU).
