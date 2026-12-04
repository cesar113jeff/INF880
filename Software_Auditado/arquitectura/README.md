# Arquitectura de Krayin CRM

Investigación documental de la arquitectura del software auditado. Todo lo aquí recogido procede de fuentes públicas oficiales; las conclusiones de auditoría se marcan explícitamente como **observación** o **punto a verificar**.

## Alcance

- Identificar la pila tecnológica y las versiones declaradas.
- Describir el modelo modular de paquetes y sus capas internas.
- Documentar los mecanismos de autenticación, autorización (ACL), API y eventos.
- Describir el despliegue y la superficie de ataque según la documentación del fabricante.

## Documentos

| Archivo | Contenido |
| --- | --- |
| [01_stack_tecnologico.md](01_stack_tecnologico.md) | Lenguaje, framework, dependencias Composer, requisitos de servidor y base de datos. |
| [02_arquitectura_modular.md](02_arquitectura_modular.md) | Principios arquitectónicos, los 19 paquetes incluidos y la estructura estándar de un módulo. |
| [03_capas_y_patrones.md](03_capas_y_patrones.md) | Repositorios, Eloquent, DataGrid, UI (Blade + Vue), eventos, atributos personalizados, ACL y API REST. |
| [04_despliegue_y_configuracion.md](04_despliegue_y_configuracion.md) | Métodos de instalación, document root, variables `.env`, ajustes de PHP, Docker y hosting compartido. |
| [05_superficie_ataque_y_controles.md](05_superficie_ataque_y_controles.md) | Controles declarados, credenciales por defecto, cabeceras HTTP, registro y puntos a verificar en la auditoría. |
| [06_fuentes_y_trazabilidad.md](06_fuentes_y_trazabilidad.md) | Fuentes consultadas, fecha de consulta y versión de documentación. |
| [07_recursos_graficos.md](07_recursos_graficos.md) | Catálogo de imágenes oficiales descargadas y diagramas elaborados para la auditoría. |
| [08_documentacion_oficial_complementaria.md](08_documentacion_oficial_complementaria.md) | Repository, DataGrid, migraciones, reporting y guía de actualización. |

## Recursos visuales

**No existe un diagrama de arquitectura publicado oficialmente.** Se han descargado 17 recursos oficiales (capturas, logos e ilustraciones) en `assets/imagenes/oficiales/` y se han elaborado 5 diagramas a partir del texto oficial en `assets/diagramas/` (fuentes `.dot` editables + `.svg` y `.png`).

![Capas y patrones de Krayin CRM](assets/diagramas/01_capas_y_patrones.svg)

Véase [07_recursos_graficos.md](07_recursos_graficos.md) para el catálogo completo y las condiciones de uso.

## Síntesis ejecutiva

Krayin CRM es un CRM **autoalojado, de código abierto (MIT)** y **solo administración** — no incluye escaparate de cliente. Está construido sobre **PHP 8.3 + Laravel 12 + Vue.js + Tailwind CSS**, con una arquitectura **modular en paquetes Laravel** bajo `packages/Webkul/`. El acceso a datos se estandariza mediante **Repository Pattern (Prettus L5)** sobre Eloquent; la UI se compone con **Blade Components** y Vue para interactividad; la extensibilidad se apoya en **eventos before/after**, **ACL por `bouncer()`** y **atributos personalizados sin migraciones**. La **API REST** es un paquete Composer independiente (`krayin/rest-api`) con autenticación **Sanctum** y Swagger UI en `/api/admin/documentation`.

La documentación recomienda explícitamente NGINX + PHP-FPM y MySQL 8.0.32+ (o MariaDB 11.4 LTS+), con `collation utf8mb4_unicode_ci`.

## Observaciones transversales para la auditoría

1. Las credenciales de administrador `admin@example.com` / `admin123` aparecen repetidamente en la documentación de instalación y Docker. Verificar que no persistan en el despliegue auditado.
2. La discrepancia de PHP está **entre ramas** (`master` 8.2+ / `2.2` 8.3+), no entre README y documentación. Tomar como referencia la rama/versión efectivamente desplegada.
3. La API REST **no viene incluida en el core desde 2.2**: es el proyecto separado https://github.com/krayin/rest-api, que requiere Krayin v2.2.6. Confirmar si está presente en el alcance de la auditoría.
4. Los controles de seguridad publicados son **recomendaciones de hardening del servidor**, no características activadas automáticamente por la aplicación. Comprobar su implementación real (TLS, whitelist IP, 2FA, cabeceras, WAF, logs).
5. La guía de *Dashboard Reporting* advierte que todo helper que informe sobre registros propios debe aplicar `bouncer()->getAuthorizedUserIds()`; si se omite, un usuario restringido ve cifras globales.
6. La guía de actualización prohíbe ejecutar `db:seed` sobre una instalación existente y advierte contra `vendor:publish --force`; verificar el procedimiento seguido en el despliegue.

## Estado de verificación

Las fuentes se verificaron el **2026-12-04** contra la rama `2.2` y el repositorio upstream. Las correcciones aplicadas se detallan en [06_fuentes_y_trazabilidad.md](06_fuentes_y_trazabilidad.md): ancla de Docker con guion largo, `packages/helpers.html` inexistente, `/features/` en 404, Brandfetch como fuente de terceros, CVSS solo cualitativo y Agent Skills incluidas en el core. Los hallazgos de calidad pública son: Packagist v2.2.8 con 9 advisories, OpenSSF Scorecard 8/10 y *quality gate* de SonarCloud en verde.
