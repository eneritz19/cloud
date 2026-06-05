# EcoMove - Despliegue en Google Cloud VM

Este repositorio está preparado para desplegar EcoMove en una máquina virtual de Google Cloud usando Docker Compose.

## 1. Requisitos en la VM

La VM debe tener instalado:

```bash
docker --version
docker compose version
```

Si no está instalado, instalar Docker y Docker Compose antes de continuar.

## 2. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
cd NOMBRE_DEL_REPOSITORIO
```

## 3. Crear el archivo `.env`

El archivo `.env` real no se sube a GitHub. Se crea en la VM a partir del ejemplo:

```bash
cp .env.example .env
nano .env
```

Cambiar todos los valores `CAMBIAR_...` por contraseñas fuertes.

## 4. Arrancar EcoMove

```bash
docker compose up -d --build
```

Comprobar estado:

```bash
docker compose ps
```

## 5. Puertos que se deben abrir en Google Cloud Firewall

Abrir únicamente estos puertos TCP para poder acceder desde fuera:

- `8083` → Web EcoMove
- `3000` → Grafana
- `8081` → Matomo

No abrir públicamente estos puertos:

- `3306` → MariaDB
- `5671` → RabbitMQ AMQPS/TLS
- `15672` → RabbitMQ Management

RabbitMQ, MariaDB, SYCD y Matomo DB funcionan dentro de la red interna de Docker.

## 6. URLs de acceso

Sustituir `IP_VM` por la IP externa de la VM:

- Web: `http://IP_VM:8083`
- Grafana: `http://IP_VM:3000`
- Matomo: `http://IP_VM:8081`

## 7. Comprobaciones rápidas

Comprobar la API de SYCD:

```bash
curl http://localhost:8083/api/sycd/status
curl http://localhost:8083/api/sycd/metrics
```

Debe aparecer `"ok":true`.

Comprobar colas y DLQ de RabbitMQ desde dentro de la VM:

```bash
docker exec -it ecomove-rabbitmq rabbitmqctl list_queues name consumers messages_ready messages_unacknowledged
```

Lo normal es que las colas principales tengan consumidores y que `messages_ready` y `messages_unacknowledged` estén a `0`.

## 8. Credenciales de demo de EcoMove

Después de arrancar, los usuarios de demo deberían poder acceder con:

- `jonu / EcoMove2026!`
- `anez / EcoMove2026!`
- `inaki / EcoMove2026!`

Si hiciera falta resetear las contraseñas de demo:

```bash
cat sql/reset_demo_passwords_strong.sql | docker exec -i ecomove-db mariadb -u "$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"
```

## 9. Seguridad aplicada

El despliegue mantiene:

- Contraseñas de servicios fuera del código mediante `.env`.
- Contraseñas de usuarios con PBKDF2-SHA256 + salt.
- RabbitMQ por AMQPS/TLS en el puerto interno `5671`.
- ACK manual en workers SYCD.
- DLX/DLQ para mensajes fallidos.
- MariaDB, RabbitMQ y SYCD no expuestos públicamente.
- Web, Grafana y Matomo como únicos servicios publicados.

## 10. Nota sobre volúmenes

Si se cambian usuarios/contraseñas de MariaDB o RabbitMQ después del primer arranque, puede ser necesario recrear los volúmenes correspondientes. Cuidado: borrar el volumen de MariaDB elimina datos.
