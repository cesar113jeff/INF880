# 06. Fuentes y trazabilidad

Fecha de consulta: **2026-12-04**. Versión de documentación consultada: **2.2** (el portal ofrece también Master, 2.1, 2.0 y 1.x). La página *Architecture Overview* y *Packages* indican *Last Updated: 10/16/2026*.

## Fuentes primarias

| # | Fuente | URL | Uso principal |
| --- | --- | --- | --- |
| F-01 | Repositorio oficial | https://github.com/krayin/laravel-crm | Código, README, licencia MIT, política de vulnerabilidades |
| F-02 | `composer.json` (rama master) | https://raw.githubusercontent.com/krayin/laravel-crm/master/composer.json | Dependencias, versiones, namespaces PSR-4, repositorios path |
| F-03 | Sitio web oficial | https://krayincrm.com/ | Posicionamiento del producto, funciones, extensiones, certificaciones, security report |
| F-04 | Developer Portal | https://devdocs.krayincrm.com/ | índice general y acceso al resto de páginas |
| F-05 | Architecture Overview | https://devdocs.krayincrm.com/2.2/architecture/overview.html | Stack, principios, repositorios, UI, eventos, estructura de módulo |
| F-06 | Packages | https://devdocs.krayincrm.com/2.2/architecture/packages.html | Lista de los 19 paquetes incluidos |
| F-07 | Requirements | https://devdocs.krayincrm.com/2.2/introduction/requirements.html | PHP, extensiones, `php.ini`, MySQL/MariaDB, collation |
| F-08 | Installation | https://devdocs.krayincrm.com/2.2/introduction/installation.html | Métodos de instalación, document root, `.env`, Docker, hosting |
| F-09 | Best Security Practices | https://devdocs.krayincrm.com/2.2/digging-deeper/security-practice.html | Hardening, cabeceras, monitorización, credenciales |
| F-10 | Explore the REST API | https://devdocs.krayincrm.com/2.2/api/getting-started-with-the-api.html | Sanctum, endpoints, Swagger UI, demo |
| F-11 | Access Control List | https://devdocs.krayincrm.com/2.2/packages/create-acl.html | `acl.php`, `bouncer()`, verificación de permisos |
| F-12 | Events Listeners | https://devdocs.krayincrm.com/2.2/digging-deeper/events.html | Convención before/after y catálogo de eventos |
| F-13 | Custom Attributes | https://devdocs.krayincrm.com/2.2/custom-attributes/custom-attribute.html | Tipos de campo, validaciones, grupos de atributos |
| F-14 | Getting Started (paquetes) | https://devdocs.krayincrm.com/2.2/packages/create-package.html | Estructura de paquete, generator, providers |
| F-15 | README del repositorio | https://raw.githubusercontent.com/krayin/laravel-crm/master/README.md | Requisitos (versión anterior), credenciales por defecto, licencia |
| F-16 | Repository | https://devdocs.krayincrm.com/2.2/packages/store-data-through-repositories.html | Repositorios Prettus, contratos Concord, métodos comunes |
| F-17 | DataGrid | https://devdocs.krayincrm.com/2.2/packages/datagrid.html | Columnas, filtros, acciones y paginación |
| F-18 | Migrations | https://devdocs.krayincrm.com/2.2/packages/create-migrations.html | Esquema, `loadMigrationsFrom()`, migrate/rollback/status |
| F-19 | Dashboard Reporting | https://devdocs.krayincrm.com/2.2/digging-deeper/dashboard-reporting.html | Helpers de informes, períodos y alcance de datos por usuario |
| F-20 | Upgrade Guide | https://devdocs.krayincrm.com/2.2/prologue/upgrade-guide.html | Procedimiento de actualización, backups, APP_KEY, seeders |

## Fuentes complementarias citadas en la documentación (no analizadas en detalle)

- Guía de usuario: https://docs.krayincrm.com/
- Foro: https://forums.krayincrm.com/
- Extensiones: https://krayincrm.com/extensions/
- Demo: https://demo.krayincrm.com/
- API Explorer: https://apidoc.krayincrm.com/api/documentation
- Security Report: https://krayincrm.com/security-report/
- Instrucciones para agentes: https://devdocs.krayincrm.com/agents.txt
- Krayin Package Generator: https://github.com/krayin/krayin-package-generator
- Agent Skills: https://github.com/krayin/agent-skills

## Limitaciones de la investigación

- No se ha clonado ni ejecutado el software: el análisis es **documental** sobre fuentes públicas. Las afirmaciones sobre el entorno auditado son hipótesis marcadas como *observación* o *punto a verificar*.
- La API de GitHub devolvió `403` al consultar el árbol de directorios; la estructura de paquetes se infiere de `composer.json` y de la documentación oficial, no de un listado directo del repositorio.
- El README del repositorio y la documentación 2.2 difieren en requisitos de PHP y motor de BD; no se ha podido determinar cuál corresponde al despliegue auditado.
- Los certificados y claims del sitio web (ISO 27001, SOC 2, CMMI 3, GDPR) corresponden a **Webkul** como organización; no deben interpretarse como certificación del despliegue concreto sin verificarlo.
- No se encontró ningún diagrama de arquitectura oficial en las fuentes consultadas. Los cinco diagramas de `assets/diagramas/` son elaboración propia derivada de los textos oficiales y están acompañados de sus fuentes `.dot` editables.
- La guía de migraciones afirma portabilidad a PostgreSQL y SQLite, pero *Requirements* solo declara soporte oficial para MySQL y MariaDB.

