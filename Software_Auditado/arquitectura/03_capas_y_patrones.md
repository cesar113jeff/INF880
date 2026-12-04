# 03. Capas, patrones y mecanismos transversales

> Diagramas relacionados (elaboración propia): [capas y patrones](assets/diagramas/01_capas_y_patrones.svg) · [flujo de escritura](assets/diagramas/04_flujo_escritura.svg).

Fuente: *Architecture Overview*, *Repository*, *DataGrid*, *Blade Components*, *Events Listeners*, *Access Control List*, *Custom Attributes* y *Explore the REST API* (DevDocs 2.2).

## 3.1 Capa de acceso a datos

- **Eloquent ORM** es la base; los repositorios se sitúan encima.
- **Repository Pattern** implementado con `prettus/l5-repository ^3.0`: estandariza las consultas, evita SQL disperso, separa lógica de negocio de acceso a datos y facilita la extensión.
- Convención de eventos alrededor de escrituras: `<entidad>.<acción>.before` recibe el array de entrada; `<entidad>.<acción>.after` recibe el modelo persistido.
- **DataGrid** proporciona columnas, filtros, orden y paginación configurables para cualquier modelo/repositorio.
- **Atributos personalizados**: los campos de entidades son registros `Attribute` (ver 3.4), por lo que el esquema no crece con migraciones por campo nuevo.

**Implicación de auditoría:** las reglas de integridad no residen solo en el esquema SQL; parte de la validación está en `Request` classes y en la definición de atributos (`is_required`, `is_unique`, `is_numeric`). Debe verificarse tanto en BD como en aplicación.

## 3.2 Capa de presentación

- UI **solo de administración** (`/admin/...`); sin tienda pública.
- Blade Components: `<x-admin::layouts>`, `<x-admin::breadcrumbs name="...">`, `<x-admin::datagrid.export :src="...">`.
- Vue.js aporta interactividad: filtros en vivo, modales, desplegables y arrastrar/soltar en kanban.
- Tailwind CSS para estilos.
- Ejemplo de composición documentado:

```blade
<x-admin::layouts>
    <x-slot:title>
        @lang('admin::app.leads.index.title')
    </x-slot>

    <x-admin::breadcrumbs name="leads" />

    <x-admin::datagrid.export :src="route('admin.leads.index')" />
</x-admin::layouts>
```

## 3.3 Eventos y extensiones

Los service providers de los paquetes pueden suscribirse a eventos del núcleo. Registro típico en `boot()`:

```php
Event::listen('lead.create.after', 'Webkul\Example\Listeners\LeadListener@onCreated');
```

Familias de eventos documentadas (selección):

| Família | Ejemplos |
| --- | --- |
| Actividades | `activity.create.before/after`, `activity.update.*`, `activity.delete.*`, `activities.file.create.*` |
| Contactos | `contacts.organization.create.*`, `contacts.person.update.*`, `contacts.person.delete.*` |
| Leads | `lead.create.*`, `lead.update.*`, `lead.delete.*`, `leads.quote.*`, `leads.tag.*` |
| Correo | `email.create.*`, `email.update.*`, `email.delete.*` |
| Productos / Cotizaciones | `product.*`, `quote.*` |
| Configuración | `core.configuration.save.before/after` |
| Atributos y plantillas | `settings.attribute.*`, `settings.email_templates.*` |
| Grupos, pipelines, roles | `settings.group.*`, `settings.pipeline.*`, `settings.role.*` |
| Fuentes, etiquetas, tipos | `settings.source.*`, `settings.tag.*`, `settings.type.*` |
| Usuarios, workflows, formularios | `settings.user.*`, `settings.workflow.*`, `settings.web_forms.*` |
| Cuenta de usuario | `user.account.update-password` |

La guía API indica que los endpoints REST disparan los **mismos** eventos `*.create.after` / `*.update.after` que la UI, por lo que los listeners aplican también a escrituras vía API.

**Observación:** los listeners son puntos de ejecución de código que pueden no ser visibles en el modelo de datos. Inventariar listeners registrados en el despliegue.

## 3.4 Atributos personalizados

- Krayin es **attribute-driven**: los campos de Leads, Persons, Organizations, Products, Quotes y Warehouses son registros `Attribute`.
- Tipos documentados: Text, Textarea, Price, Boolean, Date, Datetime, Email, Phone, Select, Multiselect, Lookup, Image, File, Address y Subheading (solo diseño, no almacena datos).
- Opciones por campo: `Code`, `Admin Name`, `Type`, `Entity Type`, `Quick Add`, `Is Required`, `Is Unique`, `Default Value`.
- Organización mediante **Attribute Groups** (Settings → Attribute Groups), con arrastre para ordenar campos y secciones.
- Un modelo personalizado puede incorporarse al sistema de atributos (guía *Make a Model With Custom Attribute*).
- Tras crear atributos: `php artisan optimize:clear`.

**Punto a verificar:** los tipos `Image`/`File` implican subida de archivos; contrastar con la recomendación de desactivar ejecución de PHP en `storage/` (ver 05).

## 3.5 Control de acceso (ACL)

- Cada permiso se declara en `Config/acl.php` del paquete con claves: `key` (identificador único, notación punteada), `name` (clave de traducción), `route` (ruta nombrada protegida) y `sort` (opcional).
- Config fusionada en `acl` desde `register()` mediante `mergeConfigFrom()`.
- Comprobación en código con `bouncer()->hasPermission('clave')`, tanto en controladores como en vistas Blade.
- Una entrada raíz actúa como grupo; las entradas hijas con punto se muestran como subpermisos en *Settings → Roles*.
- respuesta ante acceso denegado en el ejemplo: `abort(401, trans('admin::app.unauthorized'))`.

**Observación:** la autorización se aplica donde el desarrollador invoca `bouncer()` o donde la ruta está asociada a un permiso. Verificar cobertura real en rutas sensibles (exportaciones, eliminación, administración de usuarios/roles).

## 3.6 API REST (paquete aparte)

| Aspecto | Detalle documentado |
| --- | --- |
| Instalación | `composer require krayin/rest-api`; service provider registrado automáticamente |
| Configuración | `SANCTUM_STATEFUL_DOMAINS` en `.env` (host, con puerto si es no estándar; sin esquema en HTTPS) |
| Instalador | `php artisan krayin-rest-api:install` (publica config, migra y genera spec Swagger) |
| Documentación | Swagger UI en `/api/admin/documentation` (L5-Swagger); regenerar con `php artisan l5-swagger:generate` |
| Autenticación | `POST /api/admin/login` con email/password/device_name → token Sanctum; enviar como `Authorization: Bearer <token>` |
| Revocación | `POST /api/admin/logout` |
| Entidades | Leads, Persons, Organizations, Quotes, Products, Activities, Emails, Tags, Sources, Pipelines |
| Formato | JSON con Laravel API Resources; respuestas paginadas (`page`, `per_page`, `links`, `meta`) |
| Demo pública | `apidoc.krayincrm.com/api/documentation` y `/admin/login` |

Endpoints de referencia: `GET/POST /api/admin/leads`, `GET/PUT/DELETE /api/admin/leads/{id}`, `GET /api/admin/contacts/persons`, `GET /api/admin/contacts/organizations`, `GET /api/admin/quotes`, `GET /api/admin/products`.

**Punto a verificar:** si el alcance incluye la API, revisar emisión/rotación de tokens, `device_name`, expiración, limitación de tasa y exposición del Swagger UI en producción. La documentación no describe políticas de expiración de tokens ni rate limiting.

## 3.7 Importación y colas

`DataTransfer` importa CSV/XLSX usando el sistema de colas de Laravel, con validación por fila, tolerancia configurable a errores, opciones de delimitador y vista previa editable antes de finalizar.

**Punto a verificar:** configuración del driver de colas, worker, permisos y manejo de archivos temporales en el despliegue.

## Verificación de capas (2026-12-04)

### Patrón Concord de tres partes

Fuente: https://devdocs.krayincrm.com/2.2/packages/create-models.html

- **Contract**: interfaz en `Contracts/Example.php`, intencionalmente vacía; es lo que consumen los repositorios (`model()` devuelve el contrato).
- **Model**: Eloquent en `Models/Example.php`, `implements ExampleContract`, con `$fillable`.
- **Proxy**: `ExampleProxy extends Konekt\Concord\Proxies\ModelProxy`.
- Registro: `ModuleServiceProvider extends Konekt\Concord\BaseModuleServiceProvider` con `protected $models = [\Webkul\Example\Models\Example::class]`, añadido al array `modules` de `config/concord.php`. Concord enlaza `Contracts\Example` → `Models\Example`.
- Generador: `php artisan package:make-model Example Webkul/Example`; verificación con `app(\Webkul\Example\Contracts\Example::class)` en Tinker.

### Controladores finos

Fuente: https://devdocs.krayincrm.com/2.2/packages/controllers.html — base `Controller.php` con `AuthorizesRequests`, `DispatchesJobs` y `ValidatesRequests`; inyección mediante *constructor property promotion* (`__construct(protected ExampleRepository $exampleRepository) {}`). Métodos `index/show/store/update/destroy` usan `all()`, `findOrFail()`, `create()`, `update()` y `delete()`. Regla documentada: si el controlador supera 20–30 líneas, bajar lógica al repositorio o subir la validación al Form Request.

### Validación de entrada

Fuente: https://devdocs.krayincrm.com/2.2/packages/validation.html — tres opciones: `$request->validate()`, facade `Validator` y **Form Requests** (recomendado), con `authorize(): bool` y `rules(): array`; el controlador debe usar `$request->validated()` y no `$request->all()`. La validación cliente con VeeValidate (`v-validate`) es **solo UX** y nunca sustituye a la del servidor.

### Rutas

Fuente: https://devdocs.krayincrm.com/2.2/packages/routes.html — archivo `Routes/routes.php`, grupo con middleware `['web', 'admin_locale']`, prefijo `config('app.admin_path')`, nombres `admin.examples.*`, carga con `loadRoutesFrom()` en `boot()`. Para exigir autenticación hay que añadir el middleware `'admin'`. Verificación: `php artisan route:list --path=examples`.

### Helper `core()`

**Corrección:** la URL `https://devdocs.krayincrm.com/2.2/packages/helpers.html` no existe; la página correcta es https://devdocs.krayincrm.com/2.2/digging-deeper/helpers.html. Documenta `core()`, que envuelve `Webkul\Core\Core`: `timezones()`, `locales()`, `countries()`, `country_name()`, `states()`, `state_name()`, `findStateByCountryCode()`, `currencySymbol()`, `formatBasePrice()`, `formatDate()`, `getConfigField()`, `getConfigData()` y `getSingletonInstance()`. Si falla, revisar `CoreServiceProvider` en `bootstrap/providers.php`.

### Componentes Blade

Fuente: https://devdocs.krayincrm.com/2.2/packages/blade-components.html — 18 componentes bajo el namespace `admin::`: accordion, activities, attachment, avatar, button, datagrid, drawer, dropdown, flat-picker, inline-editable, lookup, media, modal, shimmer, table, tag, tinymce y tree. **No incluye componentes de iconos/SVG**; los SVG visibles en la página son decoración del sitio de documentación.

### Dependencia externa del patrón

Repositorio Prettus: https://github.com/prettus/l5-repository — la documentación de Krayin remite aquí para el listado completo de métodos de repositorio.
