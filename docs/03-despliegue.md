# Despliegue

## Despliegue local con Docker Compose

### Imágenes de contenedor

El [Dockerfile del trabajador](../trabajador/Dockerfile) tiene dos etapas.
La etapa *builder* instala el compilador mediante el paquete g++ y usa
make motor generar para compilar el motor y el generador con
-std=c++17 -O2 -Wall -Wextra -Werror -fopenmp. La compilación registrada
ejecutó ambos comandos de g++ y finalizó correctamente con las advertencias
tratadas como errores.

La etapa *runtime* parte de python:3.12-slim. Instala libgomp1 para
ejecutar el código OpenMP y libstdc++6 para la biblioteca estándar de
C++. Instala Flask desde trabajador/requirements.txt con --no-cache-dir
y copia el motor compilado a /usr/local/bin/motor, que se indica a la
aplicación mediante RUTA_MOTOR. La imagen final lleva las dependencias
de ejecución, el binario del motor y app.py. El usuario sin privilegios
appuser ejecuta ["python", "app.py"] en formato exec.

El [Dockerfile del despachador](../despachador/Dockerfile) también usa
python:3.12-slim. El script depende de la biblioteca estándar de Python.
Se ejecuta con ["python", "/app/despachar.py"] bajo el usuario appuser
(UID 10001). La ruta absoluta permite que Compose fije /datos como
directorio de trabajo y que el CSV se escriba en ese volumen.

### Orquestación y almacenamiento

El [archivo comentado de Compose](../deploy/local/docker-compose.yml)
declara la red bridge procesamiento. El despachador usa el DNS de esa
red para enviar las solicitudes a http://trabajador:8000. Cada réplica
recibe las PPM en crudo, ejecuta el motor con archivos temporales propios
y devuelve la PGM por HTTP. Por eso las réplicas prescinden del volumen
compartido.

- *Generador.* Reutiliza la etapa builder y monta datos:/datos solo
  para preparar el lote y dar al usuario del despachador permiso de
  escritura en salida/ y mediciones/. Cuando entrada/ está vacía,
  genera 64 PPM de 1024 × 1024 en un directorio temporal y publica el
  directorio completo al terminar. En la segunda corrida conserva el lote.
- *Trabajador.* Compose declara el contenedor saludable cuando pasan
  /healthz y /readyz. La primera ruta comprueba que Flask responde y la
  segunda ejecuta una conversión de prueba con el motor.
- *Despachador.* Espera al trabajador mediante service_healthy y al
  generador mediante service_completed_successfully. Durante el lote,
  solo el despachador usa el volumen. Lee las PPM de /datos/entrada,
  guarda las PGM en /datos/salida y añade una fila al CSV en
  /datos/mediciones/servicio.csv.

### Reproducción de la medición

Desde la raíz del repositorio, se construyen las imágenes una vez y se
ejecuta el mismo lote con una y cuatro réplicas. En cada corrida,
TRABAJADORES coincide con la escala y queda registrado en el CSV.
down conserva el volumen entre corridas. Al final se exporta el CSV
antes de eliminar el volumen.

bash
dc() { docker compose -p filtros-fase4 -f deploy/local/docker-compose.yml "$@"; }

dc config --quiet
dc --progress plain build

TRABAJADORES=1 dc up -d --scale trabajador=1
dc wait despachador
dc ps -a
dc logs --no-color --tail 3 generador despachador
dc down

TRABAJADORES=4 dc up -d --scale trabajador=4
dc wait despachador
dc ps -a
dc logs --no-color --tail 3 generador despachador

mkdir -p mediciones
dc cp despachador:/datos/mediciones/servicio.csv mediciones/servicio.csv
cat mediciones/servicio.csv
dc down -v


### Throughput local

La prueba del 12 de diciembre de 2026 se ejecutó con Docker Compose v5.8.1
y Docker Engine 29.10.1 en un AMD Ryzen 7 7445HS con 6 núcleos físicos y
12 hilos lógicos. Docker informó 12 CPU disponibles y 15 449 792 512 bytes
de memoria. Ambos lotes usaron OMP_NUM_THREADS=2 y CONCURRENCIA=8 para
la cadena gris,gaussiano,sobel,otsu sobre 64 PPM de 1024 × 1024.

