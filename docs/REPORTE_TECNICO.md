# Reporte técnico - Pipeline CI/CD de la API de tareas

> Autor = José Gamboa Sánchez
> Repositorio: https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/
> Tag entregado: https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/releases/tag/proyecto-final

## 1. Resumen

Se activa con push o pull_request hacia main y con ejecuciones manuales (workflow_dispatch), exponiendo la entrada booleana version_rota para pruebas controladas.<br>
En el job ci, configura Python 3.12 con caché de pip, instala requirements-dev.txt, valida la compilación y creación de la app, ejecuta ruff check . y scripts/pruebas.sh, y publica reportes/ como artefacto (always()).<br>
En empaquetar (tras ci, excepto en pull_request), calcula la etiqueta ($GITHUB_SHA o rota-$GITHUB_RUN_ID), inyecta un RuntimeError en app/__init__.py si version_rota está activo y sube la imagen a GHCR.<br>
En staging, inicia sesión en GHCR, levanta el contenedor api en el puerto 8080 con APP_ENV y API_TOKEN, espera hasta que el health check esté healthy, corre scripts/smoke.sh y guarda los logs y el resumen del despliegue.<br>
En produccion (tras empaquetar y staging, con aprobación del entorno), despliega la imagen con APP_ENV y API_TOKEN y ejecuta scripts/smoke.sh para validar la versión.<br>
Si falla produccion, el job rollback busca el último SHA exitoso en main mediante gh run list, redespliega esa imagen anterior desde GHCR y comprueba con scripts/smoke.sh, /version y los logs del contenedor.<br>

## 2. Flujo del pipeline

```mermaid
flowchart TD
    subgraph Triggers["Triggers"]
        P["push: main"]
        PR["pull_request: main"]
        WD["workflow_dispatch\n(version_rota: bool)"]
    end

    subgraph CI["Job: ci (ubuntu-latest)"]
        C1["Checkout & Setup Python 3.12"]
        C2["Install requirements-dev.txt"]
        C3["Validate: compileall & create_app()"]
        C4["Lint: ruff check ."]
        C5["Test: bash scripts/pruebas.sh"]
        C6["Upload artifact: reporte-pruebas\n(if: always())"]
        C1 --> C2 --> C3 --> C4 --> C5 --> C6
    end

    subgraph PKG["Job: empaquetar\n(needs: ci, event != pull_request)"]
        E1["Checkout & Compute image tag\n($SHA or rota-$RUN_ID)"]        
        E2["Login to GHCR"]
        E3["docker build & docker push"]
        E1 --> E2 --> E3
    end

    subgraph STG["Job: staging\n(needs: empaquetar, env: staging)"]
        S1["Checkout & GHCR Login"]
        S2["docker run -d --name api (:8080)"]
        S3["Wait for container health check\n(up to 30x2s)"]
        S4["Run scripts/smoke.sh"]
        S5["Save & upload logs-staging\n+ Write job summary (always())"]
        S1 --> S2 --> S3 --> S4 --> S5
    end

    subgraph PROD["Job: produccion\n(needs: [empaquetar, staging], env: produccion)"]
        PR1["Checkout & GHCR Login"]
        PR2["docker run -d --name api (:8080)"]
        PR3["Run scripts/smoke.sh"]
        PR1 --> PR2 --> PR3
    end

    subgraph RB["Job: rollback\n(needs: produccion, if: failure() && produccion failed, env: produccion)"]
        R1["Find last successful SHA on main\nvia gh run list"]
        R2["GHCR Login & Deploy previous SHA"]
        R3["Smoke test + verify /version == SHA"]
        R4["Print docker logs api"]
        R1 --> R2 --> R3 --> R4
    end

    P --> C1
    PR --> C1
    WD --> C1
    C6 -->|"ci succeeds"| E1
    E3 --> S1
    S5 -->|"staging succeeds"| PR1
    PR3 -.->|"produccion fails"| R1
```

## 3. Etapas y decisiones

