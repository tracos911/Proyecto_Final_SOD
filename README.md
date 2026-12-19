# Proyecto final del grupo 07
## Objetivo
Nuestro objetivo es montar 2 maquinas virtuales(VM) con Linux en Virtualbox, configurarlas, mostrar en Dockerhub una imagen propia, desplegarla en Kubernetes y contar lo que se realizo en este sitio 
## Integrantes y lo que hizo
| Integrantes | Parte del proyecto |
|---|---|
| Jeffrey Florez prado | repertorio y cordinacion |
| Jean Paul López Bolaños | Configuración de las dos VM (usuarios y grupo, sudo y permisos, firewall, llave SSH, actualización y scripts), y en el Sprint 3 el Dockerfile, el contenedor, la publicación en Docker Hub |
| Carlos Valencia | --- |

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
- Jeffrey Florez Prado

- Jean Paul López Bolaños
En este proyecto aprendí a configurar y administrar dos sistemas Linux distintos, Ubuntu y Rocky, y a ver que cada uno tiene sus propios comandos y sus propios problemas. Los errores más frecuentes fueron de escritura y de configuración, como el choque entre Docker y el firewall de Rocky, y la falta de memoria al arrancar Minikube. Resolverlos me enseñó a leer los mensajes de error antes de repetir un comando. También entendí cómo una imagen de Docker se construye, se publica en Docker Hub y se despliega en Kubernetes, y por qué Kubernetes recrea un pod cuando se borra. Trabajar en equipo con commits y capturas en el repositorio me ayudó a documentar cada paso.


- Carlos Valencia
  
## Uso de inteligencia artificial
Se uso Claude como IA para la ayuda de investigacion y para saber las formas de escribir en github.
## Repositorio 
https://github.com/tracos911/Proyecto_Final_SOD/tree/main
