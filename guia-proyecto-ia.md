# Guía Didáctica Completa de Desarrollo de Proyectos Impulsado por IA — EI1049

> **Asignatura:** EI1049 · Taller de Ingeniería del Software (Grado en Ingeniería Informática, Universitat Jaume I)  
> **Caso de estudio guiado:** **CampusDesk** — Gestor de incidencias del campus y asistente RAG sobre normativa universitaria  
> **Distribución docente:** **6 h de Teoría** (T1, T2, T3 × 2 h) + **6 h de Seminarios** (S1, S2, S3 × 2 h)

---

## 0. Visión general del proyecto guiado (*CampusDesk*)

Esta guía explica **cómo funciona por dentro cada tecnología del stack** usando fragmentos reales del repositorio `campusdesk/` y proporciona un **taller paso a paso** junto con **5 ampliaciones guiadas** (con Historia de Usuario, mini-especificación, *prompt* listo para usar, criterios de revisión y tests esperados) para practicar el desarrollo asistido por IA durante los seminarios.

### Qué construimos en *CampusDesk*
1. **Backend REST tipado ([FastAPI](https://fastapi.tiangolo.com/) + [SQLModel](https://sqlmodel.tiangolo.com/) + [uv](https://docs.astral.sh/uv/)):** gestión de incidencias del campus (`Incident`) y contrato OpenAPI automático (`/docs`, `/openapi.json`).
2. **Base de datos relacional + vectorial ([PostgreSQL](https://www.postgresql.org/docs/) + [pgvector](https://github.com/pgvector/pgvector)):** una sola BD almacena tanto incidencias como los *embeddings* de normativa universitaria.
3. **Módulo de IA (RAG desacoplado):** asistente que indexa documentos (`docs/normativa/*.md`), busca los fragmentos más relevantes por similitud coseno y responde citando fuentes con un adaptador intercambiable ([Gemini API](https://ai.google.dev/gemini-api/docs), [Groq](https://console.groq.com/docs) u [Ollama](https://ollama.com/)).
4. **Aplicación Web con SSR ([Astro](https://docs.astro.build/) + islas [React](https://react.dev/) + [Tailwind CSS](https://tailwindcss.com/docs)):** páginas renderizadas en servidor con hidratación selectiva solo donde hay interactividad.
5. **Aplicación Móvil multiplataforma ([React Native](https://reactnative.dev/) + [Expo Router](https://docs.expo.dev/)):** dos pestañas (*Incidencias* y *Asistente IA*) conectadas exactamente a la misma API REST.
6. **Infraestructura y QA ([Docker Compose](https://docs.docker.com/compose/) + [pytest](https://docs.pytest.org/) + [Ruff](https://docs.astral.sh/ruff/) + [GitHub Actions](https://docs.github.com/actions)):** entorno reproducible y verificación automática en cada *commit* y *Pull Request*.

### Por qué hemos escogido estas tecnologías (ventajas y enlaces oficiales)

| Tecnología | Qué es y por qué la escogemos | Ventajas principales para el proyecto y el mundo laboral |
| :--- | :--- | :--- |
| **[FastAPI](https://fastapi.tiangolo.com/)** + **[Pydantic v2](https://docs.pydantic.dev/)** | Framework moderno de APIs en Python basado en anotaciones de tipo estándar. Sustituye a Flask clásico. | Validación automática de entrada/salida, soporte `async/await` nativo para llamar a LLMs sin bloquear el servidor y generación automática de **OpenAPI/Swagger** (`/docs`). |
| **[uv](https://docs.astral.sh/uv/)** + **[Ruff](https://docs.astral.sh/ruff/)** + **[pytest](https://docs.pytest.org/)** | Gestor de paquetes/entornos, *linter* ultrarrápido y framework de pruebas de Python. | Entornos 100% reproducibles (`pyproject.toml`), instalación instantánea en local y CI, detección inmediata de errores de estilo/bugs y red de seguridad para código generado con IA. |
| **[PostgreSQL](https://www.postgresql.org/docs/)** + **[pgvector](https://github.com/pgvector/pgvector)** + **[SQLModel](https://sqlmodel.tiangolo.com/)** | Base de datos relacional líder con extensión vectorial y ORM tipado que unifica SQLAlchemy y Pydantic. | Evita mantener dos bases de datos separadas (relacional + vectorial): en un único motor se combinan consultas SQL clásicas con búsqueda semántica (`<=>`). |
| **[Astro](https://docs.astro.build/)** (modo SSR) | Framework web moderno orientado a rendimiento y **arquitectura de islas**. | Renderiza HTML en servidor (`output: 'server'`) enviando **0 KB de JavaScript** en vistas de lectura, simplificando el desarrollo web frente a configuraciones complejas. |
| **[React](https://react.dev/)** + **[Tailwind CSS](https://tailwindcss.com/docs)** | Biblioteca estándar de interfaces basadas en componentes y framework CSS de utilidades. | Aporta interactividad selectiva en las islas de Astro (formularios, chat RAG), agiliza la maquetación responsiva y **comparte lenguaje (TypeScript) y modelo mental con la app móvil**. |
| **[React Native](https://reactnative.dev/)** + **[Expo](https://docs.expo.dev/)** | Plataforma multiplataforma para Android e iOS usando React y TypeScript. | Reutiliza tipos y conocimientos de React de la web; con **Expo Go** y **Expo Router** se prueba al instante en móviles reales sin instalar Android Studio ni Xcode en el laboratorio. |
| **[Gemini API](https://ai.google.dev/gemini-api/docs)** / **[Groq](https://console.groq.com/docs)** / **[Ollama](https://ollama.com/)** | Proveedores de LLMs en nube y en ejecución local desacoplados tras `LLMProvider`. | Permite comprender el pipeline RAG real (sin cajas negras), cambiar de proveedor editando `.env` y evitar depender de un único servicio externo. |
| **[Docker Compose](https://docs.docker.com/compose/)** + **[GitHub Actions](https://docs.github.com/actions)** | Orquestación de contenedores en desarrollo e integración continua en GitHub. | Elimina el *"en mi máquina funciona"* levantando BD + Backend + Web con un comando, y valida automáticamente tests y *build* en cada *push* y *Pull Request*. |

### Estructura del monorrepositorio (`campusdesk/`)

```text
campusdesk/
├── AGENTS.md                   # Reglas de arquitectura y convenciones para asistentes de IA
├── README.md                   # Guía de arranque, ingesta RAG, tests y Expo
├── docker-compose.yml          # PostgreSQL (pgvector) + Backend + Web (+ perfil Ollama)
├── .env.example                # Plantilla de variables de entorno (sin secretos)
├── .gitignore                  # Excluye .env, .venv, node_modules, cachés
├── .github/workflows/ci.yml    # CI automática en cada push/PR (Backend + Web)
├── docs/
│   ├── specs/                  # Mini-especificaciones derivadas de Historias de Usuario (EI1050)
│   └── normativa/              # Corpus fuente (.md) para el sistema RAG
├── backend/                    # FastAPI + SQLModel + pgvector + uv + pytest + ruff
├── web/                        # Astro (output: 'server') + islas React + Tailwind CSS
└── mobile/                     # React Native + Expo Router (.npmrc hoisted para pnpm)
```

---

## 1. Bloque de Teoría (6 horas — 3 sesiones × 2 h)

---

### Sesión T1 (2 h) — Ingeniería del Software impulsada por IA, *Spec-Driven Development*, Docker y CI

#### 1.1. *Vibe coding* frente a Ingeniería asistida por IA
Pedir código con *prompts* vagos (*«hazme una app de incidencias»*) funciona para una demo de 10 minutos, pero fracasa en proyectos en equipo de 4–5 personas a lo largo de varios sprints:

| Dimensión | *Vibe coding* (antipatrón) | Ingeniería asistida por IA (EI1049) |
| :--- | :--- | :--- |
| **Punto de partida** | Prompt ambiguo sin criterios de aceptación. | Historia de Usuario (EI1050) + mini-spec (`docs/specs/`) + DoD. |
| **Tamaño del cambio** | 15 archivos generados de golpe sin revisar. | 1 tarea = 1 rama corta = 1 *Pull Request* auditable. |
| **Contrato API** | Nombres de campos inconsistentes entre Web y Backend. | Contrato único **OpenAPI** generado por FastAPI (`/openapi.json`). |
| **Verificación** | Prueba manual aislada en un portátil. | `ruff` + `pytest` + `npm run build` en GitHub Actions + PR review. |
| **Consistencia** | Cada asistente inventa un estilo distinto. | Reglas persistentes en `AGENTS.md`. |

#### 1.2. Flujo *Spec-Driven Development* conectado con Scrum (EI1050)
1. **Backlog (EI1050):** Historia de Usuario, criterios de aceptación (DoD) y escenarios en Jira/Confluence.
2. **Mini-especificación (`docs/specs/huXX.md`):** antes de abrir el asistente, el equipo fija modelo de datos, endpoints, códigos HTTP (`201`, `200`, `404`, `422`, `503`) y casos límite.
3. **Contrato vivo (OpenAPI):** los esquemas Pydantic de FastAPI publican `/openapi.json`, permitiendo que Backend, Web y Móvil trabajen en paralelo.
4. **Generación asistida + pruebas:** el asistente lee `AGENTS.md` + `docs/specs/huXX.md` e implementa código y tests juntos.
5. **Control humano:** CI en verde + revisión real de la PR por otro miembro del equipo.

#### 1.3. *Context Engineering* (`AGENTS.md`) y anatomía de un buen *prompt*
`AGENTS.md` vive en la raíz del repositorio y evita repetir las mismas normas en cada chat. Todo *prompt* de ingeniería debe tener **4 bloques**:
1. **Contexto:** archivos exactos que debe leer (`AGENTS.md`, `docs/specs/...`, esquemas).
2. **Objetivo acotado:** qué módulo o historia concreta implementar.
3. **Restricciones técnicas:** separación de capas, códigos HTTP, manejo de errores, sin secretos en código.
4. **Criterio de verificación:** qué tests automatizados debe añadir y pasar.

#### 1.4. Cómo funcionan Docker Compose y GitHub Actions por dentro

##### Docker Compose (`docker-compose.yml`)
Docker Compose levanta todos los servicios en una **red privada virtual** donde cada contenedor se resuelve por su nombre de servicio (`db`, `backend`, `web`):

```yaml
services:
  db:
    image: pgvector/pgvector:pg16
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-campus} -d ${POSTGRES_DB:-campusdesk}"]
      interval: 5s
      timeout: 5s
      retries: 10

  backend:
    build: { context: ./backend }
    depends_on:
      db:
        condition: service_healthy   # Espera a que PostgreSQL acepte conexiones reales
    volumes:
      - ./docs/normativa:/docs/normativa:ro  # Montaje en solo lectura
```

- **`healthcheck` + `condition: service_healthy`:** evita que el backend arranque antes de que PostgreSQL esté listo para aceptar conexiones.
- **Volúmenes nombrados (`pgdata`):** los datos sobreviven aunque destruyas o reconstruyas los contenedores.
- **Perfiles (`profiles: ["local-llm"]`):** permite dejar Ollama inactivo por defecto y encenderlo solo cuando se lanza `docker compose --profile local-llm up`.

##### Integración continua con GitHub Actions (`.github/workflows/ci.yml`)
Cada `push` o `pull_request` ejecuta automáticamente dos *jobs* independientes en máquinas limpias de Ubuntu:
- **`backend`:** usa `astral-sh/setup-uv` (fijado por SHA/versión con caché sobre `backend/pyproject.toml`), instala con `uv sync --dev`, pasa el *linter* `uv run ruff check .` y ejecuta los tests `uv run pytest -v`.
- **`web`:** usa `actions/setup-node@v5` (Node 22), instala dependencias y comprueba que `npm run build` compila Astro SSR + React + TypeScript sin errores.

#### 1.5. Revisión humana de PRs y Directrices IAG de la UJI
- **Checklist de revisión de PR:** separación `routers/` vs. `services/`, ausencia de claves en código o URLs, tests que cubran casos de error (`404`, `422`, sin contexto) y ausencia de código muerto.
- **Directrices IAG UJI:** nunca introducir datos personales reales en servicios externos (usar datos sintéticos), documentar el uso de IAG en la memoria técnica y garantizar que todo el equipo entiende y sabe defender cada línea entregada.

---

### Sesión T2 (2 h) — Cómo funcionan FastAPI, SQLModel, `pgvector` y el Pipeline RAG

#### 2.1. Anatomía de una petición en FastAPI + Pydantic v2 + `uv`
En `campusdesk/backend/`, cada petición HTTP recorre **cuatro capas bien separadas**:

```python
# backend/app/routers/incidents.py — Capa HTTP (solo rutas, Depends y códigos HTTP)
@router.post("", response_model=IncidentRead, status_code=status.HTTP_201_CREATED)
def create_incident(
    payload: IncidentCreate,                # 1. Pydantic valida automáticamente el JSON
    session: Session = Depends(get_session) # 2. FastAPI inyecta la sesión de BD y la cierra al acabar
) -> IncidentRead:
    incident = incidents_service.create_incident(session, payload) # 3. Delega a la capa de servicio
    return IncidentRead.model_validate(incident)                   # 4. Serializa la respuesta
```

- **¿Qué hace Pydantic v2 aquí?** Si un cliente envía un `title` de 2 caracteres o una `category` inexistente, FastAPI ni siquiera ejecuta `create_incident`: devuelve automáticamente `422 Unprocessable Entity` con el detalle exacto del campo erróneo.
- **¿Qué hace `Depends(get_session)`?** Es un sistema de **inyección de dependencias**. En producción abre y cierra una sesión contra PostgreSQL; en los tests (`tests/conftest.py`), una sola línea (`app.dependency_overrides[get_session] = ...`) la sustituye por SQLite en memoria sin tocar el código de producción.
- **¿Por qué `uv`?** Crea entornos aislados y resuelve dependencias órdenes de magnitud más rápido que `pip`, usando el estándar `pyproject.toml`.

#### 2.2. Cómo funciona PostgreSQL + `pgvector` y el patrón `EmbeddingVector`
PostgreSQL con la extensión `pgvector` añade el tipo de dato nativo `VECTOR(768)` y el operador de distancia coseno `<=>`. Así una sola base de datos guarda tablas relacionales (`incident`) y vectores (`knowledge_chunk`).

Para poder ejecutar `pytest` en milisegundos sin levantar PostgreSQL, `backend/app/models.py` define un `TypeDecorator` de SQLAlchemy:

```python
# backend/app/models.py
class EmbeddingVector(TypeDecorator):
    """Usa pgvector en PostgreSQL y JSON en SQLite (tests unitarios rápidos)."""
    impl = JSON
    cache_ok = True
    comparator_factory = Vector.comparator_factory  # Expone .cosine_distance() en consultas SQL

    def load_dialect_impl(self, dialect: Any) -> Any:
        if dialect.name == "postgresql":
            return dialect.type_descriptor(Vector(self.dim))
        return dialect.type_descriptor(JSON())
```

- En **PostgreSQL**, `init_db()` ejecuta `CREATE EXTENSION IF NOT EXISTS vector`, la columna se crea como `vector(768)` y las búsquedas usan `KnowledgeChunk.embedding.cosine_distance(query_embedding)` directamente dentro del motor SQL.
- En **SQLite (`pytest`)**, la misma columna se guarda como `JSON` y `retrieve_top_chunks()` calcula la similitud coseno exacta en Python.

#### 2.3. Cómo funciona el pipeline RAG paso a paso
1. **Troceado (*chunking*) en `services/ingest.py`:**
   ```python
   def chunk_text(text: str, chunk_size: int = 500, overlap: int = 80) -> list[str]:
       clean = " ".join(text.split())
       step = max(chunk_size - overlap, 1)
       return [clean[i : i + chunk_size].strip() for i in range(0, len(clean), step)]
   ```
   El **solapamiento (`overlap=80`)** garantiza que si una norma clave queda justo en el corte entre dos fragmentos, aparezca completa en al menos uno de ellos.

2. **Embeddings (vectorización):** cada fragmento se convierte en un vector de 768 números reales que representa su significado. Dos frases con significado parecido (p. ej. *"horario de exámenes"* y *"apertura hasta las 22:00 en época de pruebas"*) producen vectores con ángulo pequeño (similitud coseno cercana a `1.0`).
   - **Regla crítica:** si cambias de proveedor de *embeddings* (p. ej. de Gemini a Groq u Ollama), los espacios vectoriales ya no coinciden y debes volver a ejecutar `POST /api/v1/assistant/ingest`.

3. **Recuperación + umbral anti-alucinación en `services/rag.py`:**
   ```python
   candidates = retrieve_top_chunks(session, query_embedding, top_k=settings.rag_top_k)
   relevant = [(chunk, score) for chunk, score in candidates if score >= settings.rag_min_score]
   if not relevant:
       return AssistantAskResponse(answer=NO_CONTEXT_ANSWER, sources=[])
   ```
   Si ningún documento supera `rag_min_score` (`0.25`), el sistema **no llama al LLM** y responde honestamente que el dato no consta en la normativa.

4. **Generación fundamentada (*grounding*):** solo los fragmentos relevantes se inyectan en el *prompt* con su etiqueta `[Fuente: nombre.md]`, pidiendo al LLM que responda exclusivamente con ese contexto y devuelva las citas.

#### 2.4. Patrón Adaptador (`LLMProvider`), seguridad y resiliencia
En `backend/app/services/llm.py`, la clase abstracta `LLMProvider` desacopla el RAG de cualquier proveedor concreto:
- **Claves en cabeceras HTTP:** `GeminiProvider` envía `headers={"x-goog-api-key": self.api_key}` y `GroqProvider` envía `Authorization: Bearer ...` — **nunca** en la URL (`?key=`), para que un fallo HTTP nunca filtre la clave en los logs.
- **Reintentos con *backoff* (`_post_with_retry`):** si la API externa devuelve `429` o `503` (saturación temporal), reintenta automáticamente esperando `1.5s`, `3s`, etc.
- **Manejo de errores en el router:** `routers/assistant.py` captura `httpx.HTTPStatusError` y devuelve un `503` claro con el motivo del proveedor en lugar de un `500` sin controlar.
- **Tests deterministas (`FakeLLMProvider`):** `tests/conftest.py` inyecta un proveedor falso en memoria, logrando que `pytest` pruebe todo el flujo RAG en menos de 1 segundo y sin gastar cuota ni depender de internet.

---

### Sesión T3 (2 h) — Cómo funcionan Astro SSR, las Islas React y React Native + Expo

#### 3.1. Cómo funciona Astro en modo SSR (`output: 'server'`)
En `web/astro.config.mjs` configuramos el adaptador de Node en modo servidor:

```js
export default defineConfig({
  output: 'server',
  adapter: node({ mode: 'standalone' }),
  integrations: [react()],
  vite: { plugins: [tailwindcss()] },
});
```

Cuando un usuario visita `http://localhost:4321/?status=open`, ocurre lo siguiente dentro de `web/src/pages/index.astro`:

```astro
---
// 1. ESTE BLOQUE SOLO SE EJECUTA EN EL SERVIDOR (Node.js), nunca en el navegador
const selectedStatus = Astro.url.searchParams.get('status') ?? '';
const incidents = await fetchIncidents(selectedStatus || undefined);
---
<!-- 2. Astro genera HTML puro en el servidor (0 KB de JS para el listado) -->
{incidents.map((item) => <article>{item.title}</article>)}

<!-- 3. Solo estos dos componentes hidratan JS en el navegador (Islas React) -->
<IncidentForm client:load />
<CampusAssistant client:load />
```

- **Ventaja real:** la página llega con los datos ya pintados desde el primer milisegundo (SSR), el filtrado por URL (`/?status=open`) funciona incluso con JavaScript desactivado, y React solo se descarga donde hace falta estado interactivo (formulario y chat).

#### 3.2. Red en Docker: `INTERNAL_API_URL` frente a `PUBLIC_API_URL`
Una de las confusiones más frecuentes al usar SSR con Docker Compose:

```ts
// web/src/lib/api.ts
export function getApiBaseUrl(): string {
  if (typeof window === 'undefined') {
    // Ejecutando en el servidor Node (dentro del contenedor `web`)
    return process.env.INTERNAL_API_URL || 'http://localhost:8000';
  }
  // Ejecutando en el navegador del usuario (fuera de Docker)
  return import.meta.env.PUBLIC_API_URL || 'http://localhost:8000';
}
```
- En **servidor SSR**, `localhost:8000` sería el propio contenedor `web`; por eso usa `http://backend:8000`.
- En el **navegador**, `http://backend:8000` no existe; por eso usa `http://localhost:8000` (y FastAPI permite ese origen mediante `CORSMiddleware`).

#### 3.3. Cómo funciona React Native + Expo Router (`mobile/`)
- **Mismo React + TypeScript:** los estados (`useState`, `useEffect`) y el cliente `mobile/lib/api.ts` son prácticamente idénticos a la web.
- **Primitivas nativas en vez de DOM:** `SafeAreaView`, `View`, `Text`, `TextInput`, `Pressable`, `FlatList` (virtualiza listas largas de forma eficiente) y `StyleSheet.create`.
- **Enrutado basado en archivos (Expo Router):**
  - `app/_layout.tsx` declara el navegador de pestañas (`<Tabs>`).
  - `app/index.tsx` es la pestaña *Incidencias*.
  - `app/assistant.tsx` es la pestaña *Asistente IA*.
- **Variables públicas en Expo:** toda variable que deba llegar a la app móvil debe empezar por `EXPO_PUBLIC_` (en nuestro caso `EXPO_PUBLIC_API_URL`).
- **Compatibilidad con `pnpm`:** incluir `node-linker=hoisted` en `mobile/.npmrc` para que el *bundler* Metro resuelva las dependencias sin conflictos de enlaces simbólicos.

---

## 2. Bloque de Seminarios — Construcción base paso a paso (6 horas — S1, S2 y S3)

### Seminario S1 (2 h) — Entorno Docker, `AGENTS.md`, API CRUD, Tests y CI
1. **Pasos 1–2 (35 min):** Crear estructura, `.gitignore`, `.env.example`, `AGENTS.md`, `docker-compose.yml` (`pgvector/pgvector:pg16`), inicializar `backend/` con `uv` y redactar `docs/specs/hu01-incidencias.md`.
2. **Paso 3 (40 min) — Prompt S1:**
   > *"Lee `AGENTS.md` y `docs/specs/hu01-incidencias.md`. Implementa en `backend/app/`: `config.py`, `db.py` (habilitando `vector` en PostgreSQL), `models.py` (`Incident`), `schemas.py`, `services/incidents.py`, `routers/incidents.py` y `main.py` (`lifespan`, CORS, `/health`). Añade tests en `tests/conftest.py` y `tests/test_incidents.py` usando SQLite en memoria."*
3. **Pasos 4–5 (45 min):** Revisar capas, ejecutar `uv run ruff check .` y `uv run pytest -v`, probar `/docs` y `/openapi.json`, subir a GitHub con `.github/workflows/ci.yml` y comprobar los checks en verde.

### Seminario S2 (2 h) — Pipeline RAG con `pgvector`, Adaptador LLM y Evaluación
1. **Pasos 1–2 (35 min):** Crear el corpus en `docs/normativa/` (3 archivos `.md`), redactar `docs/specs/hu02-asistente-rag.md`, diseñar `KnowledgeChunk` (`EmbeddingVector` + `comparator_factory`) y `LLMProvider` (`gemini`, `groq`, `ollama` con reintentos y claves en cabeceras).
2. **Paso 3 (35 min) — Prompt S2:**
   > *"Siguiendo `AGENTS.md` y `docs/specs/hu02-asistente-rag.md`, añade `KnowledgeChunk` en `models.py` y los esquemas en `schemas.py`. Crea `services/llm.py` (`GeminiProvider`, `GroqProvider`, `OllamaProvider` con `_post_with_retry`), `services/ingest.py` (`chunk_text` 500/80), `services/rag.py` (búsqueda coseno + umbral + citas) y `routers/assistant.py`. Añade `FakeLLMProvider` en `tests/conftest.py` y tests en `tests/test_assistant.py`."*
3. **Pasos 4–5 (50 min):** Pasar `pytest` sin red, levantar PostgreSQL + Backend con Docker, ejecutar `curl -X POST http://localhost:8000/api/v1/assistant/ingest` (`3` documentos, `9` fragmentos) y evaluar los **3 casos de control** (directa sobre horarios, operativa sobre proyector en examen y fuera de dominio).

### Seminario S3 (2 h) — Web SSR (Astro + React), Móvil (Expo) y Prueba E2E
1. **Pasos 1–2 (50 min) — Web SSR (`web/`):** Configurar `astro.config.mjs` (`output: 'server'`), crear `web/src/lib/api.ts` (`INTERNAL_API_URL` / `PUBLIC_API_URL`) y lanzar el **Prompt S3 (Web)** para `Layout.astro`, `index.astro`, `IncidentForm.tsx` y `CampusAssistant.tsx`. Verificar SSR real con `curl -s http://localhost:4321`.
2. **Paso 3 (40 min) — Móvil (`mobile/`):** Crear `mobile/.npmrc` (`node-linker=hoisted`), `lib/api.ts` y las pestañas en `app/` (`_layout.tsx`, `index.tsx`, `assistant.tsx`). Arrancar según entorno:
   - **Navegador (Web):** `EXPO_PUBLIC_API_URL=http://localhost:8000 pnpm exec expo start --web`
   - **Expo Go (misma Wi-Fi):** `EXPO_PUBLIC_API_URL=http://<IP_LOCAL>:8000 pnpm exec expo start` (IP con `hostname -I`).
   - **Distinta red (túnel):** `cloudflared tunnel --url http://localhost:8000` (o VS Code Ports público) + `EXPO_PUBLIC_API_URL=https://<TUNEL> pnpm exec expo start --tunnel`.
   - **Distinta red (USB Android):** `adb reverse tcp:8000 tcp:8000 && adb reverse tcp:8081 tcp:8081` + `EXPO_PUBLIC_API_URL=http://localhost:8000 pnpm exec expo start`.
3. **Paso 4 (30 min) — Prueba E2E:** Levantar `docker compose up --build -d`, indexar normativa, crear incidencias cruzadas Web ↔ Móvil y verificar respuestas RAG con citas en ambos clientes.

---

## 3. Ampliaciones Guiadas para los Seminarios (5 retos con Prompts completos)

Una vez operativa la base de **CampusDesk**, los equipos pueden practicar la iteración real de un sprint añadiendo nuevas funcionalidades. Cada ampliación sigue el formato completo **Historia de Usuario → Mini-especificación → Prompt listo para usar → Qué revisar → Tests esperados**.

---

### Ampliación 1 (Seminario S1/S2) — Autenticación y Roles con JWT (`student` vs. `technician`)

#### Historia de Usuario
> *Como administrador de CampusDesk, quiero que las personas se autentiquen con cuenta y rol (`student` o `technician`) para que cualquiera pueda crear y consultar incidencias, pero solo el personal técnico pueda cambiar su estado (`in_progress`, `resolved`).*

#### Mini-especificación técnica (`docs/specs/hu03-auth-roles.md`)
- **Modelo `User`:** `id`, `email` (único), `hashed_password`, `role` (`student | technician`), `created_at`.
- **Seguridad:** *hash* de contraseñas con `pwdlib`/`bcrypt` (nunca en texto plano) y tokens JWT firmados con `JWT_SECRET_KEY` desde `.env` (`HS256`, expiración configurable).
- **Endpoints `/api/v1/auth`:**
  - `POST /api/v1/auth/register` → crea usuario (`201`, `409` si el email ya existe).
  - `POST /api/v1/auth/login` → devuelve `{ "access_token": "...", "token_type": "bearer", "role": "..." }` (`200`, `401` si credenciales inválidas).
  - `GET /api/v1/auth/me` → devuelve el usuario autenticado (`200`, `401` sin token).
- **Autorización:** `PATCH /api/v1/incidents/{id}/status` requiere token válido con rol `technician` (`401` sin token, `403` si es `student`).

#### Prompt listo para usar
> *"Lee `AGENTS.md` y `docs/specs/hu03-auth-roles.md`. Añade las dependencias necesarias en `backend/pyproject.toml` para JWT y hash seguro de contraseñas. Implementa el modelo `User` en `models.py`, los esquemas de registro/login en `schemas.py`, las utilidades de seguridad y dependencias `get_current_user` y `require_technician` en `services/auth.py`, y el router `routers/auth.py`. Protege `PATCH /api/v1/incidents/{id}/status` con `require_technician`. Añade `JWT_SECRET_KEY` en `config.py` y `.env.example`, y crea tests completos en `backend/tests/test_auth.py`."*

#### Qué revisar tras generar
- Que las contraseñas **nunca** se guarden en texto plano ni aparezcan en las respuestas JSON (`UserRead`).
- Que `JWT_SECRET_KEY` no esté fija en el código de producción sin poder configurarse por `.env`.
- Que los tests previos de `test_incidents.py` se actualicen para usar un token de `technician` al probar `PATCH /status`.

#### Tests esperados (`pytest`)
- Registro correcto (`201`) y duplicado (`409`).
- Login válido (`200` con JWT) y contraseña incorrecta (`401`).
- `PATCH /status` sin token (`401`), con rol `student` (`403`) y con rol `technician` (`200`).

---

### Ampliación 2 (Seminario S2) — Clasificación automática de categoría y prioridad con IA (salida estructurada)

#### Historia de Usuario
> *Como estudiante que reporta un problema, quiero que la IA analice automáticamente mi descripción para sugerir la categoría (`tic`, `infraestructura`, `limpieza`, `otros`) y la prioridad (`critical`, `high`, `normal`) según el protocolo del campus, ahorrando tiempo de triaje al soporte.*

#### Mini-especificación técnica (`docs/specs/hu04-triaje-ia.md`)
- **Modelo `Incident`:** añadir campo `priority` (`critical | high | normal`, por defecto `normal`) y `ai_rationale` (texto opcional corto).
- **Endpoint `POST /api/v1/incidents/triage`:**
  - Entrada: `{ "title": "...", "description": "...", "location": "..." }`.
  - Salida validada con Pydantic (`IncidentTriageResult`): `{ "category": "tic", "priority": "critical", "rationale": "Fallo audiovisual antes de un examen." }`.
- **Resiliencia:** si el LLM devuelve un JSON malformado o falla la red, el servicio hace *fallback* controlado a `category="otros"`, `priority="normal"` sin romper el flujo de alta.

#### Prompt listo para usar
> *"Lee `AGENTS.md` y `docs/specs/hu04-triaje-ia.md`. Añade el enumerado `IncidentPriority` y los campos `priority` y `ai_rationale` a `Incident` en `models.py` y `schemas.py`. Crea `services/triage.py` usando `LLMProvider.generate()` con un prompt estricto que pida JSON puro y lo valide con `IncidentTriageResult.model_validate_json()`, incluyendo fallback seguro si el parseo falla. Expón `POST /api/v1/incidents/triage` en `routers/incidents.py` y añade tests con mock (respuesta JSON válida y respuesta corrupta con fallback) en `tests/test_triage.py`."*

#### Qué revisar tras generar
- Que la validación pase por Pydantic (`model_validate_json`) y no por `eval()` ni parsing frágil.
- Que el *prompt* del sistema incluya explícitamente las reglas de prioridad crítica (exámenes, caída general de aula) de `docs/normativa/protocolo-incidencias-tic.md`.
- Que el *fallback* funcione de verdad cuando el LLM devuelve texto libre en lugar de JSON.

#### Tests esperados (`pytest`)
- Mock devolviendo JSON válido → devuelve `category="tic"`, `priority="critical"`.
- Mock devolviendo texto no-JSON → activa el *fallback* seguro sin lanzar `500`.

---

### Ampliación 3 (Seminario S2) — Subida dinámica de documentos de normativa al RAG desde la interfaz

#### Historia de Usuario
> *Como responsable de centro, quiero subir nuevos documentos de normativa (`.md` o `.txt`) desde la aplicación web para que el asistente RAG los indexe inmediatamente sin reiniciar contenedores ni entrar por consola.*

#### Mini-especificación técnica (`docs/specs/hu05-upload-normativa.md`)
- **Backend:**
  - `POST /api/v1/assistant/documents` (`multipart/form-data`, campo `file`): acepta `.md` y `.txt` (máx. 2 MB), valida extensión y codificación UTF-8, borra los *chunks* previos del mismo `source_doc` (reemplazo idempotente) e indexa los nuevos fragmentos en `pgvector` (`201 Created`).
  - `GET /api/v1/assistant/documents`: devuelve la lista de documentos indexados con su número de fragmentos (`[{ "source_doc": "...", "chunks": 3 }]`).
- **Frontend (`web/`):** pequeño panel en la columna lateral que lista los documentos indexados y permite subir un nuevo `.md`/`.txt`.

#### Prompt listo para usar
> *"Lee `AGENTS.md` y `docs/specs/hu05-upload-normativa.md`. Implementa en `backend/app/services/ingest.py` una función `ingest_single_document(session, provider, filename, content)` que reemplace únicamente los chunks de ese `source_doc`. Añade `POST /api/v1/assistant/documents` (validando extensión `.md`/`.txt` y tamaño máximo 2 MB, devolviendo `400` si no cumple) y `GET /api/v1/assistant/documents` en `routers/assistant.py`. Añade tests en `tests/test_assistant.py`. En `web/src/components/`, crea una isla React `KnowledgeUploader.tsx` para listar y subir documentos."*

#### Qué revisar tras generar
- Sanitizar el nombre de archivo (`Path(filename).name`) para evitar ataques de *path traversal* (`../../etc/passwd`).
- Comprobar que subir un documento nuevo **no borra** el resto de documentos ya indexados.
- Verificar el límite de tamaño antes de leer archivos enormes en memoria.

#### Tests esperados (`pytest`)
- Subida de un `.md` válido → `201`, aparece en `GET /documents` y el endpoint `/ask` ya responde con ese nuevo contenido.
- Subida de un `.exe` o archivo vacío → `400 Bad Request`.

---

### Ampliación 4 (Seminario S3) — Detalle de incidencia, cambio de estado y comentarios (Web SSR + Móvil)

#### Historia de Usuario
> *Como técnico o estudiante, quiero abrir una página de detalle de cada incidencia para ver su historial completo, añadir comentarios de seguimiento y cambiar su estado (`open` → `in_progress` → `resolved`) desde la web y el móvil.*

#### Mini-especificación técnica (`docs/specs/hu06-detalle-comentarios.md`)
- **Backend:**
  - Tabla `IncidentComment`: `id`, `incident_id` (FK a `incident.id`), `author_name` (2–80), `body` (3–1000), `created_at`.
  - Endpoints: `GET /api/v1/incidents/{id}/comments` (`200`/`404`) y `POST /api/v1/incidents/{id}/comments` (`201`/`404`).
- **Web SSR (`web/`):**
  - Nueva ruta dinámica SSR `web/src/pages/incidents/[id].astro` que carga la incidencia y sus comentarios en servidor (devolviendo `404` si no existe).
  - Isla React `IncidentActions.tsx` para cambiar el estado (`PATCH /status`) y publicar un nuevo comentario.
  - Enlazar cada tarjeta de `index.astro` hacia `/incidents/${item.id}`.
- **Móvil (`mobile/`):** pantalla de detalle `mobile/app/incident/[id].tsx` accesible al pulsar una tarjeta.

#### Prompt listo para usar
> *"Lee `AGENTS.md` y `docs/specs/hu06-detalle-comentarios.md`. En `backend/`, añade el modelo `IncidentComment` con clave foránea a `Incident`, los esquemas correspondientes, el servicio y los endpoints `GET/POST /api/v1/incidents/{id}/comments`, con tests en `tests/test_incidents.py`. En `web/`, crea la ruta SSR dinámica `src/pages/incidents/[id].astro`, la isla React `IncidentActions.tsx` (selector de estado + formulario de comentario) y añade el enlace desde `index.astro`. Mantén el estilo Tailwind coherente."*

#### Qué revisar tras generar
- Que `web/src/pages/incidents/[id].astro` devuelva estado HTTP `404` real cuando la incidencia no existe (usando `Astro.response.status = 404`).
- Que el backend valide que `incident_id` existe antes de insertar el comentario (`404`, nunca error de integridad `500`).

#### Tests esperados (`pytest` + Web)
- Crear y listar comentarios en una incidencia existente (`201` y `200`).
- Comentar en una incidencia inexistente (`404`).
- `npm run build` en `web/` compila la ruta dinámica `[id].astro` sin errores de TypeScript.

---

### Ampliación 5 (Seminario S3) — Panel de estadísticas (Dashboard SSR) y búsqueda combinada

#### Historia de Usuario
> *Como coordinador del campus, quiero ver un panel resumen con el número de incidencias por estado y categoría, además de un buscador por texto libre, para detectar cuellos de botella de un vistazo.*

#### Mini-especificación técnica (`docs/specs/hu07-dashboard-busqueda.md`)
- **Backend:**
  - Ampliar `GET /api/v1/incidents` con parámetro opcional `q` (búsqueda *case-insensitive* en `title`, `description` y `location`).
  - Nuevo endpoint `GET /api/v1/incidents/stats` → devuelve `{ "total": 12, "by_status": { "open": 5, ... }, "by_category": { "tic": 7, ... } }` calculado con consultas agregadas (`GROUP BY` / `COUNT`).
- **Web SSR (`web/`):**
  - Bloque de tarjetas KPI renderizadas en servidor en la parte superior de `index.astro` consumiendo `/api/v1/incidents/stats`.
  - Formulario HTML `GET /` con campo `q` + selector de `category` + filtro de `status` preservados en la URL (SSR puro, sin JS extra).

#### Prompt listo para usar
> *"Lee `AGENTS.md` y `docs/specs/hu07-dashboard-busqueda.md`. En `backend/`, añade el parámetro opcional `q` a `list_incidents` filtrando de forma insensible a mayúsculas en título, descripción y ubicación, e implementa `GET /api/v1/incidents/stats` (asegurándote de declarar `/stats` antes de `/{incident_id}` en `routers/incidents.py`). Añade tests en `tests/test_incidents.py`. En `web/src/pages/index.astro`, añade la fila de tarjetas KPI en SSR y un formulario GET de búsqueda por texto y categoría."*

#### Qué revisar tras generar
- **Detalle clásico de FastAPI:** `/api/v1/incidents/stats` **debe ir definido antes** que `/api/v1/incidents/{incident_id}`; de lo contrario FastAPI intenta parsear `"stats"` como entero y devuelve `422`.
- Que la búsqueda use parámetros enlazados de SQLAlchemy/SQLModel (`ilike`), nunca concatenación manual de SQL (evita *SQL Injection*).

#### Tests esperados (`pytest`)
- `GET /api/v1/incidents?q=proyector` devuelve solo incidencias coincidentes (sin distinguir mayúsculas/minúsculas).
- `GET /api/v1/incidents/stats` devuelve los totales exactos por `status` y `category` (y `0` cuando la BD está vacía).

---

## 4. Despliegue gratuito en la nube (Neon + Render + Vercel + Expo EAS)

El repositorio `campusdesk/` está preparado para desplegarse de extremo a extremo usando plataformas con capa gratuita conectadas directamente a GitHub:

### 4.1. Base de datos PostgreSQL + `pgvector` en [Neon](https://neon.tech/)
1. Crea una cuenta gratuita en [neon.tech](https://neon.tech/) (puedes entrar con GitHub) y pulsa **New Project** (región Europa, p. ej. *Frankfurt*).
2. En el panel del proyecto, pulsa **Connect** y copia la cadena de conexión (`postgresql://neondb_owner:...@ep-....aws.neon.tech/neondb?sslmode=require`).
3. No hace falta cambiar el prefijo a mano ni activar la extensión manualmente: `backend/app/db.py` convierte automáticamente `postgresql://` a `postgresql+psycopg://`, activa `pool_pre_ping=True` (para reconectar cuando Neon escala a cero) y ejecuta `CREATE EXTENSION IF NOT EXISTS vector` al arrancar.

### 4.2. Backend FastAPI en [Render](https://render.com/)
El repositorio incluye [render.yaml](file:///home/alex/ei1049/campusdesk/render.yaml) y un `backend/Dockerfile` autocontenido (que incluye `docs/normativa/` y respeta la variable `$PORT` de Render):
1. Entra en [render.com](https://render.com/) con tu cuenta de GitHub.
2. Pulsa **New → Blueprint** (o **New → Web Service** eligiendo Docker con contexto `.` y Dockerfile `./backend/Dockerfile`) y selecciona tu repositorio `campusdesk`.
3. Configura las variables de entorno pendientes en Render:
   - `DATABASE_URL` → la cadena copiada de **Neon**.
   - `LLM_PROVIDER` → `groq` o `gemini`.
   - `GROQ_API_KEY` (o `GEMINI_API_KEY`) → tu clave API.
   - `CORS_ORIGINS` → inicialmente `*` o `http://localhost:4321`, y en cuanto despliegues la web en Vercel, sustitúyelo por tu URL real (`https://tu-campusdesk.vercel.app`).
4. Al terminar el despliegue, copia la URL pública del backend (ej. `https://campusdesk-backend.onrender.com`) e indexa la normativa una vez:
   ```bash
   curl -X POST https://campusdesk-backend.onrender.com/api/v1/assistant/ingest
   ```
   *(Nota: el plan gratuito de Render entra en reposo tras 15 min sin peticiones; la primera llamada tras reposo tarda ~20–30 s en despertar.)*

### 4.3. Web Astro SSR en [Vercel](https://vercel.com/)
`web/astro.config.mjs` detecta automáticamente `process.env.VERCEL` para usar `@astrojs/vercel` en producción y `@astrojs/node` en Docker local:
1. Entra en [vercel.com](https://vercel.com/) con tu cuenta de GitHub y pulsa **Add New → Project**.
2. Importa tu repositorio `campusdesk` y cambia **Root Directory** a `web`.
3. En **Environment Variables**, añade:
   - `PUBLIC_API_URL` = `https://campusdesk-backend.onrender.com` (tu URL de Render, sin barra final).
4. Pulsa **Deploy**. Al obtener la URL final (`https://tu-campusdesk.vercel.app`), añádela en `CORS_ORIGINS` dentro de Render para que las islas React puedan llamar a la API desde el navegador.

### 4.4. App Móvil en [Expo EAS](https://expo.dev/)
El proyecto ya incluye `mobile/eas.json` (con perfil `preview` configurado para generar un `.apk` instalable en Android) y los identificadores de paquete en `mobile/app.json`:
1. Crea una cuenta gratuita en [expo.dev](https://expo.dev/) e inicia sesión desde la terminal:
   ```bash
   cd mobile
   pnpm add -D eas-cli   # o npm i -g eas-cli
   pnpm exec eas login
   pnpm exec eas init
   ```
2. Registra la URL del backend desplegado en Render como variable de entorno en EAS (o en `eas.json` bajo `build.preview.env`):
   ```bash
   pnpm exec eas env:create --name EXPO_PUBLIC_API_URL \
     --value https://campusdesk-backend.onrender.com --environment preview
   ```
3. Lanza la compilación gratuita en la nube para generar un `.apk` de Android listo para demos:
   ```bash
   pnpm exec eas build --platform android --profile preview
   ```
   Al finalizar, Expo te dará un **código QR y enlace de descarga directa del `.apk`** para instalar en cualquier móvil Android sin pasar por Google Play.

---

## 5. Checklist técnico (DoD) para los proyectos del curso

Antes de cada **Revisión de Sprint** y de la entrega final de EI1049, el equipo debe verificar:

- [ ] **Reproducibilidad:** arranca en limpio con `README.md` y `docker compose up`.
- [ ] **Contrato API vivo:** `/docs` y `/openapi.json` reflejan exactamente lo que consumen Web y Móvil.
- [ ] **CI en verde:** `ruff`, `pytest` y `npm run build` pasan en local y en GitHub Actions en cada *push*/PR.
- [ ] **SSR real:** páginas principales renderizadas en servidor + islas interactivas con gestión de carga y error.
- [ ] **Módulo de IA útil y robusto:** trabaja sobre datos propios, gestiona errores/reintentos, evita alucinaciones fuera de contexto y tiene tests con *mock*.
- [ ] **Seguridad y privacidad:** cero claves API en Git ni en URLs de logs (`.env.example` documentado, `.env` en `.gitignore`, datos sintéticos).
- [ ] **Proceso y memoria técnica:** `AGENTS.md` actualizado, PRs revisadas por el equipo, participación por historias de usuario y declaración responsable de uso de IAG (Directrices UJI).
