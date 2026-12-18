---
description: "Guía práctica para probar la sincronización bidireccional, Pull Request previews y redirecciones con GitBook Git Sync."
icon: arrows-rotate
---

# Flujo de trabajo con Git Sync

**GitBook Git Sync** mantiene sincronizados este repositorio de GitHub y tu espacio en GitBook en ambas direcciones.

## Sincronización bidireccional

1. **GitHub → GitBook:** cada push a la rama configurada (`main`) dispara una importación automática hacia GitBook.
2. **GitBook → GitHub:** cuando editas contenido desde el editor visual de GitBook y fusionas un **Change Request**, GitBook genera automáticamente un commit en GitHub con los archivos Markdown y el `SUMMARY.md` actualizados.

{% hint style="info" %}
Si modificas `README.md` o la estructura de `SUMMARY.md`, conviene hacerlo siempre desde una sola fuente de cambio a la vez para evitar conflictos de fusión. Si surge un conflicto, se resuelve desde Git.
{% endhint %}

## Vistas previas en Pull Requests

Cuando abres un Pull Request en GitHub contra `main` desde una rama de trabajo:

* GitBook importa los cambios de esa rama de forma aislada.
* Publica un check de estado en el Pull Request con el enlace **Preview** al sitio renderizado.
* Cada nuevo `push` en la rama actualiza la vista previa antes de fusionar.

## Organización de `SUMMARY.md` vs editor visual

* **Desde Git:** edita `documentation/SUMMARY.md` usando encabezados `##` para grupos de páginas, listas `* [Título](ruta.md)` para páginas y listas anidadas para subpáginas.
* **Desde GitBook:** al arrastrar y soltar páginas en la barra lateral y fusionar el Change Request, GitBook reescribe `SUMMARY.md` automáticamente en GitHub.
* **Regla clave:** cada archivo `.md` solo puede aparecer **una vez** dentro de `SUMMARY.md`.

## Redirecciones configuradas en `.gitbook.yaml`

El archivo `documentation/.gitbook.yaml` incluye dos redirecciones listas para probar en tu sitio publicado:

| Ruta antigua solicitada | Destino configurado |
| --- | --- |
| `/guia-rapida` | [Inicio rápido](../getting-started/inicio-rapido.md) |
| `/old/install` | [Instalación](../getting-started/instalacion.md) |
