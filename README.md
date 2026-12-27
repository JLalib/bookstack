# 📚 BookStack: Plataforma de documentación y wiki autohospedada

[![GitHub](https://img.shields.io/github/stars/BookStackApp/BookStack?style=for-the-badge)](https://github.com/BookStackApp/BookStack)
[![Docker](https://img.shields.io/docker/pulls/bookstackapp/bookstack?style=for-the-badge)](https://hub.docker.com/r/bookstackapp/bookstack)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/BookStackApp/BookStack/blob/development/LICENSE)

## 📋 Descripción general
BookStack es una aplicación open source diseñada para crear, organizar y compartir documentación técnica, wikis internas y bases de conocimiento. El proyecto estructura la información en estanterías, libros, capítulos y páginas, ofreciendo una experiencia de navegación similar a una biblioteca digital. Está desarrollado en PHP utilizando el framework Laravel y su interfaz frontend emplea tecnologías modernas como CodeMirror 6 para edición, Sass para estilos y TypeScript para lógica de cliente.

## ✨ Características principales
- Organización jerárquica: Contenido estructurado en estanterías, libros, capítulos y páginas para una navegación intuitiva tipo biblioteca.
- Editor dual: Soporte para edición WYSIWYG y Markdown con CodeMirror 6, resaltado de sintaxis para múltiples lenguajes y previsualización en tiempo real.
- Búsqueda y versionado: Búsqueda full-text integrada y historial de revisiones por página con comparación de cambios.
- Control de acceso: Sistema de permisos basado en roles para estanterías, libros y páginas, con soporte para autenticación LDAP/SAML/OIDC mediante configuración.
- Adjuntos e imágenes: Gestión de archivos e imágenes con almacenamiento local o S3-compatible, procesamiento de imágenes y inserción arrastrar-y-soltar.
- API REST y webhooks: API documentada para integración externa y webhooks para eventos como creación, actualización o eliminación de contenido.
- Multiidioma y personalización: Interfaz traducida a múltiples idiomas, temas personalizables y opciones de branding mediante variables de entorno y configuración.
- Despliegue con Docker: Imagen oficial y configuración Docker Compose para desarrollo; documentación para despliegue en producción con contenedores.

## 📋 Requisitos del sistema
- Docker y Docker Compose (para despliegue contenedorizado)
- MySQL 8.4 o MariaDB compatible (base de datos relacional)
- PHP 8.2+ con extensiones requeridas por Laravel (PDO, OpenSSL, Mbstring, Tokenizer, XML, Ctype, JSON, BCMath, Fileinfo, GD o Imagick)
- Node.js 22+ y npm (para compilación de assets frontend en desarrollo)
- Servidor web compatible (Nginx/Apache) para producción con PHP-FPM
- Mínimo 1 GB RAM y 2 vCPU recomendados para instancias pequeñas

## 🐳 Instalación

```bash
git clone https://github.com/BookStackApp/BookStack.git
cd BookStack
cp .env.example .env
# Edita .env con tus valores reales (APP_URL, credenciales de base de datos, configuración de correo, etc.)
docker compose up -d
# La aplicación estará en http://localhost:${DEV_PORT:-8080}
# Mailhog UI en http://localhost:${DEV_MAIL_PORT:-8025}
docker compose exec app php artisan key:generate --force
docker compose exec app php artisan migrate --force
```

```yaml
version: '3.8'

services:
  app:
    image: bookstackapp/bookstack:latest
    container_name: bookstack-app
    restart: unless-stopped
    depends_on:
      - db
    environment:
      - DB_HOST=db
      - DB_DATABASE=bookstack
      - DB_USERNAME=bookstack
      - DB_PASSWORD=bookstack
      - APP_URL=http://localhost:8080
      - DEV_PORT=8080
      - DEV_MAIL_PORT=8025
      - MAIL_DRIVER=smtp
      - MAIL_HOST=mailhog
      - MAIL_PORT=1025
    ports:
      - "${DEV_PORT:-8080}:80"
    volumes:
      - bookstack_storage:/var/www/bookstack/storage
      - bookstack_uploads:/var/www/bookstack/public/uploads

  db:
    image: mysql:8.4
    container_name: bookstack-db
    restart: unless-stopped
    environment:
      - MYSQL_ROOT_PASSWORD=rootpassword
      - MYSQL_DATABASE=bookstack
      - MYSQL_USER=bookstack
      - MYSQL_PASSWORD=bookstack
    volumes:
      - bookstack_db:/var/lib/mysql

  node:
    image: node:22
    container_name: bookstack-node
    depends_on:
      - app
    volumes:
      - .:/var/www/bookstack
    working_dir: /var/www/bookstack
    command: sh -c "npm ci && npm run production"

  mailhog:
    image: mailhog/mailhog:latest
    container_name: bookstack-mailhog
    restart: unless-stopped
    ports:
      - "${DEV_MAIL_PORT:-8025}:8025"

volumes:
  bookstack_storage:
  bookstack_uploads:
  bookstack_db:
```

## ⚙️ Configuración
1. Almacenamiento: Por defecto usa almacenamiento local (`STORAGE_TYPE=local`). Para S3-compatible, configura `STORAGE_TYPE=s3` y las variables `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_BUCKET`, `AWS_URL`.
2. Correo SMTP: Define `MAIL_DRIVER=smtp` y completa `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION` (tls/ssl/null).
3. URL de la aplicación: Si cambias `APP_URL`, ejecuta `php artisan bookstack:update-url https://antigua.url https://nueva.url`.
4. Autenticación externa: Soporte LDAP/OIDC/SAML mediante paquetes Laravel Socialite y configuración adicional.
5. Tareas programadas y colas: Configura el programador de Laravel (cron) para ejecutar `php artisan schedule:run` cada minuto. Para colas, usa `php artisan queue:work --sleep=3 --tries=3`.

## 🚀 Primeros pasos
1. Clona el repositorio oficial y copia el archivo de ejemplo de variables de entorno.
2. Ajusta los valores en `.env` según tu entorno (`APP_URL`, credenciales de base de datos, configuración de correo, etc.).
3. Levanta los servicios con `docker compose up -d`.
4. Genera la clave de aplicación y ejecuta las migraciones: `docker compose exec app php artisan key:generate --force` y `docker compose exec app php artisan migrate --force`.
5. Compila los assets frontend (producción): `docker compose exec app npm ci` y `docker compose exec app npm run production`.
6. Accede a BookStack en `http://localhost:8080`. El primer usuario registrado se convierte en administrador automáticamente.

## 💡 Casos de uso
- Documentación técnica de proyectos software con versionado y búsqueda
- Wiki interna para equipos de ingeniería, soporte o recursos humanos
- Base de conocimiento pública o privada para clientes y partners
- Manuales de procesos y procedimientos operativos estandarizados
- Portafolio de documentación de APIs con ejemplos de código y Markdown
- Gestión de notas de reunión, decisiones y arquitectura (ADR)

## 🔒 Acceso remoto seguro (opcional)
Para acceder de forma segura desde fuera de tu red local, se recomienda utilizar un túnel como Cloudflare Tunnel, Tailscale o WireGuard, o bien configurar un proxy inverso (Nginx Proxy Manager, Traefik) con certificados SSL/TLS mediante Let's Encrypt. No expongas el contenedor directamente a Internet sin autenticación y cifrado adecuados.

## 🛠️ Gestión y mantenimiento
- Actualización de versión: Actualiza el código (`git pull` o `docker compose pull`), reconstruye la imagen si es necesario (`docker compose build`), ejecuta migraciones (`php artisan migrate --force`) y limpia cachés (`php artisan cache:clear`, `php artisan config:clear`, `php artisan view:clear`).
- Copia de seguridad: Realiza copias de la base de datos con `mysqldump` y del directorio de almacenamiento (`storage/` y `public/uploads/` si usas local). Automatiza con scripts cron y almacena en ubicación remota.
- Limpieza de cachés y optimización: Ejecuta periódicamente `php artisan optimize`, `php artisan route:cache`, `php artisan config:cache`, `php artisan view:cache` y `composer dump-autoload -o`.
- Monitoreo de salud: Expone endpoint de health check en `/health` (requiere configuración de ruta). Integra con Prometheus/Grafana o Uptime Kuma.

## 📝 Licencia
MIT: https://github.com/BookStackApp/BookStack/blob/development/LICENSE

Nota final: Más detalles en el post [BookStack: Plataforma de documentación y wiki autohospedada](https://genbyte.blogspot.com/2026/12/bookstack-plataforma-de-documentacion-y.html)