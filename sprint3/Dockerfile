# Imagen base asignada al grupo 07: Alpine
FROM alpine:3.20
# Instala git, curl, un editor (nano) y un compilador (gcc) con apk
RUN apk add --no-cache git curl nano gcc musl-dev
# Crea un usuario sin permisos de administrador
RUN adduser -D estudiante
# Los comandos siguientes corren con ese usuario
USER estudiante
# Carpeta de trabajo
WORKDIR /home/estudiante
# Comando por defecto al iniciar el contenedor
CMD ["sh"]
