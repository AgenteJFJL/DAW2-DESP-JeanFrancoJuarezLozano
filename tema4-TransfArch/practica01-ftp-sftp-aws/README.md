
# Práctica 01. FTP y SFTP sobre AWS EC2

**Tema 4 — Prácticas de despliegue**
**Resultado de aprendizaje:** Administra servidores de transferencia de archivos, evaluando y aplicando criterios de configuración que garanticen la disponibilidad del servicio.

---

## 1. Datos del alumno

| Campo | Valor |
| :--- | :--- |
| Nombre y apellidos | Jean Franco Juarez Lozano |
| Usuario de GitHub | AgenteJFJL |
| `<ID_ALUMNO>` | `agentejfjl` |
| IP pública de la EC2 durante las pruebas | `100.48.14.56` |
| Fecha de realización de las pruebas | [[10/12/2027]] |
| Sistema operativo del cliente | MAX (basado en Ubuntu) |

### Identificadores utilizados

| Elemento | Valor |
| :--- | :--- |
| Nombre de la instancia EC2 (`Name`) | `tema4-pract01-ec2-ftp-agentejfjl` |
| Hostname del servidor Ubuntu | `ftp-agentejfjl` |
| Grupo del sistema | `grupo_agentejfjl` |
| Usuario FTP / SFTP | `ftp_agentejfjl` |
| Banner VSFTPD (`ftpd_banner`) | `Servidor FTP de Jean Franco Juarez Lozano (agentejfjl)` |
| Fichero de transferencia | `prueba_agentejfjl.txt` |

---

## 2. Arquitectura

```text
Cliente MAX (Ubuntu)
│
├── FTP (Modo Activo / Pasivo)
├── SFTP (Transferencia segura + descarga de evidencias)
├── FileZilla
└── Terminal
      │
      ▼  [AWS Security Group: TCP 22, 21, 40000-40100]
AWS EC2 Ubuntu (hostname: ftp-agentejfjl)
│
├── VSFTPD (/etc/vsftpd.conf)
└── OpenSSH
```

![Arquitectura](docs/arquitectura-practica01.jpg)

---

## 3. Infraestructura desplegada en AWS EC2

| Parámetro | Valor |
| :--- | :--- |
| Entorno | AWS Academy — Learner Lab |
| Región | us-east-1 (N. Virginia) |
| Nombre (`Name`) | `tema4-pract01-ec2-ftp-agentejfjl` |
| ID de instancia | `i-000b91bc0baedc0b6` |
| AMI | Ubuntu Server 24.04 LTS |
| Tipo de instancia | `t3a.medium` (se reutilizará en la práctica 02) |
| Par de claves | `p1ftp` (fichero `p1ftp.pem`, guardado fuera del repositorio) |
| Security Group | `pract01_ftp_agentejfjl` |
| IPv4 pública | `100.48.14.56` |

### Security Group (reglas de entrada)

| Tipo | Protocolo | Puertos | Origen | Propósito |
| :--- | :--- | :--- | :--- | :--- |
| SSH | TCP | 22 | `0.0.0.0/0` | Administración remota y SFTP |
| TCP personalizado | TCP | 21 | `0.0.0.0/0` | Canal de control FTP |
| TCP personalizado | TCP | 40000-40100 | `0.0.0.0/0` | Canal de datos FTP en modo pasivo |

FTP usa un canal de **control** (puerto 21) y un canal de **datos** que se abre dinámicamente. Como en modo pasivo es el servidor quien indica el puerto de datos, se limita a un rango fijo (40000-40100) para poder abrirlo en el Security Group.

![EC2 y Security Group](capturas/01-ec2-security-group.png)

### Conexión SSH y hostname

Conexión: `ssh -i p1ftp.pem ubuntu@100.48.14.56` (con la clave protegida mediante `chmod 400`). Hostname configurado con:

```bash
sudo hostnamectl set-hostname ftp-agentejfjl
exec bash
```

![SSH conectado](capturas/02-ssh-conectado.png)

---

## 4. Instalación de VSFTPD

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install vsftpd -y
sudo systemctl status vsftpd
```

Resultado: el servicio `vsftpd` queda en estado `active (running)`.

---

## 5. Usuarios y grupos creados

| Tipo | Nombre | Notas |
| :--- | :--- | :--- |
| Grupo | `grupo_agentejfjl` | Creado con `groupadd` |
| Usuario | `ftp_agentejfjl` | Creado con `adduser`; *Full Name*: Jean Franco Juarez Lozano; pertenece a `grupo_agentejfjl` |

```bash
sudo groupadd grupo_agentejfjl
sudo adduser ftp_agentejfjl
sudo usermod -aG grupo_agentejfjl ftp_agentejfjl
groups ftp_agentejfjl
id ftp_agentejfjl
```

La salida de `groups` e `id` (con `grupo_agentejfjl` entre los grupos del usuario) se muestra en la captura:

![Usuarios y grupos](capturas/03-usuarios-grupos.png)

---

## 6. Configuración de VSFTPD (`config/vsftpd.conf`)

Antes de modificar se hizo copia de seguridad: `sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak`. El fichero final descargado por SFTP está en [`config/vsftpd.conf`](config/vsftpd.conf).

Directivas configuradas:

```text
local_enable=YES
write_enable=YES
ftpd_banner=Servidor FTP de Jean Franco Juarez Lozano (agentejfjl)
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
pasv_address=100.48.14.56
```

| Directiva | Valor | Explicación |
| :--- | :--- | :--- |
| `local_enable` | `YES` | Permite iniciar sesión a los usuarios locales del sistema (como `ftp_agentejfjl`). Sin ella solo sería posible el acceso anónimo, que está desactivado. |
| `write_enable` | `YES` | Permite comandos que modifican el sistema de ficheros (`STOR`/`put`, `mkdir`, `delete`…). Sin ella el usuario solo podría listar y descargar. |
| `ftpd_banner` | `Servidor FTP de Jean Franco Juarez Lozano (agentejfjl)` | Mensaje de bienvenida (respuesta `220`). Sirve además de identificador de autoría en las capturas. |
| `pasv_enable` | `YES` | Habilita el modo pasivo. |
| `pasv_min_port` / `pasv_max_port` | `40000` / `40100` | Rango de puertos de datos en modo pasivo. Coincide con la regla del Security Group. |
| `pasv_address` | `100.48.14.56` | IP que el servidor anuncia al cliente en la respuesta `227`. Imprescindible en EC2 (ver apartado 9, pregunta 4). |

Tras cada cambio se ejecutó `sudo systemctl restart vsftpd` y se comprobó con `sudo systemctl status vsftpd`.

---

## 7. Pruebas realizadas

### 7.1 FileZilla — modo pasivo (criterios c, d)

Configuración del sitio: protocolo FTP, servidor `100.48.14.56`, puerto 21, cifrado *solo FTP plano (inseguro)*, usuario `ftp_agentejfjl`, transferencia en modo **Pasivo**.

Operaciones realizadas:

1. Conexión y listado del directorio remoto.
2. Subida de `prueba_agentejfjl.txt` (contiene nombre, usuario de GitHub, fecha/hora e IP pública).
3. Descarga de [[RELLENAR: fichero que descargaste y a qué carpeta]] a mi equipo.

En el log se observa el banner `220 Servidor FTP de Jean Franco Juarez Lozano (agentejfjl)` y la respuesta `227 Entering Passive Mode (…)`. El listado, la subida y la descarga se completaron correctamente.

![FileZilla pasivo](capturas/04-filezilla-pasivo.png)

### 7.2 Cliente FTP en línea de comandos — modo activo (criterios c, d)

Cliente utilizado: comando `ftp` de MAX (Ubuntu), desde la carpeta `evidencias`, forzando el **modo activo**: [[RELLENAR: comando exacto que usaste, p. ej. `ftp -A 100.48.14.56`]].

```text
ftp> ls
ftp> put prueba_agentejfjl.txt
ftp> get prueba_agentejfjl.txt
ftp> bye
```

Resultado: la autenticación fue correcta (`230 Login successful`) y los comandos `ls`, `put` y `get` se completaron **sin errores ni bloqueos**. En modo activo la conexión de datos la inicia el servidor (EC2, desde su puerto 20) hacia un puerto que el cliente anuncia con `PORT`; en esta prueba esa conexión no fue bloqueada.

![FTP CLI](capturas/05-ftp-cli.png)

### 7.3 SFTP y exportación de evidencias (criterio e)

En la EC2 se generó `/home/ubuntu/estado_servidor.txt` (fecha y host, usuario y grupo, puertos en escucha y estado de `vsftpd`). Desde el equipo cliente se descargó por SFTP junto con la configuración:

```bash
sftp -i p1ftp.pem ubuntu@100.48.14.56
sftp> get /etc/vsftpd.conf config/vsftpd.conf
sftp> get /home/ubuntu/estado_servidor.txt evidencias/estado_servidor.txt
sftp> bye
```

El resultado está en [`config/vsftpd.conf`](config/vsftpd.conf) y [`evidencias/estado_servidor.txt`](evidencias/estado_servidor.txt), que confirman el usuario y el grupo creados, los servicios `vsftpd` y `sshd` en escucha (puertos 21 y 22) y el estado `active` del servicio FTP.

SFTP no usa VSFTPD: es un subsistema de **OpenSSH** y viaja por el puerto 22, por lo que se autentica con la clave `.pem` y todo el tráfico va cifrado.

![SFTP](capturas/06-sftp.png)

---

## 8. Resumen de criterios de evaluación

| Criterio | Cómo se cumple | Dónde |
| :--- | :--- | :--- |
| a) Instalación y configuración de servidores de transferencia | VSFTPD instalado y configurado (local, escritura, banner, pasivo) | Apartados 4 y 6 |
| b) Usuarios y grupos para acceso remoto | `ftp_agentejfjl` y `grupo_agentejfjl` | Apartado 5 |
| c) Acceso en modo activo y pasivo | FileZilla en pasivo; cliente `ftp` en activo | Apartados 7.1 y 7.2 |
| d) Clientes en línea de comandos y en modo gráfico | `ftp`, `sftp` y FileZilla | Apartado 7 |
| e) Protocolo seguro de transferencia | SFTP sobre SSH (puerto 22) | Apartado 7.3 |
| h) Virtualización / nube | Servidor desplegado en una instancia AWS EC2 | Apartado 3 |

---

## 9. Comparativa FTP y SFTP

**1. ¿Qué protocolo cifra tanto las credenciales como los datos transferidos?**
**SFTP.** Va dentro de una sesión SSH, que cifra autenticación, órdenes y datos. El FTP tradicional (el configurado aquí, sin TLS) envía usuario, contraseña y ficheros en **texto plano**.

**2. ¿Sobre qué servicio y puerto funciona SFTP por defecto?**
Sobre el servicio **SSH (OpenSSH, `sshd`)**, en el **puerto TCP 22**. SFTP no es "FTP sobre SSL": es un protocolo distinto que OpenSSH ofrece como subsistema, así que no requiere VSFTPD ni los puertos 21 y 40000-40100.

**3. ¿Qué riesgos de seguridad presenta el uso de FTP tradicional?**
- Credenciales y datos visibles para cualquiera que capture el tráfico (*sniffing*) en la red.
- Posibilidad de ataques *man-in-the-middle* y de suplantación del servidor, al no haber cifrado ni verificación de identidad.
- Exposición a ataques de fuerza bruta sobre el puerto 21 y a cuentas anónimas mal configuradas.
- Superficie de red mayor: dos canales y un rango de puertos dinámicos abiertos en el firewall.

**4. ¿Qué diferencias técnicas hay entre modo activo y pasivo, y por qué el modo pasivo requiere `pasv_address` en AWS EC2?**
- **Modo activo:** el cliente se conecta al puerto 21 (control) y le dice al servidor con `PORT` su IP y un puerto local; después **el servidor abre** la conexión de datos hacia el cliente (desde su puerto 20). Falla si el cliente está tras NAT o un firewall que bloquea conexiones entrantes.
- **Modo pasivo:** el cliente envía `PASV`; el servidor elige un puerto del rango `pasv_min_port`–`pasv_max_port` y responde con su IP y ese puerto (`227 Entering Passive Mode`); **el cliente abre** ambas conexiones. Es el modo adecuado detrás de NAT/firewalls del lado cliente.
- **Por qué `pasv_address`:** en EC2 el sistema solo conoce su **IP privada** (172.31.x.x / 10.x.x.x); la IP pública se aplica mediante NAT en AWS. Sin `pasv_address`, VSFTPD anuncia en el `227` su IP privada, que el cliente no puede alcanzar desde Internet, y el login funciona pero falla el listado. Con `pasv_address=100.48.14.56` el servidor anuncia una dirección alcanzable, y el rango de puertos debe estar abierto en el Security Group.

**5. ¿Qué ventajas aporta SFTP frente a FTP en entornos de producción y nube?**
- Cifrado completo de credenciales y datos.
- **Un único puerto (22)**: sin canal de datos dinámico, sin `pasv_address` ni rangos de puertos, y fácil de proteger en un Security Group.
- Autenticación con **claves públicas/privadas**, además de contraseña, y posibilidad de deshabilitar las contraseñas.
- Reutiliza el servicio SSH que ya se administra en la instancia, con su registro de auditoría y controles de acceso (usuarios, `chroot`, etc.).
- Integridad de los datos y verificación de la identidad del servidor (huella de la clave de host).

---

## 10. Conclusiones e incidencias

### Conclusiones

Con esta práctica he desplegado en AWS EC2 un servidor FTP con VSFTPD y he comprobado su acceso con un cliente gráfico (FileZilla) y con clientes en línea de comandos (`ftp` y `sftp`). El **modo pasivo** exige configurar `pasv_address` con la IP pública y abrir el rango 40000-40100 en el Security Group, porque en EC2 el servidor solo conoce su IP privada; el **modo activo** funcionó en mi red sin bloqueos, aunque depende de que el cliente pueda recibir conexiones entrantes. FTP transmite credenciales y datos sin cifrar, mientras que **SFTP**, que funciona sobre SSH en el puerto 22, los cifra y es más sencillo de proteger en la nube; por eso lo usaría en producción y dejaría FTP solo para pruebas.

### Incidencias y soluciones

| Incidencia | Causa | Solución |
| :--- | :--- | :--- |
| Problemas con el nombre de la clave de la instancia (la clave se llama `p1ftp.pem`, no `vockey.pem` como indica el enunciado) | El nombre del par de claves/fichero `.pem` no coincidía con el que figuraba en los comandos del enunciado | Usar en `ssh` y `sftp` el nombre real de la clave con su ruta (`-i p1ftp.pem`) y mantenerla fuera del repositorio |
| Creé dos sitios (conexiones) en FileZilla | Había olvidado la contraseña del usuario `ftp_agentejfjl` | Crear de nuevo el sitio con la contraseña correcta. [[RELLENAR: indica si restableciste la contraseña con `sudo passwd ftp_agentejfjl` o cómo la recuperaste]] |

---

## 11. Estructura del repositorio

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
│   ├── estado_servidor.txt
│   └── prueba_agentejfjl.txt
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

> La clave `p1ftp.pem` **no** se incluye en el repositorio (se guarda fuera de él).
