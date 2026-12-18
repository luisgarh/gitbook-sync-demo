---
description: "Respuestas a preguntas frecuentes sobre NovaCloud y la prueba de GitBook Git Sync con GitHub."
icon: circle-question
---

# Preguntas frecuentes

Despliega cada pregunta para consultar la respuesta detallada.

<details>
<summary>1. ¿Qué diferencia hay entre Site-wide Git Sync y Space Git Sync?</summary>

* **Site-wide Git Sync** utiliza el archivo `gitbook-docs.yaml` en la raíz del repositorio para sincronizar un sitio completo y mapear múltiples secciones/espacios (`./home`, `./documentation`, `./api-reference`, `./help-center`, `./changelog`) desde un único repositorio y rama.
* **Space Git Sync** conecta un único espacio de GitBook a una carpeta específica (indicándola en *Project directory*), lo cual funciona incluso en el plan **Free** de GitBook.

</details>

<details>
<summary>2. ¿Por qué debo elegir "GitHub → GitBook" la primera vez que sincronizo?</summary>

Porque en la sincronización inicial GitBook te pide elegir qué lado manda como fuente de verdad. Si dejas **GitBook → GitHub**, GitBook exportará su espacio vacío inicial sobre el repositorio. Seleccionar **GitHub → GitBook** (pulsando **Swap direction** si hace falta) importa toda la estructura y páginas del repositorio hacia GitBook.

</details>

<details>
<summary>3. ¿Qué pasa si edito una página desde GitBook en lugar de hacerlo en GitHub?</summary>

Cuando trabajas en el editor visual de GitBook y fusionas un **Change Request**, GitBook crea un commit automático en la rama conectada de GitHub (`main`). Asegúrate de ejecutar `git pull` en tu máquina local antes de realizar nuevos cambios desde código para evitar conflictos.

</details>

<details>
<summary>4. ¿Puedo enlazar páginas entre distintas carpetas del monorepo usando rutas relativas?</summary>

No. Cada espacio de GitBook solo ve su propia carpeta asignada, por lo que una ruta como `../api-reference/README.md` no resolverá tras la sincronización. Para enlazar entre espacios distintos una vez conectados, utiliza enlaces absolutos de GitBook (`https://app.gitbook.com/s/<spaceId>/<ruta>`).

</details>

<details>
<summary>5. ¿Cómo funciona la vista previa de Pull Requests?</summary>

Si creas una rama nueva en GitHub, modificas archivos Markdown y abres un Pull Request hacia `main`, la integración de GitBook importa esa rama y añade un estado de commit con el enlace directo a la **Preview** del sitio antes de fusionar.

</details>

<details>
<summary>6. ¿Por qué openapi.yaml no aparece en SUMMARY.md?</summary>

GitBook no renderiza archivos `.yaml` como páginas normales dentro de `SUMMARY.md`. Las especificaciones OpenAPI se vinculan en GitBook desde la sección **OpenAPI** (UI, CLI o API), por ejemplo apuntando a la URL raw del archivo `api-reference/openapi.yaml` en GitHub.

</details>

[¿Necesitas resolver un error de sincronización?](solucion-de-problemas.md)
