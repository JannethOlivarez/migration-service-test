Promp completo de la generacion del contrato:

A continuación te muestro cómo lo desarrollaría paso a paso (como senior dev Java/WebFlux + “arquitecto junior”), desde el contrato OpenAPI (contract-first) hasta la implementación hexagonal, persistencia R2DBC Postgres, idempotencia, RFC7807, pruebas y calidad (JaCoCo/Checkstyle/SpotBugs).
(Me voy a apoyar en el WSDL y en tu Postman como guía funcional.)

0) Lectura rápida del WSDL → qué migramos
Operaciones SOAP

SubmitPaymentOrder

request: externalId, debtorIban, creditorIban, amount, currency, remittanceInfo?, requestedExecutionDate

response: paymentOrderId, status

GetPaymentOrderStatus

request: paymentOrderId

response: paymentOrderId, status, lastUpdate

Estados

El WSDL solo dice status: string. En REST alineado a BIAN, lo normal es normalizar estados del BQ PaymentOrder, por ejemplo:

RECEIVED, VALIDATED, INITIATED, PENDING, EXECUTED, REJECTED, CANCELLED
(para el ejercicio usaremos un subconjunto razonable y extensible).

1) Definir contrato REST (OpenAPI 3.0) alineado a BIAN SD Payment Initiation / BQ PaymentOrder
Decisiones de contrato (BIAN-ish + tu Postman)

Base: /payment-initiation

Recurso BQ: /payment-orders

Operaciones:

POST /payment-initiation/payment-orders (initiate)

GET /payment-initiation/payment-orders/{id} (retrieve)

GET /payment-initiation/payment-orders/{id}/status (retrieve status)

Reglas clave

Idempotencia para POST: header Idempotency-Key (recomendado) + opcional X-Request-Id para trazabilidad.

Errores RFC7807: application/problem+json

Validaciones fuertes: IBAN (pattern), amount > 0, currency ISO-4217, fecha >= hoy, etc.

openapi.yaml (ejemplo completo y usable)

Este archivo será la “fuente de verdad” para generar DTOs e interfaces.

openapi: 3.0.3
info:
  title: Payment Initiation - PaymentOrder (BIAN)
  version: 1.0.0
  description: REST API aligned to BIAN Service Domain Payment Initiation, Business Qualification PaymentOrder.
servers:
  - url: http://localhost:8080

paths:
  /payment-initiation/payment-orders:
    post:
      operationId: initiatePaymentOrder
      summary: Initiate a payment order (BQ: PaymentOrder)
      tags: [PaymentOrder]
      parameters:
        - in: header
          name: Idempotency-Key
          required: false
          schema:
            type: string
            maxLength: 80
          description: Ensures the same request is not processed twice.
        - in: header
          name: X-Request-Id
          required: false
          schema:
            type: string
            maxLength: 80
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PaymentOrderInitiationRequest'
      responses:
        "201":
          description: Created
          headers:
            Location:
              schema:
                type: string
              description: Resource location
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaymentOrder'
        "400":
          $ref: '#/components/responses/Problem'
        "409":
          $ref: '#/components/responses/Problem'
        "422":
          $ref: '#/components/responses/Problem'
        "500":
          $ref: '#/components/responses/Problem'

  /payment-initiation/payment-orders/{id}:
    get:
      operationId: retrievePaymentOrder
      summary: Retrieve a payment order (BQ: PaymentOrder)
      tags: [PaymentOrder]
      parameters:
        - in: path
          name: id
          required: true
          schema: { type: string, maxLength: 40 }
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaymentOrder'
        "404":
          $ref: '#/components/responses/Problem'
        "500":
          $ref: '#/components/responses/Problem'

  /payment-initiation/payment-orders/{id}/status:
    get:
      operationId: retrievePaymentOrderStatus
      summary: Retrieve payment order status
      tags: [PaymentOrder]
      parameters:
        - in: path
          name: id
          required: true
          schema: { type: string, maxLength: 40 }
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaymentOrderStatus'
        "404":
          $ref: '#/components/responses/Problem'
        "500":
          $ref: '#/components/responses/Problem'

components:
  responses:
    Problem:
      description: RFC7807 problem response
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/ProblemDetails'

  schemas:
    PaymentOrderInitiationRequest:
      type: object
      required:
        - externalReference
        - debtorAccount
        - creditorAccount
        - instructedAmount
        - requestedExecutionDate
      properties:
        externalReference:
          type: string
          maxLength: 70
          description: External correlation id (legacy externalId)
        debtorAccount:
          $ref: '#/components/schemas/AccountReference'
        creditorAccount:
          $ref: '#/components/schemas/AccountReference'
        instructedAmount:
          $ref: '#/components/schemas/Money'
        remittanceInformation:
          type: string
          maxLength: 140
          nullable: true
        requestedExecutionDate:
          type: string
          format: date

    PaymentOrder:
      type: object
      required:
        - id
        - externalReference
        - debtorAccount
        - creditorAccount
        - instructedAmount
        - requestedExecutionDate
        - status
        - createdAt
        - updatedAt
      properties:
        id:
          type: string
          description: Payment order id (e.g., PO-0001)
        externalReference:
          type: string
        debtorAccount:
          $ref: '#/components/schemas/AccountReference'
        creditorAccount:
          $ref: '#/components/schemas/AccountReference'
        instructedAmount:
          $ref: '#/components/schemas/Money'
        remittanceInformation:
          type: string
          nullable: true
        requestedExecutionDate:
          type: string
          format: date
        status:
          $ref: '#/components/schemas/PaymentOrderStatusEnum'
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time

    PaymentOrderStatus:
      type: object
      required: [id, status, lastUpdate]
      properties:
        id: { type: string }
        status: { $ref: '#/components/schemas/PaymentOrderStatusEnum' }
        lastUpdate: { type: string, format: date-time }

    PaymentOrderStatusEnum:
      type: string
      enum: [RECEIVED, VALIDATED, INITIATED, PENDING, EXECUTED, REJECTED]

    AccountReference:
      type: object
      required: [iban]
      properties:
        iban:
          type: string
          maxLength: 34
          pattern: "^[A-Z]{2}[0-9A-Z]{13,32}$"

    Money:
      type: object
      required: [amount, currency]
      properties:
        amount:
          type: number
          format: decimal
          exclusiveMinimum: 0
        currency:
          type: string
          minLength: 3
          maxLength: 3
          pattern: "^[A-Z]{3}$"

    ProblemDetails:
      type: object
      required: [type, title, status, detail, instance]
      properties:
        type: { type: string }
        title: { type: string }
        status: { type: integer }
        detail: { type: string }
        instance: { type: string }
        errors:
          type: array
          items:
            type: object
            properties:
              field: { type: string }
              message: { type: string }
              code: { type: string }

2) Crear proyecto (Spring Boot 3 + Java 17 + WebFlux + R2DBC)
Dependencias base (Maven)

spring-boot-starter-webflux

spring-boot-starter-validation

spring-boot-starter-actuator

spring-boot-starter-data-r2dbc

io.r2dbc:r2dbc-postgresql

org.flywaydb:flyway-core (opcional; para este ejercicio puedes usar SQL init)

Test:

spring-boot-starter-test + reactor-test

org.testcontainers:postgresql

org.testcontainers:junit-jupiter

org.testcontainers:r2dbc

Calidad:

JaCoCo

Checkstyle

SpotBugs (+ spotbugs-maven-plugin)

3) Contract-first real con openapi-generator
Regla

No escribimos DTOs ni firmas de controllers a mano.
Generamos:

Interfaces de API (controllers contract)

DTOs

(Opcional) modelos de error

Config del plugin (idea)

Generator: spring

Library: spring-boot

Reactive: true

interfaceOnly: true (genera interfaces)

useSpringController: true

useJakartaEe: true

performBeanValidation: true

Estructura recomendada

src/main/resources/openapi/openapi.yaml

Generated en target/generated-sources/openapi/...

Paquetes:

com.bank.paymentinitiation.api (interfaces)

com.bank.paymentinitiation.api.model (DTOs)

4) Arquitectura hexagonal (limpia y rápida)
Estructura de paquetes
com.bank.paymentinitiation
  ├─ domain
  │   ├─ model (PaymentOrder, Money, AccountRef, Status)
  │   ├─ rules (invariantes)
  │   └─ ports
  │       ├─ in  (InitiatePaymentOrderUseCase, RetrievePaymentOrderQuery, ...)
  │       └─ out (PaymentOrderRepositoryPort, IdempotencyStorePort, ClockPort)
  ├─ application
  │   ├─ service (PaymentOrderService)
  │   └─ mapper  (ApiDto <-> Domain)
  ├─ adapters
  │   ├─ in
  │   │   └─ webflux (PaymentOrderController implements generated interface)
  │   └─ out
  │       ├─ persistence (R2dbc repositories/DAOs + mappers)
  │       └─ idempotency (store key/hash/result)
  └─ config
      ├─ OpenApiConfig
      ├─ ErrorHandlingConfig (RFC7807)
      └─ ObservabilityConfig

¿Qué gana el banco con esto?

Dominio aislado (core) → migrar SOAP→REST sin ensuciar lógica.

Adaptadores reemplazables (hoy R2DBC, mañana Kafka/outbox, etc.)

Contract-first reduce fricción con consumidores.

5) Modelo de dominio e invariantes

Dominio (ejemplo de invariantes)

amount > 0

currency valida

executionDate >= hoy

debtor != creditor (opcional)

status transitions válidas (si aplicara)

Estados para este ejercicio:

al crear: RECEIVED → VALIDATED → INITIATED
(para simplificar podemos dejarlo en INITIATED tras validar.)

6) Persistencia reactiva con R2DBC + Postgres
Tablas mínimas

payment_orders

id (PK) ej: PO-0001 (puedes usar UUID y formatear)

external_reference

debtor_iban, creditor_iban

amount, currency

remittance_info

requested_execution_date

status

created_at, updated_at

idempotency_records

idempotency_key (PK)

request_hash

payment_order_id

created_at

Idempotencia (cómo lo implemento)

En POST:

Si viene Idempotency-Key:

Calcular requestHash (por ejemplo SHA-256 del body normalizado)

Buscar registro por key

Si existe:

Si hash difiere → 409 Conflict (misma key con payload distinto)

Si hash igual → devolver el mismo PaymentOrder asociado (200/201 según decidas; común: 201 repetible)

Si no existe:

Crear orden

Guardar idempotency record

Responder 201 Created

7) Controlador WebFlux implementando interfaces generadas
Regla contract-first

El controller implementa la interfaz generada por OpenAPI.

Controller: adapters.in.webflux.PaymentOrderController

No “@RestController” con mappings manuales (o mínimo), sino lo que exige el generator.

8) Manejo de errores RFC 7807 (application/problem+json)
Qué errores vamos a cubrir

400: JSON malformado / error de validación de request

422: violación de reglas de negocio (executionDate pasada, amount <= 0, etc.)

404: order no encontrada

409: idempotency conflict (key reutilizada con payload distinto)

500: inesperado

En WebFlux

Implementaría un ErrorWebExceptionHandler (o @ControllerAdvice reactivo) que:

Mapea excepciones del dominio/aplicación a ProblemDetails (según OpenAPI)

Setea Content-Type: application/problem+json

9) Observabilidad (Actuator + Micrometer)

management.endpoints.web.exposure.include=health,info,prometheus,metrics

Métricas custom:

payment_orders_initiated_total

latencia por endpoint

Logs correlacionados con X-Request-Id (si llega) o generar uno.

10) Pruebas
Unitarias (JUnit5)

Dominio: invariantes + status transitions

Application service: idempotency logic (mock ports out)

Integración (WebTestClient + Testcontainers Postgres)

Levantas Postgres container

Configuras R2DBC URL desde container

Tests:

POST crea orden → 201 + body esperado

GET /{id} devuelve orden

GET /{id}/status devuelve status y lastUpdate

POST con mismo Idempotency-Key + mismo body → devuelve misma orden

POST con mismo Idempotency-Key + body distinto → 409 problem+json

11) Calidad (JaCoCo ≥80%, Checkstyle, SpotBugs)
Gate típico en CI

mvn clean verify

falla si:

cobertura < 0.80 (líneas)

checkstyle violations

spotbugs high priority

12) Docker
Dockerfile (multi-stage)

Stage build con Maven + Java 17

Stage runtime con eclipse-temurin:17-jre

docker-compose

app + postgres

variables:

SPRING_R2DBC_URL=r2dbc:postgresql://postgres:5432/payments

SPRING_R2DBC_USERNAME

SPRING_R2DBC_PASSWORD

Plan de ejecución “paso a paso” (lo que haría en orden)

Crear repo + README con:

cómo correr local

cómo correr tests

cómo correr con docker-compose

Poner openapi.yaml (el de arriba) en src/main/resources/openapi/

Configurar openapi-generator en Maven y generar:

interfaces + DTOs (reactivo + validación Jakarta)

Montar esqueleto hexagonal (paquetes + módulos internos si quieres)

Implementar:

Domain model + invariantes

Application service (casos de uso)

Ports out: repo + idempotency

Implementar adaptador persistence R2DBC:

tablas + mappers

Implementar controller WebFlux:

implementa interfaz generada

mapea DTO ↔ domain

Implementar error handling RFC7807:

ProblemDetails consistente con OpenAPI

Actuator + micrometer

Tests:

unit + integración con Testcontainers

Añadir JaCoCo + Checkstyle + SpotBugs + thresholds

Dockerfile + compose

Validar con tu Postman collection

Bonus: mapeo directo WSDL → REST (para asegurar “no romper” consumidores)

externalId → externalReference

debtorIban → debtorAccount.iban

creditorIban → creditorAccount.iban

amount + currency → instructedAmount.amount + .currency

remittanceInfo → remittanceInformation

requestedExecutionDate → igual

paymentOrderId → id

status → enum normalizado (string controlado)