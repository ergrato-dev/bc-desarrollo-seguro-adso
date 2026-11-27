# 09. Secretos y correo

## Secretos

- Los secretos van en `.env`, que **no** se versiona. Versiona `.env.example` con valores ficticios.
- En el CI, los secretos van en los *secrets* del repositorio, nunca en el YAML.
- Un secreto que llegó a git se revoca y se rota; borrarlo no basta.
- Llaves de firma (JWT) distintas por ambiente.

## Correo en desarrollo

- Durante el desarrollo, envía a un capturador SMTP (por ejemplo Mailpit) que **no entrega** los
  mensajes y los muestra en una interfaz web protegida con clave. Así nadie recibe correos de
  prueba y no hace falta una cuenta real.
- Cliente SMTP: SSL implícito solo en el puerto 465; en otro puerto, conexión plana y `STARTTLS` e
  inicio de sesión solo si hay clave.
- La interfaz no promete «te enviamos un correo» si el envío real no existe.

## Cómo comprobarlo

gitleaks en el CI ([05](05-ci-de-seguridad.md)) y una prueba que verifique el modo SMTP según el puerto.
