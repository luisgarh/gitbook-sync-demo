---
description: "Endpoints REST para listar, crear, consultar y eliminar proyectos en NovaCloud."
icon: folder-open
---

# Proyectos

El recurso `/projects` permite administrar proyectos dentro de tu organización en NovaCloud. Todos los ejemplos toman como base `<code class="expression">space.vars.api_base_url</code>`.

## Listar proyectos (`GET /v1/projects`)

Devuelve una lista paginada de proyectos accesibles con el token actual.

### Parámetros de consulta (Query)

| Parámetro | Tipo | Requerido | Descripción |
| --- | --- | --- | --- |
| `limit` | `integer` | No | Número máximo de elementos por página (por defecto `20`, máximo `100`). |
| `environment` | `string` | No | Filtra por entorno: `sandbox` o `production`. |

{% tabs %}
{% tab title="cURL" %}
```bash
curl -sS "https://api.novacloud.example/v1/projects?limit=10" \
  -H "Authorization: Bearer $NOVACLOUD_API_KEY"
```
{% endtab %}

{% tab title="Respuesta 200 OK" %}
```json
{
  "items": [
    {
      "id": "prj_01J9DEMO882A",
      "name": "gitbook-sync-demo",
      "environment": "sandbox",
      "region": "eu-west-1",
      "createdAt": "2026-12-01T10:15:00Z"
    }
  ],
  "total": 1
}
```
{% endtab %}
{% endtabs %}

---

## Crear un proyecto (`POST /v1/projects`)

Crea un nuevo proyecto y devuelve su identificador único.

### Cuerpo de la petición (JSON)

| Campo | Tipo | Requerido | Descripción |
| --- | --- | --- | --- |
| `name` | `string` | Sí | Nombre legible del proyecto (3 a 64 caracteres). |
| `environment` | `string` | Sí | Entorno inicial (`sandbox` o `production`). |
| `region` | `string` | No | Región de despliegue (por defecto `eu-west-1`). |

{% tabs %}
{% tab title="cURL" %}
```bash
curl -sS -X POST "https://api.novacloud.example/v1/projects" \
  -H "Authorization: Bearer $NOVACLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"docs-portal","environment":"sandbox","region":"eu-west-1"}'
```
{% endtab %}

{% tab title="Respuesta 201 Created" %}
```json
{
  "id": "prj_01J9NEW991Z",
  "name": "docs-portal",
  "environment": "sandbox",
  "region": "eu-west-1",
  "createdAt": "2026-12-17T18:00:00Z"
}
```
{% endtab %}
{% endtabs %}

---

## Obtener detalle (`GET /v1/projects/{projectId}`)

Recupera los metadatos de un proyecto específico a partir de su parámetro de ruta `projectId`.

| Parámetro | Ubicación | Tipo | Descripción |
| --- | --- | --- | --- |
| `projectId` | `path` | `string` | Identificador único del proyecto (por ejemplo `prj_01J9DEMO882A`). |

```bash
curl -sS "https://api.novacloud.example/v1/projects/prj_01J9DEMO882A" \
  -H "Authorization: Bearer $NOVACLOUD_API_KEY"
```

---

## Eliminar un proyecto (`DELETE /v1/projects/{projectId}`)

Elimina de forma permanente un proyecto y sus despliegues asociados. Devuelve estado `204 No Content` cuando la operación se completa.

```bash
curl -sS -X DELETE "https://api.novacloud.example/v1/projects/prj_01J9DEMO882A" \
  -H "Authorization: Bearer $NOVACLOUD_API_KEY"
```
