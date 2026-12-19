# Proyecto final del grupo 07
## Objetivo
Nuestro objetivo es montar 2 maquinas virtuales(VM) con Linux en Virtualbox, configurarlas, mostrar en Dockerhub una imagen propia, desplegarla en Kubernetes y contar lo que se realizo en este sitio 
## Integrantes y lo que hizo
| Integrantes | Parte del proyecto |
|---|---|
| Jeffrey Florez prado | creacion de repertorio y cordinacion |
| Jean Paul López Bolaños | Configuración de las dos VM (usuarios y grupo, sudo y permisos, firewall, llave SSH, actualización y scripts), y en el Sprint 3 el Dockerfile, el contenedor, la publicación en Docker Hub |
| Carlos Valencia | Instaló Minikube, creó el Deployment con 2 réplicas de la imagen de Docker Hub, la escaló a 4 y comprobó que al borrar un pod se recrea solo. |

## Distribuciones del grupo
| VM grafica | VM de consola | Imagen base de Dockerfile |
|---|---|---|
| Xubuntu | Rocky Linux | Alpine |

La versión escogida y su verificacion esta en la [ficha de version](https://github.com/tracos911/Proyecto_Final_SOD/blob/main/plan/ficha-version.md) y el reparto esta en el [plan de trabajo](https://github.com/tracos911/Proyecto_Final_SOD/blob/main/plan/plan-de-trabajo.md)
## Paginas del proyecto
- [Sprint 1 - Montaje](https://github.com/tracos911/Proyecto_Final_SOD/blob/main/sprint%201.md)
- [Sprint 2 - Servicios](https://github.com/tracos911/Proyecto_Final_SOD/blob/main/sprint%202/README.md)
- [Sprint 3 - Montaje](https://github.com/tracos911/Proyecto_Final_SOD/blob/main/sprint%203.md)

## Conclusion
- ## Jeffrey Florez Prado
En este proyecto me encargué del repositorio, la coordinación del grupo y la construcción de la página del sitio. Aprendí a organizar un proyecto en GitHub con carpetas por sprint y a documentar cada punto con comandos, capturas y una explicación breve de lo que muestran. También vi la importancia de los commits con mensajes claros, porque dejan un registro de quién hizo cada parte. La mayor dificultad fue coordinar los tiempos del grupo y reunir las capturas de las dos máquinas virtuales antes de cada cierre. Este trabajo me ayudó a entender que documentar es parte del trabajo técnico y no un paso aparte.

## Jean Paul López Bolaños
En este proyecto aprendí a configurar y administrar dos sistemas Linux distintos, Ubuntu y Rocky, y a ver que cada uno tiene sus propios comandos y sus propios problemas. Los errores más frecuentes fueron de escritura y de configuración, como el choque entre Docker y el firewall de Rocky, y la falta de memoria al arrancar Minikube. Resolverlos me enseñó a leer los mensajes de error antes de repetir un comando. También entendí cómo una imagen de Docker se construye, se publica en Docker Hub y se despliega en Kubernetes, y por qué Kubernetes recrea un pod cuando se borra. Trabajar en equipo con commits y capturas en el repositorio me ayudó a documentar cada paso.

## Carlos Valencia
En este proyecto me encargué de la parte de Kubernetes. Instalé Minikube, creé un Deployment con dos réplicas de la imagen publicada en Docker Hub, la escalé a cuatro réplicas y comprobé que, al borrar un pod, el ReplicaSet crea otro para mantener el número pedido. La dificultad principal fue la memoria de la máquina virtual, porque Minikube necesita bastantes recursos para arrancar y se congelaba. Aprendí que Kubernetes mantiene el estado deseado por sí mismo y cómo se entra a un pod para comprobar las herramientas de la imagen. Esta parte me mostró cómo se pasa de un contenedor suelto a un servicio que se recrea solo.

## Uso de inteligencia artificial
Se uso Claude como IA para la ayuda de investigacion y para saber las formas de escribir en github.
## Repositorio 
https://github.com/tracos911/Proyecto_Final_SOD/tree/main