El tiempo del [CSV de servicio](../mediciones/servicio.csv) abarca el
procesamiento concurrente del lote, incluidas la lectura de las PPM, la
transferencia HTTP, la ejecución del motor y la escritura de las PGM.
La generación de imágenes, el arranque de los contenedores y el registro
del CSV ocurren fuera de ese intervalo. El throughput se calcula como
$Q = N/T$.

$$
\begin{array}{r|r|r|r|r|r}
\text{Trabajadores} & \text{Hilos OpenMP por petición} &
\text{Concurrencia} & \text{Imágenes} &
\text{Tiempo (s)} & \text{Throughput (imágenes/s)} \\
\hline
1 & 2 & 8 & 64 & 0{,}601886 & 106{,}33 \\
4 & 2 & 8 & 64 & 0{,}582525 & 109{,}87
\end{array}
$$

Las dos corridas terminaron con código 0 y procesaron 64/64 imágenes.
Con una réplica, los 64 POST /procesar con HTTP 200 llegaron al mismo
contenedor. Con cuatro réplicas saludables, el reparto de respuestas
exitosas fue de *12, 12, 17 y 23*, respectivamente. La limpieza final
eliminó los contenedores, la red y el volumen.

La aceleración del servicio fue $T_1/T_4 = 1{,}0332$, equivalente a
*3,32 % más throughput. El lote tardó **19,361 ms menos*, una
reducción de *3,22 %*. Con una petición activa por réplica, el paso
de una a cuatro réplicas permitiría ejecutar equipos OpenMP de **2 a 8
hilos** en total. Ocho hilos caben en los 12 hilos lógicos, aunque
superan los seis núcleos físicos. Cuando dos hilos comparten núcleo,
también comparten recursos de ejecución.

El límite de ocho solicitudes en vuelo se aplica a todo el despachador.
Flask puede atender varias a la vez en una misma réplica y cada solicitud
lanza un proceso del motor con dos hilos OpenMP. Incluso con una sola
réplica pueden coincidir varios equipos OpenMP. Si las ocho solicitudes
alcanzaran a la vez una región paralela del motor, habría hasta 16 hilos
OpenMP en cualquiera de los dos escenarios. El reparto entre réplicas,
la competencia por CPU y los costos de mover las imágenes y crear
procesos son factores que pueden limitar la ganancia al escalar.
La diferencia observada corresponde a una corrida por escenario. Harían
falta repeticiones y métricas de utilización para atribuirla a saturación
de CPU o de otro recurso.

## Análisis estático con SonarQube

SonarQube Community Build 26.1 y el complemento sonar-cxx 2.3.1
se ejecutaron en Docker local. El archivo
[sonar-project.properties](../sonar-project.properties) define el
alcance del análisis. Se usaron perfiles de proyecto para CXX y Python.

| Regla | Antes | Corrección verificada |
| --- | --- | --- |
| cxx:FunctionCognitiveComplexity | motor/src/main.cpp:33. La función aplicar tenía complejidad cognitiva 19, con un límite de 15. [Captura](evidencias/sonarqube/antes-cxx.png) | La validación y la ejecución comparten una tabla de filtros. El motor compiló sin advertencias y pasó las pruebas de igualdad byte a byte a 1 y 8 hilos. SonarQube cerró el hallazgo como Fixed. |
| python:S1142 | trabajador/app.py:54. La función procesar tenía 7 retornos, con un límite de 3. [Captura](evidencias/sonarqube/antes-python.png) | Se extrajeron la validación de la solicitud y la construcción de la respuesta. procesar quedó con 3 retornos. Nueve comprobaciones HTTP conservaron el contrato del trabajador. SonarQube cerró el hallazgo como Fixed. |

La [captura del análisis posterior](evidencias/sonarqube/despues.png)
muestra los dos hallazgos en Fixed y cero en Open.

### Cobertura y Quality Gate

La primera corrida después de las correcciones registró 0 % de
cobertura del código nuevo porque faltaba importar los reportes de
pruebas. El Quality Gate quedó en Failed con un mínimo exigido de 80 %.

Se ejecutó la suite del motor con GCC instrumentado para cobertura y
se exportó el resultado a Cobertura XML con gcovr. Para el trabajador
se ejecutaron 12 comprobaciones HTTP bajo coverage.py y se exportó su
XML. Con ambos reportes junto a sonar-project.properties, se repitió el
escaneo con los perfiles del proyecto y estas opciones de importación:

text
-Dsonar.cxx.cobertura.reportPaths=motor-cobertura.xml
-Dsonar.python.coverage.reportPaths=cobertura-trabajador.xml


La corrida final del 13 de diciembre de 2026 dejó el **Quality Gate
en Passed*. SonarQube registró **93,0 % de cobertura del código nuevo*
frente al mínimo de 80 %, *0 incidencias nuevas* y **0,0 % de
duplicación** en código nuevo.

### Evidencia visual

*Antes del cambio en C++.* SonarQube informó complejidad cognitiva de
19 en aplicar, con un máximo de 15.

![Hallazgo abierto de complejidad cognitiva en motor/src/main.cpp](evidencias/sonarqube/antes-cxx.png)

*Antes del cambio en Python.* SonarQube informó siete retornos en
procesar, con un máximo de tres.

![Hallazgo abierto por exceso de retornos en trabajador/app.py](evidencias/sonarqube/antes-python.png)

*Después de ambas correcciones.* Los dos hallazgos figuran en Fixed y
el contador de Open muestra cero.

![Listado posterior de SonarQube con dos hallazgos Fixed y cero Open](evidencias/sonarqube/despues.png)

*Quality Gate antes de importar cobertura.* SonarQube registró 0 %
frente al mínimo de 80 %.

![Quality Gate con cobertura registrada de 0 % frente al mínimo de 80 %](evidencias/sonarqube/quality-gate-cobertura.png)

*Quality Gate final.* El panel muestra Passed y 93,0 % de cobertura
del código nuevo. [Abrir captura a tamaño completo](evidencias/sonarqube/quality-gate-passed.png)

![Quality Gate Passed con 93,0 % de cobertura del código nuevo](evidencias/sonarqube/quality-gate-passed.png)
## Despliegue en Google Kubernetes Engine

El mismo servicio de la sección local se despliega en GKE con tres réplicas del trabajador detrás de un Service, y el despachador como Job. Las imágenes se publican con el SHA del commit y el despliegue lo aplica el flujo de GitHub Actions, no una persona desde la terminal.

### Infraestructura de soporte

La infraestructura de soporte (proyecto, registro, cuentas de servicio, federación de identidades y clúster) se creó con la CLI `gcloud` desde Cloud Shell, sin configurar nada desde la consola web, y los comandos quedan documentados abajo para poder reproducirla. Todo lo que corre dentro del clúster está declarado en YAML en `deploy/nube/`.

| Recurso | Valor |
|---|---|
| Proyecto | `filtros-fase6-sm0803` |
| Región y zona | `us-central1` y `us-central1-a` (clúster zonal) |
| Clúster | `filtros-fase6`: 2 nodos `e2-standard-2`, disco `pd-standard` de 30 GB, canal `regular` (nodos en Kubernetes v1.36.6-gke.1146000) |
| Registro | Artifact Registry `filtros`, formato Docker, `us-central1`, con etiquetas inmutables |
| Cuenta del flujo | `filtros-ci`: `artifactregistry.writer` sobre el repositorio y `container.developer` en el proyecto |
| Cuenta de los nodos | `filtros-nodos`: `artifactregistry.reader` sobre el repositorio y `container.defaultNodeServiceAccount` en el proyecto |

