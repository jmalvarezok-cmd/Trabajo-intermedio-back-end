# Diseño de Esquema de Base de Datos — Turnos de Canchas

## 1. Elección del dominio

Plataforma web para gestionar y reservar turnos en un complejo de canchas de fútbol y pádel, utilizada por jugadores que buscan disponibilidad y reservan horarios, y administradores que gestionan las canchas, tarifas y reservas.

* **Usuarios (`usuarios`):** personas registradas en la plataforma, diferenciadas mediante el campo `rol` (`"cliente"` o `"admin"`).
* **Entidad Principal (`turnos`):** cada reserva realizada sobre una cancha en una fecha y franja horaria determinada.
* **Entidad Referenciada (`canchas`):** las instalaciones disponibles en el complejo, a las cuales cada turno hace referencia mediante su `_id`.

---

## 2. Diagrama del modelo

```mermaid
erDiagram
    USUARIOS {
        ObjectId _id PK
        String nombre
        String email
        String passwordHash
        String telefono
        String rol
        Boolean activo
        Date creadoEn
    }

    CANCHAS {
        ObjectId _id PK
        String nombre
        String deporte
        String superficie
        Number capacidadJugadores
        Number precioHora
        Boolean disponible
        Array servicios
        Date creadoEn
    }

    TURNOS {
        ObjectId _id PK
        ObjectId usuarioId FK
        ObjectId canchaId FK
        Date fecha
        String horaInicio
        String horaFin
        String estado
        Object pago
        Date creadoEn
    }

    USUARIOS ||--o{ TURNOS : "1:N (reserva)"
    CANCHAS ||--o{ TURNOS : "1:N (asigna)"

    ---

## 3. Justificación de embeber vs. referenciar

### Por qué `canchas` se referencia (`canchaId`) en vez de embeberse en `turnos`
* **Evitar duplicación de datos:** una cancha recibe muchos turnos a lo largo del tiempo. Embeber su `nombre`, `superficie`, `deporte` o `servicios` en cada reserva repetiría la misma información en cientos o miles de documentos.
* **Independencia de actualización:** si el administrador actualiza el `precioHora` de una cancha o cambia `disponible` a `false` por mantenimiento, no hace falta modificar turnos pasados ni futuros ya registrados.
* **Ciclo de vida y consultas propias:** las canchas se administran por separado (crear, listar disponibles, filtrar por deporte o capacidad) sin depender de consultar toda la colección de turnos.

### Por qué `usuarios` también se referencia (`usuarioId`)
* Un mismo usuario puede realizar múltiples reservas (`1:N`) y actualizar su `telefono`, `nombre` o `rol` sin reescribir su historial de turnos.

### Caso embebido: `pago` dentro de `turnos`
* El subdocumento `pago` (`monto`, `metodo`, `pagado`) se embebe dentro de `turnos` porque corresponde exclusivamente a esa reserva puntual, no se reutiliza en otras colecciones por sí solo y se lee siempre junto con el turno. Además, conservar el `monto` dentro del turno evita que cambie el valor cobrado en una reserva histórica si más adelante se modifica la tarifa de la cancha.

---

## 4. Índices propuestos

* **`usuarios.email` (único):** impide registrar dos usuarios con el mismo correo electrónico y acelera la búsqueda por email en el inicio de sesión.
* **`turnos.canchaId` + `turnos.fecha` (compuesto):** acelera las consultas de disponibilidad y grilla horaria de una cancha para una fecha específica.
* **`turnos.usuarioId` + `turnos.creadoEn` (compuesto):** permite consultar rápido el historial de reservas de un usuario ordenado por fecha de creación.
* **`canchas.deporte` + `canchas.disponible` (compuesto):** agiliza el filtrado de canchas operativas según el deporte elegido (`futbol_5`, `padel`, etc.).

---

## 5. Documentos de ejemplo

### Colección `usuarios`

```json
[
  {
    "_id": "6741a1000000000000000001",
    "nombre": "Martín Gómez",
    "email": "martin.gomez@ejemplo.com",
    "passwordHash": "$2b$10$hashEjemploUsuario1",
    "telefono": "+5491155551101",
    "rol": "cliente",
    "activo": true,
    "creadoEn": "2026-10-10T14:20:00.000Z"
  },
  {
    "_id": "6741a1000000000000000002",
    "nombre": "Lucía Fernández",
    "email": "lucia.fernandez@ejemplo.com",
    "passwordHash": "$2b$10$hashEjemploUsuario2",
    "telefono": "+5491155551102",
    "rol": "cliente",
    "activo": true,
    "creadoEn": "2026-10-12T18:05:00.000Z"
  },
  {
    "_id": "6741a1000000000000000003",
    "nombre": "Diego Sosa",
    "email": "diego.sosa@ejemplo.com",
    "passwordHash": "$2b$10$hashEjemploAdmin3",
    "telefono": "+5491155551103",
    "rol": "admin",
    "activo": true,
    "creadoEn": "2026-10-01T09:00:00.000Z"
  }
]
[
  {
    "_id": "6741b2000000000000000011",
    "nombre": "Cancha 1 - Sintético Pro",
    "deporte": "futbol_5",
    "superficie": "cesped_sintetico",
    "capacidadJugadores": 10,
    "precioHora": 38000,
    "disponible": true,
    "servicios": ["iluminacion_led", "vestuarios", "pelota_incluida"],
    "creadoEn": "2026-10-01T10:00:00.000Z"
  },
  {
    "_id": "6741b2000000000000000012",
    "nombre": "Cancha 2 - Techada",
    "deporte": "futbol_5",
    "superficie": "cesped_sintetico",
    "capacidadJugadores": 10,
    "precioHora": 42000,
    "disponible": true,
    "servicios": ["iluminacion_led", "vestuarios"],
    "creadoEn": "2026-10-01T10:15:00.000Z"
  },
  {
    "_id": "6741b2000000000000000013",
    "nombre": "Pádel Central",
    "deporte": "padel",
    "superficie": "blindex",
    "capacidadJugadores": 4,
    "precioHora": 32000,
    "disponible": true,
    "servicios": ["iluminacion_led", "bar"],
    "creadoEn": "2026-10-02T11:30:00.000Z"
  }
]

