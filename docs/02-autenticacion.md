# 02. Autenticación, sesiones y MFA

## Contraseñas (NIST SP 800-63B)

- Longitud mínima de **15 caracteres** si la contraseña es el único factor; 8 si hay MFA. Acepta
  al menos 64 caracteres, espacios y Unicode.
- Compara contra una lista de contraseñas comprometidas o demasiado comunes.
- NIST no recomienda reglas de composición ni vencimiento periódico; si tu organización las exige,
  cúmplelas y documenta la fuente.
- Guarda solo el hash con **Argon2id** (o bcrypt con costo ≥12). Nunca cifrado reversible.

## Intentos fallidos

- Mensaje genérico: «usuario o contraseña incorrectos», sin decir cuál falló.
- Limita intentos por cuenta y por IP (por ejemplo, bloqueo temporal tras 5 fallos).
- Tras varios fallos, pide un desafío anti-bots. Un *proof-of-work* propio (el navegador resuelve
  un cálculo corto) evita enviar datos de los usuarios a terceros.
- Registra cada intento (fecha, usuario, IP, resultado) sin guardar la contraseña.

## Sesiones

- Token en cookie `HttpOnly`, `Secure` y `SameSite=Lax` o `Strict`; nunca en `localStorage`.
- Cierre por inactividad con aviso previo. En formularios largos, guarda un borrador local antes de
  cerrar para no perder el trabajo.
- Renueva el identificador de sesión al iniciar sesión y al cambiar privilegios.
- Sesión única por usuario cuando el riesgo lo justifique: un inicio nuevo invalida el anterior.
- El cierre de sesión invalida el token también en el servidor.

## MFA con TOTP (RFC 6238)

- Obligatorio para cuentas con privilegios (administración); opcional para el resto.
- Enrolamiento con código QR y confirmación con un primer código válido.
- Entre la contraseña y el código, una credencial temporal de vida corta (por ejemplo 5 minutos)
  que solo sirve para completar el segundo factor.
- Códigos de recuperación de un solo uso, guardados con hash.
- Un administrador puede reiniciar el MFA de otra cuenta, y queda registrado.
- Tolera un paso de reloj (±30 s) y rechaza reutilizar el mismo código.

## Cómo comprobarlo

Pruebas automáticas para: clave corta rechazada, mensaje genérico, bloqueo al quinto fallo, cookie
con los tres atributos, expiración por inactividad y código TOTP reutilizado rechazado.
