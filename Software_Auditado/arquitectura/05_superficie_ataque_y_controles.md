# 05. Superficie de ataque y controles

> Diagrama relacionado (elaboración propia): [superficie de ataque y controles](assets/diagramas/05_superficie_ataque.svg).

Fuente: *Best Security Practices* (DevDocs 2.2), *Access Control List*, *Explore the REST API*, README del repositorio, sitio web oficial. Los controles listados son **recomendaciones del fabricante**, no garantía de estar implementados.

## 5.1 Controles de autenticación y autorización declarados

| Control | Mecanismo | Alcance |
| --- | --- | --- |
| Login de administración | Credenciales de usuario (`/admin/login`) | UI |
| Roles y permisos | Config `acl.php` por paquete + `bouncer()->hasPermission()` en controladores y vistas | UI y rutas |
| API | Laravel Sanctum, token Bearer emitido por `POST /api/admin/login` | Solo si se instala `krayin/rest-api` |
| 2FA | Recomendado explícitamente para cuentas de administrador | Recomendación; no se documenta como funcionalidad nativa |
| Whitelist IP | Recomendada para la URL de administración (`.htaccess`) | Recomendación de servidor |

## 5.2 Puntos de entrada identificados

| Superficie | Ruta / mecanismo | Observación |
| --- | --- | --- |
| Panel de administración | `/admin/login`, `/admin/*` | Superficie principal; recomiendan whitelist IP y 2FA |
| API REST | `/api/admin/*`, Swagger en `/api/admin/documentation` | Paquete opcional; expone CRUD de entidades |
| Formularios web embebibles | Paquete `WebForm` | Campos configurables, incluye subida de archivos |
| Importación de datos | `DataTransfer` (CSV/XLSX) | Procesamiento por colas y validación por fila |
| Correo entrante | `webklex/laravel-imap`, parseo inbound | Procesamiento de contenido externo |
| Subida de archivos | Atributos `Image`/`File`, actividades, logos, plantillas | Recomiendan desactivar PHP en `storage/` |
| Webhooks | Paquete `Automation` | Comunicación saliente a sistemas externos |
| Extensiones | Paquetes de terceros (WhatsApp, VoIP, Google, multi-tenant, etc.) | Código adicional con privilegios de aplicación |
| Herramientas de BD | Adminer / phpMyAdmin en despliegues Docker | Recomiendan mantener parcheadas y restringidas |

## 5.3 Recomendaciones de hardening publicadas

**Actualizaciones y exposición**
- Forzar HTTPS; mantener actualizados Krayin, BD, Adminer/phpMyAdmin, servidor web y Redis; aplicar parches del SO.
- Transferencia de archivos solo por SSH/SFTP/HTTPS; **desactivar FTP**.
- En Apache, usar `.htaccess` para bloquear archivos del sistema; cerrar puertos y servicios innecesarios.

**Exposición del admin**
- Whitelist de IP para la URL de administración; ejemplo documentado:

```apache
RewriteEngine On
RewriteCond %{REQUEST_URI} .*/admin
RewriteCond %{REMOTE_ADDR} !=<tu IP>
RewriteCond %{REMOTE_ADDR} !=<otra IP>
RewriteRule ^(.*)$ - [R=403,L]
```

- Firewall: solo puertos 80 y 443 desde Internet.
- Eliminar restos de desarrollo: logs, directorios `.git`, dumps de BD, archivos ZIP.

**Fuga de información y archivos**
- `ServerSignature Off` y `ServerTokens Prod` en Apache.
- Bloquear acceso directo: `<FilesMatch "\.(git|zip|tar|sql)$"> Require all denied </FilesMatch>`.
- Desactivar ejecución de PHP en `storage/`:

```apache
<Directory "~/www/krayin/public/storage/">
    <FilesMatch "\.php$">
        Require all denied
    </FilesMatch>
    php_flag engine off
</Directory>
```

