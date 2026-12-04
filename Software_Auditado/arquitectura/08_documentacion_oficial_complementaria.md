# 08. Documentación oficial complementaria

Ampliación de las guías oficiales 2.2 no cubiertas en los documentos 01–06. Consulta: 2026-12-04.

## 8.1 Repository (acceso a datos)

Fuente: https://devdocs.krayincrm.com/2.2/packages/store-data-through-repositories.html

- Todo modelo tiene un repositorio derivado de `Webkul\Core\Eloquent\Repository`, construido sobre Prettus L5.
- El método `model()` devuelve el **contrato** (p. ej. `\Webkul\Example\Contracts\Example::class`), no la clase del modelo. Concord resuelve el contrato a la implementación registrada en `config/concord.php`, lo que permite sustituir modelos sin reescribir consumidores.
- Inyección por contenedor en el constructor del controlador; el controlador desconoce el Eloquent subyacente.
- Métodos habituales: `all()`, `find()`, `findOrFail()`, `findWhere()`, `findWhereIn()`, `first()`, `create()`, `update()`, `delete()`, `paginate()`, `with()`.
- Las consultas con lógica propia deben nombrarse como métodos del repositorio para mantener el controlador delgado.

**Implicación de auditoría:** la sustitución de modelos mediante contratos Concord amplía la superficie de configuración a revisar (`config/concord.php`); un contrato mal enlazado puede redirigir operaciones a otra implementación.

## 8.2 DataGrid

Fuente: https://devdocs.krayincrm.com/2.2/packages/datagrid.html

- Clase base `Webkul\DataGrid\DataGrid`; se extienden tres métodos: `prepareQueryBuilder()`, `prepareColumns()` y `prepareActions()`; opcional `prepareMassActions()`.
- `prepareQueryBuilder()` usa `DB::table(...)` y `addFilter()`; el filtro requiere el nombre fully-qualified de la columna (importante con joins).
- Columnas: `index`, `label`, `type` (`string`, `integer`, `number`, `boolean`, `date`, `datetime`, `dropdown`), `searchable`, `sortable`, `filterable` y `closure` para formatear celdas.
- Acciones por fila: `title`, `method` (`GET`/`DELETE`), `route` y `confirm_text`; las acciones masivas aparecen sobre la tabla.
- Propiedades globales: `$index`, `$sortOrder`, `$enableAction`, `$enableMassAction`, `$paginate`, `$itemsPerPage`, `$enableFilterMap`.
- El controlador resuelve el grid con `datagrid(Clase::class)->process()` en peticiones AJAX; la vista usa `<x-admin::datagrid :src="route(...)">`.
- Múltiples grids en una misma página se namespacian automáticamente para no mezclar parámetros.

**Implicación de auditoría:** los filtros y ordenación se construyen a partir de parámetros de petición; verificar que los `type` y `addFilter()` eviten inyección y que las acciones masivas estén protegidas por ACL.

## 8.3 Migraciones

Fuente: https://devdocs.krayincrm.com/2.2/packages/create-migrations.html

- Las migraciones usan `Schema`/`Blueprint` de Laravel y se guardan en `packages/Webkul/<Package>/src/Database/Migrations/`.
- Se registran con `$this->loadMigrationsFrom(...)` dentro de `boot()` del service provider; sin esa llamada Laravel no las descubre.
- Comandos: `php artisan migrate`, `migrate:rollback`, `migrate:status`.
- La documentación afirma que la misma migración funciona en MySQL, MariaDB, PostgreSQL y SQLite, aunque *Requirements* solo declara soporte oficial para MySQL y MariaDB.

**Implicación de auditoría:** contrastar la afirmación de portabilidad con los motores realmente soportados; revisar que exista `down()` para cada `up()` y que el estado de migraciones esté sincronizado con el esquema real.

## 8.4 Dashboard Reporting y alcance de datos

Fuente: https://devdocs.krayincrm.com/2.2/digging-deeper/dashboard-reporting.html

- Helpers bajo `Webkul\Admin\Helpers\Reporting`: `Lead`, `Quote`, `Person`, `Product`, `Activity`, `Organization`, todos extendiendo `AbstractReporting`.
- El período se fija con `setStartDate()` / `setEndDate()`; las fechas futuras se recortan a `now()` y un rango invertido se corrige (el inicio se iguala al fin).
- `getTimeInterval()` agrupa por meses (>5 meses), semanas (>6 semanas) o días (<6 semanas) usando `MONTH`, `WEEK` o `DAYOFYEAR`.
- **Control crítico:** `bouncer()->getAuthorizedUserIds()` devuelve `null` si el usuario ve todo, o los IDs a los que está restringido. La guía advierte explícitamente: *"Scope every helper that reports on owned records"*; `Person` y `Product` lo aplican, pero cualquier helper propio o extendido debe hacerlo o mostrará cifras globales a usuarios limitados.

