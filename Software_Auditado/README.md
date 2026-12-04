# Software auditado — Krayin CRM

Apartado centralizado de toda la información referente al software sobre el que se realiza la auditoría.

## Ficha del software

| Campo | Valor |
| --- | --- |
| Producto | Krayin CRM (Webkul Software) |
| Documentación oficial (developer portal) | https://devdocs.krayincrm.com/ |
| Guía de usuario | https://docs.krayincrm.com/ |
| Repositorio | https://github.com/krayin/laravel-crm |
| Demo | https://demo.krayincrm.com/ |
| Versión de documentación de referencia | 2.2 |

## Características técnicas (según el portal de desarrolladores)

- Arquitectura modular en paquetes Laravel; Repository Pattern (Prettus L5), contratos y proxies Concord, UI de administración basada en componentes.
- API REST con autenticación Sanctum para las entidades principales; Swagger UI en `/api/admin/documentation`.
- Atributos personalizados definidos desde el administrador (Leads, Persons, Quotes y otras entidades) sin migraciones.
- páginas de seguridad: *Security Practices*, control de acceso (ACL), eventos, importación/exportación y parseo de correo entrante.

## Estructura del apartado

```
Software_Auditado/
├── documentacion_oficial/      # Enlaces y notas del portal de desarrolladores y guía de usuario
├── arquitectura/               # Paquetes, modelos, repositorios, componentes
├── modulos_funcionalidades/    # Leads, Persons, Quotes, pipeline, campañas, etc.
├── seguridad/                  # ACL, Sanctum, prácticas de seguridad, configuración
├── base_de_datos/              # Esquema, tablas, migraciones, integridad
└── evidencias/                 # Capturas, logs, salidas y pruebas de la auditoría
```

## Uso

Registrar aquí hallazgos, evidencias y referencias del software. Los entregables de cada actividad se elaboran en `Actividad_N/documentacion_typst/`, citando como fuente este apartado cuando corresponda.