```bash
PROYECTO=filtros-fase6-sm0803; REGION=us-central1; ZONA=us-central1-a
CUENTA=$(gcloud billing accounts list --format='value(name.basename())')
SA_CI="filtros-ci@$PROYECTO.iam.gserviceaccount.com"
SA_NODOS="filtros-nodos@$PROYECTO.iam.gserviceaccount.com"

gcloud projects create "$PROYECTO" --name="Filtros fase 6"
gcloud billing projects link "$PROYECTO" --billing-account="$CUENTA"
gcloud services enable artifactregistry.googleapis.com container.googleapis.com \
  compute.googleapis.com iam.googleapis.com iamcredentials.googleapis.com \
  sts.googleapis.com cloudresourcemanager.googleapis.com

gcloud artifacts repositories create filtros --repository-format=docker \
  --location="$REGION" --immutable-tags
gcloud iam service-accounts create filtros-ci
gcloud iam service-accounts create filtros-nodos
gcloud artifacts repositories add-iam-policy-binding filtros --location="$REGION" \
  --member="serviceAccount:$SA_CI" --role=roles/artifactregistry.writer
gcloud artifacts repositories add-iam-policy-binding filtros --location="$REGION" \
  --member="serviceAccount:$SA_NODOS" --role=roles/artifactregistry.reader
gcloud projects add-iam-policy-binding "$PROYECTO" \
  --member="serviceAccount:$SA_CI" --role=roles/container.developer --condition=None
gcloud projects add-iam-policy-binding "$PROYECTO" \
  --member="serviceAccount:$SA_NODOS" --role=roles/container.defaultNodeServiceAccount --condition=None

gcloud container clusters create filtros-fase6 --project="$PROYECTO" \
  --zone="$ZONA" --node-locations="$ZONA" --num-nodes=2 --machine-type=e2-standard-2 \
  --disk-type=pd-standard --disk-size=30 --release-channel=regular --enable-ip-access \
  --addons=GcePersistentDiskCsiDriver --service-account="$SA_NODOS" --scopes=cloud-platform
```

### Manifiestos (`deploy/nube/`)

| Archivo | Qué declara |
|---|---|
| `configmap.yaml` | `OMP_NUM_THREADS=2`, `FILTROS_DEFECTO=gris,gaussiano,sobel,otsu`, `CONCURRENCIA=8`, `URL_TRABAJADOR=http://trabajador:8000`, `ENTORNO=nube` |
| `deployment-trabajador.yaml` | Tres réplicas, actualización gradual, sondas `liveness` en `/healthz` y `readiness` en `/readyz`, requests y limits, `automountServiceAccountToken: false` |
| `service-trabajador.yaml` | Service `ClusterIP` en el puerto 8000 con selector `app: trabajador`; es lo que reparte entre réplicas |
| `pvc-datos.yaml` | Volumen de 2 Gi, `ReadWriteOnce`, clase `standard-rwo`, para la entrada y la salida del lote |
| `job-despachador.yaml` | Job con `backoffLimit: 0` y `activeDeadlineSeconds: 600`; un init container `generador` crea las 64 imágenes de 1024x1024 si no existen y el contenedor `despachador` procesa el lote |

**Requests y limits.** Cada réplica del trabajador pide 500 m de CPU y 512 Mi, con límites de 1 CPU y 1 Gi. Los nodos `e2-standard-2` tienen 2 vCPU cada uno, así que tres réplicas con 500 m de request suman 1,5 CPU y caben con holgura entre los dos nodos. El límite de 1 CPU impide que una réplica acapare un nodo entero y hace que cada réplica tenga una cuota conocida, que es lo que permite interpretar la medición. Con `OMP_NUM_THREADS=2` el motor lanza dos hilos, que compiten por esa cuota de un CPU. La memoria se dimensionó con margen: una imagen de 1024x1024 ocupa 3 MiB en PPM y el intérprete de Python, Flask y el motor caben en 512 Mi. No se midió la memoria residente en el clúster, así que el valor es una decisión de diseño y no un dato medido.

**Job suspendido.** El Job se aplica con `suspend: true` para que cada despliegue no lance una medición por sí solo. Se activa a propósito con `kubectl patch` cuando se quiere medir.

### Flujo de GitHub Actions

El flujo `.github/workflows/desplegar.yml` se ejecuta en cada `push` a `main` que no toque solo `docs/`, `mediciones/` o `README.md`.

```mermaid
flowchart LR
    A[push a main] --> B[Compilar con -Werror<br/>y pruebas byte a byte]
    B --> C[Autenticar con WIF<br/>token OIDC de GitHub]
    C --> D[Construir 3 imágenes<br/>etiqueta = SHA]
    D --> E[Publicar en<br/>Artifact Registry]
    E --> F[Credenciales del clúster]
    F --> G[Sustituir imágenes<br/>en los manifiestos]
    G --> H[kubectl apply y<br/>rollout status]
```

1. **Compilar y probar.** `make -C motor CXX='g++ -Werror' pruebas` compila sin avisos y verifica que la salida paralela sea idéntica byte a byte a la secuencial, con `OMP_NUM_THREADS=8`.
2. **Autenticar.** `google-github-actions/auth` intercambia el token OIDC de GitHub por credenciales temporales de la cuenta `filtros-ci`.
3. **Construir y publicar.** Se construyen tres imágenes (`trabajador`, `despachador` y `generador`, esta última es la etapa de compilación que usa el init container) con la etiqueta `${{ github.sha }}`. Si una imagen con ese SHA ya existe en el registro, se reutiliza en vez de volver a subirla.
4. **Aplicar.** El flujo reemplaza las imágenes de relleno de los manifiestos por las del commit, aplica `deploy/nube/` y espera con `kubectl rollout status deployment/trabajador --timeout=300s`.

**Autenticación elegida: Workload Identity Federation.** Se prefirió a una llave de cuenta de servicio porque no hay ninguna credencial de larga vida que guardar, rotar o filtrar: Google Cloud solo acepta el token que GitHub emite en cada ejecución. El proveedor `github` del pool `github-fase6` solo acepta tokens que cumplan una condición sobre sus atributos:

```bash
--attribute-condition="assertion.repository_owner_id=='<ID_DUEÑO>' \
  && assertion.repository_id=='<ID_REPO>' \
  && assertion.ref=='refs/heads/main' \
  && assertion.job_workflow_ref=='saenz22/infra-2026-2-proyecto-filtros/.github/workflows/desplegar.yml@refs/heads/main'"
```

La condición usa los identificadores numéricos del dueño y del repositorio, que no cambian, en lugar de solo el nombre, que puede cambiar o reutilizarse. Además restringe la rama (`main`) y el archivo de flujo, de modo que ni una rama de prueba ni otro workflow del mismo repositorio pueden asumir la cuenta. En el repositorio solo hay tres valores de configuración, ninguno es una llave: los secretos `WIF_PROVIDER` y `GCP_SA` y la variable `GCP_PROJECT_ID`.

**Evidencia.** La corrida #2 del flujo (re-ejecución del commit `74fd14c` en `main`) terminó con éxito en 1 min 31 s. La primera corrida de ese mismo commit había fallado en el paso de autenticación porque todavía no existían los secretos (ver `04-conclusiones.md`).

![Corrida de Actions](capturas/nube-actions-run.png)

### Evidencia del rollout

```text
$ kubectl rollout status deployment/trabajador
deployment "trabajador" successfully rolled out

$ kubectl get deploy,pods,svc,pvc,job -o wide     (columnas recortadas)
deployment.apps/trabajador   3/3   3   3   ...  trabajador:74fd14cc081f30cf1dde981cb82b28e491421b99
pod/trabajador-5c644fc94-ksrds   1/1   Running   gke-filtros-fase6-default-pool-f97d8dd1-65x1
pod/trabajador-5c644fc94-kwqfc   1/1   Running   gke-filtros-fase6-default-pool-f97d8dd1-d7z5
pod/trabajador-5c644fc94-rhvz8   1/1   Running   gke-filtros-fase6-default-pool-f97d8dd1-65x1
service/trabajador   ClusterIP   34.118.236.235   <none>   8000/TCP
persistentvolumeclaim/datos   Pending   ...   2Gi   RWO   standard-rwo
job.batch/despachador   Suspended   0/1
```


La etiqueta de la imagen es el SHA completo del commit, no `latest`, y el registro rechaza sobrescribirla. El volumen aparece en `Pending` mientras ningún pod lo usa, porque la clase `standard-rwo` crea el disco cuando se programa el primer pod que lo reclama; pasó a `Bound` al arrancar el Job. Dos réplicas quedaron en un nodo y una en el otro. La salida completa, copiada como texto desde Cloud Shell, está en [`capturas/nube-kubectl.txt`](capturas/nube-kubectl.txt).

