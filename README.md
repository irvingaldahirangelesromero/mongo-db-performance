# Guía de Arquitectura Local con Docker, Prometheus y Grafana

**Objetivo**: Recuperar el control total del host, acceder a la base de datos admin y capturar métricas de la barrera de MongoDB.

## Tabla de Contenidos

**Configuración** (Secciones 1-6)

- [1. Apertura de Red en el Servidor](#1-apertura-de-red-en-el-servidor)
- [2. Reiniciar el Servicio de MongoDB](#2-reiniciar-el-servicio-de-mongodb)
- [3. Estructura y Red Compartida](#3-definición-de-estructura-y-red-compartida-orquestación-de-contenedores)
- [4. Almacén de Métricas](#4-almacén-de-métricas)
- [5. Despliegue](#5-despliegue)
- [6. Verificación de la Conexión](#6-verificación-de-la-conexión)

**Pruebas Prácticas** (Sección 7)

- [Guía de Arquitectura Local con Docker, Prometheus y Grafana](#guía-de-arquitectura-local-con-docker-prometheus-y-grafana)
  - [Tabla de Contenidos](#tabla-de-contenidos)
  - [Requisitos](#requisitos)
  - [1. Apertura de Red en el Servidor](#1-apertura-de-red-en-el-servidor)
  - [2. Reiniciar el Servicio de MongoDB](#2-reiniciar-el-servicio-de-mongodb)
  - [3. Definición de Estructura y Red Compartida (Orquestación de Contenedores)](#3-definición-de-estructura-y-red-compartida-orquestación-de-contenedores)
  - [4. Almacén de Métricas](#4-almacén-de-métricas)
  - [5. Despliegue](#5-despliegue)
  - [6. Verificación de la Conexión](#6-verificación-de-la-conexión)
    - [Verificar Que Prometheus se Conectó Correctamente](#verificar-que-prometheus-se-conectó-correctamente)
  - [7. Pruebas de Monitoreo](#7-pruebas-de-monitoreo)
    - [Info Relevante para Hacer las Pruebas](#info-relevante-para-hacer-las-pruebas)
    - [Prueba 1: Crecimiento de la Base de Datos](#prueba-1-crecimiento-de-la-base-de-datos)
    - [Prueba 2: Uso de Almacenamiento del Sistema de Archivos](#prueba-2-uso-de-almacenamiento-del-sistema-de-archivos)
    - [Prueba 3: Actividad de Consultas y Rendimiento](#prueba-3-actividad-de-consultas-y-rendimiento)
    - [Prueba 4: Estado General de la Conexión](#prueba-4-estado-general-de-la-conexión)
  - [](#)
  - [8. Notas Importantes](#8-notas-importantes)

## Requisitos

- **MongoDB server** ejecutándose en el **puerto 27017**
- **Docker Desktop**

> **Nota:** Los comandos indicados a continuación deben ejecutarse en la terminal.

## 1. Apertura de Red en el Servidor

Dirígete a la ruta raíz de MongoDB y abre el archivo de configuracion de mongo:

```powershell
'C:\Program Files\MongoDB\Server\8.2\bin\mongod.cfg'
```

**Habilitar puente de red de Docker**: Por defecto, MongoDB rechaza conexiones externas. Modifica la sección `net` de la siguiente manera:

```yml
#...

# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1,0.0.0.0

#processManagement:
# security:
#   authorization: enabled

#...
```

> **Punto importante:** La configuración `0.0.0.0` permite que Docker acceda a MongoDB desde contenedores. Sin esto, los contenedores no podrán conectarse a MongoDB en el host.

## 2. Reiniciar el Servicio de MongoDB

Existen dos formas de reiniciar el servicio:

**Opción A - Usando terminal (con privilegios de administrador):**

```powershell
net stop MongoDB
net start MongoDB
```

**Opción B - Usando la interfaz gráfica:**

```
Win + R
services.msc
```

Busca el servicio "MongoDB" en la lista y reinicialo:

![Captura de pantalla del servicio de MongoDB](image/README/1773509479948.png)

## 3. Definición de Estructura y Red Compartida (Orquestación de Contenedores)

**Paso 1: Crear carpeta** en la que colocaras los archivos de configuracion por ejemplo: `mongo-db-performance`

**Paso 2: Crear archivo** `docker-compose.yml` dentro de la carpeta:

**Paso 3: Contenido del archivo:**

```yml
services:
  mongodb-exporter:
    # Imagen oficial mantenida por Percona
    image: percona/mongodb_exporter:0.40
    container_name: mongo-exporter
    command:
      - "--mongodb.uri=mongodb://host.docker.internal:27017"
      - "--collector.dbstats"
      - "--collector.replicasetstatus"
      - "--collector.topmetrics"
      - "--discovering-mode"
    ports:
      - "9216:9216"
    extra_hosts:
      # Mapeo para resolver la IP dinámica de Windows desde el contenedor
      - "host.docker.internal:host-gateway"
    networks:
      - monitoring-network

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
    networks:
      - monitoring-network

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    networks:
      - monitoring-network

networks:
  monitoring-network:
    driver: bridge
```

> **Qué hace cada servicio:**
>
> - **mongodb-exporter**: Exporta las métricas de MongoDB en formato Prometheus
> - **prometheus**: Almacena y gestiona las métricas recolectadas
> - **grafana**: (Opcional) Proporciona un dashboard visual para analizar las métricas

## 4. Almacén de Métricas

**Crear el archivo** `prometheus.yml` en la misma carpeta `mongo-db-performance`:

```yml
global:
  scrape_interval: 5s
scrape_configs:
  - job_name: "mongodb_local"
    static_configs:
      - targets: ["mongo-exporter:9216"]
        labels:
          alias: "Mongo_Local"
          env: "Dev_Local"
    metric_relabel_configs:
      - source_labels: [database]
        regex: sample_mflix
        action: keep
```

> **Explicación:** Este archivo configura Prometheus para recolectar métricas de MongoDB cada 5 segundos. Las etiquetas `alias` y `env` facilitan la identificación y filtrado de métricas.

## 5. Despliegue

> **Importante:** Asegúrate de tener **Docker Desktop abierto** antes de ejecutar los comandos.
>
> verificar que la carpeta contenga los archivos de configuracion
> ![1774629041705](image/README/1774629041705.png)

**Paso 1: Ejecutar los contenedores**

Desde la carpeta `mongo-db-performance`, ejecuta el siguiente comando:

```powershell
docker-compose up -d
```

> **Nota:** Este comando descargará las imágenes necesarias (si no existen) e iniciará los tres contenedores en segundo plano. Puede tomar algunos minutos en la primera ejecución.

**Paso 2: Verificar que los contenedores estén corriendo**

Ejecuta el siguiente comando para listar los contenedores:

```powershell
docker ps
```

Deberías ver 3 contenedores en ejecución:

- `mongo-exporter` (puerto 9216)
- `prometheus` (puerto 9090)
- `grafana` (puerto 3000)

Ejemplo de salida esperada:

![Contenedores en ejecución](image/README/1774627766506.png)

> **Si no ves los contenedores:** Ejecuta `docker-compose logs` para ver los errores.

## 6. Verificación de la Conexión

Una vez desplegados los contenedores, accede a Prometheus en tu navegador:

```
http://localhost:9090/
```

### Verificar Que Prometheus se Conectó Correctamente

Para confirmar que la conexión con MongoDB está establecida correctamente:

1. En la barra de menú de Prometheus, dirígete a **Status** → **Targets**
2. Busca el job `mongodb_local`
3. Verifica que el estado sea **UP** (en color verde)
4. La métrica debe mostrar que se está monitoreando `mongo-exporter:9216`

![Verificación de conexión exitosa](image/README/1774627416431.png)

> **Si ves "DOWN":** Verifica que:
>
> - MongoDB esté corriendo en el puerto 27017
> - `mongod.cfg` esté configurado con `bindIp: 127.0.0.1,0.0.0.0`
> - Los contenedores estén ejecutándose: `docker ps`

---

## 7. Pruebas de Monitoreo

### Info Relevante para Hacer las Pruebas

**Rango de Tiempo:** Selecciona **15 minutos** en la esquina superior derecha para visualizar las métricas capturadas.

**Visualización:** Usa **Stacked** o **Unstacked** según prefieras (es libre para visualizar la gráfica como desees).

Para agregar una consulta, selecciona **Add query**:

![Agregar consulta](image/README/1774628536743.png)

Para visualizar el gráfico, selecciona la opción **Graph** una vez ingresada la consulta:

![Visualizar gráfico](image/README/1774628655683.png)

### Prueba 1: Crecimiento de la Base de Datos

**Objetivo:** Verifica el crecimiento del tamaño de almacenamiento de la base de datos.

**Paso 1: Insertar datos en MongoDB**

Ejecuta la siguiente consulta en mongosh contra la base de datos `sample_mflix`:

```javascript
for (let i = 0; i < 5000; i++) {
  db.monitoring_capacity.insertOne({
    n: i,
    titulo: "prueba_" + i,
    fecha: new Date(),
    payload: "x".repeat(200),
  });
}
```

**Paso 2: Consultar métrica en Prometheus**

Accede a http://localhost:9090/ e ingresa la siguiente consulta:

```promql
mongodb_dbstats_storageSize{database="sample_mflix"}
```

**Resultado esperado:**

![Gráfico de crecimiento de almacenamiento](image/README/1774624327060.png)

### Prueba 2: Uso de Almacenamiento del Sistema de Archivos

**Objetivo:** Monitorea el uso de almacenamiento en el sistema de archivos y el espacio consumido por la base de datos.

**Paso 1: Insertar datos de prueba**

Ejecuta la siguiente consulta en mongosh:

```javascript
for (let i = 0; i < 3000; i++) {
  db.monitoring_storage.insertOne({
    n: i,
    payload: "x".repeat(1000),
    fecha: new Date(),
  });
}
```

**Paso 2: Consultar métricas en Prometheus**

Accede a http://localhost:9090/ e ingresa las siguientes consultas en paneles separados:

**Consulta 1 - Tamaño de almacenamiento de la BD:**

```promql
mongodb_dbstats_storageSize{database="sample_mflix"}
```

**Consulta 2 - Espacio usado del sistema de archivos:**

```promql
mongodb_dbstats_fsUsedSize{database="sample_mflix"}
```

**Resultados esperados:**

- Gráfico 1 (Tamaño de almacenamiento):
  ![Tamaño de almacenamiento](image/README/image.png)

- Gráfico 2 (Espacio del FS usado):
  ![Espacio FS usado](image/README/1774625032466.png)

### Prueba 3: Actividad de Consultas y Rendimiento

**Objetivo:** Monitorea la cantidad y tiempo de ejecución de las consultas en la base de datos.

**Paso 1: Generar carga de consultas**

Ejecuta la siguiente consulta en mongosh para simular múltiples búsquedas:

```javascript
for (let i = 0; i < 3000; i++) {
  db.movies
    .find({ year: { $gte: 2000 } })
    .limit(50)
    .toArray();
}
```

**Paso 2: Consultar métricas en Prometheus**

Accede a http://localhost:9090/ e ingresa las siguientes consultas:

**Consulta 1 - Cantidad de consultas ejecutadas:**

```promql
mongodb_top_queries_count{database="sample_mflix"}
```

**Consulta 2 - Tiempo total de ejecución de consultas:**

```promql
mongodb_top_queries_time{database="sample_mflix"}
```

**Resultados esperados:**

- Gráfico 1 (Cantidad de consultas):
  ![Cantidad de consultas](image/README/1774625604344.png)

- Gráfico 2 (Tiempo de ejecución):
  ![Tiempo de ejecución](image/README/1774625870806.png)

### Prueba 4: Estado General de la Conexión

**Objetivo:** Verifica el estado operativo de la conexión entre MongoDB y el exporter.

**Paso 1: Consultar métrica en Prometheus**

Accede a http://localhost:9090/ e ingresa la siguiente consulta:

```promql
mongodb_dbstats_ok
```

Esta métrica retorna `1` si la conexión es exitosa y `0` si hay problemas.

**Resultado esperado:**

## ![alt text](image/README/image-1.png)

## 8. Notas Importantes

- **Base de datos de pruebas:** Todas las pruebas utilizan la base de datos `sample_mflix` que viene incluida en MongoDB.
- **Recolección de métricas:** Las métricas se recopilan cada 5 segundos según la configuración en `prometheus.yml`.
- **Persistencia:** Los datos de Prometheus y Grafana se pierden al reiniciar los contenedores. Para persistir datos, considera agregar volúmenes a `docker-compose.yml`.
- **Resolver problemas:** Si los contenedores no pueden conectarse a MongoDB, verifica que el servicio esté corriendo y que `mongod.cfg` esté correctamente configurado con `bindIp: 127.0.0.1,0.0.0.0`.
