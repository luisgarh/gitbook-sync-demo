---
description: "Cómo autenticar tus peticiones a la API de NovaCloud mediante tokens Bearer."
icon: key
---

# Autenticación

Todas las peticiones a **<code class="expression">space.vars.api_base_url</code>** (excepto `/health`) requieren autenticación mediante cabecera `Authorization` con formato Bearer token.

{% hint style="danger" %}
**Nunca expongas tus API keys en código cliente ni en Git:** no incluyas tokens reales en aplicaciones frontend, repositorios públicos o ejemplos de documentación. Usa siempre secretos de entorno.
{% endhint %}

## Enviar una petición autenticada

{% tabs %}
{% tab title="cURL" %}
```bash
curl -sS https://api.novacloud.example/v1/projects \
  -H "Authorization: Bearer $NOVACLOUD_API_KEY" \
  -H "Accept: application/json"
```
{% endtab %}

{% tab title="JavaScript" %}
```javascript
const response = await fetch("https://api.novacloud.example/v1/projects", {
  method: "GET",
  headers: {
    Authorization: `Bearer ${process.env.NOVACLOUD_API_KEY}`,
    Accept: "application/json",
  },
});

const data = await response.json();
```
{% endtab %}

{% tab title="Python" %}
```python
import os
import requests

response = requests.get(
    "https://api.novacloud.example/v1/projects",
    headers={
        "Authorization": f"Bearer {os.environ['NOVACLOUD_API_KEY']}",
        "Accept": "application/json",
    },
    timeout=10,
)
print(response.json())
```
{% endtab %}
{% endtabs %}

## Códigos de respuesta de autenticación

| Código HTTP | Significado | Acción recomendada |
| --- | --- | --- |
| `401 Unauthorized` | Falta la cabecera `Authorization` o el token ha expirado. | Genera un nuevo token o revisa el prefijo `Bearer `. |
| `403 Forbidden` | El token es válido pero no tiene permisos sobre el recurso. | Revisa los scopes asignados a la clave de API. |
| `429 Too Many Requests` | Se ha superado el límite de peticiones por minuto. | Respeta el tiempo indicado en la cabecera `Retry-After`. |
