## Servicios - 2

## Usuarios y grupo del linux
| nombre | usuario | grupo |
|---|---|---|
| Jeffrey florez prado | jeffrey | proyecto |
| Jean Paul López Bolaños | jeanpaul | proyecto |
| Carlos Valencia | carlos | proyecto |

## Comandos usados
Ubuntu

```cd ~```

```echo "YD07-J538" > codigo_sprint2.txt```

```cat codigo_sprint2.txt```

```date```

Grupo y usuarios

```sudo groupadd proyecto```

```sudo adduser jeanpaul```

```sudo adduser jeffrey```

```sudo adduser carlos```

```sudo adduser externo```

Agregar los integrantes al grupo

```sudo usermod -aG proyecto jeanpaul```

```sudo usermod -aG proyecto jeffrey```

```sudo usermod -aG proyecto carlos```

Carpeta compartida

```sudo mkdir -p /srv/proyecto```

```sudo chown root:proyecto /srv/proyecto```

```sudo chmod 2770 /srv/proyecto```

Evidencia

```id jeanpaul; id jeffrey; id carlos```

```getent group proyecto```

```ls -ld /srv/proyecto```

```date```

Acceso permitido y negado

```su - jeanpaul```

```touch /srv/proyecto/prueba.txt```

```ls /srv/proyecto```

```exit```

```su - externo```

```ls /srv/proyecto```

```exit```

```date```

Rocky Linux

```cd ~```

```echo "YD07-J538" > codigo_sprint2.txt```

```cat codigo_sprint2.txt```

```date```

Grupo y usuarios

```sudo groupadd proyecto```

```sudo useradd -m jeanpaul```

```sudo passwd jeanpaul```

```sudo useradd -m jeffrey```

```sudo passwd jeffrey```

```sudo useradd -m carlos```

```sudo passwd carlos```

```sudo useradd -m externo```

```sudo passwd externo```

Agregar los integrantes al grupo

```sudo usermod -aG proyecto jeanpaul```

```sudo usermod -aG proyecto jeffrey```

```sudo usermod -aG proyecto carlos```

Carpeta compartida

```sudo mkdir -p /srv/proyecto```

```sudo chown root:proyecto /srv/proyecto```

```sudo chmod 2770 /srv/proyecto```

Evidencia

```id jeanpaul; id jeffrey; id carlos```

```getent group proyecto```

```ls -ld /srv/proyecto```

```date```

Acceso permitido y negado

```su - jeanpaul```

```touch /srv/proyecto/prueba.txt```

```ls /srv/proyecto```

```exit```

```su - externo```

```ls /srv/proyecto```

```exit```

```date```

## Captura de pantalla 11


id, getent y ls -ld, y después un touch dentro de /srv/proyecto que funciona con un usuario del grupo y falla con otro que no lo es

## Ubuntu
codigo_1
<img width="1759" height="942" alt="codigo" src="https://github.com/user-attachments/assets/e2a2dda2-c1ba-446c-8be8-30b5cba4ba6d" />
id_1
<img width="1759" height="943" alt="id" src="https://github.com/user-attachments/assets/af30b5f1-28e9-407a-9fd2-8238a9eb33e8" />
getent_1
<img width="1759" height="939" alt="getent" src="https://github.com/user-attachments/assets/a32afb24-32df-495e-849b-08e6778a44fa" />
ls-ld_1
<img width="1759" height="940" alt="ls-ld" src="https://github.com/user-attachments/assets/60afd3cc-4a5a-4a08-aed2-d2fee060f2e9" />
acceso-permitido
<img width="1759" height="937" alt="acceso-permitido" src="https://github.com/user-attachments/assets/41ace13f-a6fa-4253-b386-79fcc702b05e" />
acceso-negado
<img width="1759" height="948" alt="acceso-negado" src="https://github.com/user-attachments/assets/feed075c-6980-4f7b-89a9-8e26f351ec64" />
## Rocky
rocky-codigo
<img width="1759" height="942" alt="g7@g07-consola" src="https://github.com/user-attachments/assets/bbf88529-dcc1-489d-8760-601624bfcbf3" />
rocky-usuarios
<img width="1759" height="939" alt="id-getent-ls" src="https://github.com/user-attachments/assets/ca2f1c54-c4fd-4472-b524-b2341d4239dd" />
rocky-acceso
<img width="1759" height="939" alt="acceso" src="https://github.com/user-attachments/assets/ff1a3ecd-6fd1-41bb-afa8-afc4e6929277" />


 
## Sudo y permisos
## Captura de pantalla 12
## Ubuntu
ubuntu-sudo-grupo
<img width="1759" height="939" alt="ubuntu-sudo-grupo" src="https://github.com/user-attachments/assets/8d6e3ae5-b9f2-4e18-8b2e-a589d0b88f3c" />
ubuntu-sudo
<img width="1759" height="941" alt="ubuntu-sudo" src="https://github.com/user-attachments/assets/4ac55875-04e9-4146-9389-d5d621cff0ce" />
ubuntu-permisos-archivo
<img width="1759" height="943" alt="permisos de Ubuntu" src="https://github.com/user-attachments/assets/446fab51-0924-4653-aa5d-5312c84649ef" />
ubuntu-permisos
<img width="1759" height="945" alt="ubuntu-permisos" src="https://github.com/user-attachments/assets/4fda065f-ca58-4be9-830b-b454589e0e54" />

