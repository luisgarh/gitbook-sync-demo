---
description: "Cómo está organizado este monorepo de demostración y qué comprobar después de conectarlo a GitBook."
icon: compass
---

# Acerca de este proyecto

Este repositorio replica una arquitectura real de documentación multi-producto o multi-sección en **GitBook**, donde cada área funcional vive en su propio directorio bajo la raíz del proyecto.

## ¿Por qué cada carpeta es autocontenida?

En GitBook Git Sync, cada espacio sincroniza únicamente el directorio que tiene asignado en `gitbook-docs.yaml`. Por eso:

* Cada espacio dispone de su propio `.gitbook.yaml`, `README.md`, `SUMMARY.md` y carpeta `.gitbook/`.
* Las imágenes y archivos referenciados dentro de un espacio deben residir dentro de su propio directorio `.gitbook/assets/`.
* No existen enlaces relativos (`../otro-espacio/...`) entre carpetas hermanas; esto garantiza que puedas sincronizar tanto el monorepo completo como cada carpeta por separado.

## Lista de comprobación tras la primera sincronización

Una vez que hayas conectado [el repositorio en GitHub](https://github.com/luisgarh/gitbook-sync-demo) con GitBook en dirección **GitHub → GitBook**, verifica estos puntos en la sección **Home**:

* [ ] La imagen de portada `novacloud-banner.png` aparece en la cabecera de la página principal.
* [ ] El menú lateral izquierdo muestra exactamente dos páginas: **Inicio** y **Acerca de este proyecto**.
* [ ] Las variables `<code class="expression">space.vars.product_name</code>` (**<code class="expression">space.vars.product_name</code>**) y `<code class="expression">space.vars.docs_version</code>` (**<code class="expression">space.vars.docs_version</code>**) se resuelven con los valores de `home/.gitbook/vars.yaml`.
* [ ] Puedes editar esta página en el editor visual de GitBook, hacer **Merge** del Change Request y ver el commit reflejado en GitHub.

[Volver a la portada del espacio](README.md)
