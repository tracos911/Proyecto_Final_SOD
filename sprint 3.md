## Sprint - Cierre

## 1.Dockerfile
Partimos de la imagen base asignada al grupo 07, Alpine. Con su gestor de paquetes (apk) instalamos git, curl, un editor y un compilador, y creamos un usuario sin permisos de administrador. Cada instrucción lleva un comentario.(Editar breve explicacion)
Comandos

## Captura de pantalla 19
 el Dockerfile abierto en el repositorio

 ## Captura de pantalla 20
 docker build terminando bien y docker images mostrando g07-alpine, con prompt y fecha

## 2.Contenedor
Ejecutamos un contenedor interactivo con la imagen y mostramos cada comando: run, ps, exec, logs, stop, rm e inspect. Para cada uno una captura y una explicación breve.(Editar breve explicacion)
| Comando | Que hace |
|---|---|
|1. |   |
|2. |   |
|3. |   |

## Capturas de los comandos
los siete comandos, con su resultado, el prompt y la fecha

## 3.Docker hub
Etiquetamos la imagen como usuario/nombre:versión, la publicamos, borramos la copia local y la bajamos de nuevo.(Editar breve explicacion)
Comandos
El README de la imagen en Docker Hub dice el nombre del grupo, la distribución base, las herramientas instaladas y el comando docker run para usarla.
## Captura de pantalla 21
el push terminado]

## Captura de pantalla 22
la página pública de la imagen en Docker Hub, con la URL a la vista

## Captura de pantalla 23
el pull después de borrar la imagen local

## Captura de pantalla 24
el README de la imagen

## 4.Kurbenetes
En la VM de consola (con 3 GB de RAM) instalamos Minikube, que trae su propio kubectl (vale escribir kubectl o minikube kubectl --), y lo arrancamos con el usuario normal, no con sudo ni como root: minikube start --driver=docker
Creamos un Deployment con 2 réplicas de nuestra imagen de Docker Hub. Como la imagen no tiene un servicio, el YAML lleva command: ["sleep", "infinity"] para que el contenedor no termine.Creamos un Deployment con 2 réplicas de nuestra imagen de Docker Hub. Como la imagen no tiene un servicio, el YAML lleva command: ["sleep", "infinity"] para que el contenedor no termine.

Comandos
## Captura de pantalla 25
kubectl get nodes con el nodo Ready

## Captura de pantalla 26
el YAML en el repositorio y kubectl get pods -o wide con 2 réplicas

## Captura de pantalla 27
git --version y whoami dentro del pod

## Captura de pantalla 28
get pods con 4 réplicas, antes y después de borrar un pod

## 5.SitioWeb

## Videos (5minutos)

## Lo que realizo cada integrante 
| Integrantes | Que hizo | Commits |
|---|---|---|
| Jeffrey florez prado | --- | --- |
| Jean Paul López Bolaños | --- | --- | 
| Carlos Valencia | --- | --- |