| Etapa o job | Qué hace | Qué lo dispara | Decisión técnica y alternativa descartada |
| --- | --- | --- | --- |
| **Disparadores / Eventos** | Inicia el flujo de trabajo y expone la bandera `version_rota` para simular un fallo al arrancar en producción. | `push` a `main`, `pull_request` hacia `main`, o ejecución manual (`workflow_dispatch`). | Usar `workflow_dispatch` con un booleano `version_rota` para pruebas controladas en laboratorio, en lugar de editar código manualmente o mantener ramas rotas en el repositorio. |
| **`ci` (CI)** | Configura Python 3.12 con caché de `pip`, instala `requirements-dev.txt`, compila `app` e instancía `create_app()`, corre `ruff check .` y `scripts/pruebas.sh`, y sube `reportes/` como artefacto (`always()`). | Cualquier evento del workflow (`push` o `pull_request` a `main`, o `workflow_dispatch`). | Ejecutar comprobación de sintaxis/arranque (`compileall` y `create_app()`), lint (`ruff`) y pruebas en un único job y subir siempre el reporte, en lugar de omitir artefactos al fallar o separar validación básica y lint en múltiples jobs. |
| **`empaquetar` (Empaquetar imagen)** | Calcula el tag de imagen (`$GITHUB_SHA` o `rota-$GITHUB_RUN_ID`), inyecta un `RuntimeError` en `app/__init__.py` si `version_rota` es `true`, hace login en GHCR, construye la imagen con etiquetas OCI y la publica en GHCR. | Finalización exitosa de `ci`, siempre que `github.event_name != 'pull_request'`. | Etiquetar imágenes experimentales como `rota-$GITHUB_RUN_ID` y publicar en GHCR, en lugar de sobrescribir el tag del commit (`$GITHUB_SHA`) o construir imágenes en cada PR. |
| **`staging` (Desplegar en staging)** | Inicia sesión en GHCR, levanta el contenedor `api` en `:8080` con `APP_ENV` y `API_TOKEN`, espera hasta 60 s (`30 x 2s`) a que el health check esté `healthy`, ejecuta `scripts/smoke.sh`, guarda `logs-staging.txt` y escribe un resumen en el job (`always()`). | Finalización exitosa de `empaquetar` (apuntando al environment `staging`). | Esperar explícitamente el estado `healthy` del contenedor y correr smoke tests antes de pasar a producción, en lugar de asumir que `docker run -d` implica que la app está lista o desplegar directo a producción. |
| **`produccion` (Desplegar en producción)** | Inicia sesión en GHCR, levanta el contenedor `api` en `:8080` con `APP_ENV` (por defecto `produccion`) y `API_TOKEN`, y ejecuta `scripts/smoke.sh` validando `VERSION_ESPERADA`. | Finalización exitosa de `empaquetar` y `staging`, sujeto a la aprobación del environment `produccion`. | Proteger el despliegue con el environment `produccion` (revisión manual) y validar con `smoke.sh`, en lugar de desplegar automáticamente sin gate de aprobación ni verificación posterior. |
| **`rollback` (Rollback automático en producción)** | Busca el último `headSha` exitoso en `main` para `ci-cd.yml` vía `gh run list`, inicia sesión en GHCR, despliega esa imagen anterior, corre `smoke.sh` y comprueba `/version` contra el SHA previo y los logs del contenedor. | Fallo de `produccion` (`failure() && needs.produccion.result == 'failure'`), condicionado por el environment `produccion`. | Consultar el último SHA verde en `main` mediante GitHub CLI (`gh run list`) y redesplegar su imagen en GHCR, en lugar de hacer `git revert` automático sobre el código o no tener ruta de retorno. |

## 4. Configuración, variables y secretos

| Nombre | Tipo (variable o secreto) | Environment | Para qué sirve |
| --- | --- | --- | --- |
| `APP_ENV` | Variable (`vars.APP_ENV`) | `staging` y `produccion` | Define el entorno de ejecución pasado al contenedor (`staging` o `produccion` por defecto); también lo lee la app (`cfg.ambiente`) para activar el fallo simulado cuando `version_rota` es `true`. |
| `API_TOKEN` | Secreto (`secrets.API_TOKEN`) | `staging` y `produccion` | Se inyecta como variable de entorno al contenedor `api` durante el despliegue en staging, producción y rollback para autenticar o configurar el servicio. |
| `GITHUB_TOKEN` | Secreto automático (`secrets.GITHUB_TOKEN`) | Sin environment (nivel job / workflow) | Token generado por GitHub Actions para autenticar `docker login` en GHCR (`packages: write`/`read`) y consultar ejecuciones previas en `rollback` (`gh run list` con `actions: read`). |

