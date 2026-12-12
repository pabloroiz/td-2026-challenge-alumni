# Kubernetes Challenge: Cloud Computing GKE

Práctica de la asignatura Tecnologías de Digitalización sobre Kubernetes y Google Cloud.

## Creación del clúster

Hemos creado un clúster GKE llamado `challenge-cluster` utilizando OpenTofu en la zona `us-central1-a`.

## Challenge 1: Deployment

Hemos creado el Deployment `frontend-td-app` con cuatro réplicas de nginx y comprobado que los cuatro Pods estaban funcionando.

## Challenge 2: Service

Hemos creado el Service `frontend-app-td-service` de tipo LoadBalancer en el puerto 80. Hemos comprobado que se podía acceder a nginx desde la IP pública.

## Challenge 3: ConfigMap

Hemos creado el ConfigMap `app-td-config` con la variable `PROFESOR: Juanvi` y la hemos añadido al Deployment. Hemos comprobado su valor dentro del Pod.

## Challenge 4: PVC y volúmenes

Hemos reducido el Deployment a una réplica y creado un PVC de 1Gi con acceso ReadWriteOnce.

Hemos montado el volumen en `/usr/share/nginx/html`, copiado el archivo `index.html` y comprobado que el Deployment crea un nuevo Pod al eliminar el anterior.

## Challenge 5: Troubleshooting

Hemos identificado y corregido los siguientes errores del Pod `nginx-pocho`:

- Nombre incorrecto del volumen.
- Unidades incorrectas de CPU.
- Memoria solicitada superior al límite.
- Referencia incorrecta al PVC.
- Imagen de nginx incorrecta.

Finalmente, hemos conseguido que el Pod esté en estado Running.

## Challenge 6: GitHub Actions

Hemos configurado un workflow que se ejecuta automáticamente al hacer push a la rama main.

El workflow se conecta a GKE, aplica los YAML necesarios y copia el archivo index.html. Hemos comprobado su funcionamiento modificando el HTML y viendo los cambios en la página web.

## Estructura del repositorio

- `k8s/`: archivos YAML utilizados.
- `screenshots/`: capturas de los retos.
- `.github/workflows/`: workflow de despliegue automático.
- `index.html`: página web desplegada.

## Conclusión

Con esta práctica hemos trabajado el despliegue de aplicaciones, la configuración, el almacenamiento persistente, la resolución de errores y la automatización de despliegues en Kubernetes.