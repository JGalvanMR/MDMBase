---

# 🧭 **MDM Platform — Onboarding Técnico & Arquitectura**

## 🧠 Visión General

Este sistema es una plataforma de **Mobile Device Management (MDM)** compuesta por tres piezas principales:

* Backend central en **ASP.NET Core**
* Cliente agente en **Android (Kotlin)**
* Panel administrativo en **React + TypeScript**

Su objetivo es permitir el **control remoto, monitoreo y administración de dispositivos Android en tiempo real**.

---

# 🏗️ **Arquitectura Global**

## 🔷 Diagrama lógico

```id="arch1"
        ┌────────────────────────────┐
        │   Admin Panel (React)      │
        │   - Monitoreo              │
        │   - Comandos               │
        │   - Streaming              │
        └────────────┬───────────────┘
                     │
           REST / WebSockets
                     │
        ┌────────────▼───────────────┐
        │   Backend (ASP.NET Core)   │
        │   - API REST              │
        │   - WebSockets Hub        │
        │   - Lógica de negocio     │
        └────────────┬───────────────┘
                     │
             WebSockets / HTTP
                     │
        ┌────────────▼───────────────┐
        │   Android Client           │
        │   - Ejecución comandos     │
        │   - Telemetría             │
        │   - Screen streaming       │
        └────────────────────────────┘
```

---

## 🔷 Diagrama de comunicación (comandos)

```id="arch2"
Admin → API → Backend → WS → Device → Execute → WS → Backend → API → Admin
```

---

## 🔷 Diagrama de streaming

```id="arch3"
Device → H264 → WS(Device) → Backend → WS(Viewer) → React → Canvas
```

---

# 🚀 **Onboarding para Developers**

## 1. 🧩 Entendimiento rápido del sistema

Antes de tocar código, debes entender:

| Concepto  | Qué significa          |
| --------- | ---------------------- |
| Device    | Dispositivo registrado |
| Command   | Acción remota          |
| Viewer    | Cliente viendo stream  |
| WebSocket | Canal tiempo real      |
| Heartbeat | Estado periódico       |

---

## 2. 🛠️ Setup local

### Backend

```bash id="setup1"
cd MDMServer
dotnet restore
dotnet run
```

Revisar:

* `/swagger`
* conexión a SQL Server

---

### Panel Web

```bash id="setup2"
cd mdm-admin-panel
npm install
npm run dev
```

---

### Android Client

* Abrir en Android Studio
* Configurar:

```kotlin id="setup3"
SERVER_URL
ADMIN_KEY
```

* Ejecutar en dispositivo físico (recomendado)

---

## 3. 🔌 Puntos críticos que debes entender

### WebSockets (CRÍTICO)

* `/ws/device` → dispositivos
* `/ws/viewer` → panel

Todo el sistema en tiempo real depende de esto.

---

### Flujo de comandos

* Nunca ejecutes lógica directa en controller
* Todo pasa por:

  ```
  Controller → Service → WS → Client
  ```

---

### Streaming

* Basado en H.264
* Dependiente de keyframes
* Render en frontend via Broadway.js

---

## 4. 📂 Dónde tocar según necesidad

| Necesidad     | Repositorio      |
| ------------- | ---------------- |
| Nueva API     | Backend          |
| Nuevo comando | Backend + Client |
| UI            | Panel            |
| Telemetría    | Client           |
| Streaming     | Client + Panel   |

---

# ⚠️ **Riesgos Técnicos Actuales**

## 🔴 1. Dependencia fuerte en WebSockets

**Problema:**

* Si WS falla → sistema pierde funcionalidad crítica

**Impacto:**

* comandos no llegan
* streaming se cae
* estado inconsistente

**Mitigación:**

* reconexión automática
* heartbeat validado
* fallback HTTP polling (parcial)

---

## 🔴 2. Streaming inestable (keyframe starvation)

**Problema real ya detectado:**

* Si no hay keyframe → viewer no renderiza

**Impacto:**

* pantallas negras
* mala experiencia

**Mitigación:**

* forzar IDR cada X ms
* enviar SPS/PPS periódicamente
* buffer en frontend

---

## 🔴 3. Acoplamiento backend ↔ cliente

**Problema:**

* contratos implícitos
* cambios rompen compatibilidad

**Mitigación:**

* versionado de comandos
* DTOs versionados
* contrato explícito JSON schema

---

## 🔴 4. Escalabilidad limitada

**Problema:**

* WebSockets centralizados
* sin distribución

**Impacto:**

* cuello de botella en backend

---

## 🔴 5. Observabilidad baja

Falta:

* tracing distribuido
* métricas de WS
* logs estructurados por flujo

---

# 📈 **Roadmap Técnico (Nivel Dirección)**

## 🟢 Fase 1 — Estabilización (Corto plazo)

Objetivo: **hacer el sistema confiable**

* [ ] Reconexión robusta WebSocket (cliente + panel)
* [ ] Heartbeat validado en backend
* [ ] Manejo de sesiones WS (timeout, limpieza)
* [ ] Fix streaming:

  * [ ] keyframes forzados
  * [ ] buffering básico
* [ ] Logs estructurados (Serilog enrichment)

---

## 🟡 Fase 2 — Escalabilidad (Mediano plazo)

Objetivo: **soportar crecimiento real**

### Backend

* [ ] Introducir Redis (pub/sub)
* [ ] Desacoplar WS con broker
* [ ] Cache distribuido

### Arquitectura

```id="arch4"
Client ↔ WS Node ↔ Redis ↔ Backend Services
```

---

## 🔵 Fase 3 — Madurez arquitectónica

Objetivo: **nivel enterprise real**

* [ ] CQRS (lectura vs escritura)
* [ ] Event-driven (comandos como eventos)
* [ ] Auditoría completa de acciones
* [ ] Feature flags

---

## 🟣 Fase 4 — Optimización avanzada

* [ ] Compresión de streaming
* [ ] Adaptive bitrate
* [ ] Multi-viewers
* [ ] Grabación de sesiones

---

# 🧱 **Buenas prácticas obligatorias**

## Backend

* No lógica en controllers
* Validar todo con FluentValidation
* DTOs siempre (no exponer entidades)

---

## Frontend

* No lógica de negocio en componentes
* Centralizar API calls
* Manejar reconexión WS

---

## Android

* No bloquear UI thread
* Manejar lifecycle de servicios
* Retry en networking

---

# 📚 **Guía rápida para agregar un comando nuevo**

## 1. Backend

* Crear DTO
* Agregar endpoint
* Registrar en Service

## 2. Cliente

* Implementar en `/commands`
* Mapear tipo de comando
* Ejecutar lógica

## 3. Panel

* Agregar botón/UI
* Consumir API

---

# 🎯 **Principios arquitectónicos del sistema**

* Tiempo real primero (WS como base)
* Cliente inteligente (no solo receptor)
* Backend orquestador (no ejecutor)
* UI desacoplada

---

# 🧩 **Conclusión para dirección**

Este sistema:

✅ Ya tiene una base sólida
⚠️ Pero aún no es “enterprise-ready”
🚀 Tiene alto potencial si se estabiliza y desacopla

---

Si quieres, el siguiente nivel (y aquí es donde se pone serio de verdad) puedo darte:

* Diagramas tipo **C4 (nivel software architect formal)**
* **Modelo de dominio completo**
* **Contrato de comandos versionado**
* **Estrategia de despliegue (CI/CD + infra real en nube)**

Eso ya sería nivel arquitectura empresarial completo.
