# Conclusiones

## Calidad estática

El análisis detectó complejidad excesiva en la selección de filtros y
demasiados retornos en el controlador HTTP. Las dos refactorizaciones
conservaron los resultados del motor y el contrato del trabajador,
respectivamente. SonarQube confirmó ambas correcciones. Al importar la
cobertura de las pruebas, el Quality Gate aprobó con 93,0 % de
cobertura del código nuevo. [Resultados y capturas](03-despliegue.md#análisis-estático-con-sonarqube)
## Lectura de las cifras del servicio

| Entorno | Trabajadores o réplicas | Imágenes por segundo |
|---|---|---|
| Local | 1 | 106,3 |
| Local | 4 | 109,9 |
| Nube | 1 | 6,10 |
| Nube | 3 | 12,88 |

**Local.** Cuadruplicar los trabajadores subió el throughput solo un 3 %. El reparto no crea capacidad nueva: los trabajadores comparten los mismos núcleos de una sola máquina, y el cómputo de los filtros ya los ocupa con un trabajador.

**Nube.** Con tres réplicas el throughput se multiplicó por 2,11 respecto a una réplica, con una eficiencia de 0,70 frente al ideal de 3. Aquí sí hubo capacidad nueva, porque cada réplica tiene su propia cuota de CPU (límite de 1) dentro de un clúster con 4 vCPU.

**Hilos o réplicas.** Cuando el cómputo ya ocupa la máquina, como en local, añadir trabajadores no ayuda y lo útil es dar más hilos o más núcleos al trabajador existente. Cuando cada réplica tiene una cuota de CPU propia, como en GKE, añadir réplicas escala casi linealmente (2,11 de 3). En la nube no se midió variar `OMP_NUM_THREADS`, así que esta segunda mitad de la comparación no tiene cifras de GKE que la respalden; con un límite de 1 CPU, además, dos hilos no pueden usar más que ese único CPU.

**Lo que explica que 2,11 no llegue a 3.** Son hipótesis, no resultados medidos: dos de las tres réplicas compartieron nodo, el despachador y la red del Service ponen un tope al reparto, y hay procesos del sistema de GKE que consumen parte de los nodos. El clúster ya estaba apagado cuando se planteó esta pregunta, así que no pudo comprobarse.

**La diferencia absoluta entre local y nube** (106 contra 6 imágenes por segundo con un trabajador) tampoco se aisló con una medición. Las hipótesis son el límite de 1 CPU frente a dos hilos de OpenMP, que puede limitar la ejecución cuando los hilos piden más CPU del permitido, las CPU de las máquinas virtuales frente a las del portátil, y el viaje por la red del clúster y por el disco persistente en cada imagen. Como son entornos distintos, esta cifra no sirve para concluir cuál es "mejor", solo para dimensionar cada entorno por separado.

## Lo que se intentó y no funcionó

- **Primer despliegue fallido.** El primer `push` a `main` disparó el flujo antes de que existieran los secretos de Google Cloud, y falló en el paso de autenticación con el mensaje de que debía especificarse `workload_identity_provider` o `credentials_json`. Se resolvió creando la federación de identidades y cargando `WIF_PROVIDER`, `GCP_SA` y `GCP_PROJECT_ID`, y re-ejecutando el flujo.
- **Permiso denegado al crear el vínculo de identidad.** El comando que permite a GitHub asumir la cuenta `filtros-ci` falló con `PERMISSION_DENIED` aunque el usuario era propietario del proyecto. Funcionó al repetirlo unos minutos después, lo que apunta a la propagación de permisos de IAM sobre una cuenta de servicio recién creada.
- **Errores en el trabajador antes de desplegar.** `trabajador/app.py` tenía `_name_` y `_file_` en lugar de `__name__` y `__file__`, lo que habría impedido arrancar el servicio. Se detectó con `py_compile` y revisión manual, y se corrigió antes de construir las imágenes.

## Límites encontrados

- **Una sola medición por configuración en la nube.** El motor se midió con cinco repeticiones, descartando la primera y reportando la mediana; los cuatro escenarios del servicio, en cambio, tienen una corrida cada uno en la nube, sin repeticiones ni dispersión. Las cifras de nube son una muestra, no una mediana.
- **Medición a mano sobre un despliegue automático.** Actions aplicó los manifiestos, pero activar el Job, escalar a una réplica y recrear el Job con `TRABAJADORES=1` se hicieron con `kubectl`. El YAML versionado declara tres réplicas; la prueba con una réplica no está declarada en el repositorio.
- **Gasto no verificado en el tablero.** Al apagar, el tablero de facturación no había reflejado el consumo.
- **Memoria sin medir.** Los requests y limits de memoria son un dimensionamiento con margen, no un valor medido en el clúster.
- **Hipótesis sin comprobar.** Las causas de la eficiencia de 0,70 y de la diferencia con local no se verificaron porque el clúster ya estaba apagado.

## Qué se haría distinto con más tiempo

- Repetir cada escenario de nube cinco veces, descartar la primera y reportar la mediana, con la misma metodología que el motor.
- Medir en la nube variando `OMP_NUM_THREADS` y los límites de CPU, para tener cifras de hilos contra réplicas en el mismo entorno.
- Observar el consumo durante el lote (`kubectl top pods`) y repartir las réplicas entre nodos con una restricción de topología.
- Declarar el número de réplicas de cada medición en el repositorio (por ejemplo con Kustomize) en lugar de usar `kubectl scale`.
- Configurar un presupuesto con alertas en Google Cloud antes de crear el clúster, y consultar el gasto real cuando el tablero se actualice.
