---
description: "Eventos Webhook emitidos por NovaCloud y verificación criptográfica mediante HMAC-SHA256."
icon: bolt
---

# Webhooks

Configura un endpoint HTTPS para recibir notificaciones en tiempo real cuando cambie el estado de tus proyectos o despliegues.

## Eventos soportados

| Evento | Cuándo se dispara |
| --- | --- |
| `project.created` | Al crear un nuevo proyecto mediante la API o la CLI. |
| `deployment.succeeded` | Cuando un despliegue finaliza correctamente y queda activo. |
| `deployment.failed` | Cuando un despliegue falla durante la compilación o verificación. |

## Ejemplo de payload

```json
{
  "id": "evt_01J9WH442K",
  "type": "deployment.succeeded",
  "createdAt": "2026-12-17T18:05:12Z",
  "data": {
    "projectId": "prj_01J9DEMO882A",
    "environment": "sandbox",
    "url": "https://demo.novacloud.example"
  }
}
```

## Verificación de firma HMAC-SHA256

Cada petición incluye la cabecera `X-NovaCloud-Signature` calculada con HMAC-SHA256 sobre el cuerpo crudo (`rawBody`) usando el secreto compartido del webhook.

{% tabs %}
{% tab title="Node.js" %}
```javascript
import crypto from "node:crypto";

export function verifyWebhookSignature(rawBody, signatureHeader, secret) {
  const expected = crypto
    .createHmac("sha256", secret)
    .update(rawBody, "utf8")
    .digest("hex");

  return crypto.timingSafeEqual(
    Buffer.from(signatureHeader, "utf8"),
    Buffer.from(`sha256=${expected}`, "utf8")
  );
}
```
{% endtab %}

{% tab title="Python" %}
```python
import hashlib
import hmac


def verify_webhook_signature(raw_body: bytes, signature_header: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(
        secret.encode("utf-8"),
        raw_body,
        hashlib.sha256,
    ).hexdigest()
    return hmac.compare_digest(signature_header, expected)
```
{% endtab %}
{% endtabs %}
