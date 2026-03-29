# 🧪 Guía de Testing — AustraliaPRO n8n Workflows

## Prerrequisitos

1. Docker corriendo con `docker compose up -d`
2. n8n accesible en `http://localhost:5678`
3. Los 3 workflows importados y **activos**

---

## Test 1: Flujo Principal (Compra Wix → Consultoría Creada)

### Qué se prueba

- Recepción de webhook
- Normalización de datos del cliente
- Asignación automática de agente (round-robin)
- Generación de enlace Google Meet (simulado)
- Generación de URL del formulario diagnóstico
- Preparación del email de confirmación
- Respuesta webhook con datos completos

### Comando

```powershell
Invoke-RestMethod -Uri "http://localhost:5679/webhook-test/wix-purchase" `
  -Method POST `
  -ContentType "application/json" `
  -Headers @{
    "x-wix-signature"= "test-signature"
  } `
  -Body '{
    "event": "purchase.completed",
    "data": {
      "buyer": {
        "email": "maria.garcia@ejemplo.com",
        "firstName": "María",
        "lastName": "García",
        "phone": "+56912345678"
      },
      "product": {
        "id": "consultoria-migratoria-standard",
        "name": "Consultoría Migratoria AustraliaPRO",
        "variant": "60min"
      },
      "order": {
        "id": "WIX-ORD-TEST-001",
        "createdDate": "2026-03-27T18:00:00Z"
      }
    }
  }'
```

### Respuesta esperada (HTTP 201)

```json
{
  "success": true,
  "message": "Consultoría creada exitosamente",
  "data": {
    "consultoria_id": "CON-XXXXXX",
    "agente": "Laura Gómez",
    "fecha_sesion": "2026-03-29T09:00:00.000Z",
    "meet_url": "https://meet.google.com/australiapro-con-xxxxxx",
    "form_url": "https://tally.so/r/australiapro-diagnostico?...",
    "status": "Creado"
  }
}
```

### Validaciones

- [ ] La respuesta contiene un `consultoria_id` único
- [ ] El agente asignado tiene la menor carga (Laura Gómez = carga 2)
- [ ] La `fecha_sesion` es al menos 48h en el futuro
- [ ] La `fecha_sesion` cae en horario laboral (9am-5pm, Lun-Vie)
- [ ] El `meet_url` contiene el `consultoria_id`
- [ ] El `form_url` incluye email y nombre como parámetros

---

## Test 2: Generación de Ruta Migratoria (IA)

### Qué se prueba

- Recopilación de inputs (formulario + notas)
- Construcción del prompt estructurado
- Generación de ruta (simulada para test)
- Notificación al agente
- Estado "Pendiente de Revisión"

### Comando

```powershell
Invoke-RestMethod -Uri "http://localhost:5678/webhook/generate-migration-route" `
  -Method POST `
  -ContentType "application/json" `
  -Body '{
    "consultoria_id": "CON-TEST-001",
    "cliente_nombre": "María García",
    "agente_nombre": "Ana Martínez",
    "tipo_consulta": "Inicial"
  }'
```

### Validaciones

- [ ] La respuesta contiene `status_revision: "Pendiente de Revisión"`
- [ ] La ruta generada tiene las 6 secciones del formato
- [ ] El `modelo_ia` indica que es simulado (para testing)

---

## Test 3: Derivación a Otro Equipo

### Qué se prueba

- Procesamiento de derivación
- Mapeo a canal correcto (Slack/Email)
- Generación de mensajes para equipo destino y cliente

### Comando

```powershell
Invoke-RestMethod -Uri "http://localhost:5678/webhook/handle-referral" `
  -Method POST `
  -ContentType "application/json" `
  -Body '{
    "consultoria_id": "CON-TEST-001",
    "cliente_nombre": "María García",
    "cliente_email": "maria@test.com",
    "motivo_derivacion": "Representación legal",
    "equipo_destino": "Legal",
    "prioridad": "Alta",
    "notas_derivacion": "Cliente necesita representación legal para apelación."
  }'
```

### Validaciones

- [ ] El equipo destino se mapea correctamente al canal Slack
- [ ] El status nuevo es "Derivado"
- [ ] Se genera mensaje para el cliente

---

## Test 4: Escenarios Edge

### 4.1 Datos mínimos (solo email)

```powershell
Invoke-RestMethod -Uri "http://localhost:5678/webhook/wix-purchase" `
  -Method POST `
  -ContentType "application/json" `
  -Body '{ "buyer": { "email": "minimal@test.com" } }'
```

### 4.2 Email duplicado (ejecutar 2 veces el Test 1 con el mismo email)

### 4.3 Campos vacíos

```powershell
Invoke-RestMethod -Uri "http://localhost:5678/webhook/wix-purchase" `
  -Method POST `
  -ContentType "application/json" `
  -Body '{}'
```

---

## Checklist General de QA

- [ ] Todos los webhooks responden correctamente
- [ ] Los nodos de simulación generan datos coherentes
- [ ] Los emails HTML se renderizan correctamente (copiar HTML del output y pegar en navegador)
- [ ] La lógica de round-robin asigna al agente con menor carga
- [ ] Las fechas respetan horario laboral y zona horaria
- [ ] Los IDs de consultoría son únicos
- [ ] El prompt de IA contiene todas las secciones requeridas
