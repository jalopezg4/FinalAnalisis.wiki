# 🎬 Guión Detallado - Video Sustentación Objetivo 3

## 📺 Guión para Grabar Video (6-8 minutos)

---

## 📍 ESCENA 1: Introducción (30 segundos)

**Qué decir:**
```
"Hola, somos el equipo [Nombre del equipo]. 

Hemos completado el OBJETIVO 3: Despliegue de BookStore en AWS EKS 
con alta disponibilidad, utilizando:
- AWS EKS para orquestación de Kubernetes
- RDS MySQL Multi-AZ para redundancia
- MySQL replicado en el cluster como fallback
- EFS para almacenamiento compartido
- Y soporte para múltiples usuarios concurrentes

A continuación les mostraré cómo funciona todo esto en producción."
```

**Pantalla a mostrar:**
- Fondo con logo/nombre del proyecto
- Texto: "BookStore - Objetivo 3: EKS Deployment"

---

## 🏗️ ESCENA 2: Mostrar Cluster EKS en AWS Console (1 minuto)

### Paso 1: Ir a AWS EKS Console

**Navegación:**
1. Abre navegador: https://console.aws.amazon.com/eks/
2. Asegúrate estar en región: **us-east-1**
3. Busca el cluster: **BookStore**

**Qué decir:**
```
"Primero, vamos a ver nuestro cluster EKS en AWS.
Aquí estamos en la consola de AWS EKS, región us-east-1.
Nuestro cluster se llama 'BookStore' y está completamente operativo."
```

**Qué mostrar en pantalla:**
- Cluster name: BookStore
- Status: ✅ ACTIVE
- Version: Kubernetes 1.28+
- Endpoint: [URL del cluster]

### Paso 2: Ver Nodos del Cluster

**Haz clic en:** Cluster BookStore → Compute

**Qué decir:**
```
"Aquí vemos nuestros worker nodes. 
Tenemos 2 nodos t3.medium para ejecutar los pods.
El cluster está configurado con auto-scaling 2-6 nodos.
Si aumenta la demanda, se crean más nodos automáticamente."
```

**Qué mostrar:**
- Node Group: bookstore-nodegroup
- Desiredsize: 2
- Min/Max: 2/3
- Instance type: t3.medium
- Status: ACTIVE ✅

---

## 📦 ESCENA 3: Ver Pods en Kubernetes (1 minuto 30 segundos)

### Opción A: Vía Terminal/kubectl (Recomendado)

**Abre terminal (PowerShell) y ejecuta:**

```powershell
# Mostrar todos los pods del namespace bookstore
kubectl get pods -n bookstore

# Mostrar output esperado:
# NAME                              READY   STATUS    RESTARTS   AGE
# frontend-799dc9d77d-x926q         1/1     Running   0          2h
# frontend-799dc9d77d-zrgz5         1/1     Running   0          2h
# auth-service-644446bc68-ddllm     1/1     Running   0          3h
# auth-service-644446bc68-tx4m8     1/1     Running   0          3h
# catalog-service-64897b5444-7wl4d  1/1     Running   0          30m
# catalog-service-64897b5444-bw2fq  1/1     Running   0           30m
# store-7d6c878d4d-hvwv5            1/1     Running   0          3h
# store-7d6c878d4d-njrqk            1/1     Running   0          3h
# mysql-0                           1/1     Running   0          2h
# rabbitmq-df69bbb98-mddf9          1/1     Running   0          3h
```

**Qué decir:**
```
"Ahora ejecutamos kubectl para ver los pods en el namespace 'bookstore'.
Como ven, tenemos 10 pods corriendo:

- 2 réplicas de Frontend (Gunicorn multi-worker)
- 2 réplicas de Auth Service
- 2 réplicas de Catalog Service
- 2 réplicas de Store Service
- 1 MySQL StatefulSet (base de datos local)
- 1 RabbitMQ (message broker)

Todos están en estado RUNNING, lo que significa están sanos y funcionales.
Este es el poder de Kubernetes: orquestación automática."
```



