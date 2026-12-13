# TerraBrix - Docker Compose Architecture

Arquitectura contenerizada para TerraBrix (Spring Boot Java 21 + React SPA + PostgreSQL) desplegada con Docker y Docker Compose.

## Estructura
- `docker-compose.yml`: Orquestacion de servicios (`backend` y `frontend`), red aislada y enlace con PostgreSQL del host.
- `backend/Dockerfile`: Imagen `eclipse-temurin:21-jre-alpine` con limites de memoria JVM (`-Xms128m -Xmx384m`).
- `nginx/default.conf`: Servidor web `nginx:alpine` configurado para enrutamiento SPA (`try_files`).
- `.env.example`: Plantilla de variables de entorno sin credenciales sensibles.

## Despliegue
1. Colocar `api-0.0.1-SNAPSHOT.jar` dentro de `backend/` y el build `dist/` del frontend.
2. Copiar variables: `cp .env.example .env` y configurar credenciales.
3. Levantar servicios: `docker compose up -d --build`
4. Verificar estado: `docker compose ps`
