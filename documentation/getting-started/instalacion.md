---
description: "Instala la CLI de NovaCloud y configura tu entorno local usando bloques tabs, code e include."
icon: download
---

# Instalación y requisitos

Esta guía instala la CLI de **<code class="expression">space.vars.product_name</code>** (`v<code class="expression">space.vars.cli_version</code>`) y demuestra cómo GitBook renderiza bloques reutilizables y pestañas sincronizadas.

{% include "../.gitbook/includes/requisitos-previos.md" %}

## Instalar la CLI

Elige tu gestor de paquetes preferido o ejecuta la imagen oficial en contenedor:

{% tabs %}
{% tab title="npm" %}
```bash
npm install -g @novacloud/cli@2.4.0
novacloud --version
```
{% endtab %}

{% tab title="pnpm" %}
```bash
pnpm add -g @novacloud/cli@2.4.0
novacloud --version
```
{% endtab %}

{% tab title="yarn" %}
```bash
yarn global add @novacloud/cli@2.4.0
novacloud --version
```
{% endtab %}

{% tab title="Docker" %}
```bash
docker pull ghcr.io/novacloud/cli:2.4.0
docker run --rm ghcr.io/novacloud/cli:2.4.0 --version
```
{% endtab %}
{% endtabs %}

## Archivo de configuración base

Crea un archivo de configuración en la raíz de tu proyecto apuntando al endpoint base (<code class="expression">space.vars.api_base_url</code>):

{% code title="novacloud.config.yaml" %}
```yaml
project: demo-gitbook-sync
region: eu-west-1
api:
  baseUrl: https://api.novacloud.example/v1
  timeoutMs: 5000
telemetry:
  enabled: true
```
{% endcode %}

## Siguiente paso

Cuando la CLI responda con la versión correcta, continúa con la guía de [Inicio rápido](inicio-rapido.md).