**Endurecimiento del servidor**
- `mod_security` (detección de intrusiones), `mod_passive` (protección contra fuerza bruta), allow-list de usuarios SSH, prohibir login con contraseña vacía, revisión trimestral de `iptables`, copias de seguridad fuera del sitio.

**Contraseñas**
- Contraseñas fuertes y únicas para admin, BD, usuarios del SO e integraciones; rotar la whitelist de IP cuando cambie el personal.

**Cabeceras HTTP recomendadas**

| Cabecera | Objetivo |
| --- | --- |
| `Strict-Transport-Security: max-age=<expire-time>` | Forzar HTTPS (HSTS) |
| `X-XSS-Protection: 1; mode=block` | Filtro XSS del navegador |
| `X-Frame-Options: deny` | Anti-clickjacking |
| `X-Content-Type-Options: nosniff` | Evitar MIME sniffing |
| `Content-Security-Policy` | Lista blanca de orígenes; principal defensa navegador contra XSS e inyección de contenido |

**Monitorización**
- Centralizar logs de servidor web, aplicación y base de datos.
- Alertas por fallos de autenticación, picos de 5xx y tráfico saliente inusual.
- Vigilar anomalías de negocio: volumen elevado de leads desde una IP, exportaciones masivas fuera de horario, reseteos repetidos de contraseña.

## 5.4 Credenciales y valores por defecto documentados

| Elemento | Valor documentado | Fuente |
| --- | --- | --- |
| Usuario administrador | `admin@example.com` | README, Installation, Docker |
| Contraseña administrador | `admin123` | README, Installation, Docker |
| MySQL en ejemplo Docker | `root` / `root` | Installation (docker-compose) |
| phpMyAdmin en ejemplo Docker | `PMA_USER=root`, `PMA_PASSWORD=root` | Installation (docker-compose) |

**Hallazgo preliminar (a confirmar en el entorno auditado):** la documentación suministra credenciales genéricas de acceso. Si el despliegue conserva alguna de ellas, el riesgo es crítico. Verificar también si Swagger UI es accesible sin autenticación.

## 5.5 Matriz de verificación para la auditoría

| # | Verificación | Evidencia a recoger |
| --- | --- | --- |
| V-01 | Versión exacta de Krayin, PHP, Laravel y dependencias | `composer show`, `php artisan --version`, UI |
| V-02 | Credenciales por defecto eliminadas/rotadas | Intento controlado, política de contraseñas |
| V-03 | HTTPS forzado y HSTS | Configuración del servidor, cabeceras |
| V-04 | 2FA y whitelist IP en `/admin` | Configuración y prueba controlada |
| V-05 | ACL efectiva en roles y rutas sensibles | Matriz rol-permiso, pruebas con roles limitados |
| V-06 | API REST instalada o no; token, expiración y Swagger expuesto | `composer show krayin/rest-api`, respuesta de endpoints |
| V-07 | Ejecución de PHP desactivada en `storage/`; `.git`/dumps/ZIP no servibles | Configuración Apache/Nginx, prueba controlada |
| V-08 | `APP_DEBUG`, debugbar e Ignition desactivados en producción | `.env`, respuesta de errores |
| V-09 | Logs centralizados y alertas definidas | Configuración de logging/monitorización |
| V-10 | Extensiones y paquetes de terceros inventariados y actualizados | `composer show`, lista de providers |

**Nota metodológica:** los elementos V-01 a V-10 son comprobaciones derivadas de la documentación; no implican que se hayan ejecutado. Deben ejecutarse y registrarse en las actividades 3 (evaluación documental), 4 (funcionalidad) y 5 (base de datos), con evidencia en `Software_Auditado/evidencias/`.

## Verificación de controles (2026-12-04)

### Validación y rutas como controles