| Permiso (`GITHUB_TOKEN`) | Alcance / Jobs donde aplica | Justificación |
| --- | --- | --- |
| `contents: read` | Workflow global y todos los jobs (`ci`, `empaquetar`, `staging`, `produccion`, `rollback`) | Permite leer el código del repositorio y los scripts (`actions/checkout`, `scripts/pruebas.sh`, `scripts/smoke.sh`) sin conceder permisos de escritura sobre ramas o archivos. |
| `packages: write` | Job `empaquetar` | Permite autenticar `docker login` en GHCR y subir (`docker push`) las imágenes construidas para el commit o `version_rota`. |
| `packages: read` | Jobs `staging`, `produccion` y `rollback` | Permite descargar (`docker pull` / `docker run`) las imágenes publicadas en GHCR para desplegar o hacer rollback, siguiendo el principio de mínimo privilegio. |
| `actions: read` | Job `rollback` | Permite ejecutar `gh run list` para consultar el historial de ejecuciones exitosas en `main` y obtener el último `headSha` válido al que revertir. |

## 5. Evidencia

| Evidencia | Enlace |
|---|---|
| Ejecución completa en verde (con aprobación de producción) | [Merge PR #13 Marcar Hecha](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/actions/runs/47605613295) |
| Imagen en GHCR con el tag del SHA | [SHA: 9ee69d477af3264e67c5fbd71a0a03dfeb0b7045](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/pkgs/container/lab-api-tareas-devops) |
| Ejecución con un fallo detenido por el pipeline | [Prueba Linting fallida](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/actions/runs/47608381089) |
| Ejecución del rollback | [Rollback Manual Ejecución](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/actions/runs/48226940439/job/148040907480) |
| Pull request de un cambio que recorrió todo el flujo | [Merge PR #16](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/actions/runs/47722825220) |
| Artefactos de logs | [Merge PR #16 - Logs Staging](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/actions/runs/47722825220/artifacts/16018267165) |
| Pruebas reportes | [Merge PR #16 - Pruebas Staging](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/actions/runs/47722825220/artifacts/16017802819) |
| Pruebas reportes | [Merge PR #16 - Pruebas Staging](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/actions/runs/47722825220/artifacts/16017802819) |

## 6. Fallos diagnosticados

Al menos uno: síntoma (líneas del log como texto), causa, corrección y control que lo evita ahora.

| Campo | Detalle |
| --- | --- |
| **Síntoma (líneas del log como texto)** | F401 [*] `os` imported but unused --> app/tareas.py:6:8 — help: Remove unused import: `os` — Found 1 error. Error: Process completed with exit code 1. |
| **Causa** | La importación `import os` en la línea 6 de `app/tareas.py` quedó sin uso en el código (regla `F401` de Ruff), provocando que `ruff check .` fallara con código de salida `1` antes de ejecutar pruebas o empaquetar. |
| **Corrección** | Eliminar la línea `import os` en `app/tareas.py` (o ejecutar `ruff check --fix .`), confirmar los cambios y subir el commit/PR. |
| **Control que lo evita ahora** | Mantener `ruff check .` como paso obligatorio en el job `ci` antes de construir/desplegar, y opcionalmente agregar un hook de `pre-commit` o `ruff check .` en el flujo local antes de hacer `push`. |

## 7. Mejoras pendientes

| Mejora | Riesgo que atiende |
| --- | --- |
| Agregar un paso para la validación del `API_TOKEN` | Evitar que se publique o despliegue una configuración vulnerable o incompleta por falta o formato inválido del token de acceso |
| Validar y alinear el `SHA` (o etiqueta esperada de versión) antes de ejecutar el `smoke.sh` | Evitar falsos fallos en la validación del smoke test y detectar discrepancias de versión o etiquetas (`$GITHUB_SHA` vs. `rota-$GITHUB_RUN_ID`) en etapas tempranas |
| Eliminar cualquier contenedor previo llamado `api` ( `docker rm -f api // true` ) antes de `docker run -d --name api`| Evitar que el despliegue falle por conflicto de nombre de contenedor existente o que quede un contenedor residual activo |
| Esperar y verificar el estado `healthy` y los logs del contenedor también en `produccion` y `rollback` antes del smoke test | Evitar dar por válido un despliegue cuyo contenedor aún está arrancando o fallando en silencio al iniciar |

## 8. Uso de herramientas de IA

Se usó Gemini, para completar el mermaid y corregir el formato a las tablas. 