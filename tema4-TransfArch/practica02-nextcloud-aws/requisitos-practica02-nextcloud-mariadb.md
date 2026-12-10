# Práctica 02. Despliegue de Nextcloud sobre AWS EC2

## Resultado de aprendizaje

Administra servidores de transferencia de archivos, evaluando y aplicando criterios de configuración que garanticen la disponibilidad del servicio.

---

# Criterios de evaluación

- a) Se han instalado y configurado servidores de transferencia de archivos.
- b) Se han creado usuarios y grupos para el acceso remoto al servidor.
- f) Se han configurado y utilizado servicios de transferencia de archivos integrados en servidores web.
- g) Se ha elaborado documentación relativa a la configuración y administración del servicio de transferencia de archivos.
- h) Se han utilizado tecnologías de virtualización en el despliegue de servidores de transferencia de archivos en la nube y en contenedores.

---

# Introducción

Las soluciones actuales de almacenamiento y transferencia de archivos han evolucionado desde los servidores FTP tradicionales hacia plataformas web que permiten sincronización, compartición y gestión centralizada de usuarios.

En esta práctica se desplegará una instancia completa de:

```text
Nextcloud
```

utilizando:

```text
AWS Academy
Docker
Docker Compose
MariaDB
```

Cada alumno administrará su propio servidor, desplegado sobre una instancia EC2.

---

# Objetivos

- Usar una instancia EC2 para alojar Nextcloud.
- Instalar Docker y Docker Compose.
- Desplegar Nextcloud mediante Docker Compose.
- Administrar usuarios y permisos.
- Compartir archivos mediante interfaz web.
- Comprender las ventajas de los servicios web de transferencia de archivos.

---

# Arquitectura objetivo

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
![Aplicación](docs/arquitectura-practica02.png)
---

# TAREA 1. Crear la infraestructura

## Paso 1. Iniciar AWS Academy

Acceder al laboratorio.

## Paso 2. Instancia EC2 (se puede reutilizar la de la práctica 01)

Configuración recomendada:

```text
Ubuntu Server

t2.micro
```

## Paso 3. Obtener IP pública

### Captura obligatoria

```text
capturas/01-ec2-creada.png
```
![Aplicación](capturas/01-ec2-creada.png)
---

# TAREA 2. Acceso al servidor

## Paso 1. Conexión SSH

```bash
ssh -i vockey.pem ubuntu@IP_PUBLICA
```

## Paso 2. Verificar sistema

```bash
hostname
uname -a
```

### Captura obligatoria

```text
capturas/02-ssh-ec2.png
```
![Aplicación](capturas/02-ssh-ec2.png)
---

# TAREA 3. Instalar Docker

```bash
curl -fsSL https://get.docker.com | sh
```

Verificar:

```bash
docker --version
```

### Captura obligatoria

```text
capturas/03-docker-instalado.png
```
![Aplicación](capturas/03-docker-instalado.png)

---

# TAREA 4. Instalar Docker Compose

Verificar:

```bash
docker compose version
```

### Captura obligatoria

```text
capturas/04-compose-instalado.png
```

![Aplicación](capturas/04-compose-instalado.png)
---

# TAREA 5. Crear el proyecto Nextcloud

## Paso 1. Crear directorio

```bash
mkdir nextcloud
cd nextcloud
```

## Paso 2. Crear docker-compose.yml

Investigar los contenedores necesarios para desplegar:

```text
Nextcloud
MariaDB
```

### Captura obligatoria

```text
capturas/05-compose-nextcloud.png
```
![Aplicación](capturas/05-compose-nextcloud.png)

Nos podemos traer el archivo yml con sftp y luego
```text 
get /home/ubuntu/nextcloud/docker-compose.yml docker-compose.yml
```
---
# TAREA 6. Configuración del Security Group para Nextcloud

## Objetivo

Permitir que la aplicación Nextcloud sea accesible desde Internet.

Actualmente la instancia EC2 únicamente permite conexiones SSH.

Para acceder mediante navegador es necesario habilitar:

```text
HTTP  (80)

HTTPS (443)
```

---

## Paso 1. Acceder a AWS

Abrir:

```text
AWS Console
```

---

## Paso 2. Ir al servicio EC2

Seleccionar:

```text
EC2
```

---

## Paso 3. Seleccionar la instancia

Elegir la instancia utilizada para la práctica.

---

## Paso 4. Abrir Security Group

Acceder a:

```text
Security
↓
Security Groups
```

---

## Paso 5. Editar reglas de entrada

Seleccionar:

```text
Edit inbound rules
```

---

## Paso 6. Añadir HTTP

Configurar:

```text
Tipo:
HTTP

Protocolo:
TCP

Puerto:
80

Origen:
0.0.0.0/0
```

---

## Paso 7. Añadir HTTPS

Configurar:

```text
Tipo:
HTTPS

Protocolo:
TCP

Puerto:
443

Origen:
0.0.0.0/0
```

---

## Resultado esperado

Las reglas de entrada deberán incluir:

```text
SSH     TCP     22     0.0.0.0/0

HTTP    TCP     80     0.0.0.0/0

HTTPS   TCP     443    0.0.0.0/0
```

---

## Paso 8. Guardar cambios

Seleccionar:

```text
Save rules
```

---
 
 


# TAREA 7. Desplegar la plataforma

## Paso 1. Construir servicios

```bash
sudo docker compose up -d
```

## Paso 2. Verificar contenedores

```bash
docker compose ps
```

### Captura obligatoria

```text
capturas/06-deploy-nextcloud.png
```
[Aplicación](capturas/06-deploy-nextcloud.png)
---

# TAREA 8. Configurar acceso web

## Paso 1. Abrir navegador (recuerda que es http no https)

```text
http://IP_PUBLICA
```

## Paso 2. Crear usuario administrador

Configurar la instalación inicial.

### Captura obligatoria

```text
capturas/07-instalacion-nextcloud.png
```
![Aplicación](capturas/07-instalacion-nextcloud.png)

---

# TAREA 9. Crear usuarios

## Paso 1. Acceder a Cuentas (Usuarios)

Hacer clic en el icono del perfil de administrador (esquina superior derecha) y seleccionar **Cuentas**.

## Paso 2. Crear grupo

En el menú lateral izquierdo, pulsar en **+** junto a **Grupos** e introducir el nombre:

```text
alumnos
```

## Paso 2. Crear usuarios
Pulsar en el botón + Cuenta nueva, crear al menos dos cuentas de usuario (por ejemplo, tunombre1 y tunombre2) y asignarlas al grupo alumnos en el desplegable de Grupos.
 

### Captura obligatoria

```text
capturas/08-usuarios.png
```
![Aplicación](capturas/08-usuarios.png)
---
# TAREA 10. Gestionar archivos

## Paso 1. Acceder a Archivos

Hacer clic en el icono de carpeta **Archivos** en la barra superior izquierda de Nextcloud.

## Paso 2. Crear estructura de carpetas

En el menú lateral izquierdo, asegurarse de estar en **Todos los archivos** (o **Archivos personales**), pulsar en el botón **+ Nuevo** (parte superior) y seleccionar **Nueva carpeta** para crear las siguientes carpetas:

```text
Documentacion
Practica02
Backups
```

## Paso 2. Subir archivos
Entrar en cada una de las carpetas creadas (por ejemplo, Practica02), pulsar en + Nuevo > Subir archivo (o arrastrar los ficheros directamente desde el equipo al navegador) y subir al menos un archivo de prueba.

### Captura obligatoria

```text
capturas/09-ficheros.png
```
![Aplicación](capturas/09-ficheros.png)
---

# TAREA 11. Compartir información

## Paso 1. Compartir con usuario interno

## Paso 2. Compartir mediante enlace público

### Captura obligatoria

```text
capturas/10-compartir.png
```
![Aplicación](capturas/10-compartir.png)
---

# TAREA 12. Analizar la plataforma

Responder:

- ¿Qué ventajas presenta Nextcloud frente a FTP?
- ¿Qué ventajas presenta frente a SFTP?
- ¿Qué aporta el acceso web?
- ¿Qué ventajas aporta la gestión de usuarios?

---

# TAREA 13. Documentación final

El README deberá incluir:

```text
Infraestructura desplegada.
Docker Compose utilizado.
Configuración realizada.
Usuarios creados.
Gestión de archivos.
Compartición.
Conclusiones.
```

---

# Estructura mínima obligatoria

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
