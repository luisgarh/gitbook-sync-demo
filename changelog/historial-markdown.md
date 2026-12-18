---
description: "Registro de versiones en Markdown estándar siguiendo la convención Keep a Changelog."
icon: list
---

# Historial en Markdown clásico

Esta página ofrece la misma cronología de versiones de **<code class="expression">space.vars.product_name</code>** en formato Markdown estándar (convención *Keep a Changelog*), útil para comparar cómo se sincroniza el Markdown plano frente al bloque nativo `updates` de [Changelog](README.md).

## [2.4.0] - 2026-12-15

### Añadido

* Nuevo comando `novacloud status --watch` en la CLI oficial.
* Soporte nativo para despliegues incrementales en entornos `sandbox`.
* Plantilla `starter` lista para documentar con GitBook Git Sync.

## [2.3.1] - 2026-12-01

### Mejorado

* Latencia de entrega de webhooks reducida por debajo de 120 ms en la región `eu-west-1`.
* Reintentos exponenciales automáticos ante respuestas `5xx`.

### Corregido

* Normalización de la firma HMAC-SHA256 en la cabecera `X-NovaCloud-Signature` con payloads UTF-8.

## [2.3.0] - 2026-11-18

### Añadido

* Publicación inicial de la API REST v1 (`/health`, `/projects`, `/projects/{projectId}`).
* Especificación OpenAPI `3.0.3` disponible para importación directa en GitBook.
