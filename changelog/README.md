---
description: "Registro de novedades, mejoras y correcciones de NovaCloud usando el bloque Updates de GitBook."
icon: clock-rotate-left
layout:
  width: wide
---

# Changelog

{% columns %}
{% column width="50%" %}
Consulta aquí las últimas novedades publicadas en **<code class="expression">space.vars.product_name</code>**. Puedes filtrar las entradas por etiqueta (`Nueva función`, `Mejora`, `Corrección`) en la parte superior de la línea temporal o suscribirte mediante RSS.
{% endcolumn %}

{% column width="50%" %}
{% hint style="info" %}
**Bloque nativo `updates` + `.gitbook/tags.yaml`**

Esta página utiliza el bloque nativo `updates` de GitBook con etiquetas definidas en `.gitbook/tags.yaml`, que genera un feed RSS automático. Si tu plan no habilita este bloque, consulta el [Historial en Markdown clásico](historial-markdown.md).
{% endhint %}
{% endcolumn %}
{% endcolumns %}

{% updates format="full" %}
{% update date="2026-12-15" tags="feature" %}
## Lanzamiento de NovaCloud CLI v2.4.0

Publicamos la versión `2.4.0` de nuestra CLI con soporte para despliegues incrementales, validación local de manifiestos y vistas previas instantáneas por rama.

* Nuevo comando `novacloud status --watch` para monitorizar despliegues en tiempo real.
* Plantilla `starter` optimizada para proyectos conectados con GitBook Git Sync.
{% endupdate %}

{% update date="2026-12-01" tags="improvement,fix" %}
## Mejora de rendimiento en webhooks y corrección de cabeceras

Optimizamos la cola de despacho de webhooks para reducir la latencia media por debajo de 120 ms y corregimos un problema puntual en el formato de cabeceras.

* **Mejora:** reintentos exponenciales automáticos con registro detallado de códigos HTTP.
* **Corrección:** normalización de la cabecera `X-NovaCloud-Signature` en respuestas con codificación UTF-8.
{% endupdate %}

{% update date="2026-11-18" tags="feature" %}
## API REST v1 y especificación OpenAPI 3.0.3

Ya está disponible la primera versión estable de la API REST para gestionar proyectos y consultar métricas de salud (`/health`).

* Autenticación mediante tokens Bearer con soporte para rotación sin tiempo de inactividad.
* Especificación OpenAPI 3.0.3 lista para importar y probar de forma interactiva desde GitBook.
{% endupdate %}
{% endupdates %}
