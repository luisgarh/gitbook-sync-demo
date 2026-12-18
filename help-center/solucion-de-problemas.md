---
description: "Guía rápida para diagnosticar y resolver los errores más comunes de GitBook Git Sync."
icon: wrench
---

# Solución de problemas de Git Sync

Si encuentras un comportamiento inesperado al sincronizar este repositorio con GitBook, revisa los casos más habituales a continuación.

{% hint style="warning" %}
**Precaución con las claves (`key`) en `gitbook-docs.yaml`:** nunca cambies el valor `key` de un espacio o sección que ya está en uso. GitBook identifica cada espacio por su `key`: modificarla provoca que desconecte el espacio original y cree uno nuevo con distinto `spaceId`.
{% endhint %}

## Errores frecuentes y cómo corregirlos

<details>
<summary>GitBook sobrescribió mi repositorio con una página en blanco</summary>

Esto ocurre cuando en el primer paso se mantiene la dirección **GitBook → GitHub**. Puedes revertirlo en Git fácilmente:

```bash
git log --oneline -n 5
git revert <commit-de-gitbook>
git push origin main
```

Después verifica en la configuración de **Git Sync** que la rama y el directorio de proyecto coinciden con lo esperado.

</details>

<details>
<summary>Una página no se importa o falla silenciosamente por YAML frontmatter</summary>

Si un campo `description:` en la cabecera YAML contiene dos puntos (`:`) o `#` sin comillas, el parser YAML puede fallar de forma silenciosa durante la importación. Envuelve siempre los textos con comillas dobles:

```yaml
---
description: "Guía de inicio: requisitos y primeros pasos"
---
```

</details>

<details>
<summary>Error por archivo duplicado en SUMMARY.md</summary>

Cada archivo `.md` solo puede estar referenciado **una vez** dentro de `SUMMARY.md`, porque cada página tiene una única URL canónica dentro del espacio. Si necesitas enlazarla desde otro sitio, usa un enlace dentro del contenido de la página, no otra entrada en `SUMMARY.md`.

</details>

<details>
<summary>Enlaces rotos o imágenes que no cargan entre espacios</summary>

En un monorepo con varios espacios, cada carpeta sincronizada es un límite estricto:

* Guarda todas las imágenes dentro de `.gitbook/assets/` del propio espacio que las utiliza.
* No uses rutas relativas hacia carpetas hermanas (`../home/...` o `../documentation/...`).

</details>

<details>
<summary>La sección de Changelog o Site Sections no está disponible</summary>

* **Site sections** (múltiples secciones en un mismo sitio usando `gitbook-docs.yaml`) requiere un plan **Ultimate**, **Community** o periodo de prueba. En plan **Free**, conecta una carpeta concreta (como `./documentation`) mediante **Space Git Sync**.
* Si el bloque `updates` del espacio `changelog` no está habilitado en tu plan, puedes utilizar la página alternativa en Markdown clásico (`historial-markdown.md`).

</details>

[Volver al Centro de Ayuda](README.md)