## Rocky
rocky-sudo-grupo
<img width="1759" height="945" alt="rocky-sudo-grupo" src="https://github.com/user-attachments/assets/d49f2e77-acb2-40b5-a69e-67037d1a6fe3" />
rocky-sudo
<img width="1759" height="942" alt="rocky-sudo" src="https://github.com/user-attachments/assets/60be58b3-77bb-458a-adb4-93645b6326a2" />
rocky-permisos-archivo
<img width="1756" height="939" alt="rocky-permisos-archivo" src="https://github.com/user-attachments/assets/bfc12766-1df3-4027-9e2f-2152bcbf993b" />
rocky-permisos
<img width="1759" height="942" alt="rocky-permisos" src="https://github.com/user-attachments/assets/6eb891fd-b08a-4cd7-9e22-f0532ed14d97" />

## Firewall

## Captura de pantalla 13
## Ubuntu
ubuntu-firewall
<img width="1759" height="941" alt="ubuntu-firewall" src="https://github.com/user-attachments/assets/ef59a7a1-fefd-4be2-bc8d-379e32a3ebb2" />

## Rocky
rocky-firewall
<img width="1759" height="943" alt="rocky-firewall" src="https://github.com/user-attachments/assets/81f465c3-d47e-412e-b37c-dbdffa220639" />

## llave SSH y actualización

## Captura de pantalla 14
## Ubuntu
<img width="1759" height="943" alt="sudo apt update" src="https://github.com/user-attachments/assets/d825bbf3-2f87-4f1d-8e30-2b4211c14a25" />

## Rocky
rocky-ssh
<img width="1759" height="940" alt="rocky-ssh" src="https://github.com/user-attachments/assets/7a468c69-7167-4f60-9e11-db1ebcbb7c0c" />
rocky-update
<img width="1759" height="937" alt="rocky-update" src="https://github.com/user-attachments/assets/cf138cbd-0ac3-41f0-b050-97b923296ea2" />

## Script grafico

## Captura de pantalla 15
## Ubuntu
ubuntu-script-grafico
<img width="1759" height="941" alt="ubuntu-script-grafico" src="https://github.com/user-attachments/assets/f0517043-847e-4065-a55f-3918a6a230f0" />

## Captura de pantalla 16
## Rocky
## Script de consola
Script de consola
<img width="1759" height="938" alt="Captura de pantalla 2026-12-11 234852" src="https://github.com/user-attachments/assets/3cdb2ce3-600d-4c9d-9522-92d044434788" />

## Procesos
## Captura de pantalla 17
## Ubuntu
ubuntu-procesos
<img width="1759" height="940" alt="ubuntu-procesos" src="https://github.com/user-attachments/assets/c63594cc-edd1-4dac-bf09-aff02af19ca7" />

## Rocky
rocky-procesos
<img width="1759" height="943" alt="rocky-procesos" src="https://github.com/user-attachments/assets/fc923718-84e6-4c60-8c2d-84a0ed1d293f" />

## Docker Engine
## Captura de pantalla 18
## Ubuntu
ubuntu-docker
<img width="1759" height="943" alt="ubuntu-docker" src="https://github.com/user-attachments/assets/98e8bdb6-75b7-4ee4-a65a-48b765162451" />

## Rocky
rocky-docker
<img width="1758" height="944" alt="rocky-docker" src="https://github.com/user-attachments/assets/17d64d9d-3d27-4222-8fac-d7813f8ee2ac" />

## Scripts 
Los dos scripts están en la carpeta scripts/ del repositorio. En la página va un enlace a cada uno, una captura del script ejecutándose (desde el ícono en el caso del gráfico) y, en el de consola, un caso que funciona y uno que falla con su código de salida.

## Video del sprint 2(4 minutos)

https://youtu.be/8EUEPfiuu1k

## lo que realizo cada integrante
| Integrantes | Que hizo | Commits |
|---|---|---|
| Jeffrey florez prado | Creo las pagina del sprint 2 | 11 |
| Jean Paul López Bolaños | Hice el código YD07-J538, usuarios y grupo, sudo y permisos, SSH, actualización y firewall (Rocky), más el script gráfico en Ubuntu y el de consola en Rocky. Faltan procesos, Docker, el video y subir todo a GitHub. | 20 |
| Carlos Valencia | Configuración y ejecución de los entornos en Rocky y Ubuntu, validación de permisos de usuario con sudo y pruebas de los comandos| 9 |

