# Hallazgos del repositorio

## Alcance y arquitectura observada

El proyecto es un dashboard de React + TypeScript servido por Vite y una API FastAPI, coordinados por Docker Compose. El navegador pide `/api/metrics` desde [frontend/src/App.tsx](frontend/src/App.tsx); Vite lo proxifica a `backend:8000` en [frontend/vite.config.ts](frontend/vite.config.ts). FastAPI registra las rutas de [backend/app/routes.py](backend/app/routes.py) desde [backend/app/main.py](backend/app/main.py), y el cliente calcula KPI y agregaciones mensuales en [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts). Los hallazgos siguientes se basan en archivos y comandos inspeccionados; no presuponen que el demo ya gestione datos financieros reales.

## Arquitectura

### A1. Depurador remoto incluido en el arranque normal — Alto si se expone fuera del entorno local

**Evidencia:** [backend/Dockerfile](backend/Dockerfile) inicia siempre `debugpy` escuchando en `0.0.0.0:5678`; [docker-compose.yml](docker-compose.yml) publica el puerto `5678` en el host.

**Riesgo:** un cliente que alcance ese puerto puede conectarse a un depurador con control sobre el proceso Python. La configuración es apropiada para desarrollo local, no para reutilizar sin cambios en un despliegue expuesto.

**Regla accionable:** habilitar `debugpy` solo mediante una configuración o perfil explícito de desarrollo; no publicar `5678` en despliegues compartidos o de producción.

### A2. Los datos no tienen persistencia y hay dos fuentes de muestra

**Evidencia:** las rutas de [backend/app/routes.py](backend/app/routes.py) llaman a `generate_mock_movements(seed=42)`; [frontend/src/lib/mock-data.ts](frontend/src/lib/mock-data.ts) también define movimientos de muestra, pero [frontend/src/App.tsx](frontend/src/App.tsx) carga la API y no importa ese fixture. No se encontró configuración de base de datos en las dependencias o archivos de aplicación revisados.

**Riesgo:** los valores mostrados son datos sintéticos, no transacciones persistidas. Mantener fixtures paralelos puede generar confusión sobre cuál es la fuente esperada.

**Regla accionable:** identificar de forma visible el modo demo y mantener una sola fuente de fixtures; antes de presentar datos reales, definir una capa de persistencia/repositorio y sus contratos.

### A3. Periodo del encabezado no deriva del periodo consultado

**Evidencia:** [frontend/src/App.tsx](frontend/src/App.tsx) fija `2024 - Full Year`; en [backend/app/routes.py](backend/app/routes.py), `_year_for_month` genera fechas relativas a `date.today()`.

**Riesgo:** el encabezado puede describir un año distinto al de los movimientos que alimentan los KPI y gráficos. En este entorno, con fecha 2026-12-05, la generación cubre meses de 2025 y 2026, no un año fijo 2024.

**Regla accionable:** derivar el título a partir del mínimo y máximo de fechas de la respuesta, o enviar el periodo seleccionado como parte explícita del contrato de datos.

### A4. El generador modifica el PRNG global

**Evidencia:** [backend/app/routes.py](backend/app/routes.py) invoca `random.seed(seed)` y luego usa funciones del módulo global `random` al crear movimientos; las rutas síncronas pueden procesarse concurrentemente.

**Riesgo:** solicitudes concurrentes pueden reseedear o consumir el mismo generador global y afectar la secuencia de otra solicitud; la semilla por sí sola no aísla el estado entre peticiones.

**Regla accionable:** crear un `random.Random(seed)` por generación y pasar esa instancia a las funciones que producen movimientos.

### A5. CORS permite cualquier origen y habilita credenciales

**Evidencia:** [backend/app/main.py](backend/app/main.py) configura `allow_origins=["*"]` y `allow_credentials=True`.

**Riesgo:** es una política demasiado amplia si posteriormente se agrega autenticación basada en cookies o se sirven datos sensibles; actualmente el backend analizado usa datos sintéticos.

**Regla accionable:** definir una allowlist de orígenes para cada entorno y habilitar credenciales solo si la autenticación realmente las necesita.

### A6. El frontend puede consultar la API antes de que esté lista

**Evidencia:** [docker-compose.yml](docker-compose.yml) usa `depends_on` sin `healthcheck`; [frontend/src/App.tsx](frontend/src/App.tsx) hace una sola consulta al montar.

**Riesgo:** `depends_on` espera el inicio del contenedor, no que FastAPI esté listo. Si la primera consulta coincide con el arranque del backend, la pantalla puede quedarse en estado de error sin volver a intentar.

**Regla accionable:** añadir un `healthcheck` al backend y condicionar el arranque del frontend a `service_healthy`; conservar una acción de reintento en la interfaz para fallos transitorios.

## Naming

### N1. El título del documento HTML no identifica el producto

**Evidencia:** [frontend/index.html](frontend/index.html) establece `<title>frontend</title>`, mientras que los README llaman al proyecto “Financial Metrics Dashboard”.

**Riesgo:** la pestaña del navegador, marcadores y resultados del historial muestran un nombre genérico que no permite reconocer el producto.

**Regla accionable:** usar el nombre del producto en `<title>` y mantenerlo alineado con el nombre presentado en la documentación.

**Convención observada:** Python usa `snake_case` y los componentes React `PascalCase`; los tipos de movimientos conservan campos API como `create_date` en TypeScript para coincidir con el JSON ([backend/app/routes.py](backend/app/routes.py), [frontend/src/lib/financial-types.ts](frontend/src/lib/financial-types.ts)). Mantener esa correspondencia al cambiar el contrato; convertir nombres solo mediante un mapeo explícito.

## Error Handling

### E1. El cliente descarta la causa del fallo y no ofrece reintento

**Evidencia:** `fetchFinancialData` en [frontend/src/App.tsx](frontend/src/App.tsx) lanza un error con el estado HTTP, pero el `catch` no recibe el error y presenta siempre el mismo mensaje. El flujo no programa reintentos ni ofrece un botón para reintentar.

**Riesgo:** errores de red, respuestas HTTP y fallos de servicio son indistinguibles para diagnóstico y recuperación; tras un fallo transitorio el usuario debe recargar la página.

**Regla accionable:** convertir errores de transporte y HTTP a estados manejables, registrar contexto técnico sin exponer detalles internos y ofrecer reintento accesible desde la interfaz.

## Testing

### T1. Falta cobertura de integración del flujo React/API

**Evidencia:** las pruebas del frontend están en [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts) y cubren funciones puras; no hay prueba de `App` que ejercite carga, error y renderizado de datos. [backend/tests/test_routes.py](backend/tests/test_routes.py) cubre los endpoints de API, pero no el recorrido completo desde el cliente.

**Riesgo:** las pruebas unitarias pueden pasar aunque se rompa el proxy, el contrato consumido por `App` o el estado visible durante una respuesta fallida.

**Regla accionable:** al modificar la integración, añadir una prueba de componente con respuestas simuladas para éxito y error; para cambios de proxy o despliegue, comprobar al menos una petición de extremo a extremo.

### T2. La agrupación mensual puede variar con la zona horaria

**Evidencia:** [frontend/src/lib/financial-utils.ts](frontend/src/lib/financial-utils.ts) parsea una fecha ISO sin hora (`new Date(m.create_date)`) y después usa `getFullYear()` y `getMonth()` locales. Las pruebas actuales de [frontend/src/lib/financial-utils.test.ts](frontend/src/lib/financial-utils.test.ts) no cubren cambios de mes en zonas horarias negativas.

**Riesgo:** JavaScript interpreta `YYYY-MM-DD` como medianoche UTC; en una zona horaria al oeste de UTC, el primer día del mes puede convertirse localmente en el día anterior y agruparse en el mes equivocado.

**Regla accionable:** tratar explícitamente las fechas de calendario como UTC o extraer año/mes de la cadena validada; añadir un caso del primer día del mes y ejecutarlo con una zona horaria distinta de UTC.

### T3. La prueba de alertas no asegura el cálculo del umbral

**Evidencia:** `test_metrics_alerts_returns_anomaly_candidates` en [backend/tests/test_routes.py](backend/tests/test_routes.py) solo comprueba los campos si la lista contiene elementos; una lista vacía también pasa.

**Riesgo:** una regresión que suprima todas las alertas podría pasar la prueba sin verificar el promedio histórico ni el umbral.

**Regla accionable:** probar `detect_outcome_alerts` con una secuencia determinista que produzca una alerta conocida, otra bajo el umbral y el caso sin historial previo.

## DX

### D1. Las instalaciones no están completamente fijadas

**Evidencia:** existe [frontend/package-lock.json](frontend/package-lock.json), pero [frontend/Dockerfile](frontend/Dockerfile) ejecuta `npm install`; [backend/requirements.txt](backend/requirements.txt) lista dependencias sin versiones fijadas.

**Riesgo:** reconstrucciones posteriores pueden resolver versiones distintas, haciendo menos reproducibles los entornos y dificultando comparar fallos.

**Regla accionable:** usar `npm ci` en la imagen frontend y mantener un lock/constraints de Python con versiones probadas para las dependencias del backend.

### D2. El bundle de producción supera el umbral de advertencia de Vite

**Evidencia:** `npm run build` en [frontend/package.json](frontend/package.json) terminó correctamente, pero reportó un chunk JavaScript de `584.26 kB` minificado frente al aviso de `500 kB` de Vite.

**Riesgo:** el bundle inicial puede aumentar el tiempo de descarga y evaluación, especialmente en dispositivos o redes lentas.

**Regla accionable:** analizar composición del bundle y dividir la carga de visualizaciones/componentes pesados cuando aporte valor; no silenciar el umbral sin una medición y justificación explícitas.

### D3. El arranque del proyecto no define el uso de los scripts de calidad

**Evidencia:** [frontend/package.json](frontend/package.json) ofrece `lint`, `test` y `build`, y el backend tiene pruebas en [backend/tests/test_routes.py](backend/tests/test_routes.py); los pasos “Cómo ejecutar en local” de [README.es.md](README.es.md) solo indican `docker compose up --build`.

**Riesgo:** quien contribuye no encuentra en la guía principal cómo ejecutar lint, pruebas y compilación antes de entregar cambios.

**Regla accionable:** documentar comandos de validación y su orden en el README de contribución o añadir un comando/CI que ejecute las verificaciones requeridas.

## Verificaciones ejecutadas

- `docker compose up --build -d`: imágenes construidas y ambos servicios iniciados.
- `docker compose ps`: `backend` y `frontend` en estado `Up`.
- HTTP: `/health` devolvió `{"status":"ok"}`; `/api/metrics`, `/docs` y el frontend devolvieron `200`.
- Backend: `pytest -q`, 15 pruebas aprobadas.
- Frontend: `npm test`, 5 pruebas aprobadas; `npm run lint`, sin errores.
- Frontend: `npm run build`, completó; produjo la advertencia de tamaño registrada en D2.
- Pytest emitió dos advertencias de deprecación en dependencias (`opentelemetry._logs` y `httpx` con `starlette.testclient`); no afectaron el resultado de las pruebas.