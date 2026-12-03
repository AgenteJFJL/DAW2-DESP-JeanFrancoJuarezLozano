# Ficha del proyecto: Santuario de Espíritus (Práctica 07)

Pega o adjunta este documento al empezar un chat nuevo, junto con los ficheros indicados al final.

## Qué es
Videojuego web propio de invocación y colección de espíritus (gacha sin límite, gratis). Usuario: Jean Franco Juárez Lozano (`jfjl04`), 2º DAW, módulo Despliegue de Aplicaciones Web. Desplegado en https://jfjl04.piodaw.site (VPS Contabo 62.171.130.23, puerto host 8006, ruta `/opt/alumnos/jfjl04/practica07-produccion`). Sacó la nota más alta de la clase por originalidad.

## Tecnología
Flask (MVC) + Gunicorn (2 workers, `--preload`) + MariaDB 11 + Nginx interno, todo con Docker Compose. HTTPS lo termina Nginx Proxy Manager del profesor (el stack solo expone `8006:80`). Python 3.12; Flask 3.1.3, PyMySQL, Pillow.

## Estructura
```
practica07-produccion/
├── docker-compose.yml   (name: jfjl04-practica07; contenedores jfjl04_*; red practica07_net; volúmenes mariadb_data y media_data)
├── .env                 (NO en Git: DB_ROOT_PASSWORD, DB_PASSWORD, SECRET_KEY, ADMIN_USER, ADMIN_PASSWORD, COOKIE_SECURE)
├── app/  app.py (Controlador) · models.py (Modelo) · imagenes.py · exportar.py · templates/ · static/{css,js} · seed_pictures/ (45 PNG) · Dockerfile
├── database/ schema.sql · datos.sql
└── nginx/nginx.conf
```

## Reglas del juego
- Rarezas: Común, Poco común, Raro, Súper raro, Épico, Legendario (ids 0-5). Pesos fijos 40/28/17/8/5/2 en la tabla `rarezas`.
- Las probabilidades **no se guardan**: se calculan por consulta. El peso de cada rareza se normaliza solo entre las rarezas que tienen algún espíritu, y se reparte a partes iguales entre los espíritus de esa rareza. Al añadir o cambiar de rareza un espíritu, se ajustan solas.
- Garantía: cada 5 invocaciones (`PITY=5`), al menos una es Raro o superior (campo `racha` del usuario).
- Las variantes (`variante_de`) siempre son Legendarias.
- Sorteo en el servidor con `secrets.SystemRandom`, con bloqueo de fila (`FOR UPDATE`).
- Espíritus no desbloqueados: se ven como «?» y su ficha da 404 (salvo para el administrador o si se ve desde la colección de un jugador que sí lo tiene).
- Ficha: nombre (título), subtítulo (tipo y familia) y descripción. Colección con ×N. Lista de jugadores y colecciones ajenas.
- Animación al invocar distinta por rareza (canvas, destello, banner, temblor); tiempos de carga 800-2400 ms. Código en `static/js/invocar.js`.

## Administración
- Acceso aparte bajo el login: «Iniciar sesión como moderador o administrador». Solo `ADMIN_USER` (creado/actualizado al arrancar desde `.env`). El login normal de esa cuenta es solo de jugador. La sesión de admin caduca a las 2 h.
- Panel: editar espíritus (nombre, subtítulo, descripción, rareza, familia, variante, imagen), añadir espíritus (imagen ideal 512×512; familia existente o nueva), regalar espíritus a cualquier usuario incluido uno mismo (1-50), ver probabilidades, y **exportar copia** (ZIP con `datos.sql`, `espiritus.csv`, `media/`, `LEEME.txt`; casilla opcional para usuarios y colecciones).
- Imágenes subidas: validadas con Pillow, reescritas a PNG 512×512 transparente, nombre generado en el servidor; se guardan en el volumen `media_data` (`/data/media`) y en la BD solo el nombre del fichero. Ruta pública `/media/<nombre>`.

## Seguridad aplicada
Hash de contraseñas (werkzeug), CSRF propio (campo `csrf` / cabecera `X-CSRF-Token`), CSP estricta (sin scripts ni estilos inline; solo `'self'` + Google Fonts), cookies HttpOnly/SameSite=Lax/Secure (`COOKIE_SECURE`), límite de intentos de login por IP, consultas parametrizadas, `ProxyFix(x_for=2, x_proto=1)`, contenedor Flask como usuario no root (uid 1000), `MAX_CONTENT_LENGTH` 4 MB.
Limitación conocida: el registro **no se valida contra EducaMadrid**; el usuario se normaliza quitando `@educa.madrid.org`, pero la contraseña es propia de la app.

## Cómo se despliega (lo que hay que respetar)
- El cron del servidor (08:00, 14:00, 20:00) reconstruye y reinicia con Compose. El alumno **no** ejecuta `up`/`down`; solo sube ficheros y espera. El usuario no tiene acceso a Docker (solo grupo `daw`).
- Se sube con `scp -r ./app jfjl04@62.171.130.23:/opt/alumnos/jfjl04/practica07-produccion/`. El `.env` va solo por `scp`, nunca por Git.
- Los volúmenes persisten entre despliegues. `datos.sql` solo se carga con el volumen vacío; cambiar datos de un despliegue ya existente se hace desde el panel admin, no editando `datos.sql`.
- Para esquema nuevo (columnas/tablas) hace falta migración manual (`ALTER TABLE`) o recrear volumen (`down -v`, que borra datos). Diseñar con cuidado y avisar.

## Lecciones aprendidas (problemas reales)
- Los ficheros llegan al VPS con permisos 640: hay que dejar los SQL legibles (`chmod -R a+rX`) o MariaDB no puede leerlos.
- `.env` no viaja por Git (está en `.gitignore`): hay que recrearlo.
- `scp` desde dentro de la carpeta equivocada ("No such file"); `kex_exchange_identification` = servidor saturado o IP bloqueada temporalmente: esperar y reintentar.
- Red del instituto bloquea puertos raros (5000, Portainer 9443): usar datos del móvil.
- Docker instalado con snap no lee `/media`: trabajar desde el directorio personal.
- Probar siempre en local con `docker compose up --build` (poniendo `COOKIE_SECURE=0` solo en local) antes de subir: un fallo cuesta una ventana de cron de 6 horas.

## Ideas pendientes
Pantalla de carga, nuevas funciones, mejoras de animación; posibles ideas: verificación por correo educa, copias de seguridad automáticas.

## Qué adjuntar al chat nuevo
1. Esta ficha.
2. El proyecto actual (`codigo-santuario.tgz` + el parche de exportar ya aplicado), **sin `.env`**.
3. La copia de datos descargada desde el panel (`santuario-copia-….zip`) con los espíritus actuales.
4. Una frase con lo que quieres cambiar.
