# EcoMove PBL6

Proyecto EcoMove preparado para despliegue con Docker Compose.

Archivos importantes:

- `docker-compose.yml`: despliegue cloud seguro por defecto.
- `.env.example`: plantilla de variables de entorno. Copiar como `.env` en la VM.
- `README_CLOUD.md`: pasos de despliegue en Google Cloud VM.
- `web/`: aplicación web Spring Boot.
- `sycd/`: sistema concurrente/distribuido con RabbitMQ TLS, ACK manual y DLX/DLQ.
- `rabbitmq/`: configuración TLS y certificados locales del broker.
- `data/` y `sql/`: datos y scripts de apoyo.
