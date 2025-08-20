# 🧠 Foro Hub API

Una API REST construida con **Spring Boot** que simula el backend de un foro educativo. Permite a usuarios autenticados crear, listar, actualizar y eliminar tópicos relacionados con cursos. Este proyecto forma parte del desafío práctico de Alura Latam para consolidar conocimientos en Java, Spring Security y arquitectura RESTful.

---

## 📊 Estado del proyecto y tecnologías

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Java](https://img.shields.io/badge/Java-17-blue?logo=java)
![Spring Boot](https://img.shields.io/badge/SpringBoot-3.0-green?logo=spring)
![JWT](https://img.shields.io/badge/JWT-authentication-orange)
![MySQL](https://img.shields.io/badge/MySQL-database-lightgrey?logo=mysql)
![Flyway](https://img.shields.io/badge/Flyway-migrations-red)
![REST API](https://img.shields.io/badge/RESTful-API-blueviolet)
![Alura Challenge](https://img.shields.io/badge/Alura-Challenge-yellow)

---

## 🏷️ Etiquetas del proyecto

- `spring-boot`
- `java`
- `rest-api`
- `jwt-authentication`
- `mysql`
- `flyway`
- `backend-development`
- `alura-challenge`
- `educational-forum`
- `jpa-hibernate`
- `security`
- `insomnia`
- `api-design`
- `clean-architecture`
- `dto-pattern`

---

## 📦 Estructura del proyecto

```plaintext
src/
├── main/
│   ├── java/com/alurachallenges/foro_hub/
│   │   ├── models/         # Entidades JPA (User, Topic)
│   │   ├── controllers/    # Controladores REST
│   │   ├── services/       # Lógica de negocio
│   │   ├── repositories/   # Interfaces JPA
│   │   ├── security/       # Configuración JWT y autenticación
│   │   └── dto/            # Data Transfer Objects
│   └── resources/
│       ├── application.properties
│       └── db/migration/   # Scripts Flyway
```

## 🔐 Autenticación
La API utiliza JWT para proteger los endpoints. Solo usuarios autenticados pueden crear, actualizar o eliminar tópicos.

## 🧪 Flujo de autenticación
Login POST /login
```bash
json
{
"username": "usuario@email.com",
"password": "123456"
}
```
Token JWT Se devuelve en el header como: Authorization: Bearer <token>
Acceso protegido Ejemplo: POST /topicos con el token en el header

## 📘 Endpoints principales
![img.png](img.png)

## 🛠️ Requisitos para correr el proyecto
- Java 17+
- MySQL corriendo en localhost
- Maven
- Insomnia o Postman para pruebas

## 🧪 Datos de prueba
```bash
sql
INSERT INTO usuarios (username, password)
VALUES ('d.albarracin@gmail.com', '$2a$12$r8eC/NAkM8HGIuxZjcyzluF6JC33N5yO.vm0OcHukloij5iQ4aOoa');

## 📄 Licencia
Este proyecto está bajo la Licencia MIT. Consulta el archivo LICENSE para más detalles.

## 🙌 Créditos
Desarrollado por Diego Albarracín como parte del Challenge Foro Hub de Alura Latam.
```