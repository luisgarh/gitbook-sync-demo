---
description: "Documentación principal de NovaCloud: primeros pasos, bloques de GitBook y flujo completo de Git Sync."
icon: book-open
---

# Introducción a NovaCloud

Bienvenido a la sección **Documentation** de **<code class="expression">space.vars.product_name</code>** (CLI v<code class="expression">space.vars.cli_version</code>). Este espacio concentra la mayoría de las capacidades de sincronización entre GitHub y GitBook para que puedas validarlas en un entorno realista.

## Arquitectura de sincronización

![Arquitectura de GitBook Git Sync](.gitbook/assets/git-sync-architecture.png)

## Qué puedes probar en este espacio

<table data-view="cards">
  <thead>
    <tr>
      <th>Guía</th>
      <th>Qué demuestra en GitBook</th>
      <th data-hidden data-card-target data-type="content-ref">Destino</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Instalación</strong></td>
      <td>Contenido reutilizable (<code>include</code>), pestañas (<code>tabs</code>), código con título y etiqueta personalizada en <code>SUMMARY.md</code>.</td>
      <td><a href="getting-started/instalacion.md">instalacion.md</a></td>
    </tr>
    <tr>
      <td><strong>Inicio rápido</strong></td>
      <td>Bloque <code>stepper</code> de 4 pasos secuenciales, avisos y reutilización compartida.</td>
      <td><a href="getting-started/inicio-rapido.md">inicio-rapido.md</a></td>
    </tr>
    <tr>
      <td><strong>Catálogo de bloques</strong></td>
      <td>Todos los estilos de <code>hint</code>, columnas, desplegables, Mermaid, KaTeX, tablas y variables de página.</td>
      <td><a href="guides/bloques-interactivos.md">bloques-interactivos.md</a></td>
    </tr>
    <tr>
      <td><strong>Flujo con Git Sync</strong></td>
      <td>Sincronización bidireccional, Pull Request previews y redirecciones desde <code>.gitbook.yaml</code>.</td>
      <td><a href="guides/flujo-git-sync.md">flujo-git-sync.md</a></td>
    </tr>
  </tbody>
</table>

{% hint style="info" %}
En `documentation/SUMMARY.md` también está registrada la página [Notas internas](notas-internas.md), marcada con `hidden: true` en su frontmatter para probar páginas ocultas del menú público.
{% endhint %}