## 🌐 ESCENA 4: Acceder a la Aplicación en Producción (1 minuto)

### Paso 1: Obtener URL del LoadBalancer

```powershell
# Ejecutar en terminal:
kubectl get svc frontend -n bookstore

# Output:
# NAME       TYPE           CLUSTER-IP    EXTERNAL-IP                                            PORT(S)        AGE
# frontend   LoadBalancer   10.100.x.x    a59652d469ee241138e6189daf8d385d-1182747750.us-east-1.elb.amazonaws.com   5000:31234/TCP   2h
```

**Qué decir:**
```
"El LoadBalancer de AWS está exponiendo nuestra aplicación.
La URL externa es: a59652d469ee241138e6189daf8d385d-1182747750.us-east-1.elb.amazonaws.com:5000

Vamos a acceder a la aplicación."
```

### Paso 2: Abrir la Aplicación

**En navegador:**
```
http://a59652d469ee241138e6189daf8d385d-1182747750.us-east-1.elb.amazonaws.com:5000
```

**Qué debe verse:**
- ✅ Página de inicio de BookStore
- ✅ Navbar con opciones: Catálogo, Login, Registro
- ✅ Estilos con Bootstrap aplicados

**Qué decir:**
```
"Aquí tenemos la aplicación BookStore corriendo en EKS.
Todas las funcionalidades están disponibles.
"
```
## Probar app

---

## 🗄️ ESCENA 6: Mostrar Base de Datos Redundante (1 minuto)

### Paso 1: Ver RDS en AWS Console

**Navegación:**
1. Abre: https://console.aws.amazon.com/rds/
2. Click "Databases"
3. Busca: **bookstore-db** (la primaria)

**Qué decir:**
```
"Ahora vamos a mostrar nuestra configuración de base de datos.
Este es AWS RDS, que es el MySQL administrado por Amazon.

Tenemos:
1. Una base de datos PRIMARIA con Multi-AZ (redundancia automática)
2. Una réplica 

```

**Qué mostrar en RDS Console:**
- DB Identifier: bookstore-db
- Engine: MySQL 8.0.35
- DB Instance Class: db.t3.micro
- Multi-AZ: **Yes** ✅ (Esto es importante)
- Status: **Available** ✅

### Paso 2: Explicar Multi-AZ

**Qué decir:**
```
"¿Qué es Multi-AZ?

Esto es REDUNDANCIA automática.
El failover es completamente transparente para la aplicación."
```



## 💾 ESCENA 7: Mostrar Almacenamiento Compartido (EFS) (30 segundos)

**En terminal:**
```powershell
# Ver PersistentVolume Claims
kubectl get pvc -n bookstore

# Output esperado:
# NAME      STATUS   VOLUME            CAPACITY   ACCESS MODES   STORAGECLASS   AGE
# efs-pvc   Bound    efs-pv            100Gi      RWX            efs-sc         2h
```

**Qué decir:**
```
"Aquí vemos nuestro almacenamiento persistente EFS.
EFS es un NFS administrado por AWS que:
- Está compartido entre todos los pods
- Puede montarse en múltiples nodos simultáneamente
- Persiste los datos aunque los pods se reinicien
- Replica automáticamente entre zonas de disponibilidad
"
```

---

## 📈 ESCENA 8: Mostrar Escalado Automático (HPA) (1 minuto)

### Paso 1: Ver HPA Status

**En terminal:**
```powershell
# Ver Horizontal Pod Autoscaler
kubectl get hpa -n bookstore

# Output:
# NAME            REFERENCE          TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
# frontend-hpa    Deployment/frontend 45%/70%       2        6        2         2h
```

**Qué decir:**
```
"El Horizontal Pod Autoscaler (HPA) es lo que hace que nuestra aplicación
sea ELÁSTICA. 

Está monitoreando constantemente:
- CPU de los pods
- Memoria utilizada

Reglas configuradas:
- Mínimo 2 replicas (siempre hay al menos 2 para redundancia)
- Máximo 6 replicas (para no gastar infinito)
- Target de CPU: 70%

Si el CPU sube a 70%, automáticamente crea más pods.
Si baja, elimina pods que no necesita.
Esto es eficiencia + disponibilidad."
```






