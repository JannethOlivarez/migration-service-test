Excelente pregunta.
Esta es la pregunta clave de una migración SOAP → REST bien hecha, y es justo donde se evalúa criterio senior/arquitecto.

Voy a responderte con precisión quirúrgica:
👉 qué NO está en el WSDL
👉 qué se agregó
👉 por qué se agregó
👉 si es obligatorio o decisión de diseño

📌 Qué cosas NO existen en el WSDL y se agregaron en el diseño REST

Voy por capas, de afuera hacia adentro.

1️⃣ Validaciones semánticas (NO están en el WSDL)
En el WSDL
<xsd:element name="debtorIban" type="xsd:string"/>
<xsd:element name="amount" type="xsd:decimal"/>
<xsd:element name="requestedExecutionDate" type="xsd:date"/>


➡️ Cero restricciones reales
SOAP acepta cualquier cosa mientras sea string o decimal.

En REST se agregó

amount > 0

currency ISO-4217

requestedExecutionDate >= hoy

account identifier no vacío

debtor != creditor

📌 Esto NO viene del WSDL
📌 Es validación de dominio, no de transporte

👉 Motivo
Fail-fast, evitar que basura llegue al core bancario.

2️⃣ Estados normalizados (el WSDL solo dice string)
En el WSDL
<xsd:element name="status" type="xsd:string"/>


No dice:

cuáles son

cuándo cambian

qué significan

En REST se agregó
PaymentOrderStatusEnum:
  enum:
    - RECEIVED
    - VALIDATED
    - INITIATED
    - PENDING
    - EXECUTED
    - REJECTED


📌 Esto NO está en el WSDL
📌 Es alineación a BIAN PaymentOrder lifecycle

👉 Motivo

Contrato explícito

Evitar “magic strings”

Gobierno de estados (fundamental en banca)

3️⃣ Identificadores y timestamps (NO están en el WSDL)
En el WSDL
<paymentOrderId/>
<status/>


❌ No existe:

createdAt

updatedAt

lastUpdate como campo consistente

correlación temporal

En REST se agregó
createdAt: date-time
updatedAt: date-time
lastUpdate: date-time


📌 No existe en el WSDL
📌 Es estándar REST / observabilidad

👉 Motivo

Auditoría

Trazabilidad

Cumplimiento regulatorio

4️⃣ Idempotencia (CRÍTICO – NO existe en SOAP)
En el WSDL

❌ Nada sobre idempotencia
❌ Si llamas dos veces → dos órdenes

En REST se agregó

Header Idempotency-Key

Hash del request

Tabla idempotency_records

Lógica de:

replay → misma respuesta

payload distinto → 409

📌 No existe en el WSDL
📌 Es imprescindible en REST financiero

👉 Motivo

Reintentos

Timeouts

Evitar pagos duplicados

💡 Esto solo ya justifica toda la migración.

5️⃣ Manejo de errores estándar (RFC 7807)
En el WSDL

SOAP Fault genérico:

<soap:Fault>
  <faultcode>...</faultcode>
  <faultstring>...</faultstring>
</soap:Fault>


❌ No tipado
❌ No estandarizado
❌ Poco usable por frontends modernos

En REST se agregó
Content-Type: application/problem+json

{
  "type": "about:blank",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "requestedExecutionDate must be in the future",
  "instance": "/payment-initiation/payment-orders"
}


📌 No existe en el WSDL
📌 Es best practice REST moderna

6️⃣ Recursos REST y URLs (SOAP no los tiene)
En el WSDL
<operation name="SubmitPaymentOrder"/>
<operation name="GetPaymentOrderStatus"/>


➡️ RPC-style

En REST se agregó
POST /payment-initiation/payment-orders
GET  /payment-initiation/payment-orders/{id}
GET  /payment-initiation/payment-orders/{id}/status


📌 El concepto de recurso NO existe en SOAP

👉 Motivo

BIAN = resource-oriented

REST = estado representado como recurso

7️⃣ HTTP semantics (SOAP no las usa)

SOAP:

Siempre 200 OK (incluso con errores)

Semántica escondida en el body

REST agregó:

201 Created

400 Bad Request

404 Not Found

409 Conflict

422 Unprocessable Entity

📌 No existe en el WSDL

👉 Motivo

Clientes modernos

Observabilidad

Correcto uso de HTTP

8️⃣ Headers técnicos (NO están en el WSDL)

Agregados:

Idempotency-Key

X-Request-Id

Location

📌 SOAP no maneja headers de esta forma semántica.

9️⃣ Observabilidad (inexistente en el WSDL)

Agregado:

Actuator

Métricas

Health checks

Correlation IDs

📌 SOAP legado no contempla observabilidad nativa

🔟 Arquitectura (SOAP no define esto)

WSDL:

No dice nada de arquitectura

Mezcla transporte + lógica

REST moderno agregó:

Hexagonal

Domain-first

Ports & adapters

Separación clara

📌 Esto es decisión de ingeniería, no de contrato.

🧠 Resumen ejecutivo (tabla)
Agregado	¿Está en WSDL?	¿Por qué se agregó?
Validaciones	❌	Calidad de datos
Estados enum	❌	BIAN / gobierno
createdAt / updatedAt	❌	Auditoría
Idempotencia	❌	Evitar duplicados
RFC 7807	❌	Errores estándar
URLs REST	❌	Resource orientation
HTTP status codes	❌	Semántica correcta
Headers técnicos	❌	Resiliencia
Observabilidad	❌	Operación
Arquitectura hexagonal	❌	Mantenibilidad
🎯 Conclusión clara (respuesta que convence en entrevista)

“El WSDL define solo el contrato técnico mínimo.
La migración a REST alineada a BIAN requiere enriquecer el modelo con validaciones, estados, semántica HTTP, idempotencia, observabilidad y reglas de dominio que nunca estuvieron en SOAP, pero son obligatorias en banca moderna.”

Si quieres, en el siguiente mensaje puedo:

Marcar qué agregados son obligatorios vs opcionales

O ayudarte a justificar cada uno frente a un comité de arquitectura (muy típico en banca).