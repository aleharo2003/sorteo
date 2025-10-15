# Sorteos Platform

Sistema de sorteos web escalable con autenticación segura, gestión de usuarios, administración de sorteos, y lógica de reputación.

## 🚀 Tecnologías utilizadas

- **Java 21**
- **Spring Boot 3.5.x**
- **Gradle (Kotlin DSL)**
- **PostgreSQL**
- **JWT** (Autenticación)
- **Lombok**
- **Spring Security**
- **Spring Data JPA**
- **OpenAPI (Swagger)**

## 📦 Características clave

- Registro seguro con validación de contraseña
- Ingreso con generación de JWT
- Roles y permisos con entidad propia
- Sistema de sorteos y promociones vinculadas
- Scoring de usuarios y sistema de reputación
- Módulo de reclamos y seguimiento

## 🧪 Requisitos para desarrollo

- Java 21
- PostgreSQL
- Gradle
- IDE recomendado: IntelliJ IDEA

## 📄 Cómo levantar el proyecto

```bash
# Crear archivo de configuración local (si se requiere)
cp .env.example .env

# Correr la aplicación
./gradlew bootRun
```

## 📖 Documentación de la API

Disponible en Swagger: `http://localhost:8080/swagger-ui.html`

## 📄 Archivos de configuración

### `.env.example`
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=sorteos_db
DB_USER=postgres
DB_PASSWORD=tu_password
JWT_SECRET=cambiarPorUnaClaveSegura
```

## 📄 Licencia

Este proyecto está licenciado bajo **MIT License**.
Ver el archivo [`LICENSE`](./LICENSE) para más detalles.

## 🧠 Autor

Alejandro Haro 
