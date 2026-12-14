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