- Form Requests: https://devdocs.krayincrm.com/2.2/packages/validation.html — `authorize()` y `rules()`, usando `$request->validated()`. VeeValidate es solo UX.
- Rutas y middleware: https://devdocs.krayincrm.com/2.2/packages/routes.html — grupo `['web', 'admin_locale']`, prefijo `config('app.admin_path')`; el middleware `'admin'` debe añadirse explícitamente para exigir autenticación. Comprobar que las rutas sensibles lo tienen.

### Canales de divulgación y calidad del proyecto

- https://devdocs.krayincrm.com/2.2/prologue/contribution-guide.html#security-vulnerabilities — canal preferido: ticket en https://webkul.uvdesk.com/en/ (helpdesk general de Webkul, no exclusivo de Krayin), asunto `[Security] ...`. **Corrección:** la guía no publica un CVSS numérico; el reportante estima `Critical / High / Medium / Low` y el equipo asigna afterward una severidad «estilo CVSS».
- https://devdocs.krayincrm.com/2.2/prologue/contribution-guide.html#branch-selection — política de ramas para PR; la misma guía exige PSR-12, PSR-4 y formateo con `vendor/bin/pint`.
- https://packagist.org/packages/krayin/laravel-crm — **9 advisories** de seguridad publicados para el paquete.
- https://scorecard.dev/viewer/?uri=github.com/krayin/laravel-crm — OpenSSF Scorecard **8/10** (2026-11-30): `Branch-Protection 6`, `CII-Best-Practices 0`, `Vulnerabilities 0` con 14 GHSA detectados. https://sonarcloud.io/summary/new_code?id=krayin_laravel-crm — *quality gate = passed*. No mezclar 9 advisories (Packagist) con 14 GHSA (Scorecard).

### Superficies de entrada adicionales verificadas

- **WebForm**: https://devdocs.krayincrm.com/2.2/architecture/packages.html#webform — formularios embebibles con campos personalizables y subida de archivos.
- **DataTransfer**: https://devdocs.krayincrm.com/2.2/digging-deeper/data-transfer.html — CSV/XLSX; opción *Process in Queue* (`QUEUE_CONNECTION=database|redis`) o síncrona; modos *Stop on Error* / *Skip Errors* con umbral de errores permitidos; vista previa editable; operaciones Create/Update/Delete; worker con Supervisor en producción. Si se supera el umbral, la corrida falla antes de escribir y genera reporte por fila/regla.
- **Email inbound**: https://devdocs.krayincrm.com/2.2/digging-deeper/email-inbound-parse.html — dos drivers por `MAIL_RECEIVER_DRIVER`:
  - `sendgrid`: POST `multipart/form-data` a `/admin/mail/inbound-parse` (requiere MX apuntando a SendGrid). Riesgos: usar HTTPS, verificar origen/API key y responder en **menos de 20 s** para evitar reintentos y duplicados; encolar adjuntos lentos.
  - `webklex-imap`: sondeo IMAP (p. ej. `imap.gmail.com:993`, SSL, contraseña específica de app; OAuth recomendado en Outlook). Riesgos: credenciales inválidas, certificados y MX mal configurados.

### API REST como superficie separada

https://github.com/krayin/rest-api — proyecto público independiente (rama `master`), con `src/`, `collections/`, `tests/playwright-api` (482 tests / 26 specs) y `CHANGELOG.md`. Requiere Krayin **v2.2.6**, `composer require krayin/rest-api`, `SANCTUM_STATEFUL_DOMAINS`, `L5_SWAGGER_UI_PERSIST_AUTHORIZATION` y `php artisan krayin-rest-api:install`. Confirmado por la guía de actualización: *«krayin/rest-api is no longer bundled — it's a separate package now»*. Si la API entra en el alcance, auditarla como componente separado.

**Nuevas verificaciones sugeridas:** V-11 (Form Requests y `admin` middleware en rutas sensibles), V-12 (endpoint de correo entrante protegido y tiempo de respuesta <20 s), V-13 (advisories/GHSA aplicables a la versión desplegada) y V-14 (si Swagger UI está expuesto sin autenticación).
