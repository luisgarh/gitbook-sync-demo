---
description: "Referencia de la API REST de NovaCloud y configuración de especificación OpenAPI en GitBook."
icon: code
---

# Introducción a la API

La API REST de **NovaCloud** (`v<code class="expression">space.vars.api_version</code>`) permite gestionar proyectos, despliegues y eventos mediante peticiones HTTPS con respuestas en JSON.

* **URL base:** `<code class="expression">space.vars.api_base_url</code>`
* **Formato de datos:** `application/json` (UTF-8)
* **Versionado:** incluido en el prefijo de ruta (`/v1`)

{% hint style="info" %}
**Cómo importar la especificación OpenAPI en GitBook**

El archivo `openapi.yaml` incluido en esta carpeta **no** se enlaza en `SUMMARY.md`: en GitBook las especificaciones OpenAPI se importan desde la sección **OpenAPI** de la barra lateral, la CLI o la API. Puedes importarla directamente usando la URL raw pública de GitHub:

`https://raw.githubusercontent.com/luisgarh/gitbook-sync-demo/main/api-reference/openapi.yaml`
{% endhint %}

## Límites de tasa (Rate Limits)

| Plan | Peticiones por minuto | Ráfaga máxima | Cabecera de respuesta |
| --- | --- | --- | --- |
| Sandbox / Free | 60 req/min | 10 req/s | `X-RateLimit-Remaining` |
| Pro | 600 req/min | 50 req/s | `X-RateLimit-Remaining` |
| Enterprise | 3.000 req/min | Personalizable | `X-RateLimit-Remaining` |

## Secciones de la referencia

<table data-view="cards">
  <thead>
    <tr>
      <th>Recurso</th>
      <th>Descripción</th>
      <th data-hidden data-card-target data-type="content-ref">Destino</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Autenticación</strong></td>
      <td>Uso de Bearer tokens, rotación de claves y códigos de estado HTTP.</td>
      <td><a href="autenticacion.md">autenticacion.md</a></td>
    </tr>
    <tr>
      <td><strong>Proyectos</strong></td>
      <td>Operaciones CRUD para listar, crear, consultar y eliminar proyectos.</td>
      <td><a href="endpoints/proyectos.md">endpoints/proyectos.md</a></td>
    </tr>
    <tr>
      <td><strong>Webhooks</strong></td>
      <td>Eventos en tiempo real y verificación de firma HMAC-SHA256.</td>
      <td><a href="endpoints/webhooks.md">endpoints/webhooks.md</a></td>
    </tr>
  </tbody>
</table>
