# Laboratorio 14 - Parte 1: Configuración del Cluster Shardeado de MongoDB

Esta guía detalla paso a paso cómo configurar un cluster shardeado de MongoDB usando Docker Compose.

## Arquitectura del Cluster

El cluster está compuesto por:
- **3 Config Servers** (Replica Set `configReplSet`)
- **2 Shards** (cada uno como Replica Set de 3 nodos):
  - `shard1`: 3 nodos (shard1_1, shard1_2, shard1_3)
  - `shard2`: 3 nodos (shard2_1, shard2_2, shard2_3)
- **1 Router mongos** (puerto 27017)

---

## Paso 1: Preparar Carpeta y Archivo docker-compose.yml

### 1.1 Crear la estructura de carpetas

```powershell
mkdir C:\bd2\lab14_mongo
cd C:\bd2\lab14_mongo

mkdir data
```

### 1.2 Crear archivo docker-compose.yml

Crea un archivo llamado `docker-compose.yml` en la carpeta principal con el siguiente contenido:

```yaml
services:
  configsvr1:
    image: mongo:latest
    container_name: configsvr1
    hostname: configsvr1
    command: --replSet configReplSet --configsvr --port 27019
    volumes:
      - ./data/configsvr1:/data/db
    networks:
      - mongo-cluster

  configsvr2:
    image: mongo:latest
    container_name: configsvr2
    hostname: configsvr2
    command: --replSet configReplSet --configsvr --port 27019
    volumes:
      - ./data/configsvr2:/data/db
    networks:
      - mongo-cluster

  configsvr3:
    image: mongo:latest
    container_name: configsvr3
    hostname: configsvr3
    command: --replSet configReplSet --configsvr --port 27019
    volumes:
      - ./data/configsvr3:/data/db
    networks:
      - mongo-cluster

  shard1_1:
    image: mongo:latest
    container_name: shard1_1
    hostname: shard1_1
    command: --replSet shard1 --shardsvr --port 27017
    volumes:
      - ./data/shard1_1:/data/db
    networks:
      - mongo-cluster

  shard1_2:
    image: mongo:latest
    container_name: shard1_2
    hostname: shard1_2
    command: --replSet shard1 --shardsvr --port 27017
    volumes:
      - ./data/shard1_2:/data/db
    networks:
      - mongo-cluster

  shard1_3:
    image: mongo:latest
    container_name: shard1_3
    hostname: shard1_3
    command: --replSet shard1 --shardsvr --port 27017
    volumes:
      - ./data/shard1_3:/data/db
    networks:
      - mongo-cluster

  shard2_1:
    image: mongo:latest
    container_name: shard2_1
    hostname: shard2_1
    command: --replSet shard2 --shardsvr --port 27017
    volumes:
      - ./data/shard2_1:/data/db
    networks:
      - mongo-cluster

  shard2_2:
    image: mongo:latest
    container_name: shard2_2
    hostname: shard2_2
    command: --replSet shard2 --shardsvr --port 27017
    volumes:
      - ./data/shard2_2:/data/db
    networks:
      - mongo-cluster

  shard2_3:
    image: mongo:latest
    container_name: shard2_3
    hostname: shard2_3
    command: --replSet shard2 --shardsvr --port 27017
    volumes:
      - ./data/shard2_3:/data/db
    networks:
      - mongo-cluster

  mongos:
    image: mongo:latest
    container_name: mongos
    hostname: mongos
    command: >
      mongos --configdb configReplSet/configsvr1:27019,configsvr2:27019,configsvr3:27019
      --port 27017 --bind_ip_all
    ports:
      - "27017:27017"
    depends_on:
      - configsvr1
      - configsvr2
      - configsvr3
    networks:
      - mongo-cluster

networks:
  mongo-cluster:
    driver: bridge
```

---

## Paso 2: Levantar los Contenedores

### 2.1 Iniciar todos los servicios

```powershell
docker compose up -d
```

### 2.2 Verificar que los contenedores estén corriendo

```powershell
docker ps
```

