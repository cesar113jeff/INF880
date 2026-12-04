# 01. Stack tecnológico y requisitos

> Diagrama relacionado (elaboración propia): [capas y patrones](assets/diagramas/01_capas_y_patrones.svg).

Fuente: `composer.json` y `package.json` de las ramas `master` y `2.2`, README de ambas ramas, y páginas *Requirements* / *Architecture Overview* de la documentación 2.2. Las cinco restricciones clave (PHP, Laravel, Sanctum, Prettus y Concord) son **idénticas en `master` y `2.2`**.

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
| `enshrined/svg-sanitize` | `^0.22.0` en `master`, `^1.0.0` en `2.2` | Saneamiento de SVG (superficie de subida) |
| `guzzlehttp/guzzle` | `^7.8` | Cliente HTTP (webhooks/integraciones) |
| `league/fractal` | `^0.21.0` | Transformación de respuestas API |
| `diglactic/laravel-breadcrumbs` | `^10.0` | Migas de pan de la UI |
| `khaled.alshamaa/ar-php` | `^6.3` en `master`, `^7.0` en `2.2` | Soporte de idioma árabe |

Dependencias de desarrollo declaradas: `laravel/pint`, `pestphp/pest ^3`, `phpunit/phpunit ^11`, `mockery`, `fakerphp/faker`, `laravel/sail`, `laravel/debugbar`, `spatie/laravel-ignition`, `krayin/krayin-package-generator`; la rama `2.2` añade `rector/rector ^2.8`, `phpstan/phpstan ^2.3` y `larastan/larastan ^3.14`.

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

## Discrepancias detectadas entre fuentes (corregido)

La comparación inicial era engañosa: la diferencia de PHP no era *README vs. documentación*, sino **entre ramas del repositorio**.

| Concepto | README `master` | README `2.2` | Documentación 2.2 / composer.json |
| --- | --- | --- | --- |
| PHP | 8.2 o superior | **8.3 o superior** | **8.3 o superior** / `^8.3` |
| Framework | Laravel (sin versión) | Laravel (sin versión) | Laravel `^12.0` |
| Base de datos | MySQL 8.0.32+ | MySQL 8.0.32+ o MariaDB 11.4 LTS+ | MySQL 8.0.32+ o MariaDB 11.4 LTS+ |

**Punto a verificar:** registrar en el informe la versión exacta (`php artisan --version`, `composer show krayin/laravel-crm`, cabecera de la UI).

## Verificación de la rama 2.2 (2026-12-04)

- `composer.json` (2.2): `php ^8.3`, `laravel/framework ^12.0`, `laravel/sanctum ^4.0`, `prettus/l5-repository ^3.0`, `konekt/concord ^1.17`, `platform.php = 8.3.30`. **`krayin/rest-api` no aparece** ni en `require` ni en `require-dev`.
- `package.json` (2.2): dependencias JS `laravel-echo ^2.6.1` y `pusher-js ^8.6.0`; en `devDependencies`: `@playwright/test ^1.64.0`, `axios ^1.6.4`, `laravel-vite-plugin ^1.0.0`, `vite ^6.4.3`, `fast-csv ^5.0.7`, `@fast-csv/format ^5.0.7`, `fast-check ^4.10.2`, `dotenv ^18.0.4`. **No declara Vue ni Tailwind**, aunque la documentación los describe como parte del stack. Registrar esta discrepancia y verificar los bundles reales.
- README (2.2): Apache 2 o NGINX, RAM ≥ 3 GB, PHP ≥ 8.3, Composer ≥ 2.5, MySQL ≥ 8.0.32, MariaDB ≥ 11.4 LTS (recomienda 11.8); licencia MIT (el enlace del README apunta a `blob/2.1/LICENSE`).
- Packagist: versión estable **v2.2.8** (2026-11-05), licencia MIT, 43 054 instalaciones, 24 230 stars y **9 advisories de seguridad** publicados.
- SonarCloud: *quality gate = passed*; la métrica de cobertura no está disponible. OpenSSF Scorecard: **8/10** (2026-11-30), con `Branch-Protection 6`, `CII-Best-Practices 0` y `Vulnerabilities 0` pese a 14 GHSA detectados. No mezclar el recuento de Packagist (9) con el de Scorecard (14): ámbitos y fechas distintos.

Fuentes: https://raw.githubusercontent.com/krayin/laravel-crm/2.2/composer.json · https://raw.githubusercontent.com/krayin/laravel-crm/2.2/package.json · https://github.com/krayin/laravel-crm/blob/2.2/README.md#requirements · https://packagist.org/packages/krayin/laravel-crm · https://sonarcloud.io/summary/new_code?id=krayin_laravel-crm · https://scorecard.dev/viewer/?uri=github.com/krayin/laravel-crm

## Nota de migración MySQL → MariaDB

La documentación advierte que un `mysqldump` de MySQL 8 no importa directamente en MariaDB porque MySQL etiqueta las tablas con `utf8mb4_0900_ai_ci`, collation inexistente en MariaDB; hay que reescribirlo a `utf8mb4_unicode_ci`. Tampoco se debe planear la migración mediante replicación: la replicación por filas de columnas `JSON` no funciona de MySQL a MariaDB.

**Observación para la auditoría de BD:** revisar collation real de las tablas y tipo de columnas `JSON` si se usa MariaDB.
