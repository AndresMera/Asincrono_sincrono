# Clínica Piedra Azul — Microservicios

Proyecto de microservicios para la Clínica Piedra Azul, Ingeniería de Software II — Unicauca 2026-I.

Implementa **Paciente-Microservice** y **Cita-Microservice** en dos modalidades:
- **Sync/** → comunicación síncrona via OpenFeign (HTTP directo)
- **Async/** → comunicación asíncrona via RabbitMQ (mensajería)

---

## Versión SÍNCRONA (Sync/)

### Arquitectura
```
[Cliente/Postman]
      │
      ▼ POST /api/citas
[Cita-MS :8080]
      │
      │ GET /api/pacientes/{id}  ← OpenFeign (HTTP, bloqueante)
      ▼
[Paciente-MS :8081]
      │
      ▼
   [H2 DB]
```
### Pruebas en Postman

#### 1. Ver pacientes precargados (DataLoader carga 3 pacientes al inicio)
```
GET http://localhost:8081/api/pacientes
```

#### 2. Registrar un nuevo paciente
```
POST http://localhost:8081/api/pacientes
Content-Type: application/json

{
  "id": 4,
  "nombres": "Laura",
  "apellidos": "Rodríguez",
  "dni": "10004",
  "telefono": "3201234567",
  "genero": "F",
  "correo": "laura@clinica.com"
}
```

#### 3. Crear una cita (Cita-MS llama a Paciente-MS via Feign para validar)
```
POST http://localhost:8080/api/citas
Content-Type: application/json

{
  "pacienteId": 1,
  "profesional": "Dr. García",
  "fecha": "2026-05-20",
  "hora": "09:00",
  "tipo": "CONSULTA",
  "motivo": "Control mensual"
}
```

#### 4. Ver todas las citas
```
GET http://localhost:8080/api/citas
```

#### 5. Cancelar una cita (HU-04)
```
PATCH http://localhost:8080/api/citas/1/estado?estado=CANCELADA
```

#### 6. Probar que falla si el paciente no existe
```
POST http://localhost:8080/api/citas
Content-Type: application/json

{
  "pacienteId": 999,
  "profesional": "Dr. García",
  "fecha": "2026-05-20",
  "hora": "10:00",
  "tipo": "CONSULTA",
  "motivo": "Prueba de error"
}
```
→ Respuesta esperada: 400 Bad Request con mensaje de error.

---

## Versión ASÍNCRONA (Async/)

### Arquitectura
```
[Cliente/Postman]
      │
      ▼ POST /api/pacientes
[Paciente-MS :8080] ──publica──► [RabbitMQ: pacienteQueue]
                                          │
                                          │ consume (@RabbitListener)
                                          ▼
                                 [Cita-MS :8081]
                                 guarda en H2 local

[Cliente/Postman]
      │
      ▼ POST /api/citas
[Cita-MS :8081] → busca paciente en H2 LOCAL (sin HTTP)
```

### Pruebas en Postman

#### ORDEN IMPORTANTE: primero crear el paciente, luego la cita

#### 1. Registrar paciente en Paciente-MS (publicador)
```
POST http://localhost:8080/api/pacientes
Content-Type: application/json

{
  "id": 1,
  "nombres": "Ana María",
  "apellidos": "González",
  "dni": "10001",
  "telefono": "3001234567",
  "genero": "F",
  "correo": "ana@clinica.com"
}
```
→ Paciente-MS guarda en su H2 y publica en RabbitMQ.
→ Cita-MS recibe el mensaje y lo guarda en su H2 local.
→ Ver en consola de Cita-MS: `[Cita-MS Async] Paciente recibido de la cola y guardado: Ana María González`

#### 2. Verificar que Cita-MS recibió el paciente
```
GET http://localhost:8081/api/citas/pacientes
```

#### 3. Ver pacientes en Paciente-MS (publicador)
```
GET http://localhost:8080/api/pacientes
```

#### 4. Crear una cita (usa BD local, sin llamar a Paciente-MS)
```
POST http://localhost:8081/api/citas
Content-Type: application/json

{
  "pacienteId": 1,
  "profesional": "Dra. Martínez",
  "fecha": "2026-05-21",
  "hora": "10:30",
  "tipo": "TERAPIA",
  "motivo": "Medicina alternativa"
}
```

#### 5. Ver todas las citas
```
GET http://localhost:8081/api/citas
```

#### 6. Cambiar estado (HU-04)
```
PATCH http://localhost:8081/api/citas/1/estado?estado=REPROGRAMADA

