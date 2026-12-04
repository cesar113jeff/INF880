# 02. Arquitectura modular

> Diagrama relacionado (elaboración propia): [relaciones entre paquetes](assets/diagramas/02_paquetes.svg).

Fuente: *Architecture Overview* y *Packages* (DevDocs 2.2), `composer.json` del repositorio.

## Principios declarados

1. **Estructura modular de paquetes** — cada funcionalidad principal (Leads, Contactos, Organizaciones, Cotizaciones, Actividades, Correo, Configuración…) se encapsula en su propio paquete Laravel.
2. **UI de administración por componentes** — no hay escaparate de cliente; todas las pantallas se ensamblan con Blade Components reutilizables y Vue.js para la interactividad (filtros, modales, desplegables, kanban).
3. **Arquitectura orientada a eventos** — eventos del ciclo de vida (`lead.create.after`, `contacts.person.update.after`, etc.) permiten extendir sin tocar el núcleo.
4. **Repository Pattern** — capa de abstracción entre lógica de negocio y acceso a datos, implementada con Prettus L5 sobre Eloquent.
5. **Atributos personalizados** — los campos de las entidades son registros `Attribute`, no columnas añadidas por migración.

## Paquetes incluidos (19 según documentación 2.2)

| Paquete | Responsabilidad documentada |
| --- | --- |
| `Activity` | Llamadas, reuniones y appointment; solo capa de datos (modelos, migraciones, repositorios). La UI está en `Admin/src/Http/Controllers/Activity/`. |
| `Admin` | Layout, sidebar, header, theming y widgets del dashboard (leads, pipelines, email, clientes, productos). |
| `Attribute` | Define los campos personalizados de Leads, Persons, Organizations, Products y Quotes; validación, valores por defecto y flags de búsqueda/visibilidad. |
| `Automation` | Workflows (acciones condicionadas y programadas) y webhooks (envío de eventos a sistemas externos). |
| `Contact` | Organizaciones, personas y relación persona ↔ organización. |
| `Core` | Configuración central compartida (nombre de aplicación, zona horaria, idioma por defecto); la mayoría de paquetes dependen de él. |
| `DataGrid` | Capa tabular reutilizable: columnas, filtros, ordenación y paginación sobre modelos/repositorios Eloquent. |
| `DataTransfer` | Importación masiva de leads, persons y productos desde CSV/XLSX mediante colas, validación por fila y vista previa. |
| `Email` | Bandeja integrada: redactar, responder, reenviar, borradores, enviados, papelera, etiquetas y filtros. |
| `EmailTemplate` | Plantillas de correo reutilizables (nombre, asunto, cuerpo HTML). |
| `Installer` | Instalador GUI y comando `php artisan krayin-crm:install`: `.env`, conexión, migraciones, seed, usuario admin y post-configuración. |
| `Lead` | Captación y seguimiento de leads: formularios web, correo o entrada manual; etapas (new → contacted → qualified → proposal → won/lost); asignación; vínculo con personas y productos. |
| `Marketing` | Marketing por eventos: eventos, campañas con plantillas y programador diario que encola correos. |
| `Product` | Catálogo de productos: nombre, descripción, SKU, cantidad/stock y precio. |
| `Quote` | Cotizaciones: asunto, descripción, vencimiento, persona/lead, direcciones de facturación/envío y totales (subtotal, descuentos, impuestos, ajustes). |
| `Tag` | Etiquetas de color para leads, contactos y otras entidades; nombre, color y propietario. |
| `User` | Cuentas de usuario, roles y grupos; base de las comprobaciones ACL. |
| `Warehouse` | Almacenes: nombre, identificación, contactos, dirección completa. |
| `WebForm` | Formularios embebibles para captar leads desde sitios externos; campos personalizables, mapeo a entidades y notificaciones. |

