---
description: "Despliega tu primer proyecto de prueba en NovaCloud paso a paso usando un bloque stepper de GitBook."
icon: rocket
---

# Inicio rápido

En menos de cinco minutos tendrás un entorno de pruebas funcionando con **<code class="expression">space.vars.product_name</code>**.

{% include "../.gitbook/includes/requisitos-previos.md" %}

{% hint style="warning" %}
**Seguridad de credenciales:** nunca subas tokens reales ni archivos `.env` al repositorio de GitHub. Usa variables de entorno locales o secretos en tu proveedor de CI.
{% endhint %}

## Flujo paso a paso

{% stepper %}
{% step %}
### Inicializar proyecto

Crea un directorio limpio e inicializa el manifiesto base de NovaCloud:

```bash
mkdir mi-app-novacloud && cd mi-app-novacloud
novacloud init --template starter
```
{% endstep %}

{% step %}
### Autenticar CLI

Inicia sesión con tu token de desarrollo contra el entorno sandbox:

```bash
export NOVACLOUD_TOKEN="nc_test_demo_token"
novacloud auth status
```
{% endstep %}

{% step %}
### Desplegar entorno de prueba

Publica la primera versión de prueba y obtén la URL temporal del despliegue:

```bash
novacloud deploy --env sandbox
```
{% endstep %}

{% step %}
### Verificar estado

Comprueba que el servicio responde correctamente en `/health`:

```bash
novacloud status --watch
```

{% hint style="success" %}
**Despliegue completado:** tu entorno de prueba ya está activo. Desde aquí puedes continuar explorando el [Catálogo de bloques interactivos](../guides/bloques-interactivos.md) o revisar el [Flujo de trabajo con Git Sync](../guides/flujo-git-sync.md).
{% endhint %}
{% endstep %}
{% endstepper %}
