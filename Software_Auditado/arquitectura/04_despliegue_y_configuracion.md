# 04. Despliegue y configuración

> Diagrama relacionado (elaboración propia): [despliegue](assets/diagramas/03_despliegue.svg). Recurso oficial: [captura del panel de administración](assets/imagenes/oficiales/dashboard.png).

Fuente: *Installation* y *Requirements* (DevDocs 2.2), README del repositorio, *Best Security Practices*.

## 4.1 Modelo de despliegue

Aplicación Laravel autoalojada. El **document root del servidor debe apuntar a `laravel-crm/public/`**, nunca a la raíz del proyecto. El archivo de entrada es `public/index.php`.

Rutas de document root por defecto citadas:

| Sistema | NGINX | Apache |
| --- | --- | --- |
| macOS (Homebrew) | `/opt/homebrew/var/www/` (Apple Silicon), `/usr/local/var/www/` (Intel) | igual |
| Windows | `C:\nginx\html\` | `C:\Apache24\htdocs\` |
| Linux | `/var/www/` | `/var/www/html/` |

Esquema NGINX + PHP-FPM documentado (elementos relevantes):

```nginx
server {
    listen 80;
    server_name krayin.local;
    root /var/www/laravel-crm/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

Para Apache se requiere `mod_rewrite`, `AllowOverride All` en `<Directory .../public>` y `Require all granted`.

## 4.2 Métodos de instalación documentados

| Método | Descripción | Observaciones de seguridad |
| --- | --- | --- |
| 1 — Asistido por IA | Instrucciones machine-readable en `https://devdocs.krayincrm.com/agents.txt` y `/for/agents.html` | La propia guía advierte revisar los comandos propuestos antes de aprobarlos |
| 2 — Instalador GUI | `composer create-project krayin/laravel-crm` o ZIP, luego asistente web | Requiere que el servidor apunte a `public/` |
| 3 — Composer CLI (recomendado) | `composer create-project` + `php artisan krayin-crm:install` | Solicita nombre, URL, locale, moneda, BD y credenciales de administrador |
| 4 — Docker | Imagen `webkul/krayin:latest` o `docker-compose.yml` con Nginx/Apache, MySQL 8.0 y phpMyAdmin | Los ejemplos usan `MYSQL_ROOT_PASSWORD: root`, `PMA_USER: root`, `PMA_PASSWORD: root` y mapean 3306/8080 |
| 5 — Hosting compartido | Subir ZIP (incluido `.env.example`), permisos en `storage/` y `bootstrap/cache/` | La guía menciona FTP para la subida, mientras las prácticas de seguridad recomiendan desactivar FTP |

**Observación:** los valores por defecto de Docker y las credenciales de administrador del README (`admin@example.com` / `admin123`) son ejemplos de instalación. Deben considerarse hallazgos si están presentes en producción.

## 4.3 Variables y ajustes

- `.env`: `APP_URL`, parámetros de correo y base de datos; `DB_CONNECTION=mysql` o `mariadb` (este último activa el driver y gramática MariaDB de Laravel; tras cambiar, `php artisan config:clear`).
- `SANCTUM_STATEFUL_DOMAINS`: dominios autorizados para tokens (solo si se instala la API REST).
- Collation de BD: `utf8mb4_unicode_ci`.

```sql
CREATE DATABASE krayin
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

- `php.ini`: `memory_limit=4G`, `max_execution_time=360`, `date.timezone=<zona local>`; aplicar tanto en CLI como en FPM.
- Permisos de escritura: `storage/` y `bootstrap/cache/`.
- Producción: `composer install --no-dev` para retirar dependencias de desarrollo (debugbar, Ignition, Pest…).

**Punto a verificar:** presencia de `APP_DEBUG=true`, debugbar o Ignition en producción; exposición de `.env`, `.git`, dumps SQL y archivos ZIP; permisos reales de `storage/` y `bootstrap/cache/`.

## 4.4 Arranque y mantenimiento

Comandos citados en la documentación:

| Comando | Uso |
| --- | --- |
| `php artisan krayin-crm:install` | Instalación interactiva |
| `php artisan serve` | Servidor local de desarrollo |
| `php artisan route:clear`, `optimize:clear`, `config:clear` | Limpieza de cachés |
| `php artisan l5-swagger:generate` | Regenerar especificación de la API |
| `php artisan krayin-rest-api:install` | Instalar el paquete de API REST |
| `php artisan optimize` | Optimización tras añadir paquetes |
| `php artisan about` | Verificar providers registrados |

## 4.5 Implicaciones para la auditoría documental

- La arquitectura depende de **servicios externos**: servidor web, PHP-FPM, base de datos, colas, correo (SMTP/IMAP), Redis opcional y extensiones/integraciones (WhatsApp, VoIP, Google, multi-tenant). Cada uno amplía la superficie a auditar.
- El README anuncia modalidades **Cloud**, **Multi Tenant SaaS** y extensiones de terceros. Si el despliegue auditado utiliza alguna, su modelo de responsabilidad y aislamiento de datos cambia respecto al autoalojamiento.
- El portal publica un *Security Report* en `https://krayincrm.com/security-report/`. El README indica `sales@krayincrm.com` para vulnerabilidades, pero la *Contribution Guide* 2.2 prefiere un ticket UVdesk (https://webkul.uvdesk.com/en/, asunto `[Security] ...`, producto *Krayin CRM*); ver 05.

## Verificación de configuración (2026-12-04)

### `.env.example` de la rama 2.2

Fuente: https://raw.githubusercontent.com/krayin/laravel-crm/2.2/.env.example — valores por defecto relevantes para la auditoría:

| Variable | Valor por defecto |
| --- | --- |
| `APP_ENV` / `APP_DEBUG` | `local` / `true` |
| `APP_URL` / `APP_TIMEZONE` | `http://localhost` / `Asia/Kolkata` |
| `LOG_CHANNEL` / `LOG_LEVEL` | `stack` / `debug` |
| `DB_CONNECTION` / `DB_HOST` / `DB_DATABASE` / `DB_USERNAME` | `mysql` / `127.0.0.1` / `laravel-crm` / `root` |
| `BROADCAST_DRIVER` / `CACHE_DRIVER` / `QUEUE_CONNECTION` / `SESSION_DRIVER` | `log` / `file` / `sync` / `file` |
| `SESSION_LIFETIME` | `120` minutos |
| `MAIL_MAILER` / `MAIL_HOST` / `MAIL_PORT` | `smtp` / `mailhog` / `1025` |
| `MAIL_RECEIVER_DRIVER` | `sendgrid` |
| `NOTIFICATION_DRIVER` | `polling` (intervalo 30) |

**No aparecen variables `SANCTUM_*`** en `.env.example` de 2.2: se añaden solo al instalar `krayin/rest-api`. Todos los valores sensibles están vacíos o son placeholders. **Hallazgo a verificar:** `APP_DEBUG=true`, `LOG_LEVEL=debug`, `QUEUE_CONNECTION=sync` y `DB_USERNAME=root` en producción.

### Directorio `config/` de la rama 2.2

23 archivos: `app.php`, `auth.php`, `breadcrumbs.php`, `broadcasting.php`, `cache.php`, `concord.php`, `cors.php`, `database.php`, `filesystems.php`, `hashing.php`, `imap.php`, `krayin-vite.php`, `logging.php`, `mail-receiver.php`, `mail.php`, `notifications.php`, `queue.php`, `repository.php`, `sanctum.php`, `services.php`, `session.php`, `tinker.php` y `view.php`. Fuente: https://github.com/krayin/laravel-crm/tree/2.2/config

### Docker: corrección de la versión citada

La página `/2.0/introduction/docker.html` **existe**, pero en 2.2 Docker está integrado en https://devdocs.krayincrm.com/2.2/introduction/installation.html#method-—-docker (el ancla contiene un guion largo `—`, no `#method-docker`). Citar siempre la de 2.2. Imagen oficial: https://hub.docker.com/r/webkul/krayin

### Otros recursos verificados

- Cloud hosting gestionado: https://krayincrm.com/crm-cloud-hosting
- Repositorio de la documentación: https://github.com/krayin/krayin-docs
- API REST como proyecto separado: https://github.com/krayin/rest-api — requiere Krayin **v2.2.6**, añade `L5_SWAGGER_UI_PERSIST_AUTHORIZATION` y expone Swagger en `/public/api/admin/documentation`.
- Referencia de dependencias que cambian entre versiones: https://devdocs.krayincrm.com/2.2/prologue/upgrade-guide.html#dependency-reference