**Deberías ver 10 contenedores**:
- configsvr1, configsvr2, configsvr3
- shard1_1, shard1_2, shard1_3
- shard2_1, shard2_2, shard2_3
- mongos

---

## Paso 3: Inicializar el Replica Set de los Config Servers

### 3.1 Conectarse al primer Config Server

```powershell
docker exec -it configsvr1 mongosh --port 27019
```

### 3.2 Inicializar el Replica Set

Dentro de la consola de `mongosh`, ejecuta:

```javascript
rs.initiate({
  _id: "configReplSet",
  configsvr: true,
  members: [
    { _id: 0, host: "configsvr1:27019" },
    { _id: 1, host: "configsvr2:27019" },
    { _id: 2, host: "configsvr3:27019" }
  ]
})
```

**Resultado esperado:**
```json
{ ok: 1 }
```

### 3.3 Verificar el estado del Replica Set

```javascript
rs.status()
```

Espera unos segundos hasta que veas que uno de los miembros es `PRIMARY` y los otros dos son `SECONDARY`.

### 3.4 Salir de mongosh

```javascript
exit
```

---

## Paso 4: Inicializar el Replica Set del Shard 1

### 4.1 Conectarse al primer nodo de shard1

```powershell
docker exec -it shard1_1 mongosh --port 27017
```

### 4.2 Inicializar el Replica Set

```javascript
rs.initiate({
  _id: "shard1",
  members: [
    { _id: 0, host: "shard1_1:27017" },
    { _id: 1, host: "shard1_2:27017" },
    { _id: 2, host: "shard1_3:27017" }
  ]
})
```

**Resultado esperado:**
```json
{ ok: 1 }
```

### 4.3 Verificar el estado

```javascript
rs.status()
```

### 4.4 Salir de mongosh

```javascript
exit
```

---

## Paso 5: Inicializar el Replica Set del Shard 2

### 5.1 Conectarse al primer nodo de shard2

```powershell
docker exec -it shard2_1 mongosh --port 27017
```

### 5.2 Inicializar el Replica Set

```javascript
rs.initiate({
  _id: "shard2",
  members: [
    { _id: 0, host: "shard2_1:27017" },
    { _id: 1, host: "shard2_2:27017" },
    { _id: 2, host: "shard2_3:27017" }
  ]
})
```

**Resultado esperado:**
```json
{ ok: 1 }
```

### 5.3 Verificar el estado

```javascript
rs.status()
```

### 5.4 Salir de mongosh

```javascript
exit
```

---

## Paso 6: Registrar los Shards en el Router (mongos)

### 6.1 Conectarse a mongos

```powershell
docker exec -it mongos mongosh --port 27017
```

### 6.2 Agregar shard1

```javascript
sh.addShard("shard1/shard1_1:27017,shard1_2:27017,shard1_3:27017")
```

**Resultado esperado:**
```json
{
  shardAdded: 'shard1',
  ok: 1
}
```

### 6.3 Agregar shard2

```javascript
sh.addShard("shard2/shard2_1:27017,shard2_2:27017,shard2_3:27017")
```

**Resultado esperado:**
```json
{
  shardAdded: 'shard2',
  ok: 1
}
```

### 6.4 Verificar el estado del sharding

```javascript
sh.status()
```

**🎯 IMPORTANTE: Toma un screenshot de esta salida para el entregable (`sharding.jpg`)**

Deberías ver:
- Los 2 shards registrados (shard1 y shard2)
- Cada shard mostrando su Replica Set con los 3 nodos
- El estado de las bases de datos

---

## Paso 7: Habilitar Sharding en la Base de Datos

### 7.1 Crear y habilitar sharding en text_analysis

```javascript
use text_analysis
sh.enableSharding("text_analysis")
```

**Resultado esperado:**
```json
{
  ok: 1
}
```

### 7.2 Verificar

```javascript
db
```

Debería mostrar: `text_analysis`

### 7.3 Salir de mongosh

```javascript
exit
```

---

## Paso 8: Conectar desde MongoDB Compass

### 8.1 Abrir MongoDB Compass

