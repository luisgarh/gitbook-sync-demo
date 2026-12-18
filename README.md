# NovaCloud Docs — Demo de GitBook Git Sync (Monorepo)

Repositorio de ejemplo pensado para probar **GitBook Git Sync con GitHub** en formato **monorepo multi-espacio**. Incluye la configuración global del sitio (`gitbook-docs.yaml`) y 5 carpetas independientes y autocontenidas que replican un portal completo de documentación técnica para el producto ficticio **NovaCloud**.

## Mapeo de espacios y funcionalidades demostradas

| Sección en GitBook | Directorio | Contenido y funciones de GitBook que prueba |
| --- | --- | --- |
| **Home** | `./home` | Portada con imagen `cover` (`.gitbook/assets/`), layout `wide`, columnas (`columns`), tarjetas (`cards`), variables de espacio (`vars.yaml`) y avisos (`hint`). |
| **Documentation** | `./documentation` | Grupos y etiquetas personalizadas en `SUMMARY.md`, subcarpetas, contenido reutilizable (`.gitbook/includes/`), redirecciones en `.gitbook.yaml`, página oculta (`hidden: true`), imagen embebida, `tabs`, `stepper`, `details`, diagramas Mermaid, fórmulas matemáticas y variables de página. |
| **API Reference** | `./api-reference` | Documentación de endpoints REST, pestañas multilenguaje (cURL, JS, Python), tablas de códigos de error y especificación `openapi.yaml` (OpenAPI 3.0.3) lista para importar en GitBook por URL. |
| **Help Center** | `./help-center` | Tarjetas de navegación, preguntas frecuentes con bloques desplegables (`<details>`) y guía práctica de resolución de problemas de Git Sync. |
| **Changelog** | `./changelog` | Bloque nativo `updates` con etiquetas definidas en `.gitbook/tags.yaml` (con RSS automático) más una alternativa en Markdown clásico (`historial-markdown.md`). |

## Estructura del repositorio

```text
gitbook-sync-demo/
├── gitbook-docs.yaml                  # Configuración Site-wide Git Sync (5 secciones -> 5 carpetas)
├── README.md                          # Esta guía de conexión y pruebas
├── home/                              # Espacio: Home
│   ├── .gitbook.yaml
│   ├── README.md
│   ├── SUMMARY.md
│   ├── acerca-del-proyecto.md
│   └── .gitbook/
│       ├── assets/novacloud-banner.png
│       └── vars.yaml
├── documentation/                     # Espacio: Documentation
│   ├── .gitbook.yaml                  # Incluye redirecciones de prueba
│   ├── README.md
│   ├── SUMMARY.md
│   ├── notas-internas.md              # Página con hidden: true
│   ├── getting-started/
│   │   ├── instalacion.md
│   │   └── inicio-rapido.md
│   ├── guides/
│   │   ├── bloques-interactivos.md
│   │   └── flujo-git-sync.md
│   └── .gitbook/
│       ├── assets/git-sync-architecture.png
│       ├── includes/requisitos-previos.md
│       └── vars.yaml
├── api-reference/                     # Espacio: API Reference
│   ├── .gitbook.yaml
│   ├── README.md
│   ├── SUMMARY.md
│   ├── autenticacion.md
│   ├── openapi.yaml                   # Especificación OpenAPI 3.0.3
│   ├── endpoints/
│   │   ├── proyectos.md
│   │   └── webhooks.md
│   └── .gitbook/vars.yaml
├── help-center/                       # Espacio: Help Center
│   ├── .gitbook.yaml
│   ├── README.md
│   ├── SUMMARY.md
│   ├── preguntas-frecuentes.md
│   ├── solucion-de-problemas.md
│   └── .gitbook/vars.yaml
└── changelog/                         # Espacio: Changelog
    ├── .gitbook.yaml
    ├── README.md
    ├── SUMMARY.md
    ├── historial-markdown.md
    └── .gitbook/
        ├── tags.yaml
        └── vars.yaml
```

## Cómo conectarlo a GitBook

> **Importante al iniciar la sincronización:** en el asistente de GitBook, asegúrate de seleccionar la dirección inicial **GitHub → GitBook** (pulsa **Swap direction** si por defecto aparece *GitBook → GitHub*). Así importarás el contenido de este repositorio hacia GitBook en lugar de sobrescribir el repo con un espacio vacío.

### Opción A — Site-wide Git Sync (Monorepo completo, 5 secciones)

1. En tu organización de GitBook, crea un nuevo **Docs Site** (o abre uno de prueba).
2. En el menú lateral del sitio, abre **Git Sync** y elige **GitHub**.
3. Selecciona el repositorio `luisgarh/gitbook-sync-demo` y la rama `main`.
4. Deja **Project directory** vacío (raíz del repositorio) para que GitBook lea `gitbook-docs.yaml`.
5. Verifica que la dirección inicial sea **GitHub → GitBook** y pulsa **Sync**.
6. GitBook creará y mapeará automáticamente las 5 secciones (`Home`, `Documentation`, `API Reference`, `Help Center`, `Changelog`) a sus respectivas carpetas.

> **Nota sobre planes de GitBook:** las *Site Sections* (varias secciones en la barra superior de un mismo sitio) requieren el plan **Ultimate**, **Community** o un periodo de prueba activo.

### Opción B — Space Git Sync (1 espacio individual, compatible con plan Free)

Si estás probando en el plan **Free** de GitBook, cada una de las 5 carpetas es 100% autocontenida y puede sincronizarse de forma independiente:

1. Crea o abre un **Space** en GitBook y entra en **Git Sync**.
2. Selecciona el repositorio `luisgarh/gitbook-sync-demo` y la rama `main`.
3. En **Project directory**, escribe la carpeta que quieras probar (por ejemplo `./documentation` para probar la mayoría de bloques de GitBook, o `./home`, `./api-reference`, `./help-center`, `./changelog`).
4. Selecciona dirección inicial **GitHub → GitBook** y pulsa **Sync**.

## 6 experimentos recomendados para probar Git Sync

1. **Sincronización GitHub → GitBook:** edita cualquier texto en `documentation/README.md` o añade una página nueva en `documentation/SUMMARY.md`, haz commit y push a `main`, y observa cómo GitBook se actualiza en segundos.
2. **Sincronización GitBook → GitHub:** abre una página en el editor visual de GitBook, crea un **Change Request**, haz un cambio (por ejemplo añade un bloque o reordena el índice lateral), haz **Merge** y comprueba el commit automático generado en GitHub.
3. **Vistas previas de Pull Requests:** crea una rama nueva (`git checkout -b docs/prueba-pr`), edita una página, abre un Pull Request en GitHub y revisa el check de estado de GitBook que publica una URL de vista previa para esa rama.
4. **Redirecciones desde código:** una vez publicado el espacio `documentation`, navega a las rutas `/guia-rapida` y `/old/install` definidas en `documentation/.gitbook.yaml` para comprobar que redirigen a `getting-started/inicio-rapido.md` y `getting-started/instalacion.md`.
5. **Contenido reutilizable y variables:** modifica el texto de `documentation/.gitbook/includes/requisitos-previos.md` o cambia `cli_version` en `documentation/.gitbook/vars.yaml`, haz push y verifica cómo se actualiza automáticamente en todas las páginas que los referencian.
6. **Importación de OpenAPI:** en la barra lateral de GitBook entra en **OpenAPI**, importa la especificación desde URL pegando la ruta raw pública de este repositorio:
   ```text
   https://raw.githubusercontent.com/luisgarh/gitbook-sync-demo/main/api-reference/openapi.yaml
   ```