## Verificación adicional de fuentes (2026-12-04)

| ID | Fuente | URL | Estado |
| --- | --- | --- | --- |
| F-21 | Modelo mental (ancla `#mental-model`) | https://devdocs.krayincrm.com/2.2/architecture/#mental-model | OK |
| F-22 | Layout estándar de paquete | https://devdocs.krayincrm.com/2.2/packages/#standard-package-layout | OK |
| F-23 | Concord (Contract + Model + Proxy) | https://devdocs.krayincrm.com/2.2/packages/create-models.html | OK |
| F-24 | Controllers | https://devdocs.krayincrm.com/2.2/packages/controllers.html | OK |
| F-25 | Helpers (`core()`) | https://devdocs.krayincrm.com/2.2/digging-deeper/helpers.html | OK; la URL `packages/helpers.html` es 404 |
| F-26 | Validation | https://devdocs.krayincrm.com/2.2/packages/validation.html | OK |
| F-27 | Routes | https://devdocs.krayincrm.com/2.2/packages/routes.html | OK |
| F-28 | Blade Components | https://devdocs.krayincrm.com/2.2/packages/blade-components.html | OK; sin iconografía SVG |
| F-29 | Contribution Guide (seguridad, ramas, estilo) | https://devdocs.krayincrm.com/2.2/prologue/contribution-guide.html | OK; anclas `#security-vulnerabilities` y `#branch-selection` |
| F-30 | Data Transfer | https://devdocs.krayincrm.com/2.2/digging-deeper/data-transfer.html | OK |
| F-31 | Email Inbound Parse | https://devdocs.krayincrm.com/2.2/digging-deeper/email-inbound-parse.html | OK |
| F-32 | AI Context Files | https://devdocs.krayincrm.com/2.2/introduction/ai-context.html | OK; `llms.txt` y `llms-full.txt` |
| F-33 | Agent Skills | https://devdocs.krayincrm.com/2.2/introduction/skills.html | OK; en 2.2 están dentro del core |
| F-34 | `composer.json` rama 2.2 | https://raw.githubusercontent.com/krayin/laravel-crm/2.2/composer.json | OK |
| F-35 | `package.json` rama 2.2 | https://raw.githubusercontent.com/krayin/laravel-crm/2.2/package.json | OK; sin Vue/Tailwind declarados |
| F-36 | README rama 2.2 | https://github.com/krayin/laravel-crm/blob/2.2/README.md#requirements | OK; PHP ≥8.3 |
| F-37 | `.env.example` rama 2.2 | https://raw.githubusercontent.com/krayin/laravel-crm/2.2/.env.example | OK |
| F-38 | `config/` rama 2.2 | https://github.com/krayin/laravel-crm/tree/2.2/config | OK; 23 archivos |
| F-39 | Repo `krayin/rest-api` | https://github.com/krayin/rest-api | OK; paquete separado, requiere v2.2.6 |
| F-40 | Packagist | https://packagist.org/packages/krayin/laravel-crm | OK; v2.2.8, MIT, 9 advisories |
| F-41 | SonarCloud | https://sonarcloud.io/summary/new_code?id=krayin_laravel-crm | OK (SPA; quality gate vía badge/API) |
| F-42 | OpenSSF Scorecard | https://scorecard.dev/viewer/?uri=github.com/krayin/laravel-crm | OK (SPA); 8/10 vía API |
| F-43 | Historial y releases 2.2 | https://github.com/krayin/laravel-crm/commits/2.2 · https://github.com/krayin/laravel-crm/releases | OK |
| F-44 | Repo de documentación | https://github.com/krayin/krayin-docs | OK |
| F-45 | Docker Hub oficial | https://hub.docker.com/r/webkul/krayin | OK |
| F-46 | Cloud hosting | https://krayincrm.com/crm-cloud-hosting | OK |
| F-47 | HelpDesk UVdesk | https://webkul.uvdesk.com/en/ | OK; general de Webkul, no exclusivo de Krayin |
| F-48 | Página `/features/` | https://krayincrm.com/features/ | **404**; usar la home, sección *The Functional Core of Krayin* |
| F-49 | Brandfetch | https://brandfetch.com/krayincrm.com | **403 y fuente de terceros**, no oficial |

## Correcciones resultantes de la verificación

1. La discrepancia de PHP era entre ramas (`master` 8.2 / `2.2` 8.3), no entre README y documentación.
2. `packages/helpers.html` no existe: la página es `digging-deeper/helpers.html`.
3. El ancla correcta de Docker en 2.2 es `#method-—-docker` (guion largo); la página `/2.0/introduction/docker.html` existe pero es de la versión 2.0.
4. La guía de seguridad no publica un CVSS numérico, sino una estimación cualitativa y una severidad «estilo CVSS» asignada por el equipo.
5. `/features/` da 404; Brandfetch es un servicio de terceros, no una fuente oficial.
6. En 2.2 las Agent Skills se distribuyen dentro del core (`AGENTS.md`, `.claude/skills/`, `.cursor/`, `.codex/`, `.kilocode/`); el repo `krayin/agent-skills` corresponde al flujo antiguo.
7. La documentación contiene inconsistencias internas de nombres (`app.admin_url` vs `app.admin_path`; `Routes/admin-routes.php` vs `Routes/routes.php`).
