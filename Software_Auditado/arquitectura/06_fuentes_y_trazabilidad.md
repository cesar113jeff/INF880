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
