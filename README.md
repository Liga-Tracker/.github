# Liga-Tracker/.github

Plantillas y flujos de CI compartidos por los repositorios de la organización.

> **Este repositorio es público.** GitHub solo aplica las plantillas por defecto de la organización
> desde un `.github` público. Por eso aquí no va nada del producto: ni requisitos, ni reglas de negocio,
> ni datos, ni direcciones internas.

## Qué contiene

| Ruta | Qué hace |
|---|---|
| `ISSUE_TEMPLATE/` | Formularios de Issue: historia, habilitador, defecto y pregunta de negocio. Los Issues en blanco están desactivados |
| `PULL_REQUEST_TEMPLATE.md` | Plantilla de PR con PR hermano, trazabilidad, aislamiento de datos y revisión cruzada |
| `CONTRIBUTING.md` | Flujo de trabajo: rama corta, PR, revisión cruzada y *squash* |
| `CODE_OF_CONDUCT.md` | Código de conducta |
| `.github/workflows/gitleaks.yml` | Flujo reutilizable: busca credenciales en los commits nuevos |
| `.github/workflows/pr-title.yml` | Flujo reutilizable: valida el título del PR con commitlint |
| `.github/workflows/main-guard.yml` | Flujo reutilizable: avisa si un commit llega a `main` sin PR |

Las plantillas se heredan solas en los repositorios que no tienen las suyas. Los flujos reutilizables
hay que llamarlos desde cada repositorio, como en el ejemplo.

## Cómo llamar a los flujos

En `.github/workflows/ci.yml` de cada repositorio de producto:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  secrets:
    uses: Liga-Tracker/.github/.github/workflows/gitleaks.yml@main

  pr-title:
    if: github.event_name == 'pull_request'
    uses: Liga-Tracker/.github/.github/workflows/pr-title.yml@main

  main-guard:
    if: github.event_name == 'push'
    permissions:
      contents: read
      issues: write
      pull-requests: read
    uses: Liga-Tracker/.github/.github/workflows/main-guard.yml@main
```

Requisitos del repositorio que llama:

- **`pr-title`** necesita en la raíz `package.json` (con `packageManager` de pnpm y
  `@commitlint/cli`), `pnpm-lock.yaml`, `commitlint.config.mjs` y `.nvmrc`.
- **`main-guard`** crea un Issue: el repositorio debe tener los Issues activados.
- **Etiquetas:** los formularios usan `historia`, `habilitador`, `defecto` y `pregunta-de-negocio`.
  Un repositorio nuevo debe crearlas antes (`gh label clone Liga-Tracker/ligatracker`).

## Seguridad de los flujos

- Las acciones de terceros van fijadas por SHA de commit, con la versión en un comentario.
- Al llamar con `@main`, un cambio aquí afecta a todos los repositorios al instante. Los cambios a
  los flujos se revisan con la misma rigurosidad que el código. Si el equipo crece, conviene fijar
  los llamados a un SHA o a una etiqueta de versión.
- Los valores que vienen de un evento (título del PR, nombre del autor) se pasan por variables de
  entorno y nunca se interpolan dentro del script.
