---
description: "Portal de documentación de ejemplo para probar la sincronización bidireccional entre GitBook y GitHub."
icon: house
cover:
  light: .gitbook/assets/novacloud-banner.png
  dark: .gitbook/assets/novacloud-banner.png
coverY: 0
layout:
  width: wide
  cover:
    visible: true
    size: hero
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
---

# Bienvenido a NovaCloud Docs

{% columns %}
{% column width="50%" %}
Este espacio forma parte de la documentación de ejemplo de **<code class="expression">space.vars.product_name</code>** (versión **<code class="expression">space.vars.docs_version</code>**), diseñada específicamente para comprobar cómo **GitBook Git Sync** mantiene sincronizados archivos Markdown, activos gráficos, variables e índices desde un monorepo en GitHub.

Desde aquí puedes comprobar la portada (`cover`), el diseño de ancho completo (`layout.width: wide`), las columnas paralelas, las tarjetas de navegación y las expresiones dinámicas cargadas desde `.gitbook/vars.yaml`.
{% endcolumn %}

{% column width="50%" %}
{% hint style="info" %}
**Arquitectura de 5 espacios en un monorepo**

El archivo `gitbook-docs.yaml` en la raíz del repositorio mapea cinco secciones independientes: `./home`, `./documentation`, `./api-reference`, `./help-center` y `./changelog`. Cada carpeta contiene su propio `.gitbook.yaml` y su propio `SUMMARY.md` para mantenerse 100% autocontenida.
{% endhint %}
{% endcolumn %}
{% endcolumns %}

## Explora el proyecto

<table data-view="cards">
  <thead>
    <tr>
      <th>Sección</th>
      <th>Descripción</th>
      <th data-hidden data-card-target data-type="content-ref">Destino</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Acerca de este proyecto</strong></td>
      <td>Estructura del monorepo, reglas de aislamiento y lista de comprobación tras el primer sync.</td>
      <td><a href="acerca-del-proyecto.md">acerca-del-proyecto.md</a></td>
    </tr>
    <tr>
      <td><strong>Carpeta Documentation en GitHub</strong></td>
      <td>Guías paso a paso, bloques interactivos, redirecciones y contenido reutilizable.</td>
      <td><a href="https://github.com/luisgarh/gitbook-sync-demo/tree/main/documentation">Ver en GitHub</a></td>
    </tr>
    <tr>
      <td><strong>Carpeta API Reference en GitHub</strong></td>
      <td>Referencia REST y especificación OpenAPI 3.0.3 lista para importar.</td>
      <td><a href="https://github.com/luisgarh/gitbook-sync-demo/tree/main/api-reference">Ver en GitHub</a></td>
    </tr>
    <tr>
      <td><strong>Carpeta Help Center en GitHub</strong></td>
      <td>Preguntas frecuentes y guía de diagnóstico de Git Sync.</td>
      <td><a href="https://github.com/luisgarh/gitbook-sync-demo/tree/main/help-center">Ver en GitHub</a></td>
    </tr>
    <tr>
      <td><strong>Carpeta Changelog en GitHub</strong></td>
      <td>Bloque de actualizaciones con etiquetas personalizadas y fuente RSS.</td>
      <td><a href="https://github.com/luisgarh/gitbook-sync-demo/tree/main/changelog">Ver en GitHub</a></td>
    </tr>
  </tbody>
</table>

{% hint style="success" %}
**Nota sobre enlaces entre espacios:** una vez que GitBook haya importado los espacios y les haya asignado un `spaceId`, si deseas enlazar páginas entre distintas secciones dentro de GitBook utiliza URLs absolutas con el formato `https://app.gitbook.com/s/<spaceId>/<ruta>` en lugar de rutas relativas entre carpetas.
{% endhint %}
