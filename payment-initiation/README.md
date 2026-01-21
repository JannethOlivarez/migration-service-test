# Payment Initiation – Payment Orders Microservice

Microservicio desarrollado como parte de una prueba técnica, implementado con **Spring Boot 3**, **Java 17**, enfoque **Contract-First con OpenAPI 3.0**, arquitectura **Hexagonal**, programación **reactiva con WebFlux**, persistencia con **R2DBC + PostgreSQL**, y buenas prácticas de calidad y testing.

---

## 🧱 Arquitectura

El proyecto sigue **Arquitectura Hexagonal (Ports & Adapters)**:

com.jolivarez.payment_orders
├── adapter
│ ├── in → Controllers (REST)
│ └── out → Persistencia (R2DBC)
├── application
│ └── service → Casos de uso
├── domain
│ └── model → Entidades de dominio puras
├── mapper → Conversión DTO ↔ Dominio
├── config → Configuración general
└── generated → Código generado por OpenAPI Generator


---

## 📄 Enfoque Contract-First

El contrato REST se define primero en:

/openapi/payment-orders.yaml



Luego se generan automáticamente:
- Interfaces de controladores
- DTOs
- Modelos
usando **openapi-generator-maven-plugin**.

Esto garantiza que el API cumple exactamente el contrato.

---

## 🚀 Tecnologías usadas

- Java 17
- Spring Boot 3.x
- Spring WebFlux (reactivo)
- OpenAPI 3.0 (contract-first)
- openapi-generator
- PostgreSQL
- R2DBC
- Testcontainers
- JUnit 5
- WebTestClient
- JaCoCo (cobertura)
- Checkstyle
- SpotBugs
- Micrometer + Actuator
- Docker

---

## 📌 Endpoints implementados

| Método | Endpoint | Descripción |
|-------|---------|--------------|
| POST | `/payment-initiation/payment-orders` | Crear orden de pago |
| GET | `/payment-initiation/payment-orders/{id}` | Obtener orden |
| GET | `/payment-initiation/payment-orders/{id}/status` | Obtener estado |

---

## ▶️ Cómo ejecutar el proyecto

### 1. Compilar
```bash
mvn clean compile
2. Ejecutar tests

mvn clean test
3. Ejecutar la aplicación

mvn spring-boot:run
La aplicación se levanta en:

arduino
Copiar código
http://localhost:8080
🧪 Pruebas
Las pruebas de integración usan:

WebTestClient

Testcontainers (PostgreSQL real en contenedor)

Ejecutar:


mvn test
📊 Cobertura de código (JaCoCo)
Generar reporte:


mvn clean verify
Abrir reporte en navegador:


target/site/jacoco/index.html
Objetivo mínimo:

✅ 80% cobertura de líneas

📦 OpenAPI (Contrato)
El contrato se encuentra en:


/openapi/payment-orders.yaml
Puedes visualizarlo con:

Swagger Editor

IntelliJ HTTP Client

Postman

🐳 Docker (opcional si tienes Dockerfile)
Construir imagen:


docker build -t payment-orders .
Ejecutar contenedor:


docker run -p 8080:8080 payment-orders
👩‍💻 Autora
Janneth Olivarez
Prueba técnica Backend Java / Spring Boot
2026