### 8.2 Crear nueva conexión

**URI de conexión:**
```
mongodb://localhost:27017/?directConnection=false
```

**IMPORTANTE:** Asegúrate de que `directConnection=false` esté en la URI.

### 8.3 Asignar nombre a la conexión

- Nombre sugerido: `Cluster_Heider` o `Lab14_MongoDB_Sharded`

### 8.4 Conectar

Haz clic en "Connect"

### 8.5 Verificar las bases de datos

Deberías ver:
- `admin`
- `config`
- `text_analysis` (recién creada)

**🎯 IMPORTANTE: Toma un screenshot de Compass mostrando el cluster conectado (`compass_cluster.png`)**

---

## Verificación Final: Checklist

✅ **Config Servers:**
- [ ] 3 contenedores corriendo (configsvr1, configsvr2, configsvr3)
- [ ] Replica Set `configReplSet` inicializado
- [ ] Un nodo PRIMARY, dos SECONDARY

✅ **Shard 1:**
- [ ] 3 contenedores corriendo (shard1_1, shard1_2, shard1_3)
- [ ] Replica Set `shard1` inicializado
- [ ] Un nodo PRIMARY, dos SECONDARY

✅ **Shard 2:**
- [ ] 3 contenedores corriendo (shard2_1, shard2_2, shard2_3)
- [ ] Replica Set `shard2` inicializado
- [ ] Un nodo PRIMARY, dos SECONDARY

✅ **Router mongos:**
- [ ] Contenedor corriendo
- [ ] Accesible en `localhost:27017`
- [ ] Ambos shards registrados (`sh.status()` muestra shard1 y shard2)

✅ **Base de datos:**
- [ ] `text_analysis` creada
- [ ] Sharding habilitado en `text_analysis`

✅ **MongoDB Compass:**
- [ ] Conectado exitosamente al cluster
- [ ] Muestra las bases de datos

---

## Screenshots Requeridos para el Entregable

1. **`sharding.jpg`**: Salida de `sh.status()` en mongos mostrando los 2 shards
2. **`compass_cluster.png`**: MongoDB Compass conectado al cluster

---

## Comandos Útiles de Troubleshooting

### Ver logs de un contenedor
```powershell
docker logs configsvr1
docker logs shard1_1
docker logs mongos
```

### Reiniciar un contenedor
```powershell
docker restart configsvr1
```

### Detener todos los contenedores
```powershell
docker compose down
```

### Eliminar todos los datos (CUIDADO: borra todo)
```powershell
docker compose down -v
rm -r data
```

### Ver el estado de replicación desde un nodo
```javascript
// Dentro de mongosh conectado a cualquier nodo
rs.status()
rs.conf()
```

---

## Próximos Pasos

Una vez completada la Parte 1, puedes continuar con la **Parte 2: Búsqueda de Texto Completo** usando el notebook `lab14_text_analysis.ipynb`.

La base de datos `text_analysis` ya está lista para recibir las colecciones `drake_lyrics` y `milei_news`.

---

## Resumen de Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                         MONGOS                              │
│                    (localhost:27017)                        │
└────────────────┬───────────────────────┬────────────────────┘
                 │                       │
         ┌───────▼────────┐      ┌──────▼─────────┐
         │    SHARD 1     │      │    SHARD 2     │
         │   (Replica)    │      │   (Replica)    │
         ├────────────────┤      ├────────────────┤
         │ shard1_1 (P)   │      │ shard2_1 (P)   │
         │ shard1_2 (S)   │      │ shard2_2 (S)   │
         │ shard1_3 (S)   │      │ shard2_3 (S)   │
         └────────────────┘      └────────────────┘
                 
┌─────────────────────────────────────────────────────────────┐
│              CONFIG SERVERS (Replica Set)                   │
├─────────────────────────────────────────────────────────────┤
│  configsvr1 (P)  │  configsvr2 (S)  │  configsvr3 (S)      │
└─────────────────────────────────────────────────────────────┘

P = PRIMARY
S = SECONDARY
```

---

**¡Configuración completada! ✅**