**Hallazgo preliminar:** riesgo de fuga de información por agregados si un helper personalizado omite el filtro de autorización. Verificar en la actividad 4 con un rol limitado.

## 8.5 Guía de actualización

Fuente: https://devdocs.krayincrm.com/2.2/prologue/upgrade-guide.html

Secuencia oficial: copia de seguridad (directorio, `mysqldump` y `storage/app/public/`) → obtener el nuevo código → `composer create-project` → copiar credenciales y valores custom del `.env` (incluido `APP_KEY`, **sin regenerarlo**) → `php artisan optimize` → `php artisan migrate` → `php artisan storage:link` → restaurar `storage/app/public/` → `php artisan vendor:publish --all` → verificar (`migrate:status`, `optimize:clear`, `route:list`).

Advertencias:
- **Nunca ejecutar `db:seed` en una actualización**: sobrescribe roles, pipelines y configuración personalizados.
- **No usar `--force` en `vendor:publish`**: sobrescribe vistas personalizadas.
- `krayin/rest-api` ya no se incluye en el núcleo: debe instalarse explícitamente si se usaba la versión empaquetada.
- Tras actualizar, conviene revisar de nuevo *Best Security Practices* porque las recomendaciones de cabeceras/endurecimiento pueden cambiar.

**Implicación de auditoría:** revisar el procedimiento de actualización del despliegue, la conservación de `APP_KEY`, la existencia de backups y la ausencia de seeders ejecutados sobre producción.

## 8.6 Fuentes añadidas en esta ampliación

| ID | Documento | URL |
| --- | --- | --- |
| F-16 | Repository | https://devdocs.krayincrm.com/2.2/packages/store-data-through-repositories.html |
| F-17 | DataGrid | https://devdocs.krayincrm.com/2.2/packages/datagrid.html |
| F-18 | Migrations | https://devdocs.krayincrm.com/2.2/packages/create-migrations.html |
| F-19 | Dashboard Reporting | https://devdocs.krayincrm.com/2.2/digging-deeper/dashboard-reporting.html |
| F-20 | Upgrade Guide | https://devdocs.krayincrm.com/2.2/prologue/upgrade-guide.html |

## Recursos adicionales verificados (2026-12-04)

| Recurso | URL | Nota |
| --- | --- | --- |
| Portal de documentación | https://devdocs.krayincrm.com/ | Selector con 1.x, 2.0, 2.1, 2.2 y master |
| Índice de Introduction 2.2 | https://devdocs.krayincrm.com/2.2/introduction/ | — |
| Contexto para asistentes | https://devdocs.krayincrm.com/llms.txt · https://devdocs.krayincrm.com/llms-full.txt | Ambos 200; índice curado y referencia arquitectónica completa |
| Instalación guiada por IA | https://devdocs.krayincrm.com/agents.txt · https://devdocs.krayincrm.com/for/agents.html | — |
| Agent Skills | https://devdocs.krayincrm.com/2.2/introduction/skills.html | En 2.2 vienen **dentro del core**: `AGENTS.md`, `.claude/skills/`, `.cursor/`, `.codex/`, `.kilocode/`, `bin/validate-skills.sh`; skills `crm-package-development` y `pest-testing`. El repo `https://github.com/krayin/agent-skills` corresponde al flujo antiguo |
| Guía de contribución | https://devdocs.krayincrm.com/2.2/prologue/contribution-guide.html | PSR-12, PSR-4, Pint (`vendor/bin/pint`), selección de ramas |
| Foro oficial | https://forums.krayincrm.com/ | — |
| Demo en vivo | https://demo.krayincrm.com/ | — |
| Sitio de producto | https://krayincrm.com/ | Funcionalidades en la sección *The Functional Core of Krayin*; `/features/` da 404 |
| Extensión multi-tenant | https://krayincrm.com/extensions/krayin-crm-multi-tenant-saas-extension/ | — |
| Soporte / seguridad | https://webkul.uvdesk.com/en/ | HelpDesk general de Webkul; canal preferido para vulnerabilidades |
| Documentación Laravel | https://laravel.com/docs/11.x/eloquent | Referencia base de Eloquent; el proyecto usa Laravel 12, contrastar versiones |
| API REST | https://github.com/krayin/rest-api | Proyecto separado; requiere Krayin v2.2.6, no incluido en el core 2.2 |
