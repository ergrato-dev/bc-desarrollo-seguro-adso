# Desarrollo seguro para proyectos formativos ADSO

Recomendaciones prácticas de seguridad para los proyectos de software que construyen los aprendices
del programa Análisis y Desarrollo de Software (ADSO). Cada recomendación sale de un estándar de
industria y se aplicó primero en proyectos reales con el mismo stack que se usa en formación
(Python + FastAPI, React + Vite, PostgreSQL, Docker y GitHub Actions).

No es un curso por semanas: es una guía de consulta y una lista de chequeo para revisar un proyecto
antes de cada entrega.

## Cómo usarla

1. Lee la [lista de chequeo](docs/10-lista-de-chequeo.md) y marca qué cumple hoy tu proyecto.
2. Para cada punto que falte, abre la guía del tema: dice qué hacer, por qué y cómo comprobarlo.
3. Escribe los controles como requisitos no funcionales de tu proyecto **antes** del código.
4. Copia las [plantillas](plantillas/) que necesites y ajústalas a tu repo.

## Temas

| # | Tema | Estándar de referencia |
| --- | --- | --- |
| 01 | [Requisitos de seguridad](docs/01-requisitos-de-seguridad.md) | OWASP ASVS 5.0 |
| 02 | [Autenticación, sesiones y MFA](docs/02-autenticacion.md) | NIST SP 800-63B, OWASP ASVS V6-V7, RFC 6238 |
| 03 | [Autorización y datos](docs/03-autorizacion-y-datos.md) | OWASP Top 10 2025 (A01, A05), CWE-89, CWE-532 |
| 04 | [Cadena de suministro](docs/04-cadena-de-suministro.md) | OpenSSF Scorecard, SLSA |
| 05 | [Seguridad en CI](docs/05-ci-de-seguridad.md) | OWASP DevSecOps Guideline |
| 06 | [Contenedores](docs/06-contenedores.md) | CIS Docker Benchmark |
| 07 | [Proxy y cabeceras HTTP](docs/07-proxy-y-cabeceras.md) | OWASP Secure Headers Project |
| 08 | [Pruebas dinámicas con ZAP](docs/08-pruebas-dinamicas-zap.md) | OWASP WSTG, ZAP |
| 09 | [Secretos y correo](docs/09-secretos-y-correo.md) | OWASP Secrets Management Cheat Sheet |
| 10 | [Lista de chequeo](docs/10-lista-de-chequeo.md) | Todas las anteriores |

## Reglas que atraviesan todo

- **Documentación primero.** Un control de seguridad es un requisito: se escribe, se prueba y se
  demuestra, igual que una funcionalidad.
- **Nada se silencia sin motivo escrito.** Una excepción a una herramienta lleva una línea que
  explique por qué es seguro, junto al código que exceptúa.
- **Versiones exactas y con al menos 7 días publicadas.** Nunca `latest`.
- **Datos ficticios.** Ningún proyecto formativo usa datos reales de personas, ni en pruebas ni en
  demos.

## Licencia

[MIT](LICENSE).
