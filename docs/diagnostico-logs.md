# Laboratorio de prácticas operativas DevOps

## 1. Enlaces

| Qué | Enlace |
|---|---|
| Repositorio en el tag `lab-ops` | https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/tree/lab-ops |
| Ejecución completa en verde, con el resumen y el artefacto de logs | [enlace a la ejecución](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/actions/runs/47605613295) |
| Ejecución detenida por un quality gate | [enlace a la ejecución](https://github.com/josgam0294-plabs/lab-api-tareas-DevOps/pull/14)|

## 2. Diagnóstico con logs (casos 1 a 3)

### Caso 1

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
salida_smoke
SMOKE FALLO: /health no responde

logs_contenedor
ModuleNotFoundError: No module named 'app'
No module named 'app'

Dockerfile
COPY app/ .

```

**Causa probable:** El problema se encuentra en la configuración del ambiente al no definir los folders apropiados para que las pruebas se concreten apropiadamente.

**Corrección:** Se ajustaría el Dockerfile para copiar la carpeta al folder apropiado en la imagen. 

**Control:** Definir un paso previo al smoke test para verficar el estado de la imagen y poder regresar un error más claro y así evitar realizar troubleshooting con puertos o similar.

### Caso 2

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
salida_smoke
SMOKE FALLO: se esperaba la version 3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e

logs_contenedor
2026-11-01 20:04:27,646 INFO api_tareas Iniciando API de tareas version=dev ambiente=staging token_configurado=si

```

**Causa probable:** En la configuración del pipeline en el job de empaquetar, al construir la imagen se omitió o no se configuró la variable de la versión utilizando el SHA que brinda Github Actions.

**Corrección:** Se corregiría la configuración del paso de construcción de la imagen para incluir el SHA: ``` --build-arg APP_VERSION="$GITHUB_SHA" \```

**Control:** Para validar que el SHA tenga la configuración se podría definir un paso para asegurar que el SHA tenga la composición apropiada con la cantidad de caracteres, previo a la construcción de la imagen. Lo cual permitiría identificar el error antes.

### Caso 3

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
logs_contenedor
2026-11-01 20:04:35,502 INFO api_tareas Iniciando API de tareas version=3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e ambiente=produccion token_configurado=no

```

**Causa probable:** Al log indicar que el token no fue debidamente configurado, implica que los el secreto quedó documentado en la historia del Docker, por lo cual es altamente probable que se logró penetrar y se crearon tareas como parte de un posible ataque.

**Corrección:** Hay que generar un token nuevo para remplazar el que se filtró. Y volver ejecutar el pipeline para renovar el contenedor con el token protegido.

**Control:** Implementar un paso que permita validar la presencia de la configuración del token, y de esta manera generar un error en caso de que no esté correctamente configurado.

## 3. Uso de IA

Se usó Gemini para research y consultoría. 
