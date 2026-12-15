<div align="center">

<img src="frontend/public/favicon.png" width="160" alt="KTM" />

<h1>KTM</h1>

<p><strong>Tu <code>todo.txt</code>, con teclas de terminal.</strong></p>

<p>
  <a href="https://openjdk.org/"><img src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white" alt="Java 21" /></a>
  <a href="https://spring.io/projects/spring-boot"><img src="https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot 3.4" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=0B1F2A" alt="React 18" /></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 17" /></a>
  <a href="https://docs.docker.com/compose/"><img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose" /></a>
  <a href="#licencia"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT" /></a>
</p>

</div>

Gestor de `todo.txt` con los atajos de [tuxedo](https://github.com/webstonehq/tuxedo). Lee
y escribe el mismo `todo.txt` que ya usas: el archivo vive en el servidor, así que el
navegador, el móvil y un agente MCP ven una sola lista, no tres copias. La documentación
completa está en la app, en **`/docs`**, en español y en inglés.

## Elige tu camino

| Necesito | Empieza por | Resultado |
|---|---|---|
| Probar la app en dos minutos | [Inicio rápido](#inicio-rápido) | Web, API y PostgreSQL con Docker Compose |
| Verlo funcionar | [La aplicación](#la-aplicación) | Teclado, archivo sincronizado y captura real |
| Conectar un agente | [Servidor MCP](#servidor-mcp) | Doce herramientas sobre la misma API |
| Integrar o automatizar | [API](#api) | Lotes transaccionales, archivo y SSE |
| Entender el diseño | [Cómo funciona](#cómo-funciona) y [docs/](docs/) | El archivo manda; la base es solo índice |

## La aplicación

![Lista de tareas de KTM](docs/screenshots/frontend.png)

Se maneja con el teclado: `j`/`k` para moverte, `n` para crear, `x` para completar, `dd`
para borrar, `u` para deshacer (50 pasos), `:` para la paleta y `?` para ver todos los
atajos. La barra inferior dice en todo momento en qué modo estás y qué teclas responden.

<details>
<summary>Detalles de la interfaz</summary>

Las filas imitan una TUI: índice, prioridad (`A`/`B`/`C`), título con sus proyectos y
contextos, y a la derecha las fechas (`due`, `done`), la recurrencia y las acciones. La
fila bajo el cursor se marca con una barra de acento, no solo con color.

El archivo vinculado aparece arriba con su estado (**Sincronizado con el archivo del
servidor**). Cada cambio se reconoce por el `uid:` de la línea, de modo que editar el
archivo desde `vim` no duplica ni pisa lo que acabas de escribir en la web. Los paneles de
filtros y detalle se abren con `[` y `]`.

</details>

## Inicio rápido

Desde la raíz del repositorio:

```bash
cp .env.example .env
printf 'JWT_SECRET=%s\n' "$(openssl rand -base64 48)" >> .env
printf 'DB_PASSWORD=%s\n' "$(openssl rand -base64 24)"  >> .env

docker compose up -d
```

El `.env` es obligatorio: compose se niega a arrancar sin `JWT_SECRET` y `DB_PASSWORD`,
a propósito. Arrancar con un secreto que vive en un repositorio es peor que no arrancar.

| Servicio | URL |
|---|---|
| Web | <http://localhost/> |
| Documentación | <http://localhost/docs> |
| API | <http://localhost:8080> |

Regístrate en `/login`. La web queda en `127.0.0.1:80` y la API en `127.0.0.1:8080`;
PostgreSQL no publica puerto.

Sin Docker, con tu propio PostgreSQL en `localhost:5432`:

```bash
cd backend  && DB_URL=jdbc:postgresql://localhost:5432/postgres \
              DB_USERNAME=tu_usuario DB_PASSWORD=tu_clave JWT_SECRET=... ./mvnw spring-boot:run
cd frontend && npm install && npm run dev
```

Java 21, Node 22, PostgreSQL 17.

## Cómo funciona

1. El navegador mantiene una copia del `todo.txt` y la guarda entera con `PUT`. El servidor
   reconcilia línea por línea usando el `uid:` que va al final de cada tarea.
2. El archivo es la fuente de verdad por usuario en `<data-dir>/<userId>/`: `todo.txt`,
   `done.txt`, `inbox.txt` y `notas/`. PostgreSQL es un índice para filtrar, ordenar y
   paginar; se puede reconstruir desde el archivo (`POST /api/tasks/file/rebuild`).
3. Un proceso que cambia el archivo por fuera se detecta y recarga. Los cambios llegan al
   navegador por SSE (`GET /api/tasks/stream`).
4. `inbox.txt` convierte cualquier `echo` en una tarea nueva. Las notas viven detrás de
   `note:` y se editan desde la app.

## Stack

| Capa | Tecnología | Papel |
|---|---|---|
| Backend | Java 21 · Spring Boot 3.4 · Spring Data JPA · Flyway · Spring Security · jjwt | Codec `todo.txt`, store de archivos y API REST |
| Frontend | React 18 · TypeScript (strict) · Vite 6 · Tailwind 3 · Zustand · TanStack Query | Lista, motor de keymap y editor de líneas |
| MCP | Python 3.11+ · SDK oficial `mcp` | Doce herramientas sobre la misma API |
| Base de datos | PostgreSQL 17 | Índice de tareas, usuarios y tokens de servicio |
| Contenedores | Docker Compose | Web en `:80`, API en `:8080`, PostgreSQL interno |
| CI | GitHub Actions | Tests y build |

## Servidor MCP

Doce herramientas sobre la API REST. Se autentica con un **token de servicio**, creado
desde la barra de la app (`tokens`); se revoca sin cerrar tu sesión y no puede archivar
tareas. La instalación completa está en `/docs`.

```bash
cd mcp
python3 -m venv .venv && .venv/bin/pip install -e .
export KTM_API_URL=http://localhost:8080
export KTM_SERVICE_TOKEN=ktm_...
.venv/bin/python -m ktm_mcp.server     # stdio
```

Toda escritura pasa por `POST /api/tasks/batch`: una transacción, así que o entra el lote
completo o no entra nada, y el archivo se escribe una sola vez. El navegador lleva su
propia copia del archivo y la sube entera; este cliente no, y el lote es el único camino
que escribe.

## API

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/tasks/batch` | Varias operaciones, una transacción |
| `GET` | `/api/tasks/file` | El `todo.txt` del usuario, como `text/plain` |
| `PUT` | `/api/tasks/file` | Lo reemplaza; devuelve la versión reconciliada |
| `POST` | `/api/tasks/file/rebuild` | Reescribe el archivo desde la base |
| `GET` | `/api/tasks/archived` | `done.txt` |
| `POST` | `/api/tasks/inbox` | Añade una línea de captura |
| `GET`/`PUT` | `/api/tasks/{id}/note` | El texto detrás de `note:` |
| `POST` | `/api/tasks/archive` | Mueve las completadas a `done.txt` |
| `GET` | `/api/tasks/stream` | SSE, cambios de esta cuenta |
| `POST` | `/api/auth/service-tokens` | Emite un token de servicio, se devuelve una sola vez |

Las rutas de tareas exigen sesión o token de servicio; un recurso de otra cuenta responde
`404`.

## Tests

```bash
cd backend  && ./mvnw test        # 70
cd frontend && npm run typecheck  # strict
cd frontend && npm test           # 65
cd frontend && npm run test:e2e   # 56

cd mcp && KTM_SERVICE_TOKEN=ktm_... .venv/bin/python smoke.py
```

Los e2e interceptan la API, así que no necesitan el backend encendido.

## Estructura

```
backend/     Spring Boot. El códec de todo.txt, el store de archivos, la API.
frontend/    React. La lista, el motor de keymap, el editor de líneas.
mcp/         Servidor MCP. Doce herramientas sobre la misma API.
docs/        Notas de diseño y el plan de compatibilidad con tuxedo.
```

El `todo.txt` de cada usuario vive en el servidor bajo `<data-dir>/<userId>/`: `todo.txt`,
`done.txt`, `inbox.txt` y `notas/`.

## Limitaciones conocidas

- Una línea sin `uid:` no tiene identidad, así que se duplica si el archivo se edita dos
  veces antes de que la app escriba de vuelta. Cuando la coincidencia es inequívoca se
  reconoce por contenido; con dos tareas idénticas no hay nada que adivinar.
- El QR es un **generador**, no un lector: muestra la dirección para abrir la app en el
  móvil.
- Las barras laterales y un panel dedicado de notas están fuera de alcance, y no solo
  porque falten: sin un panel real, el atajo `[` sería de esos que finge funcionar.

## Licencia

MIT. `todo.txt` es un formato abierto de Gina Trapani. Inconsolata Nerd Font es SIL OFL 1.1.
