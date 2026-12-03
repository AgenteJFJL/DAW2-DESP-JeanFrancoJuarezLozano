# Práctica 01. FTP y SFTP sobre AWS EC2

## Resultado de aprendizaje

Administra servidores de transferencia de archivos, evaluando y aplicando criterios de configuración que garanticen la disponibilidad del servicio.

---

# Criterios de evaluación

- **a)** Se han instalado y configurado servidores de transferencia de archivos.
- **b)** Se han creado usuarios y grupos para el acceso remoto al servidor.
- **c)** Se ha comprobado el acceso al servidor, tanto en modo activo como en modo pasivo.
- **d)** Se han realizado pruebas con clientes en línea de comandos y clientes en modo gráfico.
- **e)** Se ha utilizado el protocolo seguro de transferencia de archivos.
- **h)** Se han utilizado tecnologías de virtualización en el despliegue de servidores de transferencia de archivos en la nube y en contenedores.

---

# Objetivos

Al finalizar la práctica el alumnado será capaz de:

- Desplegar una instancia EC2 en AWS Academy y configurar sus reglas de tráfico (*Security Group*).
- Instalar y configurar un servidor FTP mediante VSFTPD.
- Crear usuarios y grupos para la transferencia de archivos.
- Configurar y diferenciar FTP en modo activo y modo pasivo detrás de NAT (AWS).
- Utilizar FileZilla como cliente gráfico.
- Utilizar FTP y SFTP desde línea de comandos, extrayendo ficheros de configuración del servidor remoto.
- Comparar FTP y SFTP desde el punto de vista de la seguridad.

---

# Convenciones de identificación obligatorias (Anti-copia)

Para garantizar la autoría individual de la práctica, cada estudiante deberá sustituir `<ID_ALUMNO>` por su **usuario de GitHub en minúsculas y sin guiones** (por ejemplo, si tu usuario es `jperez-daw`, usarás `jperezdaw`).

Todas las evidencias (capturas, ficheros de configuración y volcados de estado) deberán reflejar estos identificadores:

| Elemento | Formato obligatorio | Ejemplo (`jperezdaw`) |
| :--- | :--- | :--- |
| **Nombre instancia EC2 (`Name`)** | `tema4-pract01-ec2-ftp-<ID_ALUMNO>` | `tema4-pract01-ec2-ftp-jperezdaw` |
| **Hostname del servidor Ubuntu** | `ftp-<ID_ALUMNO>` | `ftp-jperezdaw` |
| **Grupo del sistema** | `grupo_<ID_ALUMNO>` | `grupo_jperezdaw` |
| **Usuario FTP / SFTP** | `ftp_<ID_ALUMNO>` | `ftp_jperezdaw` |
| **Banner VSFTPD (`ftpd_banner`)** | `Servidor FTP de <Nombre Apellidos> (<ID_ALUMNO>)` | `Servidor FTP de Juan Perez (jperezdaw)` |
| **Fichero de transferencia** | `prueba_<ID_ALUMNO>.txt` | `prueba_jperezdaw.txt` |

> **Importante:** No se evaluarán entregas en las que aparezcan identificadores genéricos o pertenecientes a otro estudiante.

---

# Arquitectura objetivo

```text
Cliente Windows
│
├── FTP (Modo Activo / Pasivo)
├── SFTP (Transferencia segura + descarga de evidencias)
├── FileZilla
└── Terminal
      │
      ▼  [AWS Security Group: TCP 22, 21, 40000-40100]
AWS EC2 Ubuntu (hostname: ftp-<ID_ALUMNO>)
│
├── VSFTPD (/etc/vsftpd.conf)
└── OpenSSH
```

![Aplicación](docs/arquitectura-practica01.jpg)

---

# TAREA 1. Crear la infraestructura y el Security Group

## Paso 1. Iniciar AWS Academy

Iniciar el laboratorio y acceder a la consola de **EC2** en AWS.

## Paso 2. Crear una instancia EC2 (que sea t3a.medium)

Necesitamos t3a.medium para la practica02

Configuración obligatoria:

```text
Name (Etiqueta): tema4-pract01-ec2-ftp-<ID_ALUMNO>
AMI: Ubuntu Server 22.04 LTS / 24.04 LTS
Tipo de instancia: t3a.medium
Par de claves (Key pair): vockey
```

## Paso 3. Configurar el Security Group (Reglas de entrada)

Dado que FTP utiliza un canal de control y un canal de datos dinámico, es imprescindible abrir los puertos necesarios en el **Security Group** asociado a la instancia:

| Tipo | Protocolo | Rango de puertos | Origen | Propósito |
| :--- | :--- | :--- | :--- | :--- |
| SSH | TCP | `22` | `0.0.0.0/0` (o tu IP) | Administración remota y SFTP |
| FTP personalizado | TCP | `21` | `0.0.0.0/0` (o tu IP) | Canal de control FTP |
| TCP personalizado | TCP | `40000 - 40100` | `0.0.0.0/0` (o tu IP) | Canal de datos FTP en modo pasivo |

## Paso 4. Obtener IP pública

Anotar la dirección **IPv4 Public IP** asignada a la instancia.

### Captura obligatoria

Donde se aprecie el nombre de la instancia (`tema4-pract01-ec2-ftp-<ID_ALUMNO>`), su estado *Running*, su IP pública y las reglas de entrada del *Security Group*:

```text
capturas/01-ec2-security-group.png
```

![Aplicación](capturas/01-ec2-security-group.png)

---

# TAREA 2. Conectarse mediante SSH y personalizar el Hostname

## Paso 1. Conexión

Desde el terminal local (en la carpeta donde esté la clave `vockey.pem`):

```bash
ssh -i vockey.pem ubuntu@IP_PUBLICA
```

## Paso 2. Configurar hostname identificativo y verificar sistema

Cambia el nombre del equipo para que quede registrado en el *prompt* de todas las capturas posteriores y en los ficheros de evidencia:

```bash
sudo hostnamectl set-hostname ftp-<ID_ALUMNO>
exec bash
hostname
uname -a
```

### Captura obligatoria

Donde se vea el nuevo prompt `ubuntu@ftp-<ID_ALUMNO>:~$` y la salida de los comandos:

```text
capturas/02-ssh-conectado.png
```

![Aplicación](capturas/02-ssh-conectado.png)

---

# TAREA 3. Instalar VSFTPD

## Paso 1. Actualizar sistema

```bash
sudo apt update
sudo apt upgrade -y
```

## Paso 2. Instalar servidor FTP

```bash
sudo apt install vsftpd -y
```

## Paso 3. Verificar servicio

```bash
sudo systemctl status vsftpd
```

---

# TAREA 4. Crear usuarios y grupos FTP personalizados

## Paso 1. Crear grupo

```bash
sudo groupadd grupo_<ID_ALUMNO>
```

## Paso 2. Crear usuario

```bash
sudo adduser ftp_<ID_ALUMNO>
```

*(Asigna una contraseña segura y completa en "Full Name" tu nombre y apellidos reales).*

## Paso 3. Asociar al grupo

```bash
sudo usermod -aG grupo_<ID_ALUMNO> ftp_<ID_ALUMNO>
```

## Paso 4. Verificar

```bash
groups ftp_<ID_ALUMNO>
id ftp_<ID_ALUMNO>
```

### Captura obligatoria

```text
capturas/03-usuarios-grupos.png
```

![Aplicación](capturas/03-usuarios-grupos.png)

---

# TAREA 5. Configurar acceso local y banner en VSFTPD

## Paso 1. Realizar copia de seguridad y editar configuración

```bash
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
sudo nano /etc/vsftpd.conf
```

## Paso 2. Habilitar acceso local, escritura y banner personalizado

Investigar y configurar en `/etc/vsftpd.conf` las siguientes directivas (asegurándose de que no estén comentadas con `#`):

```text
local_enable=YES
write_enable=YES
ftpd_banner=Servidor FTP de <Nombre Apellidos> (<ID_ALUMNO>)
```

## Paso 3. Reiniciar servicio

```bash
sudo systemctl restart vsftpd
```

---

# TAREA 6. Configurar modo pasivo para AWS EC2

En AWS EC2 la instancia tiene una IP privada interna y recibe tráfico a través de una **IP pública mediante NAT**. Si no se le indica explícitamente a VSFTPD su IP pública, enviará su IP privada al cliente al negociar el modo pasivo y la conexión fallará al listar directorios.

## Paso 1. Configurar parámetros pasivos

Añadir o modificar en `/etc/vsftpd.conf`:

```text
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
pasv_address=IP_PUBLICA_DE_TU_EC2
```

*(Sustituye `IP_PUBLICA_DE_TU_EC2` por la IPv4 pública real de tu instancia. Recuerda actualizarla si detienes y vuelves a arrancar el laboratorio de AWS Academy).*

## Paso 2. Reiniciar y verificar estado

```bash
sudo systemctl restart vsftpd
sudo systemctl status vsftpd
```

---

# TAREA 7. Realizar pruebas FTP con FileZilla (Modo Pasivo)

## Paso 1. Preparar fichero local de prueba

En la carpeta practica01-ftp-sftp-aws/evidencias , crea un fichero de texto llamado `prueba_<ID_ALUMNO>.txt` cuyo contenido incluya:
- Tu nombre completo y usuario de GitHub.
- La fecha y hora de la prueba.
- La IP pública de tu instancia EC2.

## Paso 2. Configurar conexión en FileZilla Client

En el **Gestor de Sitios** (*Archivo > Gestor de Sitios*), crear un nuevo sitio con:

- **Protocolo:** `FTP - Protocolo de Transferencia de Archivos`
- **Servidor:** `IP_PUBLICA`
- **Puerto:** `21`
- **Cifrado:** `Usar solo FTP plano (inseguro)`
- **Modo de acceso:** `Normal`
- **Usuario:** `ftp_<ID_ALUMNO>`
- **Contraseña:** *(la configurada en la Tarea 4)*
- **Pestaña Opciones de transferencia:** Seleccionar **Pasivo**.

## Paso 3. Realizar operaciones

1. Conectar y verificar el listado de directorios remoto.
2. Subir el archivo `prueba_<ID_ALUMNO>.txt` al servidor.
3. Descargar un archivo desde el servidor a tu equipo.

### Captura obligatoria

Donde se observe el registro de conexión con tu banner personalizado (`220 Servidor FTP de...`), el modo pasivo (`227 Entering Passive Mode`), el árbol de directorios y el archivo `prueba_<ID_ALUMNO>.txt` transferido:

```text
capturas/04-filezilla-pasivo.png
```

![Aplicación](capturas/04-filezilla-pasivo.png)

---

# TAREA 8. Probar cliente en línea de comandos (Modo Activo)

> **Nota técnica (Modo Activo vs. Modo Pasivo):**
> El cliente nativo `ftp.exe` incluido en la consola de Windows (CMD/PowerShell) **opera únicamente en modo activo**. En este modo, es el servidor EC2 quien intenta abrir una conexión entrante hacia un puerto aleatorio de tu PC Windows para enviar los datos (`ls`, `get`).
> - Si el **Firewall de Windows Defender** bloquea la conexión entrante hacia `ftp.exe` (o si tu router doméstico bloquea conexiones entrantes), verás que la autenticación funciona (`230 Login successful`), pero comandos como `ls` o `get` se quedan bloqueados o devuelven error `425 Can't open data connection`.
> - Si te ocurre, permite el acceso a `ftp.exe` en el Firewall de Windows o documenta este comportamiento técnico en tus conclusiones (Criterio `c`).

## Paso 1. Conectar desde el terminal de Windows

```bash
ftp IP_PUBLICA
```

Iniciar sesión con el usuario `ftp_<ID_ALUMNO>`.

## Paso 2. Probar comandos

```text
ls
put prueba_<ID_ALUMNO>.txt
get prueba_<ID_ALUMNO>.txt
bye
```

### Captura obligatoria

Donde se aprecie tu banner de bienvenida, la sesión con `ftp_<ID_ALUMNO>` y la ejecución de los comandos:

```text
capturas/05-ftp-cli.png
```

![Aplicación](capturas/05-ftp-cli.png)

---

# TAREA 9. Utilizar SFTP y exportar archivos de configuración

Además de probar la transferencia segura con SFTP, utilizarás este protocolo para descargar desde la instancia EC2 los archivos de configuración y evidencias del sistema que debes entregar en tu repositorio.

## Paso 1. Generar fichero de estado en el servidor (vía SSH)

Conectado por SSH a tu instancia EC2, ejecuta el siguiente bloque (sustituyendo `<ID_ALUMNO>`) para generar un resumen verificable del estado del servidor:

```bash
{
  echo "=== FECHA Y HOST ==="
  date
  hostname

  echo "=== USUARIOS Y GRUPOS ==="
  id ftp_IDALUMNO
  getent group grupo_IDALUMNO

  echo "=== PUERTOS EN ESCUCHA ==="
  sudo ss -tulpn | grep -E 'vsftpd|sshd'

  echo "=== ESTADO SERVICIO VSFTPD ==="
  sudo systemctl is-active vsftpd
} > /home/ubuntu/estado_servidor.txt
```

## Paso 2. Conectar por SFTP y descargar evidencias (desde tu PC Windows)

Abre un terminal en la carpeta raíz de tu repositorio local, crea las carpetas `config` y `evidencias` y descarga los archivos mediante SFTP:

```bash
mkdir -p config evidencias
sftp -i vockey.pem ubuntu@IP_PUBLICA
```
Recuerda tener en local (en tu ordenador desde donde te has conectado por sftp) una carpeta llamada config y otra llamada evidencias para que se pueda traer los archivos desde la máquina AWS a tu ordenador.
Nos traemos a local vsftpd.conf. 
Dentro de la sesión `sftp>`, ejecuta:

```text
get /etc/vsftpd.conf config/vsftpd.conf
```
Nos traemos a local estado_servidor.txt
```text
get /home/ubuntu/estado_servidor.txt evidencias/estado_servidor.txt
bye
```


### Captura obligatoria

```text
capturas/06-sftp.png
```

![Aplicación](capturas/06-sftp.png)

---

# TAREA 10. Comparativa FTP y SFTP

Responder razonadamente en el `README.md`:

1. ¿Qué protocolo cifra tanto las credenciales como los datos transferidos?
2. ¿Sobre qué servicio y puerto funciona SFTP por defecto?
3. ¿Qué riesgos de seguridad presenta el uso de FTP tradicional?
4. ¿Qué diferencias técnicas existen entre el **modo activo** y el **modo pasivo** de FTP y por qué el modo pasivo requiere configurar `pasv_address` en AWS EC2?
5. ¿Qué ventajas aporta SFTP frente a FTP en entornos de producción y nube?

---

# TAREA 11. Documentación final

El archivo `README.md` deberá incluir:

- Datos del alumno (`Nombre y Apellidos`, `<ID_ALUMNO>`) e IP pública utilizada durante las pruebas.
- Descripción de la infraestructura desplegada en AWS EC2 y configuración del *Security Group*.
- Usuarios y grupos creados.
- Explicación de los parámetros configurados en `config/vsftpd.conf` (acceso local, banner y modo pasivo).
- Pruebas realizadas en FileZilla (pasivo), CLI FTP (activo) y CLI SFTP.
- Respuestas a la comparativa FTP vs. SFTP (Tarea 10).
- Conclusiones e incidencias resueltas durante el despliegue.

---

# Estructura mínima obligatoria del repositorio

```text
practica01-ftp-sftp-aws/
│
├── README.md
├── requisitos-practica01-ftp-sftp-aws.md
│
├── config/
│   └── vsftpd.conf
│
├── evidencias/
│   └── estado_servidor.txt
│
├── docs/
│   └── arquitectura-practica01.jpg
│
└── capturas/
    ├── 01-ec2-security-group.png
    ├── 02-ssh-conectado.png
    ├── 03-usuarios-grupos.png
    ├── 04-filezilla-pasivo.png
    ├── 05-ftp-cli.png
    └── 06-sftp.png
```