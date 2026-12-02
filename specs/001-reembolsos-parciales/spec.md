# Feature Specification: Reembolsos parciales

**Feature Branch**: `001-reembolsos-parciales`

**Created**: 2026-12-02

**Status**: Draft

**Input**: User description: "reembolsos parciales. Los reembolsos parciales deben poder reembolsar una parte del monto total, solo hasta el monto total de la compra"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Solicitar un reembolso parcial (Priority: P1)

Un comercio solicita reembolsar una parte del monto de una compra aprobada y recibe el monto
exacto solicitado cuando está dentro del saldo disponible para reembolsos.

**Why this priority**: Permite recuperar una porción del pago sin revertir la compra completa,
que es el valor principal solicitado.

**Independent Test**: Con una compra de 200,00 que no tiene reembolsos previos, solicitar
80,00 debe acreditar exactamente 80,00 y dejar 120,00 disponibles.

**Acceptance Scenarios**:

1. **Given** una compra aprobada con 200,00 disponibles para reembolsar,
   **When** el comercio solicita un reembolso de 80,00,
   **Then** se procesa un reembolso de exactamente 80,00 y quedan 120,00 disponibles.
2. **Given** una compra aprobada con 300,00 disponibles para reembolsar,
   **When** el comercio solicita un reembolso de 300,00,
   **Then** se procesa el monto total y el saldo disponible para reembolsos pasa a cero.

---

### User Story 2 - Acumular reembolsos parciales (Priority: P1)

Un comercio realiza varias solicitudes parciales sobre la misma compra y el saldo disponible
disminuye después de cada reembolso aprobado.

**Why this priority**: Garantiza que una compra no pueda pagar más reembolsos que su monto
original a lo largo de múltiples solicitudes.

**Independent Test**: Con una compra de 200,00 y reembolsos previos de 50,00, solicitar 80,00
debe dejar 70,00 disponibles y no 120,00.

**Acceptance Scenarios**:

1. **Given** una compra de 200,00 con 50,00 ya reembolsados,
   **When** el comercio solicita otro reembolso de 80,00,
   **Then** el reembolso se procesa y el saldo disponible pasa de 150,00 a 70,00.
2. **Given** una compra con 70,00 disponibles,
   **When** el comercio solicita reembolsos sucesivos de 40,00 y 30,00,
   **Then** ambos reembolsos se procesan y el saldo disponible pasa a cero.

---

### User Story 3 - Evitar reembolsos superiores al disponible (Priority: P1)

El comercio recibe un rechazo claro cuando intenta reembolsar cero, una cantidad negativa o
una cantidad mayor que el saldo disponible de la compra.

**Why this priority**: Previene pagos superiores al monto original y evita estados ambiguos
o de balance incorrecto.

**Independent Test**: Para una compra con 150,00 disponibles, solicitar 151,00 debe rechazar
la operación sin cambiar el monto reembolsado ni el saldo disponible.

**Acceptance Scenarios**:

1. **Given** una compra con 150,00 disponibles,
   **When** el comercio solicita un reembolso de 151,00,
   **Then** la solicitud se rechaza, no se devuelve ningún monto y el saldo continúa en 150,00.
2. **Given** una compra con 150,00 disponibles,
   **When** el comercio solicita un reembolso de 0,00 o de un monto negativo,
   **Then** la solicitud se rechaza y el saldo disponible no cambia.
3. **Given** una compra cuyo saldo disponible es cero,
   **When** el comercio solicita cualquier reembolso mayor que cero,
   **Then** la solicitud se rechaza y no cambia el saldo.

---

### Edge Cases

- El monto solicitado tiene más decimales que la precisión monetaria admitida.
- Una solicitud excede el saldo disponible por una fracción pequeña.
- Se reciben solicitudes concurrentes que juntas exceden el saldo disponible.
- La compra no está aprobada o ya no admite reembolsos.
- El comercio solicita el monto restante exacto después de reembolsos anteriores.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST permitir solicitar un reembolso menor o igual al monto total
  original de una compra aprobada.
- **FR-002**: El sistema MUST calcular el saldo disponible restando todos los reembolsos
  aprobados y procesados del monto original de la compra.
- **FR-003**: El sistema MUST procesar exactamente el monto solicitado cuando ese monto sea
  mayor que cero y no exceda el saldo disponible.
- **FR-004**: El sistema MUST rechazar una solicitud cuyo monto exceda el saldo disponible y
  dejar el monto reembolsado y el saldo sin cambios.
- **FR-005**: El sistema MUST rechazar montos iguales a cero o inferiores a cero.
- **FR-006**: El sistema MUST impedir que la suma de reembolsos procesados para una compra
  supere el monto total de la compra.
- **FR-007**: El sistema MUST indicar al solicitante que el monto excede el saldo disponible
  cuando una solicitud supera el saldo reembolsable.
- **FR-008**: El sistema MUST mostrar al solicitante el monto disponible actualizado después
  de cada reembolso aprobado.
- **FR-009**: El sistema MUST rechazar nuevas solicitudes cuando el saldo disponible sea cero.
- **FR-010**: El sistema MUST evitar cambios parciales de estado si una solicitud rechazada
  contiene datos inválidos o excede el saldo disponible.
- **FR-011**: Las respuestas y registros de reembolso MUST ocultar el número completo de tarjeta
  y el código de seguridad del cliente.

### Key Entities *(include if feature involves data)*

- **Compra**: Transacción aprobada que posee monto original y saldo disponible para reembolsos.
- **Solicitud de reembolso**: Solicitud asociada a una compra que contiene el monto solicitado
  y su resultado.
- **Reembolso procesado**: Importe aprobado y efectivamente devuelto que reduce el saldo
  disponible de la compra.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: El 100 % de las solicitudes válidas procesa exactamente el monto solicitado y
  deja un saldo disponible correcto.
- **SC-002**: Ningún reembolso procesado hace que el total acumulado sea mayor que el monto
  original de la compra.
- **SC-003**: El 100 % de las solicitudes que exceden el saldo disponible son rechazadas sin
  cambios en el monto reembolsado ni en el saldo.
- **SC-004**: Al menos el 95 % de los usuarios comerciales puede completar una solicitud
  parcial válida y confirmar el nuevo saldo disponible en una primera tentativa.
- **SC-005**: Las respuestas y registros auditables no muestran datos completos de tarjeta ni
  códigos de seguridad en ninguna solicitud aprobada o rechazada.

## Assumptions

- La capacidad de reembolso se aplica a compras aprobadas; las políticas especiales de
  transacciones disputadas no se modifican en esta especificación.
- Los reembolsos parciales son solicitados por el comercio asociado a la compra.
- No se establece un plazo máximo para solicitar reembolsos; los controles existentes de
  elegibilidad de la compra siguen vigentes.
- Los montos se expresan con la precisión monetaria normal de la compra y no se redondean
  a valores que puedan modificar el saldo.
- Las solicitudes se tratan de forma segura ante concurrencia para que el saldo no quede
  negativo ni se permita superar el monto original.
