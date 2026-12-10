<!--
  ANTES DE ENTREGAR: busca "RELLENAR" (Ctrl+F, o `grep -n RELLENAR README.md`).
  Sustituye cada [[RELLENAR: ...]] por tu dato real y borra este comentario.
-->

# Práctica 02. Despliegue de Nextcloud sobre AWS EC2

**Tema 4 — Prácticas de despliegue**
**Resultado de aprendizaje:** Administra servidores de transferencia de archivos, evaluando y aplicando criterios de configuración que garanticen la disponibilidad del servicio.

---

## 1. Datos del alumno

| Campo | Valor |
| :--- | :--- |
| Nombre y apellidos | Jean Franco Juarez Lozano |
| Usuario de GitHub | AgenteJFJL |
| IP pública de la EC2 durante las pruebas | `100.48.14.56` |
| Fecha de realización | 10/12/2026 |
| URL de acceso a Nextcloud | `http://100.48.14.56` |

---

## 2. Arquitectura

```text
Internet
   │
 Navegador
   │
   ▼
AWS EC2
   │
Docker Compose
│
├── Nextcloud
└── MariaDB
```

![Arquitectura](docs/arquitectura-practica02.jpg)

---

## 3. Infraestructura desplegada

Se reutilizó la instancia EC2 de la práctica 01 (el mismo laboratorio de AWS Academy, sin reiniciarlo, por lo que la IP pública no cambió).

| Parámetro | Valor |
| :--- | :--- |
| Entorno | AWS Academy — Learner Lab |
| Región | us-east-1 (N. Virginia) |
| Nombre (`Name`) | `tema4-pract01-ec2-ftp-agentejfjl` |
| ID de instancia | `i-000b91bc0baedc0b6` |
| Hostname | `ftp-agentejfjl` |
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Tipo de instancia | `t3a.medium` |
| IPv4 pública | `100.48.14.56` |
| Security Group | `pract01_ftp_agentejfjl` |

![EC2](capturas/01-ec2-creada.png)

### Acceso por SSH

```bash
ssh -i p1ftp.pem ubuntu@100.48.14.56
hostname
uname -a
```

La clave `p1ftp.pem` se guarda fuera del repositorio.

![SSH](capturas/02-ssh-ec2.png)

### Security Group

Para acceder a Nextcloud desde el navegador se añadieron al Security Group las reglas de entrada de HTTP y HTTPS. Se mantuvieron las de la práctica 01.

| Tipo | Protocolo | Puerto | Origen | Propósito |
| :--- | :--- | :--- | :--- | :--- |
| SSH | TCP | 22 | `0.0.0.0/0` | Administración remota |
| HTTP | TCP | 80 | `0.0.0.0/0` | Acceso web a Nextcloud |
| HTTPS | TCP | 443 | `0.0.0.0/0` | Acceso web cifrado (reservado; en esta práctica se usa HTTP) |
| TCP personalizado | TCP | 21 | `0.0.0.0/0` | FTP (práctica 01) |
| TCP personalizado | TCP | 40000-40100 | `0.0.0.0/0` | FTP pasivo (práctica 01) |

---

## 4. Instalación de Docker y Docker Compose

```bash
curl -fsSL https://get.docker.com | sh
docker --version
sudo usermod -aG docker ubuntu     # para usar docker sin sudo (requiere volver a conectar)
docker compose version
```

El script oficial de Docker instala el motor y el plugin de Compose.

![Docker instalado](capturas/03-docker-instalado.png)

![Compose instalado](capturas/04-compose-instalado.png)

---

## 5. Docker Compose utilizado

Proyecto en `/home/ubuntu/nextcloud` de la EC2. El fichero completo (descargado por SFTP) está en [`docker-compose.yml`](docker-compose.yml).


```yaml
services:
  db:
    image: mariadb:10.11
    restart: always
    command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW
    volumes:
      - db_data:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=RootLab_agentejfjl_2026
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_PASSWORD=NcLab_agentejfjl_2026

  app:
    image: nextcloud:latest
    restart: always
    depends_on:
      - db
    ports:
      - "80:80"
    volumes:
      - nextcloud_data:/var/www/html
    environment:
      - MYSQL_HOST=db
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_PASSWORD=NcLab_agentejfjl_2026

volumes:
  db_data:
  nextcloud_data:
```

(Las contraseñas reales están en `docker-compose.yml`; aquí se omiten.)

| Elemento | Explicación |
| :--- | :--- |
| `db` (MariaDB 10.11) | Base de datos relacional donde Nextcloud guarda usuarios, grupos, metadatos de ficheros y comparticiones. |
| `app` (Nextcloud) | Aplicación web (Apache + PHP) con la interfaz y la lógica de la plataforma. |
| `MYSQL_*` | Crean la base `nextcloud` y su usuario en MariaDB, y permiten a Nextcloud conectarse a ella (`MYSQL_HOST=db`: el nombre del servicio es la dirección dentro de la red de Compose). |
| `ports: "80:80"` | Publica el puerto 80 del contenedor en el 80 de la EC2, el que se abre en el Security Group. |
| `volumes` | `db_data` y `nextcloud_data` son volúmenes persistentes: los datos sobreviven a recrear los contenedores. |
| `depends_on` | Arranca primero la base de datos. |
| `restart: always` | Los contenedores se reinician solos tras un reinicio de la instancia. |

![Compose de Nextcloud](capturas/05-compose-nextcloud.png)

---

## 6. Despliegue de la plataforma

```bash
cd ~/nextcloud
sudo docker compose up -d
docker compose ps
```

Resultado: los servicios `db` y `app` quedan en ejecución.

![Despliegue](capturas/06-deploy-nextcloud.png)

---

## 7. Configuración realizada

1. **Acceso web:** se abrió `http://100.48.14.56` (HTTP, no HTTPS) y se completó la instalación inicial de Nextcloud.
2. **Administrador:** se creó el usuario `admin_agentejfjl`. La conexión a la base de datos MariaDB llegó preconfigurada por las variables de entorno del Compose.
3. **Grupo y usuarios:** se creó el grupo `alumnos` y dos cuentas (ver apartado 8).

![Instalación](capturas/07-instalacion-nextcloud.png)

---

## 8. Usuarios creados

| Usuario | Rol | Grupo |
| :--- | :--- | :--- |
| `admin_agentejfjl` | Administrador de Nextcloud | `admin` |
| `Chachi` | Usuario | `alumnos` |
| `Carlos` | Usuario | `alumnos` |

El grupo `alumnos` permite gestionar permisos de varios usuarios a la vez.

![Usuarios](capturas/08-usuarios.png)

---

## 9. Gestión de archivos

Se crearon tres carpetas en el espacio del administrador y se subió a cada una el fichero de prueba `mensaje.txt` (el mismo en todas):

| Carpeta | Contenido |
| :--- | :--- |
| `Documentacion` | `mensaje.txt` |
| `Practica02` | `mensaje.txt` |
| `Backups` | `mensaje.txt` |

![Ficheros](capturas/09-ficheros.png)

---

## 10. Compartición

Se probaron las dos formas de compartir que ofrece Nextcloud:

1. **Con un usuario interno:** se compartió [[RELLENAR: carpeta o fichero compartido, p. ej. la carpeta `Practica02`]] con el usuario **`Carlos`** con permiso de **edición**, de modo que puede ver y modificar el contenido.
2. **Mediante enlace público:** se generó un vínculo para compartir [[RELLENAR: qué se compartió por enlace y opciones: solo lectura / con contraseña / con caducidad, o "sin restricciones adicionales"]]. Cualquier persona con el enlace accede sin tener cuenta, dentro de los permisos configurados.

![Compartir](capturas/10-compartir.png)

---

## 11. Resumen de criterios de evaluación

| Criterio | Cómo se cumple | Dónde |
| :--- | :--- | :--- |
| a) Instalación y configuración de servidores de transferencia | Nextcloud + MariaDB desplegados y configurados con Docker Compose | Apartados 5, 6 y 7 |
| b) Usuarios y grupos para el acceso remoto | Administrador, grupo `alumnos` y usuarios `Chachi` y `Carlos` | Apartado 8 |
| f) Servicios de transferencia integrados en servidores web | Gestión, subida y compartición de ficheros por interfaz web | Apartados 9 y 10 |
| g) Documentación | Este README y las capturas | Todo el documento |
| h) Virtualización en la nube y en contenedores | Instancia EC2 en AWS y contenedores Docker | Apartados 3 a 6 |

---

## 12. Análisis de la plataforma

