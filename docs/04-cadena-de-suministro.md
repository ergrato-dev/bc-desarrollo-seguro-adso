# 04. Cadena de suministro

Un paquete comprometido suele publicarse y retirarse en pocos días. Esperar una semana antes de
adoptar una versión nueva evita la mayoría de esos ataques.

## Dependencias

- Versiones **exactas** y lockfile versionado (`uv.lock`, `pnpm-lock.yaml`).
- Nunca `latest` ni rangos amplios.
- Espera mínima de 7 días:
  - **uv** (≥0.9.17), en `pyproject.toml`:

    ```toml
    [tool.uv]
    exclude-newer = "7 days"
    ```

  - **pnpm** (≥10.16), en `pnpm-workspace.yaml` o la configuración global:

    ```yaml
    minimumReleaseAge: 10080  # minutos
    ```

  - **Dependabot**: `cooldown: default-days: 7`.
- Auditoría de CVE en el CI (`pip-audit`, `pnpm audit`). Un aviso se atiende actualizando, no
  silenciando.

## GitHub Actions

- Fija cada acción por **SHA completo**, con la versión en comentario:

  ```yaml
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
  ```

  Una etiqueta (`@v4`) se puede mover a código malicioso; un SHA no.
- `permissions:` mínimos en cada workflow (`contents: read` por defecto).
- `persist-credentials: false` en el checkout si el job no necesita hacer push.

## Imágenes de contenedor

Etiqueta exacta (`python:3.12.x-slim`, `node:24.x-slim`), nunca `latest`.

## Cómo comprobarlo

Semgrep con las reglas de GitHub Actions y de cadena de suministro (ver [05](05-ci-de-seguridad.md))
señala acciones sin SHA y gestores sin espera mínima.