![Imágenes en Artifact Registry](capturas/nube-registry.png)

### Throughput de los cuatro escenarios

Mismo lote de 64 imágenes de 1024x1024 y concurrencia de 8 en el despachador. Los números salen de `mediciones/servicio.csv`.

| Entorno | Trabajadores o réplicas | Segundos | Imágenes por segundo |
|---|---|---|---|
| Local (Compose) | 1 | 0,602 | 106,3 |
| Local (Compose) | 4 | 0,583 | 109,9 |
| Nube (GKE) | 1 | 10,494 | 6,10 |
| Nube (GKE) | 3 | 4,968 | 12,88 |

Los hilos por trabajador en local están en la sección de throughput local. En la nube cada réplica se configuró con `OMP_NUM_THREADS=2` y un límite de 1 CPU.

Speedup y eficiencia del reparto en la nube, con $T(r)$ el tiempo del lote con $r$ réplicas:

$$S(3) = \frac{T(1)}{T(3)} = \frac{10{,}494}{4{,}968} \approx 2{,}11 \qquad E(3) = \frac{S(3)}{3} \approx 0{,}70$$

En local, pasar de 1 a 4 trabajadores solo cambió el throughput un 3 %, lo esperado cuando el cómputo ya ocupa la máquina. En la nube el mismo cambio, de 1 a 3 réplicas, rindió 2,11 veces, porque cada réplica trae su propia cuota de CPU dentro del clúster. Las cifras absolutas de local y nube no son comparables entre sí: son máquinas distintas, y en la nube cada réplica está limitada a 1 CPU.

![Throughput en la nube](capturas/nube-throughput.png)

**Cómo se midió en la nube.** El despliegue lo aplicó Actions con tres réplicas; la medición se lanzó después a mano con `kubectl`:

```bash
# 3 réplicas
kubectl patch job despachador -p '{"spec":{"suspend":false}}'
kubectl logs job/despachador -c despachador | tail -5      # nube,3,8,64,4.968260

# 1 réplica: se escala el Deployment y se recrea el Job con TRABAJADORES=1
kubectl scale deployment/trabajador --replicas=1
kubectl delete job despachador --wait=true
kubectl create -f job-con-un-trabajador.json               # copia del Job del clúster con TRABAJADORES=1
kubectl logs job/despachador -c despachador | tail -5      # nube,1,8,64,10.493654
```

Cada configuración se midió una sola vez en la nube. En ambas corridas,
los logs del Job registraron 64 de 64 imágenes procesadas. El paso de
una a tres réplicas redujo el tiempo observado en **5,525 s (52,65 %)**.
Este intervalo corresponde al procesamiento del lote. La creación del
clúster, el rollout y la generación de las entradas ocurrieron fuera de
la medición.

### Gasto del crédito y apagado

La ventana entre el inicio de la creación y el fin del borrado fue de
**43 min 19 s**, según las operaciones `CREATE_CLUSTER` y
`DELETE_CLUSTER` del 13 de diciembre de 2026 (hora de Colombia).
Entre el fin de la creación y el inicio del borrado transcurrieron
**30 min 06 s**. Estos tiempos describen la operación del clúster.

El crédito inicial era de **USD 50,00**. El tablero mostraba **USD 0,00**
al cierre y el informe todavía no tenía registros del despliegue. El
gasto definitivo queda pendiente de verificar en **Facturación →
Informes**, filtrando por el proyecto y las fechas de la prueba.

![Facturación](capturas/nube-facturacion.png)
![Créditos](capturas/nube-creditos.png)

Para apagar, se borraron primero el Job y el volumen, para que el disco no quedara huérfano cobrando, y después el clúster:

```bash
kubectl delete job despachador
kubectl delete pvc datos
gcloud container clusters delete filtros-fase6 --zone=us-central1-a --project=filtros-fase6-sm0803 --quiet
gcloud container clusters list --project=filtros-fase6-sm0803
gcloud compute disks list --project=filtros-fase6-sm0803
```

Los dos últimos comandos respondieron `Listed 0 items.`, lo que confirma que no quedaron clústeres ni discos.

![Apagado del clúster](capturas/nube-apagado.png)
