<p align="center"><img src="assets/demo.gif" alt="ARA 2034 demo" width="720"></p>

<p align="center"><img src="assets/logo.svg" alt="ARA 2034 logo" width="140"></p>

# ARA 2034 — Planificador de Flexibilidad de la Red Inteligente

**Planifica la respuesta a la demanda y la flexibilidad de la red: carga de alimentadores frente a capacidad firme, margen para recortar el pico y qué bloques de flexibilidad activar primero.**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![CI](https://github.com/allyxzs/ara2034/actions/workflows/ci.yml/badge.svg)

## Qué hace

Planifica la respuesta a la demanda y la flexibilidad de la red: carga de alimentadores frente a capacidad firme, margen para recortar el pico y qué bloques de flexibilidad activar primero.

Cada elemento lleva `demand`, `capacity` y `urgency` (1–5). El planificador calcula utilización, margen, puntuación de prioridad (urgencia × utilización), estado OK/atención/crítico, totales y una recomendación (ampliar, reequilibrar o monitorear).

- Unique dark premium dashboard: grid load curve shave, accent `#818cf8`
- Trilingual interface EN (default) / PT / ES with saved preference
- CLI + local JSON API, deterministic offline demo, chart SVG from the code itself

## Interfaz

![ARA 2034](assets/print.png)

## Gráfico generado por el propio código

![chart](assets/grafico.svg)

## Ejecutar localmente

Python, standard library only.

```bash
./bin/ara2034 demo
./bin/ara2034 plan exemplo/items.json
./bin/ara2034 grafico assets/grafico.svg
./bin/ara2034 serve   # http://127.0.0.1:20340
make check
```

## Demo determinista

```text
$ ./bin/ara2034 demo
ARA 2034 — Smart Grid Flexibility Planner (demo, 2026-12-18)
... utilization, headroom, priority score and status per item (MW) ...
```

## Ejemplo de entrada

Datos ficticios y fijos en [`exemplo/items.json`](exemplo/items.json), totalmente sin conexión.

## API local

| Method | Route | Description |
|---|---|---|
| GET | `/api/health` | `{"ok":true,"agente":"ara2034","porta":20340}` |
| GET | `/api/demo` | deterministic demo summary |
| POST | `/api/plan` | plan from JSON body `{"items":[...]}` |

## Pruebas

```bash
make check
```

Cubre las matemáticas del núcleo, validación, los tres diccionarios de la UI (mismas claves), enlaces de los README y la API local.

## Privacidad

Local primero: escucha solo en `127.0.0.1`, sin red externa, sin CDN, sin telemetría, solo biblioteca estándar, cero dependencias.

## Límites honestos

Solo apoyo a la planificación, basado únicamente en los números que usted proporciona. No lee sensores, no controla equipos ni reemplaza la orientación profesional, de seguridad, ambiental u oficial. Los datos de la demo son ficticios y fijos (2026-12-18).

## Licencia

MIT © 2026 allyxzs
