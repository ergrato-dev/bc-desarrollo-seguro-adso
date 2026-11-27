# 01. Requisitos de seguridad

## Qué hacer

- Escoge un nivel de **OWASP ASVS 5.0** para el proyecto. Para una aplicación web con usuarios y
  datos personales, el nivel 1 completo y los controles del nivel 2 sobre autenticación, sesiones
  y control de acceso son una meta realista en un proyecto formativo.
- Escribe cada control como requisito no funcional (RNF) con un criterio verificable:
  «la sesión se cierra tras 15 minutos sin actividad» se puede probar; «la app es segura», no.
- Enlaza cada RNF con la prueba que lo demuestra (unitaria, E2E o un paso del CI).
- Cuando el código contradiga el requisito, actualiza el requisito en el mismo cambio.

## Por qué

Un control que no está escrito no se revisa, no se prueba y se pierde en la siguiente refactorización.
ASVS da un vocabulario común y un nivel de exigencia que un evaluador externo reconoce.

## Plantilla de RNF

| Campo | Contenido |
| --- | --- |
| Identificador | RNF-0XX |
| Control | Qué se exige, en una frase |
| Referencia | Sección de ASVS, CWE o NIST |
| Criterio de aceptación | Cómo se comprueba, con números |
| Evidencia | Prueba automática, paso del CI o informe |

## Cómo comprobarlo

Cada RNF de seguridad tiene al menos una evidencia automática o un informe fechado.
