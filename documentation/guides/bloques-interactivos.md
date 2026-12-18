---
description: "Muestrario completo de bloques de GitBook escritos en Markdown para comprobar cómo se renderizan tras Git Sync."
icon: cubes
vars:
  demo_author: "Equipo NovaCloud"
  demo_env: "sandbox"
---

# Catálogo de bloques interactivos

Esta página reúne los principales bloques compatibles con **GitBook Git Sync** para que compruebes en una sola vista cómo se importan y renderizan desde GitHub.

## 1. Avisos (`hint`) en sus 4 variantes

{% hint style="info" %}
**Info (`info`):** ideal para notas contextuales o aclaraciones rápidas sobre una función.
{% endhint %}

{% hint style="success" %}
**Éxito (`success`):** útil para confirmar que un procedimiento o verificación terminó bien.
{% endhint %}

{% hint style="warning" %}
**Advertencia (`warning`):** destaca requisitos previos o efectos secundarios antes de ejecutar un comando.
{% endhint %}

{% hint style="danger" %}
**Peligro (`danger`):** alerta sobre acciones destructivas o riesgos de seguridad críticos.
{% endhint %}

## 2. Pestañas (`tabs`) sincronizadas

{% tabs %}
{% tab title="JavaScript" %}
```javascript
const res = await fetch("https://api.novacloud.example/v1/projects", {
  headers: { Authorization: `Bearer ${process.env.NOVACLOUD_TOKEN}` },
});
console.log(await res.json());
```
{% endtab %}

{% tab title="Python" %}
```python
import os, requests

resp = requests.get(
    "https://api.novacloud.example/v1/projects",
    headers={"Authorization": f"Bearer {os.environ['NOVACLOUD_TOKEN']}"},
)
print(resp.json())
```
{% endtab %}

{% tab title="cURL" %}
```bash
curl -sS https://api.novacloud.example/v1/projects \
  -H "Authorization: Bearer $NOVACLOUD_TOKEN"
```
{% endtab %}
{% endtabs %}

## 3. Pasos numerados (`stepper`)

{% stepper %}
{% step %}
### Editar en GitHub

Realiza cambios en Markdown dentro de la rama `main` o en una rama de Pull Request.
{% endstep %}

{% step %}
### Validar en GitBook

GitBook detecta el webhook y sincroniza los bloques visuales manteniendo la fidelidad con el código fuente.
{% endstep %}
{% endstepper %}

## 4. Bloques desplegables (`details`)

<details>
<summary>Ver ejemplo de configuración avanzada en YAML</summary>

```yaml
sync:
  bidirectional: true
  branch: main
  previewPullRequests: true
```

</details>

## 5. Diseño en dos columnas (`columns`)

{% columns %}
{% column width="50%" %}
### Edición desde GitHub

* Flujo Git-first con revisiones en Pull Requests.
* Historial completo y diff línea por línea.
* Validación automática en CI.
{% endcolumn %}

{% column width="50%" %}
### Edición desde GitBook

* Editor visual WYSIWYG para perfiles no técnicos.
* Change Requests con comentarios y aprobaciones.
* Exportación automática mediante commits a GitHub.
{% endcolumn %}
{% endcolumns %}

## 6. Diagrama Mermaid

```mermaid
flowchart LR
    A[Rama en GitHub] --> B[Pull Request]
    B --> C[Vista previa en GitBook]
    C --> D[Merge a main]
    D --> E[Sitio publicado actualizado]
```

## 7. Variables de espacio y de página

| Ámbito | Expresión | Valor renderizado | Origen |
| --- | --- | --- | --- |
| Espacio | `space.vars.product_name` | <code class="expression">space.vars.product_name</code> | `.gitbook/vars.yaml` |
| Espacio | `space.vars.cli_version` | <code class="expression">space.vars.cli_version</code> | `.gitbook/vars.yaml` |
| Página | `page.vars.demo_author` | <code class="expression">page.vars.demo_author</code> | Frontmatter `vars` |
| Página | `page.vars.demo_env` | <code class="expression">page.vars.demo_env</code> | Frontmatter `vars` |

## 8. Tablas, listas de tareas y fórmulas matemáticas

### Lista de comprobación

* [x] Bloques `hint`, `tabs`, `stepper` y `columns` añadidos
* [x] Diagrama Mermaid y variables configuradas
* [ ] Probar una edición desde el editor visual de GitBook

### Fórmula matemática (KaTeX)

$$E = mc^2$$
