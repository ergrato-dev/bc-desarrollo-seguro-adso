# 05. Seguridad en CI

Tres herramientas libres cubren lo básico en cada pull request:

| Herramienta | Qué busca |
| --- | --- |
| Semgrep | Código inseguro (SAST): SQL armado a mano, cabeceras peligrosas, acciones sin SHA |
| gitleaks | Secretos en el código y en **todo el historial** de git |
| Trivy | Vulnerabilidades HIGH/CRITICAL con arreglo disponible en las imágenes Docker |

La plantilla está en [`plantillas/seguridad.yml`](../plantillas/seguridad.yml): un job que se
agrega al `ci.yml` existente.

## Reglas

- El job es **obligatorio** en la protección de rama.
- Corre las herramientas desde su imagen oficial con versión exacta.
- Una excepción va en la línea anterior al código, con motivo:

  ```python
  # nosemgrep: avoid-sqlalchemy-text -- nombres fijos, valores por parámetros
  db.execute(text(f"SELECT count(*) FROM {TABLA_FIJA} WHERE id = :id"), {"id": x})
  ```

- gitleaks: los datos ficticios de pruebas se excluyen por ruta en `.gitleaks.toml`
  ([plantilla](../plantillas/.gitleaks.toml)), nunca desactivando reglas.
- Trivy: si la imagen base trae paquetes con arreglo, actualiza el sistema en el Dockerfile
  (`apt-get upgrade` / `apk upgrade`) o sube la etiqueta de la imagen.

## Si gitleaks encuentra un secreto real

Hacer un commit que lo borre no basta: queda en el historial. **Revoca y rota** la credencial
primero; después limpia el historial si hace falta.
