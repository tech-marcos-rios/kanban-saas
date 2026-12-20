# Kanban SaaS — Tablero Colaborativo en Tiempo Real

**Demo en vivo:** https://kanban.marcosrios.dev &nbsp;·&nbsp; **Repo:** [tech-marcos-rios/kanban-saas](https://github.com/tech-marcos-rios/kanban-saas)

Aplicación SaaS fullstack de gestión visual de tareas (estilo Trello) con tableros multiusuario, permisos por rol, *drag-and-drop* y sincronización instantánea en tiempo real vía **SignalR**.

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4)](https://dotnet.microsoft.com)
[![SignalR](https://img.shields.io/badge/Real--Time-SignalR-512BD4)](https://learn.microsoft.com/aspnet/core/signalr)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)](https://www.postgresql.org)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6)](https://www.typescriptlang.org)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED)](https://www.docker.com)

---

## Funcionalidades implementadas

- **Autenticación y seguridad:** registro, login y refresh tokens con JWT (refresh tokens hasheados en SHA-256 en base de datos, validación de contraseñas, normalización de emails, mitigación de *timing attack* en login y rate limiting particionado por IP).
- **Tableros y permisos por rol:** creación, edición y eliminación de tableros con roles por miembro (`Owner`, `Editor`, `Viewer`).
- **Gestión e invitación de miembros:** invitación por email con rol `Editor` o `Viewer`, listado y remoción de miembros directamente desde la UI (restringido al `Owner`).
- **Listas y tarjetas con drag-and-drop:** CRUD completo de listas y tarjetas (título, descripción, fecha de vencimiento, asignación a miembros) con reordenamiento y movimiento entre listas usando `@dnd-kit`.
- **Colaboración en tiempo real (SignalR):** al editar, crear, borrar o mover listas/tarjetas, `BoardHub` (`/hubs/board`) transmite los eventos al grupo del tablero (`ListCreated/Updated/Deleted`, `ListsReordered`, `CardCreated/Updated/Deleted`, `CardMoved`) actualizando la caché de TanStack Query al instante. Si un miembro es removido del tablero, se lo desconecta en vivo del grupo de SignalR.

---

## Arquitectura y stack

### Backend (`api/`)
- **.NET 8 Web API** con **Clean Architecture** (`Kanban.Domain` / `Kanban.Application` / `Kanban.Infrastructure` / `Kanban.Api`).
- **SignalR** (`BoardHub`) autenticado con JWT (validación de membership por tablero).
- **Entity Framework Core + PostgreSQL 16**.
- Contenedor Docker **non-root**, Swagger deshabilitado fuera de `Development` y puerto de API enlazado a `127.0.0.1` detrás de proxy reverso en producción.

### Frontend (`web/`)
- **Next.js 16** (App Router) + **React 19** + **TypeScript** + **Tailwind CSS v4**.
- **TanStack Query** para estado de servidor y sincronización incremental con `@microsoft/signalr`.
- **`@dnd-kit`** para drag-and-drop de listas y tarjetas.

---

## Modelo de dominio

```text
User (Id, Email, Name, PasswordHash)
Board (Id, Name, OwnerId)
BoardMember (BoardId, UserId, Role)   // Owner, Editor, Viewer
BoardList (Id, BoardId, Title, Position)
Card (Id, ListId, Title, Description, Position, AssignedUserId, DueDate)
Comment (Id, CardId, UserId, Content, CreatedAt)
Label (Id, BoardId, Name, Color)
CardLabel (CardId, LabelId)
```

---

## Sincronización en tiempo real

Cuando un usuario modifica un tablero, el backend emite el evento únicamente al grupo autorizado de ese tablero:

```csharp
await _hub.Clients.Group($"board-{boardId}")
    .SendAsync("CardMoved", cardId, newListId, newPosition);
```

Los clientes conectados escuchan el evento vía `@microsoft/signalr` y actualizan la caché local de TanStack Query sin recargar la página.

---

## Setup local

### Requisitos
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Node.js 20+](https://nodejs.org)
- [Docker Desktop](https://www.docker.com)

### 1. Base de datos y backend (`api/`)
```bash
docker compose -f docker-compose.dev.yml up -d
dotnet run --project api/Kanban.Api
```

### 2. Frontend (`web/`)
```bash
cd web
npm install
npm run dev
```

---

## CI/CD y Git Flow

- **CI (`.github/workflows/`):** valida build y checks de `api` y `web` en cada PR.
- **Git Flow:**
  - `master` — producción (protegida: PR + CI en verde).
  - `develop` — integración (protegida, rama default).
  - `feature/*` / `fix/*` / `docs/*` / `chore/*` → PR hacia `develop`; `release/*` / `hotfix/*` → promoción a `master`.

## Próximas mejoras (roadmap)

- Comentarios en tarjetas desde la UI (entidad ya modelada en dominio).
- Etiquetas de color (`Label` / `CardLabel`) en tarjetas desde la UI.
- Ampliar cobertura de tests unitarios e integración en `Kanban.Tests`.

---

## Autor

**Marcos Ríos** — Senior Backend Software Engineer  
[Portfolio](https://marcosrios.dev) · [LinkedIn](https://www.linkedin.com/in/marcos-rios-dev/) · [GitHub](https://github.com/tech-marcos-rios)
