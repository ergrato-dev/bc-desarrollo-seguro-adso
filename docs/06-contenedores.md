# 06. Contenedores (CIS Docker Benchmark)

- Usuario sin privilegios en el Dockerfile (`USER 10001`); nunca correr como root.
- `.dockerignore` junto a todo `COPY . .` (fuera `.env`, `.git`, `node_modules`).
- Parches del sistema base en la imagen (`apt-get upgrade -y`) y limpieza de listas.
- En Compose:

  ```yaml
  cap_drop: [ALL]
  security_opt: [no-new-privileges:true]
  read_only: true        # frontend estático
  mem_limit: 512m
  pids_limit: 200
  ```

- Base de datos publicada solo en `127.0.0.1` en desarrollo, y en ningún puerto en producción.
- En producción `ports: !reset []` (Compose fusiona listas: `ports: []` no quita puertos).

## Cómo comprobarlo

Trivy en el CI y `docker inspect` del contenedor en ejecución (`User`, `CapDrop`, `ReadonlyRootfs`).
