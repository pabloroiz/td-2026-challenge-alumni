# Kubernetes Challenge: Cloud Computing GKE

Este repositorio contiene los retos prácticos de la asignatura **Tecnologías de Digitalización (Cloud Computing)** para la evaluación de conocimientos sobre Kubernetes y Google Kubernetes Engine (GKE).

## Instrucciones Generales

* **Modalidad:** La práctica se realizará por equipos.
* **Entrega:** Se debe entregar este repositorio con los archivos `.yml` utilizados, acompañados de capturas de pantalla de la creación/modificación de recursos realizada mediante la consola web de Google Cloud.
* **Envío:** Enviar el enlace del repo o la documentación por email a: `jvherrera@comillas.edu`.
* **Evaluación:** La validación de los retos será realizada "en vivo" por el profesor.

## Requisitos Previos

1.  Creación de un clúster de **GKE** (Google Kubernetes Engine).
2.  Utilizar como base el **fork** del repositorio usado en las prácticas anteriores de la asignatura.

---

## Retos (Challenges)

### Challenge 1: Ni una, ni dos, ni tres, sino CUATRO
**Objetivo:** Desplegar la infraestructura básica de la aplicación.
* **Tarea:** Desplegar **4 réplicas** de un servidor `nginx`.
* **Nombre del recurso:** El Deployment debe llamarse `frontend-td-app`.

### Challenge 2: Hola Mundo
**Objetivo:** Exponer la aplicación al mundo exterior usando la infraestructura de red de Google Cloud (Layer 4).
* **Tarea:** Crear un Service para el despliegue anterior.
* **Configuración:** Exponerlo en el **puerto 80**.
* **Nombre del servicio:** `frontend-app-td-service`.

### Challenge 3: Configurando que es gerundio
**Objetivo:** Implementar la separación de configuración y código mediante variables de entorno.
* **Tarea 1:** Crear un `ConfigMap` llamado `app-td-config` que contenga la clave `PROFESOR: "Juanvi"`.
* **Tarea 2:** Modificar el Deployment del *Challenge 1* para inyectar este valor como una variable de entorno dentro del Pod.

### Challenge 4: Para toda la vida… (PVC & Volumes)
**Objetivo:** Garantizar la persistencia de datos ante fallos o reinicios de los Pods.
* **IMPORTANTE:** Reducir el número de réplicas del deployment a **1** antes de comenzar este reto.
* **Requisitos:**
    1.  Crear un `PersistentVolumeClaim` (PVC) llamado `frontend-td-app-pvc` con capacidad de **1Gi** y modo de acceso `ReadWriteOnce`.
    2.  Montar este volumen en el Deployment en la ruta: `/usr/share/nginx/html`.
* **Prueba de validación:** Crear un archivo `index.html` dentro del pod, borrar el pod manualmente y verificar que al levantarse el nuevo pod, el archivo sigue disponible.

### Challenge 5: Houston, tenemos un problema
**Objetivo:** Diagnóstico y resolución de fallos (Troubleshooting).
* **Escenario:** Se facilitará un recurso denominado `nginx-pocho`.
* **Tarea:** Identificar y solucionar los errores que impiden que el pod arranque correctamente.

---

## Estructura de entrega sugerida
Se recomienda organizar los archivos de la siguiente manera:
- `/k8s`: Carpeta con todos los ficheros `.yaml`.
- `/screenshots`: Capturas de pantalla de la consola de GCP.
- `README.md`: Este archivo con las conclusiones o notas de los equipos.