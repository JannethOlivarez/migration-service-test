# Migración WSDL → OpenAPI (Payment Initiation)

## Descripción general
Este repositorio contiene artefactos y proyectos creados durante el proceso de **migración de un contrato WSDL (SOAP)** hacia **OpenAPI (REST)**.  
El objetivo es comparar un enfoque **base (paridad con WSDL)** frente a un enfoque **enriquecido con validaciones y buenas prácticas modernas**.

## Contexto y decisiones en el proceso de migración (etapa inicial)
1) Se decidió **no reemplazar inmediatamente** el comportamiento del WSDL, sino crear **dos variantes de proyecto**:
- **Base**: paridad funcional con el WSDL.
- **Extendida**: incorporación gradual de validaciones y buenas prácticas.

2. Separación de responsabilidades
La migración se planteó separando claramente:
- **Contrato** (OpenAPI)
- **Validaciones de dominio**
- **Infraestructura y arquitectura**

3. Validaciones fuera del WSDL

4. Resultado de la etapa inicial
La etapa inicial de migración produjo:
- Un **contrato OpenAPI base**, fiel al WSDL.
- Un **contrato OpenAPI extendido**, preparado para banca moderna.
- Un marco claro para evolucionar servicios SOAP sin romper consumidores.

## Sección para indicar el uso de la IA que incluya prompts
Promps usados:
Generación de open OpenAPI (Archivo promps 1.-)
Validación con contrato con respecto wsdl original (Archivo promps 2.-)
Generacion de proyecto con ID windsurf

---

## Estructura del repositorio
promps/ → Entradas y definiciones usadas en el análisis
salidas/ → Contratos y resultados generados
validaciones/ → Reglas y criterios identificados
payment-initiation/
payment-initiation-base/


---

## Proyecto: `payment-initiation`
Proyecto generado para la migración del contrato WSDL a OpenAPI **con validaciones adicionales**, obtenidas a partir de análisis asistido por inteligencia artificial y estándares bancarios.

## Ejecucion docker
cd payment-initiation
docker compose up --build
 

### Validaciones implementadas
Incluye validaciones que **NO existen en el WSDL original**:

- Validaciones semánticas de datos (calidad de datos)
- Estados controlados mediante enum (gobierno de estados)
- Campos de auditoría (`createdAt`, `updatedAt`)
- Idempotencia (evitar duplicados)
- Manejo de errores estándar (RFC 7807)
- Uso de URLs REST orientadas a recursos
- Semántica correcta de códigos HTTP
- Headers técnicos (resiliencia)
- Observabilidad
- Arquitectura hexagonal (mantenibilidad)

---

## Validación IBAN (ISO 13616)
En este proyecto se aplica validación de IBAN según el estándar:

**ISO 13616 – International Bank Account Number**

- Longitud máxima: **34 caracteres**
- Estructura general:
CC KK BBBB CCCC CCCC CCCC CCCC



Donde:
- `CC`: código de país (ISO 3166-1 alpha-2)
- `KK`: dígitos de control
- Resto: identificador bancario nacional (BBAN)

⚠️ Debido a esta validación, algunos datos de prueba **fallarán** si no cumplen el formato IBAN.

### Ejemplo de request (puede fallar por validación IBAN)
```json
{
"externalReference": "EXT-1",
"debtorAccount": { "iban": "EC12BANK00000000001" },
"creditorAccount": { "iban": "EC12BANK00000000002" },
"instructedAmount": { "amount": 150.75, "currency": "USD" },
"remittanceInformation": "Factura 001-123",
"requestedExecutionDate": "2025-10-31"
}
```
---
## Proyecto: payment-initiation-base
Proyecto base de migración WSDL → OpenAPI sin agregar lógica de validación adicional.
Su objetivo es mantener paridad funcional con el WSDL, aceptando los datos tal como vienen.

## Ejecucion docker
cd payment-initiation
docker compose up --build

Características
No aplica validaciones semánticas

No valida IBAN según ISO 13616

Mantiene comportamiento más cercano al servicio SOAP original

Ejemplo de request aceptado
```json
{
  "externalReference": "EXT-8",
  "debtorAccount": { "iban": "EC12DEBTOR" },
  "creditorAccount": { "iban": "EC98CREDITOR" },
  "instructedAmount": { "amount": 150.75, "currency": "USD" },
  "requestedExecutionDate": "2025-10-31"
}
```

## Resumen

| Aspecto                    | payment-initiation | payment-initiation-base |
| -------------------------- | ------------------ | ----------------------- |
| Validaciones de datos      | ✅ Sí               | ✅ Sí                    |
| Validación IBAN ISO 13616  | ✅ Sí               | ❌ No                    |
| Estados controlados (enum) | ✅ Sí               | ✅ Sí                    |
| Idempotencia               | ✅ Sí               | ✅ Sí                    |
| RFC 7807                   | ✅ Sí               | ✅ Sí                     |
| Observabilidad             | ✅ Sí               | ✅ Sí                     |
| Arquitectura hexagonal     | ✅ Sí               | ✅ Sí                     |


## Conclusión
payment-initiation-base representa la migración mínima necesaria desde WSDL a OpenAPI.

payment-initiation representa una evolución hacia una API REST moderna, con controles, validaciones y prácticas recomendadas para entornos bancarios.


