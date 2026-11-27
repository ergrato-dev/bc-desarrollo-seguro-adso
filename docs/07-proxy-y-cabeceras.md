# 07. Proxy y cabeceras HTTP

## nginx frente al backend

- No reenvíes el `Host` que manda el cliente sin validarlo: un `Host` falso puede envenenar enlaces
  de recuperación de contraseña o cachés. Usa `$server_name` o una lista permitida con `map`:

  ```nginx
  map $http_host $host_valido {
      default     localhost;
      "~^(?<dominio>[a-z0-9-]+\.ejemplo\.edu)$" $dominio;
  }
  proxy_set_header Host $host_valido;
  ```

- Pasa `Upgrade` solo para WebSocket (evita *h2c smuggling*):

  ```nginx
  map $http_upgrade $upgrade_ws {
      default   "";
      websocket websocket;
  }
  proxy_set_header Upgrade $upgrade_ws;
  ```

- Un `Host` desconocido en un vhost por defecto responde `return 444;`.

## Cabeceras de respuesta (OWASP Secure Headers)

| Cabecera | Valor sugerido |
| --- | --- |
| `Content-Security-Policy` | `default-src 'self'` y solo los orígenes que la app usa |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | desactiva cámara, micrófono y geolocalización si no se usan |
| `X-Frame-Options` / `frame-ancestors` | `DENY` / `'none'` |

Oculta la versión del servidor (`server_tokens off;`).

## Cómo comprobarlo

ZAP baseline ([08](08-pruebas-dinamicas-zap.md)) reporta las cabeceras ausentes.
