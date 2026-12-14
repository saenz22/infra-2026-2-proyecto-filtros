# Contexto y bitácora del proyecto

## Servicio paralelo de procesamiento de imágenes y despliegue en Kubernetes

> **Para retomar el proyecto:** leer `AGENTS.md` y la sección 0 de este
> archivo. La bitácora recoge el avance verificado y el siguiente paso.
> Las secciones 1 a 14 conservan los requisitos y las listas de trabajo.
>
> **Fuente principal:** `Proyecto.pdf`, proyecto final de la asignatura
> *Infraestructuras Paralelas y Distribuidas*, diciembre de 2026. En
> caso de conflicto, prevalece el enunciado y el repositorio base sobre
> cualquier interpretación de este resumen.

------------------------------------------------------------------------

## 0. Estado actual y bitácora

**Última actualización (13 de diciembre de 2026).** Las fases 1 a 5
están completas y verificadas. Sigue la **Fase 6, GKE y GitHub Actions**.

### Estado por fase

La numeración de esta tabla sigue el plan acordado con el equipo.

| Fase | Estado | Resultado o trabajo pendiente |
|---|---|---|
| 0. Auditoría e higiene | Auditoría local completa | Fork público confirmado, `.gitignore` actualizado y cuatro integrantes registrados en el [README](README.md#integrantes). Falta verificar sus permisos de escritura en GitHub. |
| 1. Filtros y pruebas | Completa | Gaussiano, Sobel, histograma, ecualización y Otsu integrados. Cadena completa verificada con 1 y 8 hilos. |
| 2. Rendimiento y localidad | Completa | Línea base y medición final a 1, 2, 4 y 8 hilos, perfilado con Callgrind y fusión de pasadas del gaussiano verificada. |
| 3. Trabajador HTTP y despachador | Completa y verificada en local | Implementación en `trabajador/` y `despachador/`. Contrato HTTP, reparto y prueba de humo en [el documento de arquitectura](docs/01-arquitectura.md). |
| 4. Contenedores y despliegue local | Completa y verificada | Dockerfiles y Compose probados con el mismo lote de 64 PPM de 1024 × 1024. Filas de [servicio.csv](mediciones/servicio.csv) en local: `local,1,8,64,0.601886` y `local,4,8,64,0.582525`. Análisis en el [informe de despliegue](docs/03-despliegue.md#throughput-local). |
| 5. SonarQube | Completa y verificada | Dos hallazgos Fixed y Quality Gate Passed con 93,0 % de cobertura del código nuevo. El [informe](docs/03-despliegue.md#análisis-estático-con-sonarqube) conserva las capturas y las opciones de importación. |
| 6. GKE y GitHub Actions | Pendiente | Preparar manifiestos y CI/CD. Medir con 1 y 3 réplicas y guardar evidencia del costo y del apagado. |
| 7. Informe y entrega | Informe del motor iniciado | El informe del motor recoge las pruebas y las mediciones de las fases 1 y 2. Faltan los resultados de las fases siguientes y el cierre de la entrega. |

### Historial de avances verificados

| Fecha | Paso | Entrega y verificación |
|---|---|---|
| 2026-12-11 | 0 | La compilación base pasó sus nueve pruebas. GitHub confirmó que `saenz22/infra-2026-2-proyecto-filtros` es un fork público de `EjerciciosClasesCardel/infra-2026-2-proyecto-filtros`. El `README.md` recoge los cuatro integrantes. |
| 2026-12-11 | 1A | Gaussiano separable secuencial y paralelo para PGM y PPM, con intermedio `double` y bordes replicados. `gaussiano-directo` ofrece la referencia 5×5 a un hilo. Medianas a un hilo sobre 4096×4096 de 534,78 ms para el separable y 1055,84 ms para el directo. Las cuatro salidas coincidieron byte a byte. |
| 2026-12-11 | 1B | Sobel secuencial y paralelo para PGM. Calcula ambos gradientes en una sola lectura de la vecindad 3×3. Se verificaron magnitud, bordes, saturación e imagen constante. |
| 2026-12-11 | 1C | Histogramas privados alineados a 64 bytes con reducción secuencial y variante compartida con `atomic`. La ecualización conserva las imágenes constantes. Otsu evalúa los umbrales 0–254 en secuencia y binariza por filas. En la medición rápida a 8 hilos, el histograma privado tardó 1,515 ms y el compartido 117,94 ms. El barrido secuencial de Otsu tardó 0,823 µs. |
| 2026-12-11 | 1D | Los cuatro binarios compilaron con `-Wall -Wextra` y cero advertencias. `OMP_NUM_THREADS=8 OMP_DYNAMIC=false make -C motor pruebas` pasó 87 comprobaciones. Gaussiano, Sobel, ecualización, Otsu y la cadena completa coincidieron byte a byte con la versión secuencial a 1 y 8 hilos. La cadena también coincidió sobre 4096×4096. |
| 2026-12-11 | 2A | Línea base de gaussiano, Sobel, Otsu y cadena completa a 4096×4096, con 1, 2, 4 y 8 hilos. El gaussiano obtuvo la menor aceleración a 8 hilos (1,63×). |
| 2026-12-11 | 2B | Callgrind perfiló el gaussiano antes y después. Los fallos simulados de datos en el último nivel de caché (LL) disminuyeron un 88,8 %. |
| 2026-12-11 | 2C | La fusión de pasadas del gaussiano con un búfer circular de 5 filas por banda redujo la mediana a 8 hilos de 97,84 a 46,00 ms (aceleración de 1,63× a 2,91×). La cadena bajó de 197,25 a 138,57 ms. Pasaron 87 comprobaciones con cero advertencias e igualdad byte a byte con la versión secuencial a 1 y 8 hilos. Se actualizaron el [informe del motor](docs/02-motor.md) y la [medición definitiva](mediciones/motor.csv). |
| 2026-12-12 | 3A | El trabajador HTTP se verificó en localhost. `GET /healthz` devolvió 200, `GET /readyz` devolvió 200 con el motor operativo y 503 cuando falló la comprobación, y `POST /procesar` devolvió 200 con PGM y 400 para solicitudes inválidas. |
| 2026-12-12 | 3B | El despachador procesó tres PPM con concurrencia 3 y verificó el esquema y la escritura de filas del CSV. Lee `URL_TRABAJADOR`, `CONCURRENCIA`, `DIRECTORIO_DATOS`, `ENTORNO` y `TRABAJADORES`. |
| 2026-12-12 | 3C | Se completó la [documentación de arquitectura](docs/01-arquitectura.md). Los tres PGM del lote coincidieron byte a byte con la salida del motor invocado directamente. |
| 2026-12-12 | 4A | El build construyó las imágenes del trabajador, el generador y el despachador. El motor y el generador compilaron con C++17, OpenMP, `-Wall -Wextra` y `-Werror`. |
| 2026-12-12 | 4B | Compose validó la configuración y arrancó el lote al pasar ambas sondas del trabajador y terminar el generador con código 0. El generador creó 64 PPM de 1024 × 1024 y conservó el lote para la segunda corrida. |
| 2026-12-12 | 4C | Ambos despachos terminaron con código 0 y 64 imágenes procesadas. Se midieron 106,33 imágenes/s con 1 trabajador y 109,87 imágenes/s con 4. Con cuatro réplicas se observaron 12, 12, 17 y 23 respuestas HTTP 200 por réplica. Se exportó el CSV y se eliminaron los contenedores, la red y el volumen con `down -v`. |
| 2026-12-13 | 5 | SonarQube registró como Fixed la complejidad cognitiva de `aplicar` y el exceso de retornos en `procesar`. El motor compiló sin advertencias y pasó las pruebas de igualdad byte a byte. Nueve comprobaciones HTTP conservaron el contrato del trabajador. El Quality Gate quedó en Failed por cobertura de código nuevo. |
| 2026-12-13 | 5, cierre de cobertura | Se midió la suite del motor y se ejecutaron 12 comprobaciones HTTP del trabajador bajo cobertura. Tras importar los XML, SonarQube mostró Quality Gate Passed, 93,0 % de cobertura del código nuevo, 0 incidencias nuevas y 0,0 % de duplicación en código nuevo. Se incorporó la captura final al informe. |

Los comandos, los resultados y el cálculo de Amdahl están en
[el informe del motor](docs/02-motor.md). La cadena del lote sigue siendo
`gris,gaussiano,sobel,otsu`. Los modos de medición disponibles en el arnés
incluyen `histograma-privado`, `histograma-compartido` y `barrido-otsu`.

### Siguiente sesión

Empezar la **Fase 6, GKE y GitHub Actions**. Preparar los manifiestos
declarativos y el flujo de entrega automatizado.

La auditoría registró un AMD Ryzen 7 7445HS de 6 núcleos y 12 hilos, 14 GiB de
RAM y GCC 15.2.0. Al cierre de la Fase 1, `main` seguía en `a92c0ae` y los
cambios estaban en el directorio de trabajo local. `ESTADO_ACTUAL.txt` es una
captura de la auditoría inicial. La entrega indicada en el enunciado es el
domingo 13 de diciembre de 2026 a las 23:59. Falta confirmar el grupo de
sustentación del equipo.

### Cómo mantener esta bitácora

Al terminar cada paso de una fase, agregar una entrada fechada con lo que
se hizo, la verificación y el enlace a los archivos o resultados. Si el
trabajo queda parcial, registrar qué falta y cómo retomarlo. Actualizar la
tabla y el siguiente paso cuando cambie el estado, conservando el historial.
Al abrir otro chat sobre este repositorio, contrastar esta sección con
`git status --short` y seguir desde el primer paso pendiente de la fase
solicitada.

## 1. Objetivo del proyecto

Construir un servicio por lotes que procese imágenes PPM mediante una
cadena fija de filtros. El motor de procesamiento se implementa en
**C++17 con OpenMP**. Un trabajador expone el motor por HTTP y un
despachador Python distribuye las imágenes entre trabajadores
concurrentes. El sistema se ejecuta primero localmente con Docker
Compose y después en Google Kubernetes Engine (GKE), con configuración
declarada en YAML y despliegue automatizado mediante GitHub Actions. Se
debe medir y analizar el rendimiento del motor y del servicio.

El proyecto integra dos ejes de la asignatura:

1.  Paralelización de cómputo intensivo, instrumentación, perfilado y
    localidad de caché.
2.  Distribución del trabajo entre procesos/contendores y despliegue en
    Kubernetes.

### 1.1 Cadena de procesamiento obligatoria

La cadena aplicada por el servicio a cada imagen debe respetar
exactamente este orden:

`PPM color → escala de grises → gaussiano separable → Sobel → umbral de Otsu → PGM binario`

-   Entrada: PPM binario RGB, normalmente `P6`, máximo de componente
    `255`.
-   Salida: PGM binario de un canal, normalmente `P5`.
-   El desenfoque de caja 3x3 es un ejemplo resuelto del repositorio,
    pero **no forma parte de la cadena obligatoria del servicio**.
-   La ecualización de histograma es parte del entregable del motor y
    debe implementarse junto con el histograma. No confundirla con el
    umbral de Otsu: son operaciones diferentes.

## 2. Stack tecnológico y restricciones obligatorias

### 2.1 Tecnologías permitidas/exigidas

  -----------------------------------------------------------------------
  Área                                Tecnología / requisito
  ----------------------------------- -----------------------------------
  Motor de imágenes                   C++17, biblioteca estándar

  Paralelismo                         OpenMP

  Formatos                            Lectura/escritura PPM y PGM
                                      binarios sin biblioteca de imágenes

  Capa HTTP del trabajador            Python estándar o framework web
                                      usado en el curso

  Despachador                         Python estándar; concurrencia con
                                      `threading` o `concurrent.futures`

  Contenedores                        Docker

  Ejecución local                     Docker Compose

  Nube                                Google Kubernetes Engine (GKE)

  Manifiestos                         Kubernetes YAML versionado en
                                      `deploy/nube/`

  CI/CD                               GitHub Actions

  Registro de imágenes                Google Artifact Registry

  Calidad estática                    SonarQube, integrado como
                                      contenedor o mediante escáner en el
                                      flujo

  Documentación                       Markdown, diagramas Mermaid y
                                      fórmulas LaTeX
  -----------------------------------------------------------------------

### 2.2 Restricciones que no se deben violar

1.  Todo el cómputo de filtros debe hacerse en C++. Un filtro
    implementado en Python no cuenta.
2.  No utilizar bibliotecas de procesamiento de imágenes (por ejemplo,
    OpenCV), bibliotecas de serialización ni primitivas de concurrencia
    no presentadas en el curso.
3.  Para el motor: C++17 + biblioteca estándar + OpenMP.
4.  Compilar con `-Wall -Wextra` y **sin advertencias**.
5.  La salida paralela debe ser idéntica byte a byte a la secuencial
    para cada filtro nuevo y para la cadena completa, con 1 y 8 hilos.
    Sin esa evidencia, el criterio de corrección queda en nivel 0.
6.  Toda configuración de Kubernetes debe estar declarada en YAML dentro
    de `deploy/nube/`. No depender de configuraciones hechas manualmente
    desde la consola.
7.  El despliegue a GKE debe ejecutarlo GitHub Actions. Un despliegue
    aplicado manualmente no satisface el requisito de automatización.
8.  SonarQube debe quedar integrado y declarado en el repositorio; no
    basta con usar una aplicación del Marketplace.
9.  No subir credenciales, llaves de cuentas de servicio, tokens de
    Sonar ni archivos de configuración de `gcloud`.
10. Ignorar archivos generados/temporales: `build/`, binarios, imágenes
    generadas para medición, `__pycache__/`, etc.
11. Toda desviación técnica frente al enunciado debe justificarse
    expresamente en el informe.
12. No inventar resultados, capturas, mediciones, gastos ni ejecuciones.
    Generar evidencia real y reproducible.

### 2.3 Reglas numéricas y de formato

-   PPM/PGM binario: cabecera textual y datos de píxeles crudos por
    filas, de arriba hacia abajo.
-   PPM: `P6`, ancho/alto, máximo `255`, tres bytes RGB por píxel.
-   PGM: `P5`, ancho/alto, máximo `255`, un byte por píxel.
-   Las líneas de comentario que comienzan con `#` en la cabecera son
    admitidas por el lector base.
-   Bordes: extender el píxel más cercano (replicación del borde).
-   Operaciones ponderadas: acumular en `double`, redondear al final al
    entero más cercano con empates hacia arriba y saturar a `[0,255]`.
-   Reducciones: contadores del histograma enteros; Otsu trabaja sobre
    el histograma para que el resultado no dependa del orden de
    acumulación.

## 3. Motor de procesamiento: requisitos funcionales y paralelos

### 3.1 Qué trae resuelto el repositorio base

Confirmar esto en el código real antes de modificarlo. Según el
enunciado, el repositorio ya incluye:

-   Lectura y escritura PPM/PGM y sus pruebas.
-   Escala de grises secuencial y paralela.
-   Desenfoque de caja 3x3 secuencial y paralelo.
-   Arnés de medición que cronometra, repite, descarta la primera
    ejecución y escribe CSV.
-   Generador de imagen de medición.
-   Conjunto de imágenes pequeñas para pruebas de corrección.
-   Comparador byte a byte de archivos de salida.

No reimplementar ni reemplazar estas piezas sin necesidad. Primero
inspeccionar interfaces, convenciones, pruebas y Makefile existentes.

### 3.2 Entregables de filtros que sí se deben implementar

  ----------------------------------------------------------------------------
  Entregable              Operación               Patrón / paralelización
  ----------------------- ----------------------- ----------------------------
  Gaussiano separable     Secuencial y paralelo   Stencil;
                                                  `#pragma omp parallel for`
                                                  sobre filas

  Sobel con magnitud      Secuencial y paralelo   Stencil; `parallel for`
                                                  sobre filas

  Histograma +            Secuencial y paralelo   Reducción; histograma
  ecualización                                    privado por hilo y
                                                  combinación final

  Umbral de Otsu          Secuencial y paralelo   Construcción del histograma
                          en la cadena            paralela; barrido de 255
                                                  umbrales secuencial;
                                                  aplicación del umbral sobre
                                                  píxeles paralelizable

  Optimización de         Aplicada al filtro que  Medición antes/después
  localidad               peor escale             
  ----------------------------------------------------------------------------

#### Gaussiano separable

-   Kernel unidimensional binomial: `[1, 4, 6, 4, 1] / 16`.
-   Primera pasada horizontal sobre la entrada; segunda pasada vertical
    sobre el resultado.
-   Mantener el intermedio `T` en coma flotante para evitar redondeo
    intermedio; redondear al producir la salida.
-   La forma directa 5x5 cuesta 25 multiplicaciones por píxel; la
    separable cuesta 10. Comparar ambas formas con un hilo, como exige
    el informe.
-   La pasada vertical es candidata a problema de localidad.

#### Sobel

Máscaras:

``` text
Gx = [-1  0  1]       Gy = [-1 -2 -1]
     [-2  0  2]            [ 0  0  0]
     [-1  0  1]            [ 1  2  1]
```

-   Calcular `gx` y `gy` sobre la misma vecindad.
-   Magnitud: `min(255, round(sqrt(gx*gx + gy*gy)))`.
-   Preferir un único recorrido de la vecindad para calcular ambas
    componentes, reduciendo accesos redundantes.
-   Entrada: imagen en escala de grises.

#### Histograma y ecualización

-   Histograma de 256 niveles: `h(v)`, para `v ∈ [0,255]`.
-   Acumulado: `c(v) = Σ h(u)` para `u ≤ v`.
-   `cmin`: primer acumulado distinto de cero.
-   `N = W * H`.
-   Transformación indicada en el enunciado:
    `round(((c(I(x,y)) - cmin) / (N - cmin)) * 255)`.
-   Evitar división por cero en casos degenerados (por ejemplo, imagen
    constante) de acuerdo con una política coherente y documentada;
    verificar si el repositorio base o pruebas definen el caso esperado
    antes de decidir.

#### Otsu

-   Calcular el umbral que maximiza la varianza entre clases a partir
    del histograma.
-   Evaluar `t` en `[0,254]`.
-   Salida binaria: `0` si `I(x,y) ≤ t*`; `255` en otro caso.
-   El barrido de los 255 umbrales se deja secuencial porque su costo es
    despreciable frente al recorrido de la imagen.
-   Justificar esta decisión con la Ley de Amdahl.

### 3.3 Estrategias OpenMP obligatorias

-   Map/stencil: distribuir el ciclo de filas con
    `#pragma omp parallel for`; justificar filas frente a columnas por
    localidad y jerarquía de memoria. Documentar la política de
    planificación utilizada.
-   Histograma: implementar una versión con histograma privado por hilo
    y combinar al final. También implementar/medir una alternativa de
    acumulador compartido protegido por `atomic` o `critical` para
    comparar la contención.
-   Discutir false sharing entre histogramas privados y qué se hizo para
    evitarlo o mitigarlo.
-   Otsu: barrido secuencial de umbrales; explicar su fracción de tiempo
    mediante Amdahl.
-   No introducir condiciones de carrera ni compartir acumuladores sin
    sincronización.

### 3.4 Optimización de localidad

Elegir el filtro que peor escale según los resultados. Se permite una de
estas estrategias:

1.  Recorrer la pasada vertical del gaussiano por bloques de filas en
    vez de columnas completas.
2.  Fusionar las dos pasadas del gaussiano para que el intermedio quepa
    en caché.
3.  Calcular `gx` y `gy` de Sobel en un único recorrido de vecindad.
4.  Separar histogramas privados con padding para evitar compartir
    líneas de caché.

Medir antes/después con el mismo arnés. Explicar qué cambió en el patrón
de acceso a memoria. Una optimización que no mejore el tiempo puede
reportarse si se explica con evidencia.

## 4. Instrumentación y pruebas de rendimiento

### 4.1 Metodología obligatoria del motor

  -----------------------------------------------------------------------
  Parámetro                           Valor
  ----------------------------------- -----------------------------------
  Imagen                              4096 × 4096, generada por
                                      herramienta del repositorio

  Hilos                               `OMP_NUM_THREADS` = 1, 2, 4, 8

  Repeticiones                        5 por configuración

  Descarte                            Descartar primera ejecución

  Estadístico                         Mediana de las 4 ejecuciones
                                      restantes

  Cronómetro                          `omp_get_wtime` o
                                      `std::chrono::steady_clock`

  Tiempo medido                       Alrededor del filtro; excluir
                                      lectura y escritura

  Máquina                             Declarar CPU, núcleos físicos,
                                      hilos, RAM y versión del compilador

  Comparabilidad                      Todas las tablas del motor medidas
                                      en la misma máquina
  -----------------------------------------------------------------------

Reportar para los tres filtros nuevos y la cadena completa:

-   `T(p)`: tiempo con `p` hilos.
-   `S(p) = T(1) / T(p)`: speedup.
-   `E(p) = S(p) / p`: eficiencia.

CSV obligatorio: `mediciones/motor.csv`, con columnas:

`filtro,hilos,repeticion,milisegundos`

Incluir tabla de tiempos, tabla de speedup/eficiencia y gráfica de
speedup con línea ideal.

### 4.2 Perfilado

Se exige **una herramienta**, con evidencia y conclusión. Opciones
aceptadas en el enunciado:

-   `perf stat` (ciclos, instrucciones, fallos de caché).
-   `perf record` + `perf report --stdio`.
-   `valgrind --tool=callgrind`.
-   `/usr/bin/time -v`.

No basta con adjuntar la salida: explicar qué cifra ayuda a entender el
rendimiento y cómo se relaciona con la optimización de localidad.

## 5. Arquitectura del servicio

Hay exactamente tres componentes lógicos, cada uno en su propio
contenedor:

1.  **Trabajador:** capa HTTP Python + motor C++/OpenMP. Es el
    componente replicable.
2.  **Despachador:** programa Python que lee el lote, envía solicitudes
    concurrentes, recoge resultados, los escribe y calcula throughput.
3.  **Almacenamiento:** volumen con `entrada/` y `salida/`; lo monta
    únicamente el despachador. Los trabajadores no acceden a disco
    compartido.

### 5.1 Contrato HTTP del trabajador

  ----------------------------------------------------------------------------------------
  Método/ruta                                          Comportamiento
  ---------------------------------------------------- -----------------------------------
  `POST /procesar?filtros=gris,gaussiano,sobel,otsu`   Recibe bytes PPM en el cuerpo
                                                       (`application/octet-stream`),
                                                       ejecuta filtros y responde bytes
                                                       PGM

  `GET /healthz`                                       HTTP 200 si el proceso está vivo;
                                                       liveness

  `GET /readyz`                                        HTTP 200 solo si el binario del
                                                       motor existe y responde; readiness
  ----------------------------------------------------------------------------------------

Respuesta correcta de `POST /procesar`:

-   Cuerpo: bytes crudos del PGM.
-   `Content-Type: application/octet-stream`.
-   Cabecera `X-Tiempo-Ms`: tiempo del motor.
-   Cabecera `X-Hilos`: número de hilos usado.
-   Filtro desconocido: HTTP 400.

**No codificar imágenes en Base64/JSON.** El enunciado exige enviar los
bytes binarios crudos para evitar aumento de tamaño y conversiones.

### 5.2 Despachador

-   Lee archivos PPM de `entrada/`.
-   Siempre llama al nombre DNS estable `http://trabajador:8000`; no
    descubre IPs ni necesita saber el número de réplicas.
-   Envía múltiples solicitudes en vuelo usando `threading` o
    `concurrent.futures`.
-   Límite de concurrencia configurable mediante variable de entorno
    `CONCURRENCIA`.
-   URL configurable mediante `URL_TRABAJADOR`.
-   Recoge respuestas y las guarda en `salida/`.
-   Aplica siempre la cadena fija: `gris,gaussiano,sobel,otsu`.
-   Registra throughput en `mediciones/servicio.csv`, con columnas:
    `entorno,trabajadores,concurrencia,imagenes,segundos`.

### 5.3 Decisiones de comunicación/almacenamiento

-   El despachador usa siempre `http://trabajador:8000`.
-   Docker Compose resuelve el nombre de servicio y distribuye
    solicitudes entre instancias.
-   En GKE, el Service `ClusterIP` distribuye entre Pods.
-   El despachador no debe tener lógica especial para saber si hay 1, 3
    o 4 workers.
-   Los trabajadores son stateless y no montan el volumen compartido.
-   El despachador es el único que lee/escribe en el volumen de
    entrada/salida.

## 6. Despliegue local con Docker Compose

Ubicación: `deploy/local/docker-compose.yml`.

-   Un Dockerfile para `trabajador/` y otro para `despachador/`.
-   Compose debe levantar todo el servicio con una sola orden.
-   Configuración de ejemplo del enunciado:
    -   Trabajador: `OMP_NUM_THREADS: "2"`.
    -   Despachador: `URL_TRABAJADOR: "http://trabajador:8000"`,
        `CONCURRENCIA: "8"`.
    -   Volumen montado solo en despachador.
-   Medir throughput con un lote de **64 imágenes de 1024 × 1024**:
    -   1 trabajador.
    -   4 trabajadores.
-   Registrar también hilos por trabajador y concurrencia.
-   No asumir que más trabajadores crean más capacidad física:
    interpretar resultados teniendo en cuenta CPU/hilos disponibles. El
    enunciado da como ejemplo 4 workers × 2 hilos en una máquina de 8
    hilos para discutir saturación.

Comandos de referencia del enunciado:

``` bash
docker compose up --build --scale trabajador=1
docker compose up --build --scale trabajador=4
```

La ejecución final debe ser reproducible para quien clone el
repositorio, sin pasos manuales ocultos.

## 7. Despliegue en GKE

Ubicación de manifiestos: `deploy/nube/`.

Todo debe estar versionado como YAML. No se exige ni se debe agregar un
balanceador externo: el Service Kubernetes hace el reparto.

### 7.1 Recursos obligatorios

-   Deployment del trabajador con **3 réplicas**.
-   Service de tipo `ClusterIP`.
-   ConfigMap que incluya:
    -   `OMP_NUM_THREADS`.
    -   Cadena de filtros por defecto.
    -   Límite de concurrencia del despachador.
-   Requests y limits de CPU y memoria en cada contenedor.
-   Liveness probe hacia `/healthz`.
-   Readiness probe hacia `/readyz`.
-   Despachador ejecutado como Kubernetes Job, procesa el lote y
    termina.
-   PersistentVolumeClaim para entrada y salida del Job/despachador.
-   Imágenes en Artifact Registry con etiqueta inmutable; no usar
    `latest`.

### 7.2 Mediciones y costos

-   Mismo lote de 64 imágenes de 1024 × 1024.
-   Medir con 1 y 3 réplicas del trabajador.
-   Comparar con los escenarios locales de 1 y 4 trabajadores.
-   Justificar requests/limits para que las mediciones sean
    interpretables.
-   Crédito de Google Cloud indicado: USD 50 por estudiante (equipo de
    3: USD 150; equipo de 4: USD 200).
-   Reportar gasto real desde el panel de facturación.
-   Eliminar recursos al terminar; incluir comando de eliminación y
    evidencia de que el clúster quedó eliminado.
-   No consumir el crédito antes de completar las mediciones requeridas.

## 8. GitHub Actions y SonarQube

### 8.1 GitHub Actions

El flujo debe estar declarado bajo `.github/workflows/` y realizar, como
mínimo:

1.  Checkout del repositorio.
2.  Compilación del motor.
3.  Ejecución de pruebas de corrección.
4.  Construcción de imágenes Docker de trabajador y despachador.
5.  Autenticación en Google Cloud.
6.  Publicación en Artifact Registry.
7.  Etiquetado inmutable basado en `${{ github.sha }}`; no `latest`.
8.  Aplicación de manifiestos Kubernetes desde el flujo.
9.  Espera/verificación del rollout.

La autenticación debe explicarse en el informe. Preferir Workload
Identity Federation si el proyecto/cuenta lo permite; no guardar
secretos en el repositorio. Si se usan secretos de GitHub, deben ser
referencias a secretos protegidos, nunca credenciales en texto plano o
archivos versionados.

### 8.2 SonarQube

-   Integrar SonarQube como contenedor o mediante el escáner dentro del
    flujo.
-   Declarar la configuración en `sonar-project.properties` y/o archivos
    de automatización.
-   Ejecutar análisis sobre el código relevante.
-   Corregir al menos **dos hallazgos**.
-   Documentar evidencia de los hallazgos antes y después de la
    corrección.
-   No usar únicamente la aplicación del Marketplace como evidencia de
    integración.

## 9. Estructura obligatoria del repositorio

El enunciado indica que lo que esté fuera de las ubicaciones evaluadas
puede no contar. Respetar esta estructura mínima y adaptar los nombres
internos solo cuando el repositorio base ya tenga convenciones
compatibles.

``` text
.
├── README.md
├── docs/
│   ├── README.md
│   ├── 01-arquitectura.md
│   ├── 02-motor.md
│   ├── 03-despliegue.md
│   └── 04-conclusiones.md
├── motor/
│   ├── src/
│   ├── tests/
│   ├── bench/
│   └── Makefile
├── trabajador/
│   └── Dockerfile
├── despachador/
│   └── Dockerfile
├── mediciones/
│   ├── motor.csv
│   └── servicio.csv
├── deploy/
│   ├── local/
│   │   └── docker-compose.yml
│   └── nube/
│       └── *.yaml
├── sonar-project.properties
└── .github/
    └── workflows/
        └── *.yml
```

### 9.1 README raíz

Debe incluir:

-   Nombres completos de integrantes.
-   Códigos.
-   Correos institucionales.
-   Cómo construir y ejecutar el proyecto.
-   Enlace al informe.

README incompleto: penalización del 10 % indicada por el enunciado.

### 9.2 Documentación `docs/`

No agregar archivos Markdown temáticos adicionales dentro de `docs/`; el
enunciado dice que solo evalúa los cuatro archivos y el índice
indicados.

-   `docs/README.md`: índice con enlaces relativos y tabla criterio de
    rúbrica → archivo que lo atiende.
-   `docs/01-arquitectura.md`: componentes, diagrama Mermaid, contrato
    HTTP, reparto del despachador, justificación de bytes crudos y
    almacenamiento montado solo por el despachador.
-   `docs/02-motor.md`: filtros, estrategias OpenMP, comparación
    gaussiano separable/directo 5x5, histogramas compartido/privado,
    T/S/E, gráfica, perfilado, optimización de localidad, igualdad byte
    a byte y especificación de la máquina.
-   `docs/03-despliegue.md`: Dockerfiles, Compose, YAML Kubernetes,
    requests/limits, Actions, autenticación, rollout, SonarQube y dos
    hallazgos corregidos, cuatro escenarios de throughput, costo y
    apagado.
-   `docs/04-conclusiones.md`: interpretación de mediciones, intentos
    que no funcionaron, límites y mejoras futuras.

Usar diagramas Mermaid, fórmulas LaTeX y terminología precisa. Adjuntar
evidencia real y referenciarla desde el informe.

## 10. Decisiones técnicas tomadas / alternativas descartadas

### 10.1 Decisiones impuestas por el enunciado

  -----------------------------------------------------------------------
  Decisión                            Estado / razón
  ----------------------------------- -----------------------------------
  Motor de filtros en C++17           Obligatorio; Python no cuenta como
                                      implementación de filtros

  OpenMP para paralelismo intraimagen Obligatorio

  PPM/PGM binarios                    Formatos definidos por el proyecto

  Cadena gris → gaussiano → Sobel →   Orden fijo
  Otsu                                

  Reparto de stencils por filas       Obligatorio; mejor localidad de
                                      memoria

  Histograma privado por hilo +       Obligatorio y comparado contra
  combinación                         acumulador compartido

  Barrido de Otsu secuencial          Decisión explícita del enunciado;
                                      justificar con Amdahl

  HTTP con bytes crudos               Obligatorio; evita Base64/JSON y su
                                      sobrecosto

  Despachador llama al DNS            Permite escalar sin cambiar código
  `trabajador:8000`                   

  Solo el despachador monta           Workers stateless y replicables
  almacenamiento                      

  Compose local y GKE nube            Plataformas requeridas

  Service ClusterIP                   Kubernetes distribuye solicitudes;
                                      no se requiere balanceador externo

  Job para despachador                Procesa lote y termina

  GKE con 3 réplicas                  Escenario de nube requerido

  Actions realiza despliegue          Despliegue manual no cuenta

  Tag basado en `github.sha`          Inmutable; `latest` descartado
  -----------------------------------------------------------------------

### 10.2 Opciones aceptadas, aún por decidir en el repositorio

-   `omp_get_wtime` o `std::chrono::steady_clock`.
-   `threading` o `concurrent.futures` para concurrencia del
    despachador.
-   Biblioteca estándar Python o framework HTTP usado en el curso.
-   `perf stat`, `perf record`, Callgrind o `/usr/bin/time -v` como
    único perfilador.
-   Una de las cuatro optimizaciones de localidad permitidas,
    seleccionada después de medir.
-   Workload Identity Federation preferida para GitHub Actions si está
    disponible; alternativa: secretos protegidos de GitHub.
-   SonarQube en contenedor o escáner dentro del flujo.

### 10.3 Enfoques que no deben introducirse

-   OpenCV u otras bibliotecas de procesamiento de imágenes.
-   Procesamiento de filtros en Python.
-   Enviar archivos como Base64 dentro de JSON.
-   Hacer que cada worker lea/escriba el volumen compartido.
-   Hacer que el despachador mantenga una lista fija de IPs o conozca el
    número de workers.
-   Agregar balanceador externo a Kubernetes.
-   Depender de cambios manuales en la consola GKE.
-   Usar `latest` como etiqueta de imágenes.
-   Versionar credenciales, binarios, imágenes de prueba generadas o
    carpetas temporales.
-   Inventar resultados o declarar como completadas tareas no
    verificadas.

## 11. Rúbrica: objetivo de máximo nivel

El proyecto suma 105 puntos: 7 criterios × 15 puntos. La nota del equipo
se calcula como:

`Nota equipo = (puntos obtenidos / 105) * 5`

La nota individual se multiplica además por el factor de sustentación y
el factor de aporte al repositorio.

  -----------------------------------------------------------------------
  Criterio (15 puntos cada uno)       Evidencia para nivel 3
  ----------------------------------- -----------------------------------
  Corrección de filtros               Gaussiano, Sobel y Otsu correctos
                                      con reglas de borde/redondeo;
                                      igualdad byte a byte
                                      secuencial/paralelo en filtros y
                                      cadena, 1 y 8 hilos; pruebas

  Paralelización OpenMP               Estrategias adecuadas; reparto por
                                      filas justificado; histograma
                                      privado y comparación con
                                      compartido; false sharing; Amdahl
                                      para Otsu

  Instrumentación y análisis          Mediciones completas,
                                      speedup/eficiencia, gráfica,
                                      perfilado con conclusión y
                                      optimización de localidad
                                      antes/después

  Separación de componentes y         Trabajador, despachador y
  despliegue local                    almacenamiento separados; contrato
                                      HTTP y sondas; Compose de una
                                      orden; throughput con 1 y 4 workers

  Despliegue Kubernetes               YAML versionado;
                                      requests/limits/sondas; 3 réplicas
                                      y Service; despachador Job;
                                      evidencia `kubectl`; throughput 1/3
                                      réplicas; costo y apagado

  Automatización y calidad            Actions compila/prueba/publica con
                                      tag inmutable; despliega y verifica
                                      rollout; SonarQube integrado y 2
                                      hallazgos corregidos

  Informe y conclusiones              Cuatro archivos e índice;
                                      Mermaid/LaTeX; conclusiones
                                      respaldadas por datos, intentos
                                      fallidos y límites
  -----------------------------------------------------------------------

### Reglas de entrega que afectan la calificación

-   Debe ser un **fork público** del repositorio oficial:
    `https://github.com/EjerciciosClasesCardel/infra-2026-2-proyecto-filtros`.
    Entregar un repositorio que no sea fork implica perder el 30 % de la
    nota del proyecto.
-   Un solo fork por equipo; dar acceso de escritura a los integrantes.
-   Solo se evalúa la rama principal (`main` o `master`).
-   Commits desde las cuentas personales de cada integrante; cuentan
    cambios significativos, no solo formato/comentarios.
-   La entrega se hace mediante push a la rama principal antes del plazo
    y registro de la URL en Campus Virtual; no se aceptan ZIP ni otros
    medios.
-   Todos deben asistir a la sustentación. Las preguntas pueden cubrir
    cualquier parte del proyecto.
-   Equipos de 3 o 4 integrantes; alcance y rúbrica iguales.

## 12. Lista técnica de referencia

Esta lista conserva la división original del trabajo. Para el orden y el
estado vigentes, consultar la sección 0. En el plan acordado, las fases 3 y
4 de la lista corresponden a la fase 3, la fase 5 a la fase 4, SonarQube a
la fase 5, GKE y GitHub Actions a la fase 6 y la entrega a la fase 7.

### Fase 0 --- Auditoría inicial

1.  Inspeccionar `git status`, rama actual, remotos y commits.
2.  Confirmar que el repositorio es fork del URL oficial y que el remoto
    `origin` apunta al fork del equipo.
3.  Inspeccionar árbol de carpetas, `README.md`, `Makefile`, fuentes,
    tests y arnés de medición.
4.  Leer las instrucciones del repositorio y cualquier comentario
    TODO/FIXME.
5.  Ejecutar compilación y pruebas existentes sin modificar nada.
6.  Registrar:
    -   comandos ejecutados;
    -   resultado real;
    -   advertencias/errores;
    -   filtros y utilidades ya implementados;
    -   interfaces y funciones pendientes.
7.  Presentar un diagnóstico con tabla
    `requisito | estado | evidencia | acción`.
8.  No reescribir el proyecto ni cambiar estructura antes de entender la
    base.

### Fase 1 --- Motor C++

1.  Confirmar lectura/escritura PPM/PGM y pruebas existentes.
2.  Implementar gaussiano separable secuencial y paralelo.
3.  Comparar gaussiano separable con forma directa 5x5 usando un hilo.
4.  Implementar Sobel secuencial y paralelo.
5.  Implementar histograma/ecualización secuencial y paralelo.
6.  Implementar Otsu y la aplicación del umbral.
7.  Integrar la cadena fija completa.
8.  Respetar bordes, doble precisión, redondeo y saturación.
9.  Añadir pruebas de casos pequeños, bordes, dimensiones pequeñas,
    imagen constante y casos degenerados según expectativas del
    enunciado/repositorio.
10. Comparar byte a byte secuencial y paralelo para cada filtro y cadena
    completa con 1 y 8 hilos.
11. Compilar con C++17, OpenMP, `-Wall -Wextra` y cero advertencias.
12. No avanzar con fallos de corrección pendientes.

### Fase 2 --- Paralelismo y rendimiento

1.  Documentar patrón de cada operación.
2.  Paralelizar stencils por filas.
3.  Documentar política de planificación.
4.  Implementar histograma privado por hilo y reducción final.
5.  Implementar variante compartida con sincronización solo para
    comparación y medir ambas.
6.  Investigar/discutir false sharing.
7.  Mantener barrido de Otsu secuencial y estimar impacto con Amdahl.
8.  Ejecutar metodología 4096×4096, hilos 1/2/4/8, cinco repeticiones,
    descartar primera y tomar mediana de las cuatro restantes.
9.  Excluir lectura/escritura de tiempos.
10. Generar `mediciones/motor.csv`, tablas y gráfica.
11. Ejecutar una herramienta de perfilado y explicar resultados.
12. Identificar filtro de peor escalabilidad.
13. Aplicar una optimización de localidad permitida y medir
    antes/después.

### Fase 3 --- Trabajador HTTP

1.  Definir interfaz entre Python y binario C++ sin bibliotecas
    prohibidas.
2.  Crear capa HTTP con `POST /procesar`, `GET /healthz`, `GET /readyz`.
3.  Recibir PPM binario en `application/octet-stream`.
4.  Validar cadena de filtros; desconocidos → HTTP 400.
5.  Devolver PGM binario con `X-Tiempo-Ms` y `X-Hilos`.
6.  Asegurar que readiness comprueba que el binario existe y responde.
7.  Probar endpoints localmente con solicitudes reales y errores.

### Fase 4 --- Despachador y almacenamiento

1.  Implementar lectura de `entrada/`.
2.  Enviar solicitudes concurrentes a `URL_TRABAJADOR` con
    `CONCURRENCIA`.
3.  Usar siempre DNS `trabajador:8000`, no IPs fijas.
4.  Guardar cada resultado en `salida/`.
5.  Medir segundos totales e imágenes/segundo.
6.  Generar `mediciones/servicio.csv` con el esquema requerido.
7.  Manejar errores HTTP, fallos de worker y archivos inválidos de forma
    explícita.
8.  Verificar que el despachador sea el único que monta el
    almacenamiento.

### Fase 5 --- Docker Compose

1.  Crear/verificar Dockerfile del trabajador y del despachador.
2.  Configurar Compose con servicio trabajador, despachador y volumen.
3.  Configurar variables de entorno.
4.  Confirmar que solo el despachador monta el volumen.
5.  Levantar el servicio con una sola orden.
6.  Procesar 64 imágenes de 1024×1024 con 1 worker.
7.  Repetir con 4 workers.
8.  Registrar concurrencia, hilos por worker, throughput y condiciones
    de la máquina.
9.  Explicar resultados considerando saturación de CPU.

### Fase 6 --- GKE

1.  Verificar proyecto/cuenta/crédito de Google Cloud antes de crear
    recursos.
2.  Preparar YAML de Deployment, Service ClusterIP, ConfigMap, Job y
    PVC.
3.  Definir requests/limits razonables y justificarlos.
4.  Configurar liveness `/healthz` y readiness `/readyz`.
5.  Publicar imágenes en Artifact Registry con SHA inmutable.
6.  Desplegar mediante GitHub Actions, no manualmente.
7.  Ejecutar el lote de 64 imágenes con 1 réplica y luego con 3.
8.  Registrar evidencia `kubectl`, rollout, throughput y facturación.
9.  Eliminar el clúster/recursos y guardar evidencia de apagado.

### Fase 7 --- GitHub Actions y SonarQube

1.  Configurar workflow de checkout, build y tests.
2.  Construir las dos imágenes Docker.
3.  Configurar autenticación segura a Google Cloud.
4.  Publicar en Artifact Registry con `${{ github.sha }}`.
5.  Aplicar YAML desde Actions.
6.  Esperar y verificar rollout.
7.  Integrar SonarQube como servicio/escáner declarado en el
    repositorio.
8.  Ejecutar análisis.
9.  Corregir dos hallazgos reales.
10. Guardar evidencia antes/después.

### Fase 8 --- Documentación y entrega

1.  Completar `README.md` raíz con integrantes, códigos, correos e
    instrucciones.
2.  Completar los cinco archivos exactos de `docs/` (índice + cuatro
    temáticos).
3.  Mapear los siete criterios de rúbrica en `docs/README.md`.
4.  Añadir diagramas Mermaid, fórmulas LaTeX, tablas, gráficas y
    evidencias.
5.  Explicar limitaciones, decisiones, resultados negativos y positivos.
6.  Revisar `.gitignore`.
7.  Revisar que no existan credenciales, datos temporales ni binarios
    versionados.
8.  Verificar que todo lo evaluable esté en la rama principal.
9.  Verificar commits significativos de los cuatro integrantes.
10. Confirmar URL del fork y registrar la entrega en Campus Virtual.

## 13. Instrucciones de trabajo

Actúa como agente de desarrollo senior con experiencia en C++17, OpenMP,
Python, Docker, Kubernetes y CI/CD, pero respeta estrictamente el nivel
tecnológico permitido por el enunciado académico.

### Forma de trabajar

-   **Primero audita; después modifica.** No empieces generando archivos
    nuevos sin inspeccionar la base.
-   Lee el código, pruebas, Makefile y estructura existente antes de
    proponer cambios.
-   Conserva lo que ya funciona. No reemplaces utilidades resueltas por
    implementaciones nuevas innecesarias.
-   Trabaja en cambios pequeños y verificables.
-   Antes de cada cambio importante, explica brevemente el objetivo y
    los archivos que planeas tocar.
-   Después de cada cambio, compila y ejecuta las pruebas pertinentes.
-   No afirmes que algo funciona si no lo ejecutaste.
-   No inventes salidas, tiempos, speedups, throughput, capturas ni
    resultados de SonarQube.
-   No agregues dependencias que contradigan el enunciado.
-   No hagas despliegues cloud ni consumas crédito sin autorización
    explícita del usuario.
-   No hagas commits, push, cambios de rama ni operaciones destructivas
    sin autorización del usuario.
-   Nunca expongas ni guardes secretos.
-   Si un requisito contradice el estado real del repositorio, detente,
    explica la discrepancia y propone la solución compatible con el
    enunciado.
-   Mantén una lista de requisitos cumplidos, pendientes y bloqueados
    con evidencia verificable.
-   Prioriza un resultado correcto y demostrable frente a una
    arquitectura innecesariamente compleja.

------------------------------------------------------------------------

## 14. Repositorio oficial y referencia

-   Repositorio base:
    https://github.com/EjerciciosClasesCardel/infra-2026-2-proyecto-filtros
-   Documento rector: `Proyecto.pdf` (21 páginas).
-   La especificación del PDF y el contenido real del repositorio son la
    fuente de verdad. Este archivo consolida el contexto de trabajo y no
    sustituye la lectura del enunciado.
