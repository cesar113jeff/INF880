# 07. Recursos gráficos y diagramas

## 7.1 Advertencia sobre procedencia

Tras revisar el repositorio oficial, el Developer Portal 2.2 y el sitio web oficial **no existe un diagrama de arquitectura publicado oficialmente**. Los recursos oficiales disponibles son capturas del panel, ilustraciones comerciales, logos y una captura de endurecimiento de Apache. Los diagramas de esta carpeta son **elaboración propia a partir de la documentación oficial** y se identifican como tal; no deben citarse como "diagrama oficial de Krayin".

## 7.2 Recursos oficiales descargados

Ubicación: `assets/imagenes/oficiales/`. Consulta: 2026-12-04.

| Archivo | Contenido | Fuente |
| --- | --- | --- |
| `dashboard.png` | Captura del panel de administración | README del repo (`krayin/temp-media/master/dashboard.png`) |
| `krayin_saas_multitenant.png` | Ilustración de la modalidad multi-tenant (tenants aislados en una instancia) | README (`krayin-saas.png`) |
| `cloud_hosting.png` | Ilustración del hosting gestionado Krayin Cloud | README (`cloud_hosting.png`) |
| `whatsapp_integration.png` | Integración WhatsApp: generación de leads | README (`krayin-crm-whatsapp-integration.png`) |
| `voip_integration.png` | Integración VoIP: llamadas trunk e inbound routes | README (`krayin-voip.png`) |
| `logo_claro.svg`, `logo_oscuro.svg` | Logotipos del producto (temas claro y oscuro) | Repo, `packages/Webkul/Admin/src/Resources/assets/images/` |
| `devdocs_logo.svg` | Logotipo del Developer Portal | https://devdocs.krayincrm.com/logo.svg |
| `limitar_errores_apache.jpg` | Captura de la guía *Best Security Practices* (ocultar versión de Apache) | DevDocs, `/assets/img/limiting-error-messages.36e9c79d.jpg` |
| `infraestructura_hero.svg` | Ilustración "CRM Infrastructure Illustration" del sitio oficial | https://krayincrm.com/wp-content/themes/krayincrm/images/ai-hero.svg |
| `core_ventas.png`, `core_marketing.png`, `core_soporte.png`, `core_analitica.png` | Iconos del núcleo funcional: ventas, marketing, soporte y analítica | krayincrm.com, sección *The Functional Core of Krayin* |
| `ext_saas.png`, `ext_whatsapp.png`, `ext_voip.png` | Ilustraciones de extensiones Multi Tenant SaaS, WhatsApp y VoIP | krayincrm.com, sección *Power Up with Extensions* |

Todas las URL se obtuvieron de páginas oficiales y se verificaron como `image/*` antes de guardarlas. Se conservan con su nombre de archivo original renombrado a snake_case para mayor claridad.

## 7.3 Diagramas elaborados para la auditoría

Ubicación: `assets/diagramas/`. Cada diagrama tiene su fuente `.dot` editable y versiones `.svg` y `.png`.

| Diagrama | Qué representa | Basado en |
| --- | --- | --- |
| [`01_capas_y_patrones.svg`](assets/diagramas/01_capas_y_patrones.svg) | Capas cliente → UI → controladores → repositorios → Eloquent → BD, con ACL, DataGrid y atributos | Architecture Overview; guías Repository y DataGrid |
| [`02_paquetes.svg`](assets/diagramas/02_paquetes.svg) | Relaciones entre los paquetes del núcleo, negocio, seguridad, automatización y extensiones | Packages; composer.json |
| [`03_despliegue.svg`](assets/diagramas/03_despliegue.svg) | Flujo desde Internet hasta la BD, con firewall/WAF, servidor web, `public/`, colas, storage y correo | Installation; Requirements; Security Practices |
| [`04_flujo_escritura.svg`](assets/diagramas/04_flujo_escritura.svg) | Secuencia de una escritura: autenticación, ACL, validación, evento `before`, repositorio, BD, evento `after` y listeners | Repository; Events Listeners; ACL; REST API |
| [`05_superficie_ataque.svg`](assets/diagramas/05_superficie_ataque.svg) | Puntos de entrada y controles documentados asociados | Security Practices; WebForm; DataTransfer; REST API |

### Inserción en documentos

Ejemplo de referencia relativa desde esta carpeta:

```markdown
![Capas y patrones](assets/diagramas/01_capas_y_patrones.svg)
```

## 7.4 Uso en el informe

- Los diagramas **01**, **03** y **05** son adecuados para el marco teórico y el análisis de riesgos (actividad 1).
- El diagrama **02** apoya la evaluación documental (actividad 3).
- El diagrama **04** apoya la evaluación de funcionalidad (actividad 4).
- Las capturas oficiales pueden incorporarse como evidencia documental citando siempre su URL de origen.

## Verificación de fuentes gráficas (2026-12-04)

| Fuente | Estado | Observación |
| --- | --- | --- |
| https://devdocs.krayincrm.com/logo.svg | OK | Logotipo del portal, ya descargado |
| https://raw.githubusercontent.com/krayin/laravel-crm/2.2/packages/Webkul/Admin/src/Resources/assets/images/logo.svg | OK | Logotipo del producto en la rama 2.2 (la rama `2.2` es la coherente con la documentación) |
| https://raw.githubusercontent.com/krayin/temp-media/master/dashboard.png | OK | Captura usada en el README; ya descargada |
| https://devdocs.krayincrm.com/assets/img/limiting-error-messages.36e9c79d.jpg | OK | Captura de la guía de seguridad; ya descargada |
| https://devdocs.krayincrm.com/2.2/packages/blade-components.html | OK | **Corrección:** la guía no incluye iconografía ni SVG de componentes; los SVG presentes son decoración del sitio |
| https://brandfetch.com/krayincrm.com | 403 y terceros | No es fuente oficial; los activos de marca deben tomarse de `krayincrm.com` o del repositorio |
| https://krayincrm.com/features/ | 404 | No existe página dedicada; las funcionalidades están en la home, sección *The Functional Core of Krayin* |

El resto de recursos del catálogo (ilustraciones de infraestructura, extensiones y núcleo funcional) proceden de la home oficial `https://krayincrm.com/` y fueron verificados como imágenes antes de descargarse.