**Nota:** `composer.json` registra los mismos namespaces PSR-4 bajo `Webkul\<Package>\` → `packages/Webkul/<Package>/src`, incluido `Webkul\Automation`. El portal describe además `krayin/rest-api` como paquete Composer **separado**, no incluido en el núcleo.

## Estructura estándar de un módulo

Cada paquete sigue un layout predecible:

```
packages/Webkul/<Package>/src/
├── Config/        # configuración del módulo (acl.php, menu.php, etc.)
├── Database/      # migraciones, seeders y factories
├── Http/          # controladores, middleware y request classes
├── Models/        # modelos Eloquent
├── Repositories/  # implementaciones del Repository Pattern
├── Resources/     # vistas, archivos de idioma y assets
├── Routes/        # rutas del módulo
├── Providers/     # service providers (incluido EventServiceProvider)
└── Tests/         # pruebas unitarias y funcionales
```

Los componentes Blade viven en `packages/Webkul/<Package>/src/Resources/views/components/` y se registran automáticamente mediante el namespace de vistas del paquete (p. ej. `admin::`).

## Registro y carga de paquetes

Según la guía *Getting Started* y el `composer.json`:

- Los namespaces PSR-4 se declaran en el `autoload` del `composer.json` raíz.
- Los paquetes bajo `packages/*/*` se registran como repositorios de tipo `path` con `symlink: true`.
- El service provider de cada paquete se añade al array `providers` de `config/app.php` mediante `ServiceProvider::defaultProviders()->merge([...])->toArray()`.
- La configuración ACL y de menú se fusiona con `mergeConfigFrom()` dentro de `register()` (no en `boot()`).
- Tras cambios: `composer dump-autoload`, `php artisan optimize`, `vendor:publish` y, si aplica, `php artisan optimize:clear`.

**Observación para la auditoría:** el modelo de paquetes permite que código de terceros (extensiones) se cargue con privilegios de aplicación. Conviene inventariar paquetes instalados, extensiones y providers registrados en el despliegue real, y verificar su procedencia y actualizaciones.

## Modelo mental por capas (verificado)

Fuente: https://devdocs.krayincrm.com/2.2/architecture/#mental-model — el ancla `#mental-model` existe y la tabla oficial usa estos nombres exactos:

| Capa | Responsabilidad documentada | Ubicación |
| --- | --- | --- |
| **Routing** | Rutas Laravel por paquete, prefijo `config('app.admin_url')` | `packages/Webkul/<Name>/src/Routes/admin-routes.php` |
| **Controllers** | Finos; inyectan repositorio; devuelven vista o DataGrid | `Http/Controllers/Admin/` |
| **Data access** | Prettus (`Webkul\Core\Eloquent\Repository`); *"never raw queries in controllers"* | `src/Repositories/` |
| **Models** | Concord de tres partes: Contract + Eloquent + Proxy | `Contracts/`, `Models/` |
| **UI** | `<x-admin::layouts>`, `<x-admin::datagrid>` | `Resources/views/` |
| **Side effects** | `Event::dispatch('<entity>.<action>.{before,after}')`; listeners | `Providers/EventServiceProvider.php` |

Índice de arquitectura: https://devdocs.krayincrm.com/2.2/architecture/ · catálogo de paquetes: https://devdocs.krayincrm.com/2.2/architecture/packages.html

## Layout estándar de paquete (verificado)

Fuente: https://devdocs.krayincrm.com/2.2/packages/#standard-package-layout — el ancla existe.

```text
packages/Webkul/Example/src/
├── Config/{acl.php, admin-menu.php, system.php}
├── Console/Commands
├── Contracts/Example.php
├── Database/{Migrations/..., Seeders}
├── DataGrids/Admin/ExampleDataGrid.php
├── Events
├── Http/{Controllers/Admin/ExampleController.php, Middleware, Requests/ExampleRequest.php}
├── Listeners
├── Mail
├── Models/{Example.php, ExampleProxy.php}
├── Providers/{ExampleServiceProvider.php, ModuleServiceProvider.php, EventServiceProvider.php}
├── Repositories/ExampleRepository.php
├── Routes/admin-routes.php
└── Resources/{assets, lang/en/app.php, views/admin/examples, views/components}
```

## Inconsistencias internas detectadas en la documentación oficial

- La tabla *Mental model* usa `config('app.admin_url')`, pero la guía *Routes* usa `config('app.admin_path')`.
- El layout estándar indica `Routes/admin-routes.php` y `Http/Controllers/Admin/`, mientras las guías de routes/controllers usan `Routes/routes.php` y `Http/Controllers/Example/`.

**Punto a verificar:** el prefijo real de administración y la estructura de rutas/controladores del despliegue; no asumir literalmente ninguna de las dos convenciones.

## Sobrescritura de componentes sin tocar el núcleo

Fuente: https://devdocs.krayincrm.com/2.2/digging-deeper/override-a-layout.html — complementa el modelo de paquetes con el mecanismo de *override* de layouts/vistas.