[
  {
    "_id": "6741c3000000000000000101",
    "usuarioId": "6741a1000000000000000001",
    "canchaId": "6741b2000000000000000011",
    "fecha": "2026-11-26T00:00:00.000Z",
    "horaInicio": "20:00",
    "horaFin": "21:00",
    "estado": "reservado",
    "pago": {
      "monto": 38000,
      "metodo": "transferencia",
      "pagado": true
    },
    "creadoEn": "2026-11-24T12:10:00.000Z"
  },
  {
    "_id": "6741c3000000000000000102",
    "usuarioId": "6741a1000000000000000002",
    "canchaId": "6741b2000000000000000013",
    "fecha": "2026-11-26T00:00:00.000Z",
    "horaInicio": "18:00",
    "horaFin": "19:00",
    "estado": "reservado",
    "pago": {
      "monto": 32000,
      "metodo": "efectivo",
      "pagado": false
    },
    "creadoEn": "2026-11-24T12:35:00.000Z"
  },
  {
    "_id": "6741c3000000000000000103",
    "usuarioId": "6741a1000000000000000001",
    "canchaId": "6741b2000000000000000012",
    "fecha": "2026-11-20T00:00:00.000Z",
    "horaInicio": "21:00",
    "horaFin": "22:00",
    "estado": "completado",
    "pago": {
      "monto": 42000,
      "metodo": "transferencia",
      "pagado": true
    },
    "creadoEn": "2026-11-18T16:40:00.000Z"
  }
]