## 🧪 ESCENA 11: Prueba de Failover (Opcional, 1 minuto)

**Si tienes tiempo, muestra resilencia:**

```powershell
# 1. Eliminar un pod y ver cómo se recupera
kubectl delete pod frontend-799dc9d77d-x926q -n bookstore

# Inmediatamente ejecutar:
kubectl get pods -n bookstore -w

# Deberías ver:
# El pod desaparece
# Kubernetes INMEDIATAMENTE crea un nuevo pod
# La aplicación sigue funcionando (sin downtime)
```

**Qué decir:**
```
"Vamos a demostrar la RESILIENCIA de Kubernetes.
Voluntariamente elimino un pod que está corriendo.
(Ejecuto el comando)

Ahora ejecuto kubectl get pods con -w (watch).
Como ven, el pod desaparece...
Pero Kubernetes INMEDIATAMENTE:
1. Detecta que se perdió un pod
2. Crea un nuevo pod para mantener el número deseado de replicas
3. Lo coloca en el LoadBalancer

LA APLICACIÓN NUNCA SE CAE.
Esto es alta disponibilidad."
```

---



---

## 📋 Checklist de Pruebas para el Video

- [ ] ✅ Mostrar cluster EKS en AWS Console
- [ ] ✅ Mostrar 3+ nodos corriendo
- [ ] ✅ Ejecutar `kubectl get pods` y mostrar 10 pods corriendo
- [ ] ✅ Acceder a la aplicación vía LoadBalancer
- [ ] ✅ Hacer login con Usuario 1 (Samuel)
- [ ] ✅ Hacer login SIMULTÁNEAMENTE con Usuario 2 (Monica) en otra ventana
- [ ] ✅ Verificar que ambos usuarios ven sus datos independientes
- [ ] ✅ Mostrar RDS primario en AWS Console
- [ ] ✅ Mostrar que Multi-AZ está habilitado
- [ ] ✅ Ejecutar `SHOW SLAVE STATUS` en MySQL local
- [ ] ✅ Mostrar EFS PersistentVolumeClaim
- [ ] ✅ Mostrar HPA status y métricas
- [ ] ✅ Ver health checks en descripción de pod
- [ ] ✅ Ver logs en tiempo real
- [ ] (Opcional) Eliminar un pod y mostrar auto-recovery

---

## 🎬 Tips para Grabar Exitosamente

1. **Preparación:**
   - Abre todos los tabs/ventanas que necesitarás
   - Prueba los comandos antes de grabar
   - Ten dos navegadores abiertos para demostrar usuarios

2. **Durante la grabación:**
   - Habla claro y despacio
   - Señala qué elementos importantes ver
   - Explica qué significa cada cosa
   - Deja pausas para que se entienda

3. **Edición (Opcional):**
   - Acelera las partes lentas (comandos esperando)
   - Agrega captions con términos técnicos
   - Musik suave de fondo (sin voces)
   - Zoom en áreas importantes

4. **Calidad:**
   - 1080p mínimo
   - Audio claro (micrófono buen calibrado)
   - Luz natural o lámpara
   - Fondo limpio/profesional

---

## ⏱️ Timing Sugerido

```
Escena 1 (Intro):        30s
Escena 2 (EKS Console):  60s
Escena 3 (Pods):         90s
Escena 4 (App):          60s
Escena 5 (Multi-users): 90s   ← MÁS IMPORTANTE
Escena 6 (Base de datos): 60s
Escena 7 (EFS):         30s
Escena 8 (HPA):         60s
Escena 9 (Health):      30s
Escena 10 (Logs):       30s
Escena 11 (Failover):   60s   (Opcional)
Escena 12 (Conclusión): 30s
─────────────────────────────
TOTAL:                  ~10 minutos
```

---

**Guión Objetivo 3 - Sustentación Video**  
**Versión:** 1.0  
**Última actualización:** Noviembre 3, 2025
