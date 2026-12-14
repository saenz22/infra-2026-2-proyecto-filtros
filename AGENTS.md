# Instrucciones y Contexto del Proyecto Final (Univalle - Infraestructuras Paralelas y Distribuidas)

## 1. Fuentes de Contexto Obligatorias
Antes de escribir o modificar cualquier archivo, lee y respeta estrictamente la documentación local en la raíz del repositorio:
- `CONTEXTO_PROYECTO.md`: Plan y bitácora. Empieza por la sección 0 para conocer el avance, las verificaciones y el siguiente paso.
- `guia_tecnica_openmp_perfilado.md`: Sintaxis C++17/OpenMP, flags y comandos de perfilado enseñados en clase.
- `guia_tecnica_python_docker_compose.md`: Stack HTTP en Python, estructura de contenedores y Docker Compose usados en clase.
- `guia_tecnica_k8s_cicd_sonarqube.md`: Plantillas YAML de Kubernetes (GKE), GitHub Actions y SonarQube vistas en clase.

## 2. Estado y orden de trabajo

Consulta la [tabla de fases y la bitácora](CONTEXTO_PROYECTO.md#0-estado-actual-y-bitácora) para ubicar el paso que corresponde. La tabla usa la numeración del plan acordado con el equipo. Los requisitos técnicos y de entrega están en las secciones siguientes de `CONTEXTO_PROYECTO.md`.

Las fases 1 y 2 están completas y verificadas. Pasaron 87 comprobaciones
con cero advertencias e igualdad byte a byte con la versión secuencial a
1 y 8 hilos.

La fusión de pasadas del gaussiano con un búfer circular de 5 filas por
banda redujo la mediana a 8 hilos de 97,84 a 46,00 ms y elevó la
aceleración de 1,63× a 2,91×. La cadena completa pasó de 197,25 a
138,57 ms. Callgrind registró un 88,8 % menos de fallos simulados de
datos en el último nivel de caché (LL). El [informe del motor](docs/02-motor.md)
recoge las mediciones y el perfilado.

La **Fase 3** está completa y verificada en local. La implementación
está en `trabajador/` y `despachador/`. La prueba de humo verificó
`GET /healthz`, `GET /readyz` y `POST /procesar`. El despachador lee
`URL_TRABAJADOR`, `CONCURRENCIA`, `DIRECTORIO_DATOS`, `ENTORNO` y
`TRABAJADORES`. Los resultados están en [el documento de arquitectura](docs/01-arquitectura.md).

La **Fase 4** está completa y verificada en Docker Compose. Cada
escenario procesó las 64 PPM de 1024 × 1024 con concurrencia 8 y dos
hilos OpenMP por petición. Las filas de
[`mediciones/servicio.csv`](mediciones/servicio.csv) son
`local,1,8,64,0.601886` y `local,4,8,64,0.582525`, equivalentes a
106,33 y 109,87 imágenes/s. El
[informe de despliegue](docs/03-despliegue.md) recoge la configuración,
el reparto por réplica y el análisis.

La **Fase 5** está completa y verificada. SonarQube registró los dos
hallazgos como Fixed y el Quality Gate quedó en Passed con 93,0 % de
cobertura del código nuevo. El [informe de despliegue](docs/03-despliegue.md#análisis-estático-con-sonarqube)
recoge las correcciones, las capturas y el resultado de cobertura.

El siguiente paso es la **Fase 6, GKE y GitHub Actions**.

## 3. Reglas No Negociables (Penalizaciones de Rúbrica)
- **C++ / OpenMP:** Usar únicamente C++17, biblioteca estándar y OpenMP. Compilar con `-Wall -Wextra` con **cero warnings**. Prohibido usar librerías externas de imágenes.
- **Convenciones numéricas:** Bordes por repetición del píxel más cercano (*clamping* a $[0, W-1]$ y $[0, H-1]$), aritmética intermedia en `double` con redondeo al entero más cercano (empates hacia arriba) y saturación a $[0, 255]$. La salida paralela debe ser **idéntica byte a byte** a la secuencial para 1 y 8 hilos.
- **Python:** Usar únicamente la biblioteca estándar o el framework web visto en `guia_tecnica_python_docker_compose.md`. Imágenes viajan en crudo (`application/octet-stream`), nunca en base64.
- **Kubernetes y CI/CD:** Todo en YAML declarativo dentro de `deploy/nube/`. Prohibido usar etiqueta `latest`. Prohibido incluir credenciales o tokens en el repositorio.
- **Documentación:** Solo se evalúan los 5 `.md` dentro de `docs/`. Prohibido generar PDFs, DOCX o enlaces externos como entrega.

## 4. Forma de Trabajo
- Ejecuta fase por fase. Al terminar cada cambio en C++, compila con `make` y ejecuta `motor/tests/pruebas.sh` para verificar que no hay warnings ni diferencias byte a byte antes de pasar al siguiente filtro.
- Al terminar un paso o dejarlo en curso, actualiza la sección 0 de `CONTEXTO_PROYECTO.md` con una entrada fechada, el resultado verificado o el pendiente y el siguiente paso. Conserva las entradas anteriores para continuar el trabajo desde otro chat.
- No hagas `git push` sin autorización explícita.
