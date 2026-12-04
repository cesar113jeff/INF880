# 01. Stack tecnológico y requisitos

> Diagrama relacionado (elaboración propia): [capas y patrones](assets/diagramas/01_capas_y_patrones.svg).

Fuente: `composer.json` de la rama `master` del repositorio, README del repositorio y páginas *Requirements* / *Architecture Overview* de la documentación 2.2.

## Pila principal

| Capa | Tecnología | Evidencia |
| --- | --- | --- |
| Lenguaje servidor | PHP `^8.3` (plataforma fijada en `8.3.30` en `composer.json`) | composer.json, Requirements 2.2 |
| Framework backend | Laravel `^12.0` | composer.json |
| ORM | Eloquent (incluido en Laravel) | Architecture Overview |
| Capa de datos | `prettus/l5-repository ^3.0` | composer.json, Architecture Overview |
| Contratos/proxies de paquetes | `konekt/concord ^1.17` | composer.json, DevDocs portal |
| Frontend | Vue.js + Tailwind CSS | Architecture Overview, README |
| Plantillas | Blade Components (namespace `admin::`) | Architecture Overview |
| Autenticación API | `laravel/sanctum ^4.0` | composer.json, REST API guide |
| Documentación API | L5-Swagger (generada desde anotaciones) | REST API guide |
| Servidor web | Nginx + PHP-FPM (recomendado) o Apache 2 | Requirements 2.2 |
| Base de datos | MySQL 8.0.32+ **o** MariaDB 11.4 LTS+ | Requirements 2.2 |
| Cachilla/colas | Laravel queue (requerida por DataTransfer); Redis mencionado en hardening | DataTransfer, Security Practices |

## Dependencias Composer declaradas (`require`)

| Paquete | Versión | Función probable en la arquitectura |
| --- | --- | --- |
| `laravel/framework` | `^12.0` | Núcleo de la aplicación |
| `php` | `^8.3` | Lenguaje |
| `konekt/concord` | `^1.17` | Contratos y proxies entre paquetes |
| `prettus/l5-repository` | `^3.0` | Implementación del Repository Pattern |
| `laravel/sanctum` | `^4.0` | Tokens de API |
| `laravel/ui` | `^4.6` | Autenticación/blade de Laravel |
| `laravel/tinker` | `^2.10` | REPL de desarrollo |
| `barryvdh/laravel-dompdf` | `^3.1` | Generación de PDF |
| `mpdf/mpdf` | `^8.2` | Generación de PDF |
| `maatwebsite/excel` | `^3.1` | Importación/exportación XLSX/CSV |
| `smalot/pdfparser` | `^2.11` | Lectura de PDF |
| `webklex/laravel-imap` | `^6.0` | Correo entrante (IMAP) |
| `enshrined/svg-sanitize` | `^0.22.0` | Saneamiento de SVG (superficie de subida) |
| `guzzlehttp/guzzle` | `^7.8` | Cliente HTTP (webhooks/integraciones) |
| `league/fractal` | `^0.21.0` | Transformación de respuestas API |
| `diglactic/laravel-breadcrumbs` | `^10.0` | Migas de pan de la UI |
| `khaled.alshamaa/ar-php` | `^6.3` | Soporte de idioma árabe |

Dependencias de desarrollo declaradas: `laravel/pint`, `pestphp/pest ^3`, `phpunit/phpunit ^11`, `mockery`, `fakerphp/faker`, `laravel/sail`, `laravel/debugbar`, `spatie/laravel-ignition`, `krayin/krayin-package-generator`.

**Observación:** la lista anterior son dependencias *declaradas*; la versión efectivamente instalada debe verificarse con `composer show` sobre el despliegue auditado.

## Requisitos de servidor (documentación 2.2)

| Concepto | Requisito |
| --- | --- |
| Servidor web | Apache 2 o NGINX; **recomendado NGINX + PHP-FPM** |
| RAM | 3 GB o más |
| PHP | 8.3 o superior |
| Composer | 2.5 o superior |
| Extensiones PHP | `intl` (localización) e `gd` (imágenes) |
| `memory_limit` | 4 G o superior (composer e importaciones masivas) |
| `max_execution_time` | 360 s o superior (importaciones/exportaciones largas) |
| `date.timezone` | Zona horaria local configurada |
| MySQL | 8.0.32 o superior |
| MariaDB | 11.4 LTS o superior (11.8 LTS recomendada; ≤10.6 sin soporte) |
| Collation | `utf8mb4_unicode_ci` |

## Discrepancias detectadas entre fuentes

| Concepto | README del repo | Documentación 2.2 / composer.json |
| --- | --- | --- |
| PHP | 8.2 o superior | 8.3 o superior / `^8.3` |
| Framework | Laravel (sin versión) | Laravel `^12.0` |
| Base de datos | MySQL 8.0.32+ | MySQL 8.0.32+ **o** MariaDB 11.4 LTS+ |

**Punto a verificar:** la rama `master` del repositorio y la documentación `2.2` pueden no coincidir con la versión desplegada. Registrar en el informe la versión exacta (`php artisan --version`, `composer show krayin/laravel-crm`, cabecera de la UI).

## Nota de migración MySQL → MariaDB

La documentación advierte que un `mysqldump` de MySQL 8 no importa directamente en MariaDB porque MySQL etiqueta las tablas con `utf8mb4_0900_ai_ci`, collation inexistente en MariaDB; hay que reescribirlo a `utf8mb4_unicode_ci`. Tampoco se debe planear la migración mediante replicación: la replicación por filas de columnas `JSON` no funciona de MySQL a MariaDB.

**Observación para la auditoría de BD:** revisar collation real de las tablas y tipo de columnas `JSON` si se usa MariaDB.
