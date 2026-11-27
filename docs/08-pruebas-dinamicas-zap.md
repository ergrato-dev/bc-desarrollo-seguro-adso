# 08. Pruebas dinámicas con ZAP

El análisis estático no ve la aplicación corriendo. ZAP (OWASP) la ataca desde afuera.

## Dos niveles

| Escaneo | Cuándo | Contra qué |
| --- | --- | --- |
| **Baseline** (pasivo) | En cada pull request, dentro del job E2E | La app levantada para las pruebas E2E |
| **Full** (activo) | Antes de cada entrega o cada semestre | Un ambiente de preproducción, **nunca producción** |

El baseline solo observa respuestas: cabeceras, cookies, divulgación de información. El full envía
ataques reales (inyección, XSS); por eso va contra un ambiente desechable y con autorización
escrita del responsable.

## Reglas

- Imagen oficial con versión exacta.
- Un archivo de reglas versionado decide qué alerta falla el CI (`FAIL`), cuál solo avisa (`WARN`)
  y cuál se ignora (`IGNORE`), cada una con su motivo.
- El informe HTML se guarda como artefacto del CI y se adjunta a la evidencia de la entrega.

## Cómo comprobarlo

El job falla si aparece una alerta `FAIL`; el informe del escaneo full queda fechado y firmado por
quien lo hizo.