**¿Qué ventajas presenta Nextcloud frente a FTP?**
- Interfaz web: no hace falta instalar ningún cliente FTP ni configurar modos activo/pasivo ni rangos de puertos; basta un navegador y los puertos 80/443.
- Gestión de usuarios y grupos propia de la plataforma, con permisos por carpeta, en lugar de usuarios del sistema operativo.
- Compartición con usuarios internos y por enlace público, con permisos (lectura/edición), contraseña y caducidad.
- Funciones que FTP no tiene: papelera, versiones de ficheros, actividad, sincronización con clientes de escritorio y móvil, y aplicaciones adicionales.
- Mejor posibilidad de proteger el tráfico: se puede servir por HTTPS, mientras que FTP clásico envía credenciales y datos en claro. Cabe señalar que en esta práctica se usó HTTP, por lo que el tráfico tampoco fue cifrado; en producción habría que añadir HTTPS.

**¿Qué ventajas presenta frente a SFTP?**
- SFTP es seguro en el transporte, pero es solo transferencia: no ofrece interfaz web, compartición por enlace, edición colaborativa ni gestión de permisos granular por usuario final.
- Nextcloud permite que usuarios no técnicos compartan ficheros sin cuentas en el sistema operativo ni claves SSH.
- A cambio, SFTP expone menos superficie de ataque (solo SSH) y es más sencillo de asegurar por defecto; Nextcloud necesita HTTPS, actualizaciones y una base de datos que mantener.

**¿Qué aporta el acceso web?**
- Acceso desde cualquier dispositivo con navegador, sin instalar software y sin depender del sistema operativo del cliente.
- Una experiencia común para subir, descargar, organizar y compartir ficheros.
- En esta práctica quedó demostrado: cuando el PC del instituto bloqueó el acceso HTTP, el servicio se pudo seguir usando desde el navegador del móvil. Como contrapartida, el acceso web depende de los filtros de la red desde la que se accede.

**¿Qué ventajas aporta la gestión de usuarios?**
- Cada persona trabaja con su propia cuenta y su propio espacio, de modo que se puede aplicar el principio de mínimo privilegio.
- Los grupos (`alumnos`) permiten asignar permisos o compartir con varios usuarios de una vez.
- Se pueden compartir recursos con permisos distintos por usuario (por ejemplo, edición para `Carlos`) y revocarlos cuando se quiera.
- Se puede auditar quién accede y qué hace, y establecer cuotas de almacenamiento.

---

## 13. Conclusiones e incidencias

### Conclusiones

Con esta práctica he desplegado una plataforma de transferencia y compartición de ficheros completa (Nextcloud con MariaDB) en una instancia EC2 usando solo un fichero `docker-compose.yml`. Docker Compose hace el despliegue reproducible: dos contenedores, una red interna, volúmenes persistentes y un único puerto publicado. Frente a FTP y SFTP, Nextcloud aporta interfaz web, gestión de usuarios y grupos y compartición con permisos y enlaces públicos, a costa de mantener más componentes y de necesitar HTTPS en producción, ya que en esta práctica el acceso fue por HTTP sin cifrar.

### Incidencias y soluciones

| Incidencia | Causa | Solución |
| :--- | :--- | :--- |
| Al entrar a `http://100.48.14.56` desde el PC del instituto, el acceso fue bloqueado | Filtrado de la red del centro, que impide acceder por HTTP a esa dirección (el servicio y el Security Group estaban correctos, ya que respondía desde otra red) | Realicé las últimas tareas desde el móvil, usando su navegador. Las capturas [[RELLENAR: números de las capturas hechas desde el móvil, p. ej. 08 a 10]] son del móvil |

---

## 14. Estructura del repositorio

```text
practica02-nextcloud-aws/
│
├── README.md
├── requisitos-practica02-nextcloud-mariadb.md
├── docker-compose.yml
│
├── docs/
│   └── arquitectura-practica02.jpg
│
└── capturas/
    ├── 01-ec2-creada.png
    ├── 02-ssh-ec2.png
    ├── 03-docker-instalado.png
    ├── 04-compose-instalado.png
    ├── 05-compose-nextcloud.png
    ├── 06-deploy-nextcloud.png
    ├── 07-instalacion-nextcloud.png
    ├── 08-usuarios.png
    ├── 09-ficheros.png
    └── 10-compartir.png
```

> La clave `p1ftp.pem` **no** se incluye en el repositorio.
