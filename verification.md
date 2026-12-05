# Memoria del proyecto: Financial Metrics Dashboard

## 1. Cómo levantarlo y verificarlo

El flujo respaldado por la configuración del repositorio es Docker Compose desde la raíz. Requiere Docker con el comando `docker compose` disponible.

1. Abre una terminal en la raíz del proyecto.
2. Construye las imágenes e inicia ambos servicios:

   ```bash
   docker compose up --build
   ```

   Compose construye cada servicio con su propio Dockerfile. El backend usa Python 3.13, Uvicorn y `debugpy`; el frontend usa Node 24, instala dependencias con `npm install` y ejecuta Vite. La configuración y comandos están en [docker-compose.yml](docker-compose.yml), [backend/Dockerfile](backend/Dockerfile) y [frontend/Dockerfile](frontend/Dockerfile).

3. En otra terminal, comprueba el estado de los servicios:

   ```bash
   docker compose ps
   ```

4. Comprueba el endpoint de salud y que la API responde HTTP 200:

   ```bash
   curl -fsS http://localhost:8000/health
   curl -fsS -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8000/api/metrics
   ```

   La respuesta de salud definida en [backend/app/routes.py](backend/app/routes.py) es `{"status":"ok"}`. La segunda comprobación consulta la colección de movimientos; se espera `HTTP 200`.

5. Abre y revisa estas URLs locales:
   - Dashboard: http://localhost:5173/
   - Documentación interactiva de FastAPI: http://localhost:8000/docs
   - Salud del backend: http://localhost:8000/health
   - Datos de movimientos: http://localhost:8000/api/metrics

   Los puertos publicados están declarados en [docker-compose.yml](docker-compose.yml); la ruta `/docs` corresponde a la documentación automática de FastAPI.

6. Para ejecutar las pruebas disponibles mientras Compose sigue activo:

   ```bash
   docker compose exec backend pytest -q
   docker compose exec frontend npm test
   ```

   El backend instala `pytest` desde [backend/requirements.txt](backend/requirements.txt) y tiene pruebas en [backend/tests/test_routes.py](backend/tests/test_routes.py). El frontend define `test` como `vitest run` en [frontend/package.json](frontend/package.json) y tiene pruebas en `frontend/src/lib/financial-utils.test.ts`.

7. Para detener los servicios en primer plano, usa `Ctrl+C`; para limpiar los contenedores iniciados por Compose:

   ```bash
   docker compose down
   ```

Puertos reales publicados: `5173` (frontend), `8000` (API) y `5678` (depurador Python). El `vite.config.ts` reenvía `/api` a `http://backend:8000` dentro de la red de Compose. `depends_on` espera a que el servicio backend se inicie, pero Compose no declara un `healthcheck`; por eso se recomienda comprobar `/health` explícitamente. [frontend/.env.example](frontend/.env.example) documenta `VITE_API_BASE_URL` como opción para usar otro origen de API.

## 2. Qué hace el proyecto

Es un panel de métricas financieras con frontend React + TypeScript y API FastAPI, según los README y el código. Las carpetas de código comprobadas son `backend/app`, `backend/tests` y `frontend/src` (con `assets`, `components/dashboard`, `components/ui` y `lib`), además de `frontend/public`.

- **Arranque y conexión:** [docker-compose.yml](docker-compose.yml) ejecuta los servicios `frontend` y `backend`. Vite configura el proxy `/api` hacia el backend en [frontend/vite.config.ts](frontend/vite.config.ts).
- **API:** [backend/app/main.py](backend/app/main.py) crea la aplicación FastAPI y registra las rutas de [backend/app/routes.py](backend/app/routes.py). Ofrece `/health`, `/api/metrics`, `/api/metrics/facets`, `/api/metrics/summary`, `/api/metrics/categories/top`, `/api/metrics/comparison`, `/api/metrics/alerts`, `/api/metrics/b2b` y `/api/metrics/b2c`.
- **Datos:** los endpoints generan movimientos de muestra con semilla `42`; el modelo y los cálculos de filtrado, agregación, comparación y alertas están en `backend/app/routes.py`. No se observa una conexión a una base de datos en la configuración y dependencias inspeccionadas.
- **Interfaz:** [frontend/src/App.tsx](frontend/src/App.tsx) solicita `/api/metrics`, calcula KPI y datos mensuales mediante [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts), y organiza la vista con componentes en `frontend/src/components/dashboard`.
- **Pruebas:** backend y frontend tienen pruebas automatizadas en `backend/tests` y `frontend/src/lib/financial-utils.test.ts`, respectivamente.

## 3. Tabla / rastro de verificación

| Estado | Afirmación | Evidencia / alcance |
| --- | --- | --- |
| ✅ Verificado | Compose define los servicios `frontend` y `backend`, publica `5173`, `8000` y `5678` y conecta ambos servicios. | `docker-compose.yml`; también se ejecutó `docker compose config` correctamente. |
| ✅ Verificado | El contenedor frontend ejecuta Vite en `0.0.0.0:5173`; el backend ejecuta Uvicorn en `0.0.0.0:8000` y escucha `debugpy` en `5678`. | `frontend/Dockerfile`, `backend/Dockerfile`. |
| ✅ Verificado | `/health` devuelve `{"status":"ok"}` y `/api/metrics` devuelve movimientos con filtros opcionales. | `backend/app/routes.py`, `backend/tests/test_routes.py`. |
| ✅ Verificado | La interfaz consulta `/api/metrics` y calcula sus KPI y series mensuales en el cliente. | `frontend/src/App.tsx`, `frontend/src/lib/financial-utils.ts`. |
| ✅ Verificado | `frontend/.env.example` sí existe; contiene la variable opcional `VITE_API_BASE_URL`. | `frontend/.env.example`. La primera inspección no mostró este archivo; el inventario completo corrigió esa impresión. |
| ❌ Incorrecto / corregido | Dar por hecho que el dashboard ya usa todos los endpoints agregados de la API. | La API define facets, resúmenes, categorías, comparación, alertas y filtros B2B/B2C, pero `frontend/src/App.tsx` solo solicita `/api/metrics`. |
| ✅ Verificado | Los servicios levantan correctamente y continúan activos después de las comprobaciones. | `docker compose up --build -d` finalizó correctamente; `docker compose ps` mostró `backend` y `frontend` en estado `Up`, en los puertos publicados `8000`, `5678` y `5173`. |
| ✅ Verificado | Las URLs de salud, métricas, documentación API y frontend responden correctamente desde el entorno. | `GET /health` devolvió `{"status":"ok"}`; `/api/metrics`, `/docs` y `http://localhost:5173/` devolvieron HTTP `200`. |
| ✅ Verificado | Las suites de pruebas automatizadas terminan sin fallos. | `docker compose exec -T backend pytest -q`: 15 pasaron; `docker compose exec -T frontend npm test`: 5 pasaron. |
| ❓ Sin verificar | Que la ejecución de Vite directamente en el host, fuera de Compose, resuelva el proxy al backend. | `frontend/vite.config.ts` usa `http://backend:8000`, nombre de servicio de Compose; el flujo documentado aquí es el de Compose. |
| ❓ Sin verificar | Que las cifras del dashboard representen información real o persistente de un negocio. | El backend genera datos de muestra; no se identificó integración de persistencia en los archivos inspeccionados. |

**Advertencias durante las pruebas:** pytest mostró dos advertencias de deprecación en dependencias: `opentelemetry._logs` y el uso de `httpx` con `starlette.testclient`. No impidieron que las 15 pruebas del backend pasaran.