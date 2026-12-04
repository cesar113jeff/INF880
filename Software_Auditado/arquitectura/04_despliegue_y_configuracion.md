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
- El portal publica un *Security Report* en `https://krayincrm.com/security-report/` y una política de divulgación a `sales@krayincrm.com`.
