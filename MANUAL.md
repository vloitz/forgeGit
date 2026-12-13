# forgeGit — Manual de uso

Guía completa de instalación, uso, configuración y mantenimiento para `forgeGit v1.5.12`.

---

## Requisitos

- **Sistema operativo:** Windows 10 u 11
- **Node.js:** 18+ (requerido por el bootstrap y el servidor estático)
- **Git:** 2.30+
- **VS Code CLI (`code` en `PATH`):** opcional, para `forge open` y abrir reportes de auditoría

---

## Instalación

### Opción A — npm (recomendada)

```cmd
npm install -g forgegit

```

### Opción B — GitHub Release (ZIP portable)

1. Descarga el ZIP desde: https://github.com/vloitz/forgeGit/releases/latest
2. Extrae el contenido en una carpeta fija (por ejemplo, `C:\Tools\forgeGit`).
3. Ejecuta una vez:

```cmd
tools\install.cmd

```

> `tools\install.cmd` agrega `tools\bin` a tu variable `PATH` de usuario mediante la API .NET de PowerShell (evitando el límite de 1024 caracteres de `setx`) y guarda un respaldo automático en `tools\backups\PATH_backup_YYYY-MM-DD_HHmmss.txt`.

---

## Uso rápido

### 1. Inicializar un proyecto nuevo

```cmd
cd ruta\del\proyecto
forge

```

El bootstrap (`.forge\init.cmd`, 17 pasos) deja el proyecto listo con:

* Repositorio Git inicializado en la rama `main`
* Archivo `.gitignore` universal (o agrega el bloque `# ==== forgeGit ====` al final si ya existía un `.gitignore`)
* Archivo `README.md` adaptativo (si no existía previamente)
* Commit inicial (`chore: initial commit`) y tag anotado `v1.0.0`
* Archivo `forge.cmd` en la raíz y 7 helpers en `.forge\commands\`

### 2. Trabajar en un proyecto existente

Dentro de cualquier carpeta que ya tenga `forgeGit` instalado:

```cmd
cd ruta\del\proyecto
forge <comando>

```

El comando global `forge` detecta `forge.cmd` en el directorio actual y delega la ejecución automáticamente. Si ejecutas `forge` sin argumentos, abre el menú interactivo.

---

## Comandos disponibles

### Comandos globales (kit)

| Comando | Descripción |
| --- | --- |
| `forge` | Instala `forgeGit` en la carpeta actual (si no existe) o abre el menú local |
| `forge update` | Actualiza `forge.cmd` y `.forge/` desde el kit global sin tocar tus archivos |
| `forge-update` | Atajo directo equivalente a `forge update` |
| `forge version` | Muestra la versión instalada del kit global (`--version` también válido) |
| `forge help` | Muestra la ayuda global (`-h` / `--help` también válidos) |

### Comandos de proyecto (CLI y menú interactivo)

| Comando CLI | Opción menú | Helper | Descripción |
| --- | --- | --- | --- |
| `forge` | — | `forge.cmd` | Abre el menú interactivo del proyecto |
| `forge save` | `[1]` | `save.cmd` | Hace `git add -A`, muestra archivos y crea un commit local |
| `forge push` | `[2]` | `push.cmd` | Ofrece guardar cambios pendientes y ejecuta `git push -u origin main --follow-tags` |
| `forge log` | `[3]` | `historial.cmd` | Muestra los últimos 20 commits, tags Git y snapshots disponibles |
| `forge snap` | `[4]` | `snapshots.cmd` | Crea, lista o restaura copias completas del proyecto en `versiones\` |
| `forge audit` | `[5]` | `auditar.cmd` | Genera un reporte `.txt` en `audits\` con commits, diff completo y `git status` |
| `forge open` | `[6]` | `abrir.cmd` | Abre el proyecto (o rutas indicadas) en VS Code |
| `forge serve` | `[7]` | `serve.cmd` | Detecta el stack del proyecto y levanta el servidor de desarrollo |
| `forge init` | `[r]` | `.forge\init.cmd` | Re-ejecuta el bootstrap de forma idempotente (`--force` / `-f` admitidos) |
| `forge version` | — | `forge.cmd` | Muestra la versión configurada en `.forge\config.cmd` |
| `forge help` | — | `forge.cmd` | Muestra la ayuda de comandos locales |

---

## Detalle de herramientas clave

### Snapshots (`forge snap`)

Crea copias completas del proyecto en `versiones\YYYY-MM-DD_HHmmss_<nombre>` excluyendo `.git`, `versiones`, `node_modules`, `audits` y cachés de build.

* `forge snap` — Abre el menú interactivo (`[c]` crear, `[v]` volver, `[l]` listar)
* `forge snap crear` — Crea un snapshot nuevo
* `forge snap listar` — Lista todos los snapshots con su conteo de archivos
* `forge snap volver <idx>` — Restaura un snapshot por índice en modo *overlay* (no borra archivos nuevos), exige confirmación escribiendo `SI` en mayúsculas y crea antes un respaldo automático `pre-restore`

### Auditoría de cambios (`forge audit`)

Genera reportes limpios en `audits\audit_YYYY-MM-DD_HHmmss_<rango>.txt` listos para revisión o análisis con IA:

* `0,W` *(por defecto)* — Compara el último commit `[0]` contra el estado actual (*working tree*)
* `0,3` o `0-3` — Compara el commit `[0]` contra el commit `[3]`
* `T` — Al preguntar cuántos commits listar, muestra el historial completo

### Servidor de desarrollo (`forge serve`)

Detecta automáticamente el stack del proyecto en este orden de prioridad:

1. `package.json` con script `"dev"` → `npm run dev`
2. `package.json` con script `"start"` → `npm start`
3. `manage.py` → `python manage.py runserver <puerto>` (busca puerto libre desde `8000`)
4. `app.py` o `main.py` → `python app.py` / `python main.py`
5. `server.js` → `node server.js`
6. `Cargo.toml` → `cargo run`
7. `go.mod` → `go run .`
8. `docker-compose.yml` / `.yaml` → `docker-compose up`
9. `index.html` → `node .forge\serve-static.js <puerto>` en `127.0.0.1` (puerto libre desde `8080`, con bloqueo de *path traversal* y `Cache-Control: no-cache`) o fallback `python -m http.server <puerto>`

---

## Estructura del proyecto

```text
MiProyecto/
|-- forge.cmd              Menu + CLI (unico .cmd visible en raiz)
|-- .forge/
|   |-- init.cmd           Bootstrap (17 pasos)
|   |-- config.cmd         Configuracion del proyecto
|   |-- commands/          7 helpers generados
|   |   |-- abrir.cmd
|   |   |-- auditar.cmd
|   |   |-- historial.cmd
|   |   |-- push.cmd
|   |   |-- save.cmd
|   |   |-- serve.cmd
|   |   +-- snapshots.cmd
|   |-- lib/               Modulos internos (git-ops, templates, ui)
|   |-- templates/         Plantillas fuente (.tpl + serve-static.js)
|   +-- serve-static.js    Servidor HTTP estatico sin dependencias
|-- versiones/             Snapshots locales (excluido en .gitignore)
|-- audits/                Reportes diff (excluido en .gitignore)
+-- (tus archivos)

```

---

## Personalización (`.forge/config.cmd`)

Puedes editar `.forge\config.cmd` dentro de cada proyecto para ajustar los valores por defecto del bootstrap:

```bat
set "FG_VERSION=1.5.12"
set "TAG_INITIAL=v1.0.0"
set "TAG_MESSAGE=Primera version estable"
set "BRANCH_MAIN=main"
set "COMMIT_MESSAGE=chore: initial commit"

```

> **Nota sobre regeneración:** `init.cmd` es idempotente y nunca sobrescribe helpers existentes en `.forge\commands\`. Si deseas regenerar un helper específico desde su plantilla `.tpl`, elimínalo primero y ejecuta `forge init`.

---

## Actualizar

### 1. Actualizar el kit global

Si instalaste vía npm:

```cmd
npm install -g forgegit@latest

```

Si instalaste vía ZIP de GitHub Releases, descarga la nueva versión y reemplaza los archivos en tu carpeta de instalación.

### 2. Actualizar un proyecto existente

```cmd
cd ruta\del\proyecto
forge update

```

Esto sincroniza `forge.cmd` y `.forge\` (incluyendo `init.cmd`, `config.cmd`, `lib/`, `templates/` y `serve-static.js`) desde el kit global sin modificar tus archivos de proyecto ni tus snapshots.

---

## Desinstalar

### Instalado vía npm

```cmd
npm uninstall -g forgegit

```

### Instalado vía ZIP (`tools\install.cmd`)

Ejecuta desde la carpeta del kit:

```cmd
tools\uninstall.cmd

```

Si necesitas revertir un cambio en tu variable `PATH` de usuario a un estado anterior, ejecuta:

```cmd
tools\restore.cmd

```

---

## Herramientas de mantenimiento (del repositorio fuente)

Si trabajas directamente sobre el repositorio `forgeGit`:

* `tests\test.cmd` — Ejecuta la batería automatizada de pruebas (16 verificaciones en directorio temporal aislado)
* `tools\bump.cmd [version]` — Actualiza la versión en `.forge\config.cmd`, `README.md`, `tests\test.cmd`, `tools\pack.cmd`, `tools\release.cmd` y `package.json`
* `tools\pack.cmd` — Genera una distribución limpia en `..\forgeGit-dist\forgeGit`
* `tools\release.cmd` — Empaqueta `forgeGit-v<version>.zip` y abre GitHub Releases

---

## Links

* Repositorio: https://github.com/vloitz/forgeGit
* Paquete npm: https://www.npmjs.com/package/forgegit
* Releases: https://github.com/vloitz/forgeGit/releases
* Workflow con IA: [WORKFLOW.md](WORKFLOW.md)
* Roadmap: [FUTURE.md](FUTURE.md)

## Licencia

MIT