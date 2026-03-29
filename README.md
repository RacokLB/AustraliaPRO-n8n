# 🇦🇺 AustraliaPRO — Sistema de Consultoría Migratoria

> **Propuesta técnica de automatización** para el proceso de consultoría migratoria de AustraliaPRO, centralizado en Airtable y orquestado por n8n (self-hosted).

[![n8n](https://img.shields.io/badge/n8n-Self--Hosted-FF6D5A?style=for-the-badge&logo=n8n)](https://n8n.io)
[![Airtable](https://img.shields.io/badge/Airtable-Database-18BFFF?style=for-the-badge&logo=airtable)](https://airtable.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker)](https://docker.com)
[![AI](https://img.shields.io/badge/AI-Claude%20%2B%20GPT--4o-8B5CF6?style=for-the-badge)](https://anthropic.com)

## 🔗 Ver Arquitectura del Sistema

**👉 [Ver diagrama interactivo](https://racoklb.github.io/AustraliaPRO-n8n/)**

---

## 📋 Descripción

Sistema de automatización **end-to-end** para el proceso de consultoría migratoria que incluye:

- **Captura de leads** desde Wix checkout + registros manuales
- **Asignación inteligente de agentes** (Round-Robin ponderado por carga)
- **Generación automática de sesiones** Google Meet
- **Formulario de diagnóstico** pre-sesión pre-filled
- **Generación de Ruta Migratoria con IA** (Claude 3.5 Sonnet / GPT-4o)
- **Gestión de no-shows** (política 2-strikes con reprogramación automática)
- **Sistema de derivaciones** a equipos especializados
- **Emails transaccionales** profesionales vía SendGrid

## 📁 Estructura del Proyecto

```
├── docker-compose.yml              # n8n self-hosted en Docker
├── .env.example                    # Template de variables de entorno
├── workflows/
│   ├── australiapro_main_workflow.json        # Flujo principal (17 nodos)
│   ├── australiapro_ai_route_generation.json  # Generación de ruta con IA (12 nodos)
│   └── australiapro_exceptions_handler.json   # No-shows + Derivaciones (20 nodos)
├── docs/
│   ├── index.html                  # Diagrama de arquitectura (GitHub Pages)
│   ├── system_architecture.html    # Diagrama de arquitectura (local)
│   └── testing_guide.md            # Guía de testing con curl/PowerShell
└── shared/                         # Carpeta montada en el container
```

## 🚀 Despliegue Rápido

### Pre-requisitos
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado
- Puerto 5679 disponible

### 1. Clonar el repositorio
```bash
git clone https://github.com/RacokLB/AustraliaPRO-n8n.git
cd AustraliaPRO-n8n
```

### 2. Configurar variables de entorno
```bash
cp .env.example .env
# Editar .env con tus API keys reales
```

### 3. Levantar n8n
```bash
docker compose up -d
```

### 4. Acceder a n8n
Abrir `http://localhost:5679` y crear la cuenta de administrador.

### 5. Importar workflows
1. En n8n, click **"Create workflow"** → Menú ⋯ → **"Import from file"**
2. Importar los 3 archivos JSON de `workflows/`
3. Agregar las credenciales necesarias (Airtable, Google, SendGrid)
4. Activar los nodos desactivados uno por uno

## ⚙️ Workflows

### Workflow 1 — Consultoría Migratoria (Main)
```
Webhook Wix → Convert Binary → Validar HMAC → Normalizar → Deduplicar
→ Asignar Agente → Google Calendar+Meet → Formulario → Email → Respuesta
```
> 17 nodos | 7 sticky notes explicativas

### Workflow 2 — Generación de Ruta Migratoria (IA)
```
Webhook → Airtable → Preparar Inputs → Prompt Builder
→ Claude 3.5 / GPT-4o → Parsear+Validar → Airtable → Slack+Email
```
> 12 nodos | 4 sticky notes | Human-in-the-loop (la ruta NUNCA llega al cliente sin aprobación)

### Workflow 3 — No-Shows, Reprogramaciones & Derivaciones
```
Sub-flujo A: Cron → Buscar No-Shows → 2do Strike? → Cancelar / Reprogramar
Sub-flujo B: Webhook → Validar → Borrar Evento → Nuevo Evento → Airtable
Sub-flujo C: Webhook → Clasificar → Airtable → Slack → Email → Respuesta
```
> 20 nodos | 4 sticky notes | 3 sub-flujos independientes

## 🗄️ Base de Datos (Airtable)

| Tabla | Campos clave | Relación |
|-------|-------------|----------|
| **Clientes** | email (PK), nombre, teléfono, país, fuente | → Consultorías |
| **Consultorías** | consultoria_id (PK), status (10 estados), fecha_sesion, meet_url | → Clientes, Agentes, Rutas |
| **Agentes** | nombre, email, calendario_id, carga_actual, max_carga, activo | → Consultorías |
| **Rutas Migratorias** | ruta_generada, modelo_ia, prompt_version, status_revision | → Consultorías |

## 🔄 Máquina de Estados

```
Creado → Datos Completados → Confirmado → Finalizado → Ruta Generada → Seguimiento
                                    ↓
                              Reprogramado ←→ Cancelado (No-Show)
                                    ↓
                                Derivado
```

## 🔑 APIs y Credenciales Necesarias

| Servicio | Para qué | Dónde obtener |
|----------|----------|---------------|
| Airtable | Base de datos | [airtable.com/create/tokens](https://airtable.com/create/tokens) |
| Google Calendar | Eventos + Meet | [console.cloud.google.com](https://console.cloud.google.com) |
| SendGrid | Emails transaccionales | [sendgrid.com](https://sendgrid.com) |
| Anthropic | Claude 3.5 (IA) | [console.anthropic.com](https://console.anthropic.com) |
| OpenAI | GPT-4o (IA fallback) | [platform.openai.com](https://platform.openai.com) |
| Slack | Notificaciones internas | [api.slack.com](https://api.slack.com) |
| Wix | Webhook Secret | Panel de Wix |

## 📧 Testing

Ver [docs/testing_guide.md](docs/testing_guide.md) para comandos de prueba.

```powershell
# Test rápido del webhook principal
Invoke-RestMethod -Uri "http://localhost:5679/webhook/wix-purchase" `
  -Method POST -ContentType "application/json" `
  -Body '{"event":"purchase.completed","data":{"buyer":{"email":"test@demo.com","firstName":"Test","lastName":"User"}}}'
```

## 📄 Licencia

Proyecto privado — AustraliaPRO © 2026

---

<div align="center">
  <strong>Diseñado y desarrollado por</strong><br>
  <a href="https://github.com/RacokLB">Victor (RacokLB)</a><br><br>
  <em>Powered by n8n • Airtable • Google Workspace • Anthropic • SendGrid</em>
</div>
