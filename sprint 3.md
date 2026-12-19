## Sprint - Cierre

## 1.Dockerfile
Partimos de la imagen base asignada al grupo 07, Alpine. Con su gestor de paquetes (apk) instalamos git, curl, un editor y un compilador, y creamos un usuario sin permisos de administrador. Cada instrucción lleva un comentario.
Comandos

## Captura de pantalla 19
 el Dockerfile abierto en el repositorio
 <img width="1365" height="689" alt="captura-19-dockerfile" src="https://github.com/user-attachments/assets/99bbd7ad-d9e2-4fd5-a3fd-4d46badeeb7b" />

 ## Captura de pantalla 20
 docker build terminando bien y docker images mostrando g07-alpine, con prompt y fecha
 <img width="1759" height="943" alt="captura-20-build" src="https://github.com/user-attachments/assets/76fc9fe3-966a-4e13-b4f2-da2b9bed8866" />

## 2.Contenedor
Ejecutamos un contenedor interactivo con la imagen y mostramos cada comando: run, ps, exec, logs, stop, rm e inspect. Para cada uno una captura y una explicación breve.
| Comando | Que hace |
|---|---|
|1. run | Crea e inicia el contenedor g07c a partir de la imagen, en modo interactivo y en segundo plano |
|2. ps | Lista los contenedores que están en ejecución  |
|3. exec | Ejecuta un comando dentro del contenedor activo; aquí comprueba que git quedó instalado |
|4. logs | 	Muestra lo que el contenedor imprimió, en este caso hola grupo 7 |
|5. inspect | Muestra la configuración y el estado del contenedor en detalle |
|6. stop | Detiene el contenedor |
|7. rm | Elimina el contenedor ya detenido |

## Capturas de los comandos
los siete comandos, con su resultado, el prompt y la fecha
## run
<img width="1759" height="942" alt="captura-run" src="https://github.com/user-attachments/assets/a4281ee3-24a4-4b13-a6de-58708aabd718" />

## ps
<img width="1759" height="942" alt="captura-ps" src="https://github.com/user-attachments/assets/6e91cc32-83b2-4da8-99a3-32eaea0a7df1" />

## exec
<img width="1759" height="941" alt="captura-exec" src="https://github.com/user-attachments/assets/802da987-e23d-4539-9c62-97eb072374f9" />

## logs
<img width="1759" height="944" alt="captura-logs" src="https://github.com/user-attachments/assets/120345e0-d8a9-484e-bebc-6f67a9d3aeb5" />

## inspect
<img width="1759" height="941" alt="captura-inspect" src="https://github.com/user-attachments/assets/9232a6b8-c4ba-417d-8213-9fdb7de55ebd" />

## stop
<img width="1759" height="943" alt="captura-stop" src="https://github.com/user-attachments/assets/3ce9ec8b-7ce7-4c33-9f4a-3faf229dbaa6" />

## rm
<img width="1759" height="941" alt="captura-rm" src="https://github.com/user-attachments/assets/a6916750-a531-4898-a9cb-8ba127c12f5b" />

## 3.Docker hub
Etiquetamos la imagen como usuario/nombre:versión, la publicamos, borramos la copia local y la bajamos de nuevo.
Comandos
El README de la imagen en Docker Hub dice el nombre del grupo, la distribución base, las herramientas instaladas y el comando docker run para usarla.
## Captura de pantalla 21
el push terminado
<img width="1759" height="942" alt="captura-21-push" src="https://github.com/user-attachments/assets/9a62a77b-9627-45d2-9f6f-d80aad99337b" />

## Captura de pantalla 22
la página pública de la imagen en Docker Hub, con la URL a la vista
<img width="1365" height="729" alt="captura-22-hub" src="https://github.com/user-attachments/assets/22260b5b-1b82-4131-9ffa-f096e90b7fa9" />

## Captura de pantalla 23
el pull después de borrar la imagen local
<img width="1759" height="940" alt="captura-23-pull" src="https://github.com/user-attachments/assets/bdb0808f-77ca-413c-b050-5629db30d037" />

## Captura de pantalla 24
el README de la imagen
<img width="1365" height="726" alt="captura-24-readme" src="https://github.com/user-attachments/assets/feda3a25-22bf-403f-833e-a6514763de2e" />

## 4.Kubernetes
En la VM de consola (con 3 GB de RAM) instalamos Minikube, que trae su propio kubectl (vale escribir kubectl o minikube kubectl --), y lo arrancamos con el usuario normal, no con sudo ni como root: minikube start --driver=docker
Creamos un Deployment con 2 réplicas de nuestra imagen de Docker Hub. Como la imagen no tiene un servicio, el YAML lleva command: ["sleep", "infinity"] para que el contenedor no termine.

## Comandos

minikube start --driver=docker

minikube kubectl -- get nodes

minikube kubectl -- apply -f deployment.yaml

minikube kubectl -- get pods -o wide

minikube kubectl -- exec deploy/g07-deploy -- git --version

minikube kubectl -- exec deploy/g07-deploy -- whoami

minikube kubectl -- scale deployment g07-deploy --replicas=4

minikube kubectl -- get pods

minikube kubectl -- delete pod NOMBRE_DEL_POD

minikube kubectl -- get pods

## Captura de pantalla 25
kubectl get nodes con el nodo Ready

<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/d2ae6ecf-17fa-427a-8530-bea06183c65b" />

## Captura de pantalla 26
el YAML en el repositorio y kubectl get pods -o wide con 2 réplicas

<img width="1919" height="1030" alt="image" src="https://github.com/user-attachments/assets/d6703853-b65b-4fea-90bc-93e1a33a7b9d" />

## Captura de pantalla 27
git --version y whoami dentro del pod

<img width="1919" height="1030" alt="image" src="https://github.com/user-attachments/assets/d6bb0bc2-6cad-4dbd-83c5-b32805af7039" />

## Captura de pantalla 28
get pods con 4 réplicas, antes y después de borrar un pod

<img width="1919" height="1030" alt="image" src="https://github.com/user-attachments/assets/87c9aac3-f70d-4f64-8fe7-ad04c43af00a" />

## Video del sprint 3 (5 minutos)

https://youtu.be/mb4REmql9k8

## Lo que realizo cada integrante 
| Integrantes | Que hizo | Commits |
|---|---|---|
| Jeffrey florez prado | Repositorio, coordinación y la página del sitio | 17 |
| Jean Paul López Bolaños | Configuración de las dos VM (usuarios y grupo, sudo y permisos, firewall, SSH, actualización y scripts), y en el Sprint 3 el Dockerfile, el contenedor y la publicación en Docker Hub | 15 | 
| Carlos Valencia | Kubernetes (Minikube, Deployment, escalado y recreación de pods) | 10 |




