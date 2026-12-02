# Feature Specification: Reembolsos parciales

**Feature Branch**: `[002-partial-refunds]`

**Created**: 2026-12-02

**Status**: Draft

**Input**: User description: "reembolsos parciales. Los reembolsos parciales deben poder reembolsar una parte del monto total, solo hasta el monto total de la compra."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Solicitar un reembolso parcial (Priority: P1)

Un usuario autorizado solicita reembolsar una parte del monto de una compra sin exceder el monto total comprado.

**Why this priority**: Permite atender devoluciones parciales, que son el objetivo principal de la funcionalidad.

**Independent Test**: Puede validarse solicitando un reembolso menor al saldo disponible y comprobando que se registra por ese importe exacto.

**Acceptance Scenarios**:

1. **Given** una compra cuyo monto original es mayor que cero y cuyo monto aún disponible para reembolsar es suficiente, **When** el usuario solicita un reembolso parcial positivo, **Then** el reembolso se aprueba por el importe solicitado y se reduce el monto disponible en esa misma cantidad.
2. **Given** una compra con uno o varios reembolsos parciales anteriores, **When** el usuario solicita otro reembolso positivo dentro del monto restante, **Then** el reembolso se aprueba sin superar la suma del monto original.
3. **Given** una compra cuyo monto restante para reembolsar es de cincuenta unidades, **When** el usuario solicita un reembolso de veinte unidades, **Then** el reembolso se aprueba y el monto restante queda en treinta unidades.

---

### User Story 2 - Evitar reembolsos superiores al monto comprado (Priority: P1)

Un usuario autorizado intenta solicitar un reembolso que supera el monto disponible de una compra.

**Why this priority**: Protege el monto total de la compra y evita que un usuario reciba más de lo pagado.

**Independent Test**: Puede validarse solicitando montos iguales a cero, negativos o superiores al restante y comprobando que se rechazan.

**Acceptance Scenarios**:

1. **Given** una compra con un monto original de cien unidades y sin reembolsos previos, **When** el usuario solicita reembolsar ciento uno unidades, **Then** el reembolso se rechaza y el monto disponible no cambia.
2. **Given** una compra con ochenta unidades ya reembolsadas de un total de cien, **When** el usuario solicita reembolsar veintiuna unidades, **Then** el reembolso se rechaza porque solo quedan veinte disponibles.
3. **Given** una compra elegible, **When** el usuario solicita un monto cero o negativo, **Then** el reembolso se rechaza.

---

### User Story 3 - Consultar el monto restante reembolsable (Priority: P2)

Un usuario autorizado quiere conocer cuánto puede reembolsar de una compra después de una devolución parcial.

**Why this priority**: Permite al usuario realizar solicitudes válidas y entender el estado acumulado de los reembolsos.

**Independent Test**: Puede validarse consultando una compra antes y después de reembolsos parciales y comparando el monto restante.

**Acceptance Scenarios**:

1. **Given** una compra sin reembolsos previos, **When** se consulta su monto restante reembolsable, **Then** se muestra el monto total original.
2. **Given** una compra cuyo monto original es cien unidades y a la que se le reembolsaron treinta unidades, **When** se consulta su monto restante reembolsable, **Then** se muestra setenta unidades.

---

### Edge Cases

- El importe solicitado debe ser positivo y expresarse con precisión compatible con la moneda de la compra.
- Si el monto solicitado es exactamente el monto restante, el reembolso puede aprobarse y agota el saldo reembolsable.
- Si ya no queda monto disponible, nuevas solicitudes deben rechazarse.
- El monto acumulado de reembolsos aprobados nunca puede exceder el monto original de la compra.
- Una solicitud rechazada no debe modificar el monto ya reembolsado ni el saldo restante.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST permitir solicitar un reembolso por una parte positiva del monto original de una compra.
- **FR-002**: El sistema MUST rechazar toda solicitud cuyo importe sea menor o igual a cero.
- **FR-003**: El sistema MUST rechazar toda solicitud cuyo importe exceda el monto que aún queda disponible para reembolsar de la compra.
- **FR-004**: El sistema MUST calcular el monto disponible restando al monto original el total acumulado de reembolsos aprobados.
- **FR-005**: El sistema MUST registrar el importe exacto aprobado en cada reembolso parcial.
- **FR-006**: El sistema MUST permitir reembolsos parciales sucesivos mientras la suma acumulada no supere el monto original de la compra.
- **FR-007**: El sistema MUST mantener el monto original sin cambios durante las operaciones de reembolso parcial.
- **FR-008**: El sistema MUST rechazar solicitudes cuando el monto disponible para reembolsar sea cero.
- **FR-009**: Una solicitud rechazada MUST dejar sin cambios el monto reembolsado acumulado y el monto disponible.
- **FR-010**: El sistema MUST informar al usuario el monto disponible antes o después de rechazar una solicitud que exceda el límite.

### Key Entities *(include if feature involves data)*

- **Compra**: Representa la transacción original; incluye su monto total y el monto actualmente disponible para reembolsar.
- **Reembolso**: Representa una devolución aprobada asociada a una compra; incluye el monto reembolsado y su relación con el total acumulado.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% de las solicitudes válidas de reembolso parcial se aprueban por el importe exacto solicitado.
- **SC-002**: 100% de las solicitudes mayores al monto disponible son rechazadas sin modificar los montos acumulados.
- **SC-003**: En todas las compras, la suma de los reembolsos aprobados más el monto restante es exactamente igual al monto original.
- **SC-004**: 95% de los usuarios autorizados completan una solicitud válida de reembolso parcial sin ayuda ni corrección.
- **SC-005**: El monto restante se actualiza correctamente en menos de un segundo desde la aprobación del reembolso.

## Assumptions

- Los reembolsos parciales se realizan en la moneda y unidad monetaria de la compra original.
- Se considera únicamente el monto ya aprobado para calcular el límite acumulativo; las solicitudes pendientes no reducen el monto disponible.
- La existencia y elegibilidad de una compra se valida antes de permitir el reembolso parcial.
- El monto original de una compra es mayor que cero.
