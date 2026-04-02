========================================================
  PARROQUIA CATÓLICA — PLANTILLA DE SITIO WEB
  Catholic Parish Website Template (ESP)
  ✠ ORDER OF CHRIST'S PILGRIMS ✠  |  pilgrim.help
========================================================

Versión: 1.0  |  Fecha: 2026-04-03
Repositorio: https://github.com/G2ORG/catholic.church


--------------------------------------------------------
ÍNDICE / TABLE OF CONTENTS
--------------------------------------------------------
1. Descripción del proyecto
2. Requisitos del servidor
3. Instalación rápida
4. Personalización obligatoria (buscar y reemplazar)
5. Estructura de archivos
6. Panel de administración (Admin)
7. CAMBIO DE CONTRASEÑA — Guía paso a paso
8. Gestión de contenido
9. Formulario de Cáritas
10. Preguntas frecuentes
11. Créditos y licencia


========================================================
1. DESCRIPCIÓN DEL PROYECTO
========================================================

Plantilla de sitio web para parroquias católicas romanas.
Diseñada como solución genérica lista para personalizar:
  - sin base de datos
  - sin Node.js
  - sin WordPress
  - Bootstrap 5.3 + PHP 8.1 en hosting compartido (Apache/cPanel)

Idiomas soportados: Español (ES), Inglés (EN), Ruso (RU)
i18n mediante atributos data-i18n + objeto translations en JS.

Páginas incluidas:
  - / (Inicio): Hero, Horario, Noticias, Cáritas, Donativo, Contacto
  - /about/ : Historia de la parroquia
  - /news/  : Noticias y anuncios
  - /gallery/: Galería de fotos
  - /sermons/: Sermones y homilías
  - /admin/  : Panel de administración (BasicAuth)


========================================================
2. REQUISITOS DEL SERVIDOR
========================================================

  - PHP 8.1+ (con extensión mbstring)
  - Apache 2.4+ con mod_rewrite, mod_headers, mod_deflate
  - Soporte .htaccess en hosting compartido (cPanel/DirectAdmin)
  - Acceso FTP o administrador de archivos del hosting
  - Mínimo 100 MB de espacio en disco


========================================================
3. INSTALACIÓN RÁPIDA
========================================================

Paso 1: Subir todos los archivos al servidor via FTP o
        el administrador de archivos de cPanel.
        Directorio destino: /public_html/ (o /www/, etc.)

Paso 2: Personalizar los placeholders (ver sección 4).

Paso 3: Configurar la contraseña del panel admin
        (ver sección 7 — ¡OBLIGATORIO antes de publicar!).

Paso 4: Actualizar el email en caritas-form.php:
        Buscar: parish@example.com
        Reemplazar con el email real del párroco.

Paso 5: Reemplazar pexe.jpg con una foto real de la iglesia.

Paso 6: Actualizar sitemap.xml con la URL real del sitio.


========================================================
4. PERSONALIZACIÓN OBLIGATORIA
========================================================

Abra cada archivo y realice los siguientes reemplazos:

  [Nombre]          → Nombre real de la parroquia
                       Ej: "San Ignacio de Loyola"

  [Ciudad]          → Ciudad donde se ubica la iglesia
                       Ej: "Ciudad de México"

  [País]            → País
                       Ej: "México"

  [City]            → Nombre de ciudad en inglés
  [Country]         → Nombre de país en inglés

  [Город]           → Nombre de ciudad en ruso
  [Страна]          → Nombre de país en ruso

  [AÑO]             → Año de fundación de la parroquia
                       Ej: "1987"

  [Nombre del Párroco] → Nombre del sacerdote actual
                         Ej: "Juan García"

  [Nombre del Banco]   → Nombre del banco para donaciones
  [IBAN de la parroquia] → Código IBAN para transferencias
  [Nombre legal...]    → Nombre legal del beneficiario

  [Calle, Nº]       → Dirección física de la iglesia
  [LAT],[LNG]       → Coordenadas GPS (latitud, longitud)
                       Busque su iglesia en maps.google.com
                       y copie las coordenadas de la URL.

  parish@example.com → Email real del párroco/parroquia
  @yourparish        → Usuario real en Telegram/Facebook/YouTube

  yourparish         → Nombre de usuario en redes sociales
                       Ej: en links de Facebook, YouTube, etc.

  [Nombre de la Diócesis] → Diócesis o estructura eclesiástica

ARCHIVOS donde hacer los reemplazos:
  index.html
  about/index.html
  news/index.html
  gallery/index.html
  sermons/index.html
  admin/index.html
  caritas-form.php
  sitemap.xml
  robots.txt (URL base)

HERRAMIENTAS para búsqueda-reemplazo masiva:
  - Notepad++ (Windows): Ctrl+Shift+H → "Buscar en archivos"
  - VS Code: Ctrl+Shift+H → activar "Buscar en carpeta"
  - PhpStorm / WebStorm: Ctrl+Shift+R


========================================================
5. ESTRUCTURA DE ARCHIVOS
========================================================

/
├── index.html          ← Página principal
├── pexe.jpg            ← Foto principal (¡reemplazar!)
├── favicon.ico         ← Ícono del sitio
├── caritas-form.php    ← Formulario de ayuda Cáritas
├── load-news.php       ← API de noticias (lee /news/data/*.md)
├── load-events.php     ← API de eventos (lee /events/*.md)
├── gallery-api.php     ← API de galería (lee /uploads/)
├── .htaccess           ← Seguridad, HTTPS, caché, compresión
├── robots.txt          ← SEO
├── sitemap.xml         ← SEO
│
├── about/index.html    ← Página "Acerca de"
├── news/
│   ├── index.html      ← Lista de noticias
│   └── data/           ← Archivos .md de noticias
├── gallery/index.html  ← Galería
├── sermons/
│   ├── index.html      ← Lista de sermones
│   └── data/           ← Archivos .md de sermones
│
├── uploads/            ← Imágenes subidas via admin (NO publicar)
├── data/
│   ├── schedule.json   ← Horario de Misas (editar con admin)
│   ├── caritas/        ← Solicitudes Cáritas (NO publicar)
│   └── .htaccess       ← Bloquea acceso público a /data/
│
└── admin/
    ├── index.html      ← Panel de administración
    ├── save.php        ← Guarda contenido (BasicAuth protegido)
    ├── .htaccess       ← Protección BasicAuth
    └── .htpasswd       ← Contraseñas (NO commitear al git)


ARCHIVOS QUE NO SE DEBEN PUBLICAR EN GIT:
  admin/.htpasswd
  uploads/
  data/caritas/
(ya configurados en .gitignore)


========================================================
6. PANEL DE ADMINISTRACIÓN (ADMIN)
========================================================

URL: https://su-dominio.com/admin/

El panel está protegido con HTTP Basic Authentication.
Se requiere usuario y contraseña para acceder.

Funciones del admin:
  - Crear/editar noticias (con editor Quill WYSIWYG)
  - Crear/editar sermones
  - Crear/editar eventos
  - Editar el horario de Misas
  - Ver solicitudes de Cáritas

IMPORTANTE: Antes de publicar el sitio, cambie la
contraseña por defecto. Ver sección 7.


========================================================
7. CAMBIO DE CONTRASEÑA — GUÍA PASO A PASO
========================================================

La autenticación del panel admin usa HTTP Basic Auth
con el archivo admin/.htpasswd

El archivo .htpasswd tiene el formato:
    usuario:$hash_bcrypt_de_la_contraseña


--- PASO 1: GENERAR EL HASH BCRYPT ---

NO almacene la contraseña en texto plano.
Use bcrypt (costo ≥10) para generar el hash.

OPCIÓN A — Servicios web (recomendado para principiantes):

  1. Vaya a uno de estos sitios:
       https://bcrypt.online/
       https://www.browserling.com/tools/bcrypt
       https://www.devglan.com/online-tools/bcrypt-hash-generator

  2. Ingrese su contraseña nueva (mínimo 12 caracteres,
     incluya letras, números y un símbolo: ej. "Misa2026!Paz")

  3. Seleccione "Cost factor" = 12 (más seguro que 10)

  4. Haga clic en "Generate" / "Hash"

  5. Copie el resultado — se verá así:
       $2y$12$AbCdEfGhIjKlMnOpQrStUv.WxYzAbCdEfGhIjKlMnO

OPCIÓN B — Comando en terminal (si tiene acceso SSH):

  Método PHP (en el servidor o local con PHP instalado):
    php -r "echo password_hash('SuNuevaContraseña', PASSWORD_BCRYPT, ['cost'=>12]);"

  Método Apache htpasswd (Linux/macOS):
    htpasswd -B -c admin/.htpasswd admin

  Nota: Apache aceptará hashes que empiecen con $2y$ o $2a$


--- PASO 2: EDITAR EL ARCHIVO .htpasswd ---

Ubique el archivo: admin/.htpasswd

Su contenido actual es similar a:
    admin:$2y$12$[hash_actual_de_ejemplo]

Edite la línea con su usuario y el nuevo hash:
    admin:$2y$12$AbCdEfGhIjKlMnOpQrStUv.WxYzAbCdEfGhIjKlMnO

Para cambiar SOLO la contraseña: reemplace el hash.
Para cambiar usuario Y contraseña: modifique ambos campos.
Para añadir otro usuario admin: agregue una nueva línea.

Formato de cada línea:
    nombre_usuario:$hash_bcrypt


--- PASO 3: SUBIR EL ARCHIVO AL SERVIDOR ---

  1. Suba admin/.htpasswd al servidor vía FTP
     (a la misma carpeta admin/)

  2. Pruebe el acceso en:
     https://su-dominio.com/admin/

  3. Si no funciona:
     - Verifique que el archivo se llama exactamente .htpasswd
       (con el punto al inicio, sin extensión .txt)
     - Verifique que admin/.htaccess tiene:
         AuthType Basic
         AuthName "Panel de administración"
         AuthUserFile /ruta/absoluta/al/admin/.htpasswd
         Require valid-user

     La ruta absoluta en cPanel suele ser:
       /home/USUARIO_CPANEL/public_html/admin/.htpasswd
     Puede verla en cPanel → Información de cuenta.


--- SEGURIDAD ADICIONAL ---

  ✓ Use contraseñas de al menos 12 caracteres
  ✓ No comparta la contraseña por email sin cifrar
  ✓ Cambie la contraseña cada 6-12 meses
  ✓ Nunca incluya .htpasswd en el repositorio Git
  ✓ El archivo .htpasswd ya está en .gitignore

ADVERTENCIA: HTTP Basic Auth transmite credenciales
codificadas en Base64 (no cifradas). El sitio DEBE
usar HTTPS (SSL). El .htaccess ya incluye redirección
forzada a HTTPS.


========================================================
8. GESTIÓN DE CONTENIDO
========================================================

--- NOTICIAS ---
Las noticias se almacenan como archivos Markdown (.md)
en la carpeta news/data/

Formato del archivo (frontmatter YAML):
---
title_es: "Título en español"
title_en: "Title in English"
title_ru: "Заголовок на русском"
excerpt_es: "Resumen breve en español"
excerpt_en: "Brief summary in English"
excerpt_ru: "Краткое описание на русском"
date: "2026-04-15"
category: liturgy
status: published
image: uploads/foto.jpg
author: "P. [Nombre]"
---

Texto en español...

===EN===
Text in English...

===RU===
Текст на русском...

Categorías disponibles: liturgy | caritas | announce | event
Estados: published | draft


--- HORARIO DE MISAS ---
Edite el archivo data/schedule.json
El formato usa objetos multilinguies:

{
  "rows": [
    {
      "day":   { "es": "Domingo", "en": "Sunday", "ru": "Воскресенье" },
      "time":  "10:00",
      "type":  { "es": "Misa", "en": "Mass", "ru": "Месса" },
      "langs": ["ES", "EN"],
      "note":  { "es": "Misa principal", "en": "Main Mass", "ru": "Главная Месса" }
    }
  ]
}

Idiomas en "langs": ES | EN | RU | PL


--- GALERÍA ---
Suba imágenes a la carpeta uploads/
El sistema las muestra automáticamente.
Formatos soportados: .jpg, .jpeg, .png, .webp, .gif


========================================================
9. FORMULARIO DE CÁRITAS
========================================================

El formulario de solicitud de ayuda (caritas-form.php):

  - Límite de envío: 5 solicitudes por hora por IP
  - Las solicitudes se guardan en data/caritas/*.json
  - Se envía un email de notificación al párroco

Para configurar el email del párroco, edite caritas-form.php:
  Busque:  parish@example.com
  Cambie a: nombre@parroquia.org (email real)

SEGURIDAD: La carpeta data/caritas/ está bloqueada al
acceso público por data/.htaccess


========================================================
10. PREGUNTAS FRECUENTES
========================================================

P: ¿Cómo cambio el mapa de Google?
R: En index.html, busque:
     maps.google.com/maps?q=[LAT],[LNG]
   Reemplace [LAT] y [LNG] con las coordenadas de su iglesia.
   Ejemplo: maps.google.com/maps?q=19.4326,-99.1332&z=16&output=embed

P: ¿Cómo cambio la foto de fondo (hero)?
R: Reemplace el archivo pexe.jpg con su foto.
   Tamaño recomendado: 1920x1080px, menos de 500KB.
   Para optimizar: https://squoosh.app/

P: ¿Cómo añado un idioma nuevo?
R: Agregue la clave al objeto translations en index.html
   y en cada página. Añada un botón al lang-switcher.

P: El formulario de Cáritas no envía emails.
R: Verifique que su hosting tiene configurada la función
   mail() de PHP (muchos hostings compartidos lo limitan).
   Alternativa: use SMTP con PHPMailer.

P: ¿Cómo conecto mi página de Facebook?
R: En index.html, busque "yourparish" y reemplace con
   su usuario real de Facebook.

P: ¿Cómo cambio el calendario?
R: En index.html, busque el iframe de Google Calendar.
   Actualice el parámetro ctz= con su zona horaria.
   Ejemplo: ctz=America%2FMexico_City
   Lista de zonas: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

P: ¿Cómo añado donaciones online con Stripe?
R: Cree una cuenta en stripe.com → Payment Links.
   Reemplace el enlace en index.html:
     href="mailto:parish@example.com?subject=Donativo"
   con:
     href="https://buy.stripe.com/su_link_aqui"


========================================================
11. CRÉDITOS Y LICENCIA
========================================================

Plantilla desarrollada por:
  ✠ ORDER OF CHRIST'S PILGRIMS (OPC) ✠
  https://pilgrim.help

Tecnologías utilizadas:
  - Bootstrap 5.3  (MIT License)
  - Font Awesome 6.5 (Icons: CC BY 4.0, Code: MIT)
  - Quill Editor 1.3 (MIT License)
  - GLightbox 3.3 (MIT License)
  - Google Fonts: Cormorant Garamond, Lato

Uso libre para parroquias católicas.
Para soporte técnico: pilgrim.help

========================================================
                Ad Maiorem Dei Gloriam
========================================================
