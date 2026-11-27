# 10. Lista de chequeo

Marca cada punto antes de una entrega. El enlace lleva a la guía.

## Requisitos

- [ ] Los controles de seguridad están escritos como RNF con criterio verificable ([01](01-requisitos-de-seguridad.md))

## Autenticación y sesiones ([02](02-autenticacion.md))

- [ ] Contraseñas con hash Argon2id o bcrypt
- [ ] Longitud mínima según la política escogida y lista de claves comunes
- [ ] Mensaje genérico en el inicio de sesión
- [ ] Bloqueo o espera tras intentos fallidos, y registro de intentos
- [ ] Desafío anti-bots tras varios fallos
- [ ] Cookie de sesión `HttpOnly`, `Secure`, `SameSite`
- [ ] Cierre por inactividad con aviso
- [ ] MFA obligatorio para cuentas de administración

## Autorización y datos ([03](03-autorizacion-y-datos.md))

- [ ] Permisos validados en el backend en cada endpoint
- [ ] Prueba de acceso a recursos ajenos (IDOR) por rol
- [ ] Sin SQL armado con datos del usuario
- [ ] Sin secretos ni datos personales en los registros

## Cadena de suministro ([04](04-cadena-de-suministro.md))

- [ ] Versiones exactas y lockfile versionado
- [ ] Espera mínima de 7 días en uv, pnpm y Dependabot
- [ ] Acciones de GitHub fijadas por SHA
- [ ] Auditoría de CVE en el CI

## CI ([05](05-ci-de-seguridad.md))

- [ ] Semgrep, gitleaks y Trivy en cada pull request, obligatorios en la rama protegida
- [ ] Cada excepción tiene su motivo escrito

## Contenedores ([06](06-contenedores.md))

- [ ] Imágenes sin root, con `.dockerignore` y parches del sistema
- [ ] Compose sin capacidades, `no-new-privileges`, con topes de recursos
- [ ] Base de datos sin puerto público

## Proxy y cabeceras ([07](07-proxy-y-cabeceras.md))

- [ ] `Host` validado y `Upgrade` solo para WebSocket
- [ ] CSP, HSTS, `nosniff`, `Referrer-Policy` y `frame-ancestors`

## Pruebas dinámicas ([08](08-pruebas-dinamicas-zap.md))

- [ ] ZAP baseline en el CI
- [ ] ZAP full contra preproducción antes de la entrega, con informe

## Secretos ([09](09-secretos-y-correo.md))

- [ ] `.env` fuera de git y `.env.example` con valores ficticios
- [ ] Correo de desarrollo a un capturador, no a buzones reales
