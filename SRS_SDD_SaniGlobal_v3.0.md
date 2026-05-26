# SRS/SDD — SaniGlobal USA v3.0
## Software Design Document · Clean Architecture · Agente-Ready

| Campo | Valor |
|-------|-------|
| Versión | 3.0 — Clean Architecture + SDD Completo |
| Fecha | Mayo 2026 |
| Dominio | saniglobalusa.com (local primero → producción después) |
| Stack | Next.js 14 · TypeScript Strict · PostgreSQL · Clean Architecture |
| Destinatario | Superpowers Agent + Emil Kowalski Skill + Impeccable + Taste Skill |
| Clasificación | CONFIDENCIAL |

---

## Tabla de Contenidos

1. [Introducción y Contexto](#1-introducción-y-contexto)
2. [Principios de Arquitectura](#2-principios-de-arquitectura)
3. [Stack Tecnológico](#3-stack-tecnológico)
4. [Estructura de Carpetas](#4-estructura-de-carpetas)
5. [Domain Layer — Entidades y Repositorios](#5-domain-layer--entidades-y-repositorios)
6. [Application Layer — Use Cases y DTOs](#6-application-layer--use-cases-y-dtos)
7. [Infrastructure Layer](#7-infrastructure-layer)
8. [Presentation Layer — API Routes y Componentes](#8-presentation-layer--api-routes-y-componentes)
9. [Design System](#9-design-system)
10. [Sitemap y Navegación](#10-sitemap-y-navegación)
11. [Requisitos Funcionales Detallados](#11-requisitos-funcionales-detallados)
12. [Modelo de Datos — Prisma Schema](#12-modelo-de-datos--prisma-schema)
13. [Contrato de API](#13-contrato-de-api)
14. [Modelo de Seguridad](#14-modelo-de-seguridad)
15. [Estrategia de Testing](#15-estrategia-de-testing)
16. [Entorno Local — Setup Completo](#16-entorno-local--setup-completo)
17. [Architecture Decision Records](#17-architecture-decision-records)
18. [Requisitos No Funcionales](#18-requisitos-no-funcionales)
19. [Matriz de Trazabilidad](#19-matriz-de-trazabilidad)
20. [Fases de Desarrollo](#20-fases-de-desarrollo)
21. [Instrucciones para Agentes Autónomos](#21-instrucciones-para-agentes-autónomos)

---

## 1. INTRODUCCIÓN Y CONTEXTO

### 1.1 Propósito

Este documento es la **fuente única de verdad** para el desarrollo completo del sistema SaniGlobal USA. Está escrito para ser consumido directamente por agentes de desarrollo autónomos (Superpowers, Claude Code con skills Impeccable, Emil Kowalski y Taste Skill). Todo requisito es vinculante. Toda decisión técnica está justificada.

El agente debe leer este documento completo antes de escribir una sola línea de código.

### 1.2 Descripción del Negocio

SaniGlobal USA es una empresa de servicios B2B especializada en inocuidad alimentaria para la industria de frutas y verduras frescas (fresh produce) en Estados Unidos. Opera en New Jersey, Pennsylvania, Delaware y California.

**Servicios al lanzar (activos):**
- Quality Control — inspecciones técnicas, re-inspecciones, reempaque
- Food Safety Audits — evaluación de protocolos FSMA, SQF, BRC, Primus GFS
- Sanitation — programas de saneamiento con tecnología avanzada

**Servicio futuro (inactivo al lanzar):**
- Training — GMP, HACCP, FSPCA (se activa desde el CMS sin deploy)

### 1.3 Alcance del Sistema

Dos módulos en el mismo dominio `saniglobalusa.com`:

- **Sitio Público (`/`)** — vitrina corporativa B2B, conversión de leads, disponible en ES y EN con detección automática por navegador
- **Dashboard Administrativo (`/admin`)** — gestión interna de cotizaciones, contenido, usuarios y exportación de datos

### 1.4 Fuera de Alcance v1.0

- Blog o publicación de artículos
- Pasarela de pagos o e-commerce
- App móvil nativa
- Integración con CRM externo
- Analytics de visitas (Google Analytics)
- Testimonios de clientes
- Sistema de chat en vivo

### 1.5 Glosario

| Término | Definición |
|---------|-----------|
| Cotización | Solicitud de presupuesto enviada desde el sitio público |
| Lead | Visitante que completa el formulario de cotización |
| FSMA | Food Safety Modernization Act |
| SQF | Safe Quality Food — estándar de auditoría |
| BRC | British Retail Consortium — estándar global |
| HACCP | Hazard Analysis and Critical Control Points |
| GMP | Good Manufacturing Practices |
| FSPCA | Food Safety Preventive Controls Alliance |
| Fresh Produce | Frutas y verduras frescas — nicho principal |
| Presigned URL | URL temporal de S3 con acceso limitado por tiempo |
| ISR | Incremental Static Regeneration de Next.js |
| RBAC | Role-Based Access Control |
| ADR | Architecture Decision Record |
| Use Case | Caso de uso — unidad de lógica de negocio en la capa de aplicación |
| Repository | Interfaz de acceso a datos — abstrae la persistencia |
| DTO | Data Transfer Object — objeto que viaja entre capas |
| Entity | Entidad del dominio — objeto de negocio puro sin dependencias externas |

---

## 2. PRINCIPIOS DE ARQUITECTURA

### 2.1 Clean Architecture — Regla de Dependencia

```
┌─────────────────────────────────────────────────────┐
│                   PRESENTATION                       │
│         (Next.js Pages, API Routes, Components)      │
│  ┌───────────────────────────────────────────────┐  │
│  │               APPLICATION                      │  │
│  │        (Use Cases, DTOs, Interfaces)           │  │
│  │  ┌─────────────────────────────────────────┐  │  │
│  │  │              DOMAIN                      │  │  │
│  │  │   (Entities, Repository Interfaces,      │  │  │
│  │  │    Domain Services, Value Objects)        │  │  │
│  │  └─────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────┐  │
│  │            INFRASTRUCTURE                      │  │
│  │   (Prisma Repos, S3 Service, Resend Service,   │  │
│  │    Lambda Client, NextAuth Adapter)             │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

**Regla absoluta:** Las dependencias solo apuntan hacia adentro.

- **Domain** no importa nada externo. Cero dependencias de npm salvo tipos primitivos.
- **Application** importa solo Domain. No importa Prisma, no importa S3, no importa Next.js.
- **Infrastructure** implementa las interfaces del Domain. Importa Prisma, AWS SDK, Resend.
- **Presentation** importa Application (Use Cases) y llama a Infrastructure via inyección de dependencias.

### 2.2 Reglas de Capas para el Agente

```
❌ NUNCA en Domain:
   - import { PrismaClient } from '@prisma/client'
   - import { S3Client } from '@aws-sdk/client-s3'
   - import { NextRequest } from 'next/server'

❌ NUNCA en Application:
   - Queries de Prisma directas
   - Llamadas a AWS SDK
   - Lógica de HTTP (req, res, headers)

❌ NUNCA en un API Route:
   - import { db } from '@/lib/prisma' (usar Use Cases)
   - Lógica de negocio (validaciones de dominio, cálculos)
   - Múltiples queries encadenadas (eso es un Use Case)

✅ SIEMPRE:
   - API Route → llama a Use Case
   - Use Case → llama a Repository Interface
   - Repository Implementation → llama a Prisma/S3/etc.
   - Inyectar dependencias via constructor, no importar singletons en Use Cases
```

### 2.3 Flujo de un Request (de punta a punta)

```
HTTP Request
    ↓
Next.js API Route (Presentation)
    ↓ valida con Zod (DTO de entrada)
    ↓ instancia Use Case con sus dependencias
Use Case (Application)
    ↓ aplica lógica de negocio
    ↓ llama Repository Interface
Repository Implementation (Infrastructure)
    ↓ ejecuta query Prisma
    ↓ retorna Entity
Use Case
    ↓ transforma Entity → DTO de salida
    ↓ llama servicios externos si aplica (email, S3)
API Route
    ↓ serializa DTO → JSON Response
HTTP Response
```

---

## 3. STACK TECNOLÓGICO

### 3.1 Stack Completo — No Negociable

| Capa | Tecnología | Versión | Justificación |
|------|-----------|---------|--------------|
| Framework | Next.js App Router | 14+ | SSR/SSG/ISR nativo, API Routes, i18n |
| Lenguaje | TypeScript | 5+ | Strict mode obligatorio, no `any` |
| Estilos | Tailwind CSS | 3+ | Utility-first, sin runtime CSS |
| Componentes UI | shadcn/ui | latest | Open source, copiar no wrappear |
| Tablas | TanStack Table | v8 | Server-side pagination, headless |
| Gráficas | Recharts | latest | Basado en D3, declarativo |
| Formularios | React Hook Form + Zod | RHF 7+ | Validación unificada cliente/servidor |
| ORM | Prisma | 5+ | Type-safe, migraciones, PostgreSQL |
| Base de Datos | PostgreSQL | 15+ | Relacional, índices, JSON fields |
| Auth | NextAuth.js | v5 | Sessions en BD, credentials provider |
| Email | Resend + React Email | latest | SDK Next.js, plantillas React |
| Editor CMS | Tiptap | 2+ | ProseMirror, extensible, open source |
| Mapa | react-simple-maps | latest | SVG, sin API key, sin costo |
| PDF | @react-pdf/renderer | latest | Solo en servidor |
| Excel | xlsx (SheetJS) | latest | Apache 2.0 |
| i18n | next-intl | 3+ | App Router, detección automática |
| Rate limiting | @upstash/ratelimit | latest | Redis serverless |
| Imágenes | Sharp (en API Route) | latest | WebP conversion, sin Lambda en local |
| Storage local | Sistema de archivos | — | En local, S3 en producción |
| Auth Sessions | BD local (SQLite dev) | — | PostgreSQL en producción |
| Testing unit | Vitest | 1+ | Rápido, TypeScript nativo |
| Testing E2E | Playwright | 1+ | Cross-browser |
| Linting | ESLint + Prettier | latest | Obligatorio en CI |

### 3.2 Diferencias Local vs Producción

| Servicio | Local | Producción |
|---------|-------|-----------|
| Base de datos | PostgreSQL via Docker | AWS RDS PostgreSQL |
| Storage archivos | `/tmp/uploads/` en disco | AWS S3 (2 buckets) |
| Email | Resend test mode (no envía) | Resend producción |
| Rate limiting | Deshabilitado | @upstash/ratelimit |
| SSL | HTTP (localhost) | HTTPS + HSTS |
| Procesamiento imágenes | Sharp en API Route | Sharp en API Route (igual) |
| Deploy | `npm run dev` | EC2 + Nginx + PM2 |

### 3.3 Librerías Adicionales Requeridas

```bash
# Dependencias de producción
npm install next-intl @tanstack/react-table recharts
npm install react-hook-form @hookform/resolvers zod
npm install @prisma/client prisma
npm install next-auth@beta @auth/prisma-adapter
npm install resend @react-email/components
npm install @tiptap/react @tiptap/pm @tiptap/starter-kit @tiptap/extension-image
npm install react-simple-maps
npm install @react-pdf/renderer xlsx date-fns
npm install sharp isomorphic-dompurify
npm install @upstash/ratelimit @upstash/redis
npm install lucide-react clsx tailwind-merge

# Dev dependencies
npm install -D vitest @vitejs/plugin-react jsdom
npm install -D @playwright/test
npm install -D @types/node prettier eslint-config-prettier
```

---

## 4. ESTRUCTURA DE CARPETAS

### 4.1 Estructura Completa

```
saniglobal/
│
├── src/
│   │
│   ├── domain/                          # CAPA DE DOMINIO — sin dependencias externas
│   │   ├── entities/
│   │   │   ├── quotation.entity.ts      # Clase Quotation con lógica de dominio
│   │   │   ├── user.entity.ts
│   │   │   ├── service.entity.ts
│   │   │   ├── certification.entity.ts
│   │   │   ├── job-posting.entity.ts
│   │   │   ├── job-application.entity.ts
│   │   │   └── content-block.entity.ts
│   │   │
│   │   ├── repositories/                # Interfaces (contratos), no implementaciones
│   │   │   ├── IQuotationRepository.ts
│   │   │   ├── IUserRepository.ts
│   │   │   ├── IServiceRepository.ts
│   │   │   ├── ICertificationRepository.ts
│   │   │   ├── IJobRepository.ts
│   │   │   └── IContentRepository.ts
│   │   │
│   │   ├── services/                    # Domain Services (lógica que no pertenece a una entidad)
│   │   │   └── certification-status.service.ts  # Calcula Vigente/Vencida
│   │   │
│   │   └── value-objects/
│   │       ├── email.vo.ts
│   │       ├── quotation-status.vo.ts
│   │       └── locale.vo.ts
│   │
│   ├── application/                     # CAPA DE APLICACIÓN — orquesta el dominio
│   │   ├── dtos/
│   │   │   ├── quotation/
│   │   │   │   ├── create-quotation.dto.ts
│   │   │   │   ├── quotation-response.dto.ts
│   │   │   │   ├── quotation-detail.dto.ts
│   │   │   │   ├── update-quotation.dto.ts
│   │   │   │   └── quotation-filters.dto.ts
│   │   │   ├── user/
│   │   │   │   ├── create-user.dto.ts
│   │   │   │   ├── user-response.dto.ts
│   │   │   │   └── update-user.dto.ts
│   │   │   ├── content/
│   │   │   │   ├── update-content.dto.ts
│   │   │   │   └── content-response.dto.ts
│   │   │   ├── careers/
│   │   │   │   ├── create-job.dto.ts
│   │   │   │   ├── apply-job.dto.ts
│   │   │   │   └── job-response.dto.ts
│   │   │   └── metrics/
│   │   │       └── metrics-response.dto.ts
│   │   │
│   │   ├── use-cases/
│   │   │   ├── quotations/
│   │   │   │   ├── CreateQuotationUseCase.ts
│   │   │   │   ├── GetQuotationsUseCase.ts
│   │   │   │   ├── GetQuotationByIdUseCase.ts
│   │   │   │   └── UpdateQuotationUseCase.ts
│   │   │   ├── users/
│   │   │   │   ├── CreateUserUseCase.ts
│   │   │   │   ├── GetUsersUseCase.ts
│   │   │   │   └── UpdateUserUseCase.ts
│   │   │   ├── content/
│   │   │   │   ├── GetContentUseCase.ts
│   │   │   │   ├── UpdateContentUseCase.ts
│   │   │   │   └── ApproveContentUseCase.ts
│   │   │   ├── careers/
│   │   │   │   ├── CreateJobUseCase.ts
│   │   │   │   ├── ApplyToJobUseCase.ts
│   │   │   │   └── GetJobApplicationsUseCase.ts
│   │   │   ├── metrics/
│   │   │   │   └── GetMetricsUseCase.ts
│   │   │   └── export/
│   │   │       ├── ExportQuotationsXlsxUseCase.ts
│   │   │       └── ExportQuotationsPdfUseCase.ts
│   │   │
│   │   └── ports/                       # Interfaces de servicios externos (el dominio no los conoce)
│   │       ├── IEmailService.ts
│   │       ├── IFileStorageService.ts
│   │       ├── IImageProcessorService.ts
│   │       └── IAuditLogService.ts
│   │
│   ├── infrastructure/                  # CAPA DE INFRAESTRUCTURA — implementaciones concretas
│   │   ├── repositories/
│   │   │   ├── PrismaQuotationRepository.ts
│   │   │   ├── PrismaUserRepository.ts
│   │   │   ├── PrismaServiceRepository.ts
│   │   │   ├── PrismaCertificationRepository.ts
│   │   │   ├── PrismaJobRepository.ts
│   │   │   └── PrismaContentRepository.ts
│   │   │
│   │   ├── services/
│   │   │   ├── ResendEmailService.ts    # Implementa IEmailService
│   │   │   ├── LocalFileStorageService.ts  # Local dev
│   │   │   ├── S3FileStorageService.ts     # Producción (stub en local)
│   │   │   ├── SharpImageProcessorService.ts  # Implementa IImageProcessorService
│   │   │   └── PrismaAuditLogService.ts
│   │   │
│   │   └── persistence/
│   │       └── prisma.ts                # Singleton Prisma Client
│   │
│   └── presentation/                   # CAPA DE PRESENTACIÓN
│       ├── app/                         # Next.js App Router
│       │   ├── [locale]/
│       │   │   └── (public)/            # Sitio público con i18n
│       │   ├── (admin)/                 # Dashboard sin locale
│       │   └── api/                     # API Routes (solo orquestan Use Cases)
│       │
│       ├── components/
│       │   ├── ui/                      # shadcn/ui — NO modificar
│       │   ├── public/                  # Componentes del sitio público
│       │   ├── admin/                   # Componentes del dashboard
│       │   └── shared/                  # Compartidos
│       │
│       └── lib/
│           ├── auth.ts                  # NextAuth config
│           ├── container.ts             # Inyección de dependencias
│           ├── validations/             # Schemas Zod (DTOs de entrada)
│           └── utils.ts                 # cn(), formatDate(), etc.
│
├── emails/                              # Plantillas React Email
├── messages/
│   ├── es.json
│   └── en.json
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── public/
│   ├── logo.svg
│   ├── logo.png
│   └── og-image.png
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── .env.local                           # Variables locales (no commitear)
├── .env.example                         # Template con keys vacías (sí commitear)
├── CLAUDE.md
├── docker-compose.yml                   # PostgreSQL local
└── package.json
```

### 4.2 Reglas de Importación entre Capas

```typescript
// ✅ CORRECTO — API Route importa Use Case
import { CreateQuotationUseCase } from '@/application/use-cases/quotations/CreateQuotationUseCase'
import { container } from '@/presentation/lib/container'

// ✅ CORRECTO — Use Case importa interfaz de repositorio
import type { IQuotationRepository } from '@/domain/repositories/IQuotationRepository'

// ✅ CORRECTO — Infrastructure implementa interfaz
import { IQuotationRepository } from '@/domain/repositories/IQuotationRepository'
class PrismaQuotationRepository implements IQuotationRepository { ... }

// ❌ INCORRECTO — Use Case importa Prisma directamente
import { db } from '@/infrastructure/persistence/prisma' // NO

// ❌ INCORRECTO — Componente llama a Prisma
import { db } from '@/infrastructure/persistence/prisma' // NO EN COMPONENTES
```

---

## 5. DOMAIN LAYER — ENTIDADES Y REPOSITORIOS

### 5.1 Entidades del Dominio

#### `src/domain/entities/quotation.entity.ts`

```typescript
export type QuotationStatus =
  | 'PENDING'
  | 'REVIEWING'
  | 'QUOTED'
  | 'ACCEPTED'
  | 'REJECTED'

export type ServiceType =
  | 'QUALITY_CONTROL'
  | 'FOOD_SAFETY_AUDITS'
  | 'SANITATION'
  | 'TRAINING'

export class Quotation {
  constructor(
    public readonly id: string,
    public readonly firstName: string,
    public readonly lastName: string,
    public readonly email: string,
    public readonly phone: string | null,
    public readonly company: string,
    public readonly state: string,
    public readonly services: ServiceType[],
    public readonly frequency: string | null,
    public readonly employeeCount: string | null,
    public readonly message: string | null,
    public status: QuotationStatus,
    public readonly locale: string,
    public estimatedPrice: number | null,
    public proposedDate: Date | null,
    public conditions: string | null,
    public internalNotes: string | null,
    public assignedToId: string | null,
    public readonly createdAt: Date,
    public updatedAt: Date,
  ) {}

  get fullName(): string {
    return `${this.firstName} ${this.lastName}`
  }

  canTransitionTo(newStatus: QuotationStatus): boolean {
    const validTransitions: Record<QuotationStatus, QuotationStatus[]> = {
      PENDING:    ['REVIEWING', 'REJECTED'],
      REVIEWING:  ['QUOTED', 'REJECTED'],
      QUOTED:     ['ACCEPTED', 'REJECTED'],
      ACCEPTED:   [],
      REJECTED:   [],
    }
    return validTransitions[this.status].includes(newStatus)
  }

  updateStatus(newStatus: QuotationStatus): void {
    if (!this.canTransitionTo(newStatus)) {
      throw new Error(
        `Invalid transition: ${this.status} → ${newStatus}`
      )
    }
    this.status = newStatus
    this.updatedAt = new Date()
  }
}
```

#### `src/domain/entities/user.entity.ts`

```typescript
export type Role = 'ADMIN' | 'EDITOR' | 'VIEWER'

export class User {
  constructor(
    public readonly id: string,
    public readonly name: string,
    public readonly email: string,
    public readonly role: Role,
    public active: boolean,
    public readonly lastLogin: Date | null,
    public readonly createdAt: Date,
  ) {}

  canAccessDashboard(): boolean {
    return this.active
  }

  canEdit(): boolean {
    return this.active && (this.role === 'ADMIN' || this.role === 'EDITOR')
  }

  canAdmin(): boolean {
    return this.active && this.role === 'ADMIN'
  }
}
```

#### `src/domain/entities/certification.entity.ts`

```typescript
export class Certification {
  constructor(
    public readonly id: string,
    public readonly nameEn: string,
    public readonly nameEs: string,
    public readonly issuer: string,
    public readonly validUntil: Date,
    public readonly s3Key: string,
    public readonly active: boolean,
    public readonly sortOrder: number,
    public readonly createdAt: Date,
  ) {}

  get isValid(): boolean {
    return new Date() < this.validUntil
  }

  get status(): 'VALID' | 'EXPIRED' {
    return this.isValid ? 'VALID' : 'EXPIRED'
  }
}
```

### 5.2 Interfaces de Repositorios

#### `src/domain/repositories/IQuotationRepository.ts`

```typescript
import type { Quotation, QuotationStatus, ServiceType } from '../entities/quotation.entity'

export interface QuotationFilters {
  status?: QuotationStatus[]
  services?: ServiceType[]
  search?: string
  dateFrom?: Date
  dateTo?: Date
  assignedToId?: string
}

export interface PaginatedResult<T> {
  data: T[]
  total: number
  page: number
  limit: number
}

export interface IQuotationRepository {
  create(data: Omit<Quotation, 'id' | 'createdAt' | 'updatedAt'>): Promise<Quotation>
  findById(id: string): Promise<Quotation | null>
  findMany(filters: QuotationFilters, page: number, limit: number): Promise<PaginatedResult<Quotation>>
  update(id: string, data: Partial<Quotation>): Promise<Quotation>
  countByStatus(): Promise<Record<QuotationStatus, number>>
  getConversionRate(from: Date, to: Date): Promise<number>
  getTopServices(from: Date, to: Date, limit: number): Promise<Array<{ service: ServiceType; count: number }>>
}
```

#### `src/domain/repositories/IUserRepository.ts`

```typescript
import type { User, Role } from '../entities/user.entity'

export interface IUserRepository {
  create(data: { name: string; email: string; passwordHash: string; role: Role }): Promise<User>
  findById(id: string): Promise<User | null>
  findByEmail(email: string): Promise<(User & { passwordHash: string }) | null>
  findMany(): Promise<User[]>
  update(id: string, data: Partial<Pick<User, 'name' | 'role' | 'active'>>): Promise<User>
  updateLastLogin(id: string): Promise<void>
  findAdmins(): Promise<User[]>
}
```

#### `src/domain/repositories/IContentRepository.ts`

```typescript
export type ContentStatus = 'DRAFT' | 'PENDING_APPROVAL' | 'PUBLISHED' | 'REJECTED'

export interface ContentBlock {
  id: string
  key: string
  type: string
  valueEs: string
  valueEn: string
  status: ContentStatus
  serviceId: string | null
  publishedAt: Date | null
  createdBy: string
  updatedAt: Date
}

export interface IContentRepository {
  findByKey(key: string): Promise<ContentBlock | null>
  findMany(filters?: { serviceId?: string; status?: ContentStatus }): Promise<ContentBlock[]>
  update(id: string, data: Partial<ContentBlock>): Promise<ContentBlock>
  saveVersion(contentBlockId: string, valueEs: string, valueEn: string, createdBy: string): Promise<void>
  getVersions(contentBlockId: string): Promise<Array<{ id: string; valueEs: string; valueEn: string; createdAt: Date }>>
  revertToVersion(contentBlockId: string, versionId: string): Promise<ContentBlock>
}
```

#### `src/domain/repositories/IJobRepository.ts`

```typescript
export type JobType = 'FULL_TIME' | 'PART_TIME' | 'CONTRACT'

export interface JobPosting {
  id: string
  titleEs: string
  titleEn: string
  descriptionEs: string
  descriptionEn: string
  location: string
  type: JobType
  active: boolean
  createdAt: Date
  updatedAt: Date
}

export interface JobApplication {
  id: string
  jobPostingId: string
  firstName: string
  lastName: string
  email: string
  phone: string
  coverLetter: string | null
  cvFileKey: string
  createdAt: Date
}

export interface IJobRepository {
  findActivePostings(): Promise<JobPosting[]>
  findAllPostings(): Promise<JobPosting[]>
  findById(id: string): Promise<JobPosting | null>
  create(data: Omit<JobPosting, 'id' | 'createdAt' | 'updatedAt'>): Promise<JobPosting>
  update(id: string, data: Partial<JobPosting>): Promise<JobPosting>
  createApplication(data: Omit<JobApplication, 'id' | 'createdAt'>): Promise<JobApplication>
  findApplicationsByJob(jobId: string): Promise<JobApplication[]>
  getTopJobsByApplications(from: Date, to: Date, limit: number): Promise<Array<{ jobId: string; title: string; count: number }>>
}
```

### 5.3 Ports (Interfaces de Servicios Externos)

#### `src/application/ports/IEmailService.ts`

```typescript
export interface SendConfirmationEmailParams {
  to: string
  quotationId: string
  firstName: string
  services: string[]
  locale: 'es' | 'en'
}

export interface SendAdminNotificationParams {
  adminEmails: string[]
  quotationId: string
  company: string
  services: string[]
}

export interface SendWelcomeEmailParams {
  to: string
  name: string
  setPasswordUrl: string
}

export interface IEmailService {
  sendQuotationConfirmation(params: SendConfirmationEmailParams): Promise<void>
  sendAdminNotification(params: SendAdminNotificationParams): Promise<void>
  sendWelcomeEmail(params: SendWelcomeEmailParams): Promise<void>
}
```

#### `src/application/ports/IFileStorageService.ts`

```typescript
export type FileType = 'CERTIFICATION' | 'CV' | 'SERVICE_IMAGE' | 'HOME_IMAGE'

export interface UploadResult {
  key: string
  url: string
}

export interface IFileStorageService {
  upload(file: Buffer, key: string, mimeType: string, type: FileType): Promise<UploadResult>
  getPresignedUrl(key: string, expiresIn: number): Promise<string>
  delete(key: string): Promise<void>
  getPublicUrl(key: string): string
}
```

#### `src/application/ports/IImageProcessorService.ts`

```typescript
export interface ProcessedImage {
  buffer: Buffer
  width: number
  height: number
  sizeBytes: number
}

export interface IImageProcessorService {
  processToWebP(input: Buffer, maxWidth?: number, maxHeight?: number): Promise<ProcessedImage>
}
```

---

## 6. APPLICATION LAYER — USE CASES Y DTOs

### 6.1 DTOs

#### `src/application/dtos/quotation/create-quotation.dto.ts`

```typescript
import { z } from 'zod'

export const CreateQuotationSchema = z.object({
  firstName:     z.string().min(1).max(100),
  lastName:      z.string().min(1).max(100),
  email:         z.string().email(),
  phone:         z.string().optional(),
  company:       z.string().min(1).max(200),
  state:         z.enum(['NJ', 'PA', 'DE', 'CA', 'OTHER']),
  services:      z.array(z.enum(['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION', 'TRAINING'])).min(1),
  frequency:     z.enum(['ONE_TIME', 'MONTHLY', 'QUARTERLY', 'ANNUAL']).optional(),
  employeeCount: z.enum(['1-10', '11-50', '51-200', '200+']).optional(),
  message:       z.string().max(1000).optional(),
  locale:        z.enum(['es', 'en']).default('en'),
  _honeypot:     z.string().max(0, 'Bot detected'),
})

export type CreateQuotationDTO = z.infer<typeof CreateQuotationSchema>
```

#### `src/application/dtos/quotation/quotation-response.dto.ts`

```typescript
import type { QuotationStatus, ServiceType } from '@/domain/entities/quotation.entity'

// Lo que retorna la API pública al crear una cotización
export interface QuotationCreatedResponseDTO {
  id: string
  message: string
}

// Lo que retorna el dashboard (lista)
export interface QuotationListItemDTO {
  id: string
  company: string
  fullName: string
  email: string
  services: ServiceType[]
  status: QuotationStatus
  assignedTo: { id: string; name: string } | null
  createdAt: string
  updatedAt: string
}

// Lo que retorna el dashboard (detalle) — incluye campos internos
export interface QuotationDetailDTO extends QuotationListItemDTO {
  phone: string | null
  state: string
  frequency: string | null
  employeeCount: string | null
  message: string | null
  locale: string
  estimatedPrice: number | null    // Solo Admin y Editor
  proposedDate: string | null      // Solo Admin y Editor
  conditions: string | null        // Solo Admin y Editor
  internalNotes: string | null     // Solo Admin
  auditLog: AuditLogEntryDTO[]
}

export interface AuditLogEntryDTO {
  id: string
  action: string
  oldValue: unknown
  newValue: unknown
  performedBy: string
  createdAt: string
}
```

#### `src/application/dtos/quotation/update-quotation.dto.ts`

```typescript
import { z } from 'zod'

export const UpdateQuotationSchema = z.object({
  status:         z.enum(['PENDING', 'REVIEWING', 'QUOTED', 'ACCEPTED', 'REJECTED']).optional(),
  assignedToId:   z.string().cuid().optional().nullable(),
  estimatedPrice: z.number().positive().optional().nullable(),
  proposedDate:   z.string().datetime().optional().nullable(),
  conditions:     z.string().max(2000).optional().nullable(),
  internalNotes:  z.string().max(2000).optional().nullable(),
})

export type UpdateQuotationDTO = z.infer<typeof UpdateQuotationSchema>
```

### 6.2 Use Cases

#### `src/application/use-cases/quotations/CreateQuotationUseCase.ts`

```typescript
import type { IQuotationRepository } from '@/domain/repositories/IQuotationRepository'
import type { IEmailService } from '@/application/ports/IEmailService'
import type { IAuditLogService } from '@/application/ports/IAuditLogService'
import type { IUserRepository } from '@/domain/repositories/IUserRepository'
import type { CreateQuotationDTO } from '@/application/dtos/quotation/create-quotation.dto'
import type { QuotationCreatedResponseDTO } from '@/application/dtos/quotation/quotation-response.dto'

export class CreateQuotationUseCase {
  constructor(
    private readonly quotationRepo: IQuotationRepository,
    private readonly userRepo: IUserRepository,
    private readonly emailService: IEmailService,
    private readonly auditLogService: IAuditLogService,
  ) {}

  async execute(dto: CreateQuotationDTO): Promise<QuotationCreatedResponseDTO> {
    // 1. Crear la cotización en BD
    const quotation = await this.quotationRepo.create({
      firstName:     dto.firstName,
      lastName:      dto.lastName,
      email:         dto.email,
      phone:         dto.phone ?? null,
      company:       dto.company,
      state:         dto.state,
      services:      dto.services,
      frequency:     dto.frequency ?? null,
      employeeCount: dto.employeeCount ?? null,
      message:       dto.message ?? null,
      status:        'PENDING',
      locale:        dto.locale,
      estimatedPrice: null,
      proposedDate:   null,
      conditions:     null,
      internalNotes:  null,
      assignedToId:   null,
    })

    // 2. Registrar en audit log
    await this.auditLogService.log({
      action:     'QUOTATION_CREATED',
      entityType: 'Quotation',
      entityId:   quotation.id,
      newValue:   { status: 'PENDING' },
    })

    // 3. Email de confirmación al lead (no bloquea si falla)
    this.emailService.sendQuotationConfirmation({
      to:          quotation.email,
      quotationId: quotation.id,
      firstName:   quotation.firstName,
      services:    quotation.services,
      locale:      quotation.locale as 'es' | 'en',
    }).catch(err => console.error('[Email] Confirmation failed:', err))

    // 4. Notificación a admins (no bloquea si falla)
    this.userRepo.findAdmins().then(admins => {
      const adminEmails = admins.map(a => a.email)
      return this.emailService.sendAdminNotification({
        adminEmails,
        quotationId: quotation.id,
        company:     quotation.company,
        services:    quotation.services,
      })
    }).catch(err => console.error('[Email] Admin notification failed:', err))

    return {
      id:      quotation.id,
      message: 'Quotation created successfully',
    }
  }
}
```

#### `src/application/use-cases/quotations/UpdateQuotationUseCase.ts`

```typescript
import type { IQuotationRepository } from '@/domain/repositories/IQuotationRepository'
import type { IAuditLogService } from '@/application/ports/IAuditLogService'
import type { UpdateQuotationDTO } from '@/application/dtos/quotation/update-quotation.dto'
import type { QuotationDetailDTO } from '@/application/dtos/quotation/quotation-response.dto'
import type { Role } from '@/domain/entities/user.entity'

export class UpdateQuotationUseCase {
  constructor(
    private readonly quotationRepo: IQuotationRepository,
    private readonly auditLogService: IAuditLogService,
  ) {}

  async execute(
    id: string,
    dto: UpdateQuotationDTO,
    performedBy: string,
    performedByRole: Role,
    performedByIp: string,
  ): Promise<QuotationDetailDTO> {
    const existing = await this.quotationRepo.findById(id)
    if (!existing) throw new Error('Quotation not found')

    // Validar transición de estado en el dominio
    if (dto.status && dto.status !== existing.status) {
      if (!existing.canTransitionTo(dto.status)) {
        throw new Error(`Invalid status transition: ${existing.status} → ${dto.status}`)
      }
    }

    // Viewer no puede actualizar nada
    if (performedByRole === 'VIEWER') {
      throw new Error('Insufficient permissions')
    }

    // internalNotes solo Admin
    if (dto.internalNotes !== undefined && performedByRole !== 'ADMIN') {
      throw new Error('Only Admin can edit internal notes')
    }

    const oldStatus = existing.status
    const updated = await this.quotationRepo.update(id, dto)

    // Audit log del cambio
    await this.auditLogService.log({
      action:     dto.status ? 'QUOTATION_STATUS_CHANGED' : 'QUOTATION_UPDATED',
      entityType: 'Quotation',
      entityId:   id,
      oldValue:   dto.status ? { status: oldStatus } : null,
      newValue:   dto.status ? { status: dto.status } : dto,
      userId:     performedBy,
      ipAddress:  performedByIp,
    })

    // Mapear a DTO — ocultar internalNotes si no es Admin
    return this.toDetailDTO(updated, performedByRole)
  }

  private toDetailDTO(quotation: any, role: Role): QuotationDetailDTO {
    const base = {
      id:           quotation.id,
      company:      quotation.company,
      fullName:     `${quotation.firstName} ${quotation.lastName}`,
      email:        quotation.email,
      phone:        quotation.phone,
      state:        quotation.state,
      services:     quotation.services,
      frequency:    quotation.frequency,
      employeeCount: quotation.employeeCount,
      message:      quotation.message,
      status:       quotation.status,
      locale:       quotation.locale,
      assignedTo:   quotation.assignedTo,
      createdAt:    quotation.createdAt.toISOString(),
      updatedAt:    quotation.updatedAt.toISOString(),
      estimatedPrice: quotation.estimatedPrice,
      proposedDate: quotation.proposedDate?.toISOString() ?? null,
      conditions:   quotation.conditions,
      internalNotes: role === 'ADMIN' ? quotation.internalNotes : undefined,
      auditLog:     [],
    }
    return base as QuotationDetailDTO
  }
}
```

#### `src/application/use-cases/metrics/GetMetricsUseCase.ts`

```typescript
import type { IQuotationRepository } from '@/domain/repositories/IQuotationRepository'
import type { IJobRepository } from '@/domain/repositories/IJobRepository'
import type { MetricsResponseDTO } from '@/application/dtos/metrics/metrics-response.dto'

export class GetMetricsUseCase {
  constructor(
    private readonly quotationRepo: IQuotationRepository,
    private readonly jobRepo: IJobRepository,
  ) {}

  async execute(): Promise<MetricsResponseDTO> {
    const now = new Date()
    const startOfMonth = new Date(now.getFullYear(), now.getMonth(), 1)
    const startOfLastMonth = new Date(now.getFullYear(), now.getMonth() - 1, 1)
    const endOfLastMonth = new Date(now.getFullYear(), now.getMonth(), 0)

    const [
      topServicesCurrent,
      topServicesLast,
      conversionRateCurrent,
      conversionRateLast,
      topJobs,
    ] = await Promise.all([
      this.quotationRepo.getTopServices(startOfMonth, now, 3),
      this.quotationRepo.getTopServices(startOfLastMonth, endOfLastMonth, 3),
      this.quotationRepo.getConversionRate(startOfMonth, now),
      this.quotationRepo.getConversionRate(startOfLastMonth, endOfLastMonth),
      this.jobRepo.getTopJobsByApplications(startOfMonth, now, 3),
    ])

    return {
      topServices: topServicesCurrent.map(s => ({
        service:  s.service,
        count:    s.count,
        prevCount: topServicesLast.find(p => p.service === s.service)?.count ?? 0,
      })),
      conversionRate:     conversionRateCurrent,
      conversionRatePrev: conversionRateLast,
      topJobs,
    }
  }
}
```

### 6.3 Dependency Injection Container

#### `src/presentation/lib/container.ts`

```typescript
// Contenedor de inyección de dependencias
// El agente DEBE usar este container en todas las API Routes

import { db } from '@/infrastructure/persistence/prisma'
import { PrismaQuotationRepository } from '@/infrastructure/repositories/PrismaQuotationRepository'
import { PrismaUserRepository } from '@/infrastructure/repositories/PrismaUserRepository'
import { PrismaContentRepository } from '@/infrastructure/repositories/PrismaContentRepository'
import { PrismaJobRepository } from '@/infrastructure/repositories/PrismaJobRepository'
import { PrismaCertificationRepository } from '@/infrastructure/repositories/PrismaCertificationRepository'
import { PrismaAuditLogService } from '@/infrastructure/services/PrismaAuditLogService'
import { ResendEmailService } from '@/infrastructure/services/ResendEmailService'
import { LocalFileStorageService } from '@/infrastructure/services/LocalFileStorageService'
import { SharpImageProcessorService } from '@/infrastructure/services/SharpImageProcessorService'

// Repositories
export const quotationRepo = new PrismaQuotationRepository(db)
export const userRepo = new PrismaUserRepository(db)
export const contentRepo = new PrismaContentRepository(db)
export const jobRepo = new PrismaJobRepository(db)
export const certificationRepo = new PrismaCertificationRepository(db)

// Services
export const auditLogService = new PrismaAuditLogService(db)
export const emailService = new ResendEmailService()
export const fileStorageService = new LocalFileStorageService()  // S3FileStorageService en producción
export const imageProcessor = new SharpImageProcessorService()

// Use Case factories — llamar una nueva instancia por request (no singletons)
export const makeCreateQuotationUseCase = () =>
  new CreateQuotationUseCase(quotationRepo, userRepo, emailService, auditLogService)

export const makeUpdateQuotationUseCase = () =>
  new UpdateQuotationUseCase(quotationRepo, auditLogService)

export const makeGetMetricsUseCase = () =>
  new GetMetricsUseCase(quotationRepo, jobRepo)

// ... resto de factories
```

---

## 7. INFRASTRUCTURE LAYER

### 7.1 Prisma Repository — Ejemplo completo

#### `src/infrastructure/repositories/PrismaQuotationRepository.ts`

```typescript
import type { PrismaClient } from '@prisma/client'
import type {
  IQuotationRepository,
  QuotationFilters,
  PaginatedResult,
} from '@/domain/repositories/IQuotationRepository'
import { Quotation } from '@/domain/entities/quotation.entity'

export class PrismaQuotationRepository implements IQuotationRepository {
  constructor(private readonly db: PrismaClient) {}

  async create(data: Omit<Quotation, 'id' | 'createdAt' | 'updatedAt'>): Promise<Quotation> {
    const record = await this.db.quotation.create({ data })
    return this.toDomain(record)
  }

  async findById(id: string): Promise<Quotation | null> {
    const record = await this.db.quotation.findUnique({
      where: { id },
      include: { assignedTo: true },
    })
    return record ? this.toDomain(record) : null
  }

  async findMany(
    filters: QuotationFilters,
    page: number,
    limit: number,
  ): Promise<PaginatedResult<Quotation>> {
    const where = this.buildWhereClause(filters)
    const [data, total] = await Promise.all([
      this.db.quotation.findMany({
        where,
        include: { assignedTo: true },
        orderBy: { createdAt: 'desc' },
        skip: (page - 1) * limit,
        take: limit,
      }),
      this.db.quotation.count({ where }),
    ])
    return { data: data.map(this.toDomain), total, page, limit }
  }

  async update(id: string, data: Partial<Quotation>): Promise<Quotation> {
    const record = await this.db.quotation.update({
      where: { id },
      data: { ...data, updatedAt: new Date() },
      include: { assignedTo: true },
    })
    return this.toDomain(record)
  }

  async countByStatus() {
    const counts = await this.db.quotation.groupBy({
      by: ['status'],
      _count: { id: true },
    })
    return Object.fromEntries(
      counts.map(c => [c.status, c._count.id])
    ) as Record<string, number>
  }

  async getConversionRate(from: Date, to: Date): Promise<number> {
    const [total, accepted] = await Promise.all([
      this.db.quotation.count({ where: { createdAt: { gte: from, lte: to } } }),
      this.db.quotation.count({ where: { createdAt: { gte: from, lte: to }, status: 'ACCEPTED' } }),
    ])
    if (total === 0) return 0
    return Math.round((accepted / total) * 100)
  }

  async getTopServices(from: Date, to: Date, limit: number) {
    // PostgreSQL: unnest del array de services + conteo
    const result = await this.db.$queryRaw<Array<{ service: string; count: bigint }>>`
      SELECT unnest(services) as service, COUNT(*) as count
      FROM quotations
      WHERE "createdAt" >= ${from} AND "createdAt" <= ${to}
      GROUP BY service
      ORDER BY count DESC
      LIMIT ${limit}
    `
    return result.map(r => ({
      service: r.service as any,
      count: Number(r.count),
    }))
  }

  private buildWhereClause(filters: QuotationFilters) {
    return {
      ...(filters.status?.length && { status: { in: filters.status } }),
      ...(filters.search && {
        OR: [
          { company: { contains: filters.search, mode: 'insensitive' as const } },
          { email: { contains: filters.search, mode: 'insensitive' as const } },
        ],
      }),
      ...(filters.dateFrom && { createdAt: { gte: filters.dateFrom } }),
      ...(filters.dateTo && { createdAt: { lte: filters.dateTo } }),
      ...(filters.assignedToId && { assignedToId: filters.assignedToId }),
    }
  }

  private toDomain(record: any): Quotation {
    return new Quotation(
      record.id, record.firstName, record.lastName, record.email,
      record.phone, record.company, record.state, record.services,
      record.frequency, record.employeeCount, record.message,
      record.status, record.locale, record.estimatedPrice,
      record.proposedDate, record.conditions, record.internalNotes,
      record.assignedToId, record.createdAt, record.updatedAt,
    )
  }
}
```

### 7.2 File Storage — Local vs Producción

#### `src/infrastructure/services/LocalFileStorageService.ts`

```typescript
import fs from 'fs/promises'
import path from 'path'
import type { IFileStorageService, FileType, UploadResult } from '@/application/ports/IFileStorageService'

// Usado solo en desarrollo local
// En producción: S3FileStorageService (mismo interface)
export class LocalFileStorageService implements IFileStorageService {
  private readonly uploadDir = path.join(process.cwd(), 'tmp', 'uploads')

  async upload(file: Buffer, key: string, mimeType: string, type: FileType): Promise<UploadResult> {
    const dir = path.join(this.uploadDir, type.toLowerCase())
    await fs.mkdir(dir, { recursive: true })
    const filePath = path.join(dir, key.replace(/\//g, '_'))
    await fs.writeFile(filePath, file)
    return {
      key,
      url: `/api/local-files/${type.toLowerCase()}/${key.replace(/\//g, '_')}`,
    }
  }

  async getPresignedUrl(key: string, expiresIn: number): Promise<string> {
    // En local, retorna URL directa sin expiración
    return `/api/local-files/${key}`
  }

  async delete(key: string): Promise<void> {
    const filePath = path.join(this.uploadDir, key.replace(/\//g, '_'))
    await fs.unlink(filePath).catch(() => {})
  }

  getPublicUrl(key: string): string {
    return `/api/local-files/${key}`
  }
}
```

### 7.3 Email Service

#### `src/infrastructure/services/ResendEmailService.ts`

```typescript
import { Resend } from 'resend'
import type { IEmailService } from '@/application/ports/IEmailService'
import { QuotationConfirmationEs } from '@/emails/confirmation-es'
import { QuotationConfirmationEn } from '@/emails/confirmation-en'
import { AdminNewQuotation } from '@/emails/admin-new-quotation'
import { WelcomeUser } from '@/emails/welcome-user'

const resend = new Resend(process.env.RESEND_API_KEY)
const FROM_EMAIL = process.env.RESEND_FROM_EMAIL!

export class ResendEmailService implements IEmailService {
  async sendQuotationConfirmation(params: any): Promise<void> {
    const Template = params.locale === 'es'
      ? QuotationConfirmationEs
      : QuotationConfirmationEn

    await resend.emails.send({
      from: FROM_EMAIL,
      to: params.to,
      subject: params.locale === 'es'
        ? 'Recibimos tu solicitud de cotización — SaniGlobal'
        : 'We received your quote request — SaniGlobal',
      react: Template({ ...params }),
    })
  }

  async sendAdminNotification(params: any): Promise<void> {
    await resend.emails.send({
      from: FROM_EMAIL,
      to: params.adminEmails,
      subject: `New quotation request — ${params.company}`,
      react: AdminNewQuotation({ ...params }),
    })
  }

  async sendWelcomeEmail(params: any): Promise<void> {
    await resend.emails.send({
      from: FROM_EMAIL,
      to: params.to,
      subject: 'Welcome to SaniGlobal Dashboard',
      react: WelcomeUser({ ...params }),
    })
  }
}
```

---

## 8. PRESENTATION LAYER — API ROUTES Y COMPONENTES

### 8.1 Ejemplo de API Route — Patrón correcto

#### `src/presentation/app/api/quotations/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { CreateQuotationSchema } from '@/application/dtos/quotation/create-quotation.dto'
import { makeCreateQuotationUseCase } from '@/presentation/lib/container'

export async function POST(req: NextRequest) {
  try {
    const body = await req.json()

    // 1. Validar DTO de entrada con Zod
    const parsed = CreateQuotationSchema.safeParse(body)
    if (!parsed.success) {
      return NextResponse.json(
        { error: 'Validation failed', details: parsed.error.flatten() },
        { status: 400 }
      )
    }

    // 2. Instanciar Use Case via container (no lógica de negocio aquí)
    const useCase = makeCreateQuotationUseCase()
    const result = await useCase.execute(parsed.data)

    return NextResponse.json(result, { status: 201 })
  } catch (error) {
    console.error('[POST /api/quotations]', error)
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}
```

#### `src/presentation/app/api/admin/quotations/[id]/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { auth } from '@/presentation/lib/auth'
import { UpdateQuotationSchema } from '@/application/dtos/quotation/update-quotation.dto'
import { makeUpdateQuotationUseCase } from '@/presentation/lib/container'

export async function PATCH(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const session = await auth()
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  if (session.user.role === 'VIEWER') return NextResponse.json({ error: 'Forbidden' }, { status: 403 })

  const body = await req.json()
  const parsed = UpdateQuotationSchema.safeParse(body)
  if (!parsed.success) {
    return NextResponse.json({ error: 'Validation failed', details: parsed.error.flatten() }, { status: 400 })
  }

  const ip = req.headers.get('x-forwarded-for') ?? 'unknown'
  const useCase = makeUpdateQuotationUseCase()

  const result = await useCase.execute(
    params.id,
    parsed.data,
    session.user.id,
    session.user.role,
    ip,
  )

  return NextResponse.json(result)
}
```

### 8.2 Middleware de Autenticación

#### `src/presentation/app/middleware.ts`

```typescript
import { auth } from '@/presentation/lib/auth'
import { NextResponse } from 'next/server'
import createIntlMiddleware from 'next-intl/middleware'

const intlMiddleware = createIntlMiddleware({
  locales: ['es', 'en'],
  defaultLocale: 'en',
  localeDetection: true,
})

export default auth((req) => {
  const { pathname } = req.nextUrl

  // Proteger rutas admin
  if (pathname.startsWith('/admin') && pathname !== '/admin/login') {
    if (!req.auth) {
      const loginUrl = new URL('/admin/login', req.url)
      loginUrl.searchParams.set('callbackUrl', pathname)
      return NextResponse.redirect(loginUrl)
    }
  }

  // i18n para rutas públicas
  if (!pathname.startsWith('/admin') && !pathname.startsWith('/api')) {
    return intlMiddleware(req)
  }

  return NextResponse.next()
})

export const config = {
  matcher: ['/((?!_next|.*\\..*).*)'],
}
```

---

## 9. DESIGN SYSTEM

### 9.1 Paleta de Colores

```css
:root {
  --color-primary:       #1A3A5C;  /* headers, botones primarios */
  --color-primary-mid:   #2E6DA4;  /* links, bordes activos */
  --color-primary-light: #D6E8F7;  /* fondos de secciones */
  --color-accent:        #E8A020;  /* CTAs secundarios, badges */
  --color-accent-light:  #FDF3DC;  /* callouts informativos */
  --color-success:       #1E7E4A;  /* estados positivos */
  --color-danger:        #C0392B;  /* errores, estados negativos */
  --color-gray:          #4A5568;  /* texto secundario */
  --color-gray-light:    #F7F9FC;  /* fondos de página */
  --color-border:        #CBD5E0;  /* bordes */
  --color-white:         #FFFFFF;
  --color-black:         #1A202C;  /* texto principal */
}
```

### 9.2 Tipografía

| Elemento | Fuente | Tamaño | Peso |
|---------|--------|--------|------|
| Display | Inter | 48px | 700 |
| H1 | Inter | 36px | 700 |
| H2 | Inter | 28px | 600 |
| H3 | Inter | 22px | 600 |
| Body | Inter | 16px | 400 |
| Small | Inter | 14px | 400 |
| Code | JetBrains Mono | 14px | 400 |

Cargar desde Google Fonts con `display: swap`. Incluir `latin` y `latin-ext`.

### 9.3 Espaciado — Base 4px

```
--space-1: 4px    --space-2: 8px    --space-3: 12px   --space-4: 16px
--space-6: 24px   --space-8: 32px   --space-12: 48px  --space-16: 64px
--radius-sm: 4px  --radius-md: 8px  --radius-lg: 16px
--max-width: 1280px
```

### 9.4 Motion Design (Emil Kowalski)

```css
/* Easings personalizados — no usar los CSS por defecto */
--ease-out:    cubic-bezier(0.23, 1, 0.32, 1);
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);

/* Duraciones */
/* Micro (hover, focus):    100-150ms */
/* Transición de estado:    200-250ms */
/* Entrada en pantalla:     300-400ms */
/* NUNCA más de 500ms       */
```

Animaciones **aprobadas** para SaniGlobal:
- Progress bar formulario multi-paso (`ease-out`, 250ms)
- Hover en cards de servicios (`scale 1.02`, 150ms)
- Toast notifications con Sonner
- Dropdown del menú (fade + slide, 200ms)
- Cambio de estado en tabla (color transition, 200ms)
- Sidebar mobile (drawer, `ease-drawer`, 300ms)

Animaciones **prohibidas**:
- Parallax en el hero
- Scroll-triggered animations en cada sección
- Loading spinners grandes
- Animaciones de entrada en cada card del grid

Siempre incluir:
```css
@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

### 9.5 Anti-patrones (Impeccable)

```
❌ Cards anidadas dentro de cards
❌ Icono redondeado (rounded-square) encima de cada heading
❌ Gradiente de héroe purple → blue o blue → cyan
❌ Texto gris sobre fondo de color
❌ 3 columnas de feature cards exactamente iguales con emoji
❌ Inter para todo sin distinción (buscar alternativas para display)
❌ font-size < 12px para texto de contenido
❌ line-height < 1.4 en body text
❌ FOUT sin size-adjust override
```

---

## 10. SITEMAP Y NAVEGACIÓN

### 10.1 Rutas del Sistema

| Ruta | Archivo Next.js | Idioma | Acceso | Descripción |
|------|----------------|--------|--------|------------|
| `/` | `app/[locale]/(public)/page.tsx` | ES+EN | Público | Home |
| `/servicios` | `app/[locale]/(public)/servicios/page.tsx` | ES+EN | Público | Índice de servicios |
| `/servicios/[slug]` | `app/[locale]/(public)/servicios/[slug]/page.tsx` | ES+EN | Público | Detalle de servicio |
| `/cotizacion` | `app/[locale]/(public)/cotizacion/page.tsx` | ES+EN | Público | Formulario multi-paso |
| `/cobertura` | `app/[locale]/(public)/cobertura/page.tsx` | ES+EN | Público | Mapa SVG interactivo |
| `/certificaciones` | `app/[locale]/(public)/certificaciones/page.tsx` | ES+EN | Público | Descarga certificaciones |
| `/careers` | `app/[locale]/(public)/careers/page.tsx` | ES+EN | Público | Vacantes y postulaciones |
| `/nosotros` | `app/[locale]/(public)/nosotros/page.tsx` | ES+EN | Público | Sobre la empresa |
| `/contacto` | `app/[locale]/(public)/contacto/page.tsx` | ES+EN | Público | Contacto general |
| `/admin/login` | `app/(admin)/login/page.tsx` | EN | Público | Login dashboard |
| `/admin/dashboard` | `app/(admin)/dashboard/page.tsx` | EN | Auth | Métricas en tiempo real |
| `/admin/cotizaciones` | `app/(admin)/cotizaciones/page.tsx` | EN | Auth | Tabla de cotizaciones |
| `/admin/cotizaciones/[id]` | `app/(admin)/cotizaciones/[id]/page.tsx` | EN | Auth | Detalle cotización |
| `/admin/contenido` | `app/(admin)/contenido/page.tsx` | EN | Admin+Editor | CMS |
| `/admin/contenido/[tipo]/[id]` | `app/(admin)/contenido/[tipo]/[id]/page.tsx` | EN | Admin+Editor | Editor Tiptap |
| `/admin/vacantes` | `app/(admin)/vacantes/page.tsx` | EN | Admin+Editor | Gestión vacantes |
| `/admin/usuarios` | `app/(admin)/usuarios/page.tsx` | EN | Admin | CRUD usuarios |
| `/admin/exportar` | `app/(admin)/exportar/page.tsx` | EN | Admin+Editor | Exportación PDF/Excel |

### 10.2 Navegación Pública — Header

- Logo SVG → enlaza a home
- Links: Servicios (dropdown 3 activos), Cobertura, Certificaciones, Careers, Nosotros, Contacto
- CTA: botón **"Solicitar Cotización"** siempre visible → `/cotizacion`
- Selector `EN | ES` en el extremo derecho
- Mobile: drawer lateral

### 10.3 Dashboard — Sidebar

| Ítem | Ícono | Roles | Ruta |
|------|-------|-------|------|
| Dashboard | `LayoutDashboard` | Todos | `/admin/dashboard` |
| Cotizaciones | `FileText` | Todos | `/admin/cotizaciones` |
| Contenido | `PenSquare` | Admin, Editor | `/admin/contenido` |
| Vacantes | `Briefcase` | Admin, Editor | `/admin/vacantes` |
| Usuarios | `Users` | Admin | `/admin/usuarios` |
| Exportar | `Download` | Admin, Editor | `/admin/exportar` |
| Mi perfil | `User` | Todos | `/admin/perfil` |
| Cerrar sesión | `LogOut` | Todos | `signOut()` |

---

## 11. REQUISITOS FUNCIONALES DETALLADOS

> Cada RF tiene criterio de aceptación en formato **DADO / CUANDO / ENTONCES**.

### 11.1 Internacionalización (i18n)

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-I18N-01 | Detección automática por `Accept-Language`. Si `es` → `/es`. Si `en` o cualquier otro → `/en`. **DADO** navegador en español, **CUANDO** visita el sitio, **ENTONCES** redirige a `/es`. | Alta |
| RF-I18N-02 | Preferencia persiste en cookie `NEXT_LOCALE` (SameSite=Lax, 1 año). **DADO** usuario seleccionó EN, **CUANDO** reabre el navegador, **ENTONCES** carga en inglés. | Alta |
| RF-I18N-03 | Selector de idioma recarga la misma página en el nuevo locale (no va a home). **DADO** usuario en `/es/servicios/auditoria`, **CUANDO** cambia a EN, **ENTONCES** va a `/en/services/audit`. | Alta |
| RF-I18N-04 | Cero strings hardcodeados. Todo en `messages/es.json` y `messages/en.json`. | Alta |
| RF-I18N-05 | Meta tags con `hreflang` para `es` y `en` en todas las páginas públicas. | Alta |

### 11.2 Formulario de Cotización

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-COT-01 | 3 pasos con barra de progreso. Retroceder sin perder datos (RHF modo `all`). | Alta |
| RF-COT-02 | **Paso 1:** Nombre\*, Apellido\*, Email\*, Teléfono, Empresa\*, Estado\* (NJ/PA/DE/CA/Otro). **DADO** Email vacío, **CUANDO** intenta avanzar, **ENTONCES** muestra error inline. | Alta |
| RF-COT-03 | **Paso 2:** Servicios\* (checkboxes múltiples), Frecuencia, Nº empleados. **DADO** ningún servicio seleccionado, **CUANDO** intenta avanzar, **ENTONCES** error "Selecciona al menos un servicio". | Alta |
| RF-COT-04 | **Paso 3:** Mensaje (max 1000), checkbox política privacidad\*, honeypot oculto. **DADO** honeypot con valor, **CUANDO** API recibe, **ENTONCES** retorna 200 sin crear registro. | Alta |
| RF-COT-05 | Al enviar exitosamente → crea en BD con `PENDING`, retorna 201 con `quotationId`. **DADO** envío válido, **CUANDO** procesado, **ENTONCES** aparece en dashboard en < 5s. | Alta |
| RF-COT-06 | Email confirmación al lead vía Resend en el idioma del formulario. **DADO** envío exitoso, **CUANDO** dispara email, **ENTONCES** lead lo recibe en < 2 min. | Alta |
| RF-COT-07 | Email notificación a todos los Admin. Incluye empresa, servicios, link al detalle. | Alta |

### 11.3 Servicios

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-SRV-01 | Servicios cargados desde BD. Al lanzar: 3 activos (QC, Audits, Sanitation). Training inactivo. | Alta |
| RF-SRV-02 | Cada página de servicio: descripción (Tiptap HTML), sub-servicios, estándares, galería (máx 6), FAQ acordeón, CTA a `/cotizacion?servicio=[slug]`. | Alta |
| RF-SRV-03 | CMS permite agregar/quitar servicios sin deploy. Flujo de aprobación requerido. | Alta |

### 11.4 Mapa de Cobertura

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-MAP-01 | `react-simple-maps` + proyección `AlbersUSA`. NJ, PA, DE, CA en `--color-primary`. | Alta |
| RF-MAP-02 | Hover/tap sobre estado cubierto: tooltip con nombre + servicios disponibles. | Media |
| RF-MAP-03 | Estados cubiertos configurables desde CMS sin deploy (ISR revalidation < 60s). | Alta |
| RF-MAP-04 | Responsive. Mobile: pinch-to-zoom con `react-zoom-pan-pinch`. | Alta |

### 11.5 Certificaciones

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-CERT-01 | Lista con nombre, organismo, fecha vigencia, badge Vigente/Vencida (calculado automáticamente). | Alta |
| RF-CERT-02 | PDFs en storage público. URL directa sin login. | Alta |
| RF-CERT-03 | CMS: subir PDF (máx 10MB), editar metadatos, activar/desactivar. Publica en < 60s. | Alta |

### 11.6 Careers

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-CAR-01 | Vacantes activas como cards. Si no hay: mensaje + formulario CV espontáneo. | Alta |
| RF-CAR-02 | Formulario postulación: Nombre\*, Apellido\*, Email\*, Teléfono\*, Carta (max 2000, opcional), CV\* (PDF, máx 10MB). | Alta |
| RF-CAR-03 | CV en storage privado: `careers/{jobId}/{timestamp}-{name}.pdf`. Acceso vía presigned URL (TTL 1h). | Alta |
| RF-CAR-04 | CMS: crear/editar/activar-desactivar vacantes. Ver postulaciones por vacante. | Alta |

### 11.7 Autenticación Dashboard

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-AUTH-01 | Login email + contraseña. bcrypt salt=12. | Alta |
| RF-AUTH-02 | Sesión expira a los 10 min de inactividad. Silencioso → redirect a login. | Alta |
| RF-AUTH-03 | Bloqueo tras 5 intentos fallidos (15 min). `@upstash/ratelimit`. | Alta |
| RF-AUTH-04 | Middleware protege `/admin/*`. Redirect con `?callbackUrl`. | Alta |
| RF-AUTH-05 | RBAC en middleware Y en cada API Route. Viewer: solo GET. Editor: sin `/admin/usuarios`. Admin: todo. | Alta |

### 11.8 Gestión de Cotizaciones (Dashboard)

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-COTADM-01 | TanStack Table v8: paginación server-side (25/pág), ordenamiento, filtros combinables (estado, servicio, fechas, búsqueda texto). | Alta |
| RF-COTADM-02 | Estados con colores: PENDING (gris), REVIEWING (azul), QUOTED (amarillo), ACCEPTED (verde), REJECTED (rojo). Cambio vía dropdown. Registra en AuditLog. | Alta |
| RF-COTADM-03 | Detalle: todos los datos, historial de estados, presupuesto interno (precio, fecha, condiciones), notas internas (solo Admin). | Alta |
| RF-COTADM-04 | Asignación de cotización a usuario. Aparece en columna de tabla. | Media |

### 11.9 CMS

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-CMS-01 | Gestiona: servicios, certificaciones, cobertura, textos del home, vacantes. | Alta |
| RF-CMS-02 | Flujo: `DRAFT` → `PENDING_APPROVAL` → `PUBLISHED` (ISR < 60s) / `REJECTED`. | Alta |
| RF-CMS-03 | Vista previa con Next.js Draft Mode. Token secreto, expira en 1h. | Alta |
| RF-CMS-04 | Historial de versiones: últimas 10 por bloque. Admin puede revertir. | Media |
| RF-CMS-05 | Upload imágenes: Sharp convierte a WebP, máx 1920x1080, entrada 5MB, salida ~200KB. | Alta |

### 11.10 Gestión de Usuarios

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-USR-01 | Admin crea usuario → email de bienvenida con link de contraseña (token, expira 24h). | Alta |
| RF-USR-02 | Admin no puede cambiar su propio rol. UI deshabilita el campo. | Alta |
| RF-USR-03 | Desactivar usuario (soft delete). No pueden autenticarse. Datos preservados. | Alta |
| RF-USR-04 | Tabla: nombre, email, rol (badge), estado, fecha creación, último acceso. | Alta |

### 11.11 Métricas

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-MET-01 | 3 KPI cards con polling SWR cada 30s: top 3 servicios, tasa de conversión, top 3 vacantes por postulaciones. | Alta |
| RF-MET-02 | Comparativa mes actual vs mes anterior. Flecha verde (mejora) o roja (baja). | Alta |
| RF-MET-03 | Datos calculados en BD con queries agregadas. Máximo 30s de delay. | Alta |

### 11.12 Exportación

| ID | Requisito | Prior. |
|----|-----------|--------|
| RF-EXP-01 | Excel (.xlsx) con SheetJS: respeta filtros activos. Columnas definidas en Sección 13. | Alta |
| RF-EXP-02 | PDF con `@react-pdf/renderer` en servidor: portada con logo, filtros, tabla, resumen estadístico. | Alta |
| RF-EXP-03 | Nombre de archivo: `cotizaciones_[estado]_[YYYY-MM].xlsx/.pdf`. | Baja |
| RF-EXP-04 | Generación 100% en servidor. Descarga < 10s para 200 registros. | Alta |

---

## 12. MODELO DE DATOS — PRISMA SCHEMA

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum Role {
  ADMIN
  EDITOR
  VIEWER
}

enum QuotationStatus {
  PENDING
  REVIEWING
  QUOTED
  ACCEPTED
  REJECTED
}

enum ServiceType {
  QUALITY_CONTROL
  FOOD_SAFETY_AUDITS
  SANITATION
  TRAINING
}

enum ContentStatus {
  DRAFT
  PENDING_APPROVAL
  PUBLISHED
  REJECTED
}

enum JobType {
  FULL_TIME
  PART_TIME
  CONTRACT
}

model User {
  id          String    @id @default(cuid())
  name        String
  email       String    @unique
  password    String
  role        Role      @default(VIEWER)
  active      Boolean   @default(true)
  lastLogin   DateTime?
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  sessions    Session[]
  quotations  Quotation[]    @relation("AssignedQuotations")
  auditLogs   AuditLog[]

  @@index([email])
  @@index([role])
  @@index([active])
}

model Quotation {
  id             String          @id @default(cuid())
  firstName      String
  lastName       String
  email          String
  phone          String?
  company        String
  state          String
  services       ServiceType[]
  frequency      String?
  employeeCount  String?
  message        String?
  status         QuotationStatus @default(PENDING)
  locale         String          @default("en")
  estimatedPrice Decimal?
  proposedDate   DateTime?
  conditions     String?
  internalNotes  String?
  assignedToId   String?
  assignedTo     User?           @relation("AssignedQuotations", fields: [assignedToId], references: [id])
  auditLogs      AuditLog[]
  createdAt      DateTime        @default(now())
  updatedAt      DateTime        @updatedAt

  @@index([status])
  @@index([email])
  @@index([company])
  @@index([createdAt])
  @@index([assignedToId])
}

model Service {
  id            String         @id @default(cuid())
  slug          String         @unique
  type          ServiceType    @unique
  active        Boolean        @default(false)
  sortOrder     Int            @default(0)
  contentBlocks ContentBlock[]
  createdAt     DateTime       @default(now())

  @@index([active])
  @@index([slug])
}

model ContentBlock {
  id          String        @id @default(cuid())
  key         String        @unique
  type        String
  valueEs     String
  valueEn     String
  status      ContentStatus @default(DRAFT)
  serviceId   String?
  service     Service?      @relation(fields: [serviceId], references: [id])
  versions    ContentVersion[]
  publishedAt DateTime?
  createdBy   String
  updatedAt   DateTime      @updatedAt

  @@index([key])
  @@index([status])
  @@index([serviceId])
}

model ContentVersion {
  id             String       @id @default(cuid())
  contentBlockId String
  contentBlock   ContentBlock @relation(fields: [contentBlockId], references: [id])
  valueEs        String
  valueEn        String
  createdBy      String
  createdAt      DateTime     @default(now())

  @@index([contentBlockId])
  @@index([createdAt])
}

model Certification {
  id         String   @id @default(cuid())
  nameEn     String
  nameEs     String
  issuer     String
  validUntil DateTime
  fileKey    String
  active     Boolean  @default(true)
  sortOrder  Int      @default(0)
  createdAt  DateTime @default(now())

  @@index([active])
}

model JobPosting {
  id            String           @id @default(cuid())
  titleEs       String
  titleEn       String
  descriptionEs String
  descriptionEn String
  location      String
  type          JobType
  active        Boolean          @default(false)
  applications  JobApplication[]
  createdAt     DateTime         @default(now())
  updatedAt     DateTime         @updatedAt

  @@index([active])
}

model JobApplication {
  id           String     @id @default(cuid())
  jobPostingId String
  jobPosting   JobPosting @relation(fields: [jobPostingId], references: [id])
  firstName    String
  lastName     String
  email        String
  phone        String
  coverLetter  String?
  cvFileKey    String
  createdAt    DateTime   @default(now())

  @@index([jobPostingId])
  @@index([createdAt])
}

model AuditLog {
  id         String   @id @default(cuid())
  action     String
  entityType String
  entityId   String
  oldValue   Json?
  newValue   Json?
  userId     String?
  user       User?    @relation(fields: [userId], references: [id])
  ipAddress  String?
  createdAt  DateTime @default(now())

  @@index([entityType, entityId])
  @@index([userId])
  @@index([createdAt])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  expires      DateTime

  @@index([userId])
  @@index([expires])
}
```

---

## 13. CONTRATO DE API

### 13.1 Endpoints Públicos

| Método | Endpoint | Body/Params | Respuesta | Rate limit |
|--------|---------|------------|-----------|-----------|
| POST | `/api/quotations` | `CreateQuotationDTO` | 201: `{ id, message }` / 400 / 429 | 10 req/min/IP |
| POST | `/api/contact` | `{ name, email, message, _honeypot }` | 201 / 400 / 429 | 10 req/min/IP |
| POST | `/api/careers/apply` | FormData con CV | 201: `{ id }` / 400 / 413 / 415 | 5 req/min/IP |
| GET | `/api/content/[key]` | — | 200: `{ valueEs, valueEn }` / 404 | — |
| GET | `/api/services` | `?locale=es\|en` | 200: `Service[]` | — |
| GET | `/api/services/[slug]` | — | 200: `ServiceDetail` / 404 | — |
| GET | `/api/certifications` | — | 200: `Certification[]` con `downloadUrl` | — |
| GET | `/api/careers` | — | 200: `JobPosting[]` activas | — |
| GET | `/api/coverage` | — | 200: `{ states: [] }` | — |

### 13.2 Endpoints Protegidos Dashboard

| Método | Endpoint | Rol mínimo | Notas |
|--------|---------|-----------|-------|
| GET | `/api/admin/quotations` | VIEWER | `?page&limit&status[]&services[]&search&dateFrom&dateTo` |
| GET | `/api/admin/quotations/[id]` | VIEWER | Detalle con auditLog. `internalNotes` solo Admin |
| PATCH | `/api/admin/quotations/[id]` | EDITOR | `UpdateQuotationDTO` |
| GET | `/api/admin/metrics` | VIEWER | Polling SWR cada 30s |
| GET | `/api/admin/users` | ADMIN | — |
| POST | `/api/admin/users` | ADMIN | `CreateUserDTO` |
| PATCH | `/api/admin/users/[id]` | ADMIN | No puede cambiar su propio rol |
| GET | `/api/admin/content` | EDITOR | `?serviceId&status` |
| PATCH | `/api/admin/content/[id]` | EDITOR | — |
| POST | `/api/admin/content/[id]/approve` | ADMIN | `{ approved: boolean, comment? }` |
| GET | `/api/admin/content/[id]/preview-token` | EDITOR | Token expira en 1h |
| POST | `/api/admin/upload` | EDITOR | FormData con File y tipo |
| GET | `/api/admin/careers` | EDITOR | Todas (activas + inactivas) |
| POST | `/api/admin/careers` | EDITOR | `CreateJobDTO` |
| PATCH | `/api/admin/careers/[id]` | EDITOR | — |
| GET | `/api/admin/careers/[id]/applications` | EDITOR | Con presigned URL del CV |
| GET | `/api/admin/export/xlsx` | EDITOR | Binary stream `.xlsx` |
| GET | `/api/admin/export/pdf` | EDITOR | Binary stream `.pdf` |

### 13.3 Formato de Error Estándar

```typescript
// Todos los errores siguen este formato
interface ApiError {
  error:   string   // Mensaje legible para el humano
  code:    string   // Código técnico (ej: VALIDATION_ERROR, NOT_FOUND, FORBIDDEN)
  details?: unknown // Detalles adicionales (solo en desarrollo)
}
```

---

## 14. MODELO DE SEGURIDAD

### 14.1 Headers HTTP (next.config.js)

```javascript
const securityHeaders = [
  { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains; preload' },
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
]
```

### 14.2 Threat Model STRIDE

| Amenaza | Mitigación |
|---------|-----------|
| Spoofing | bcrypt salt=12, bloqueo 5 intentos, sesiones en BD |
| Tampering | Zod en servidor en todos los endpoints, TypeScript strict |
| Repudiation | AuditLog con userId, IP, timestamp en toda acción del dashboard |
| Info Disclosure CVs | Bucket privado, presigned URL TTL 1h, rol EDITOR mínimo |
| Info Disclosure passwords | bcrypt, nunca retornar campo `password` en API |
| DoS | Rate limiting 10 req/min/IP en endpoints públicos |
| Elevation of privilege | RBAC en middleware + API Routes independientemente |
| CSRF | NextAuth v5 CSRF tokens automáticos |
| SQL Injection | Prisma prepared statements, nunca SQL raw con interpolación |
| XSS en CMS | DOMPurify antes de guardar HTML de Tiptap en BD |

### 14.3 RBAC — Permisos por Rol

| Acción | VIEWER | EDITOR | ADMIN |
|--------|--------|--------|-------|
| Ver cotizaciones | ✅ | ✅ | ✅ |
| Cambiar estado cotización | ❌ | ✅ | ✅ |
| Ver notas internas | ❌ | ❌ | ✅ |
| Editar contenido (CMS) | ❌ | ✅ (propone) | ✅ (aprueba) |
| Gestionar vacantes | ❌ | ✅ | ✅ |
| Exportar datos | ❌ | ✅ | ✅ |
| Gestionar usuarios | ❌ | ❌ | ✅ |
| Aprobar contenido | ❌ | ❌ | ✅ |
| Subir archivos | ❌ | ✅ | ✅ |

---

## 15. ESTRATEGIA DE TESTING

### 15.1 Pirámide

| Nivel | Framework | Cobertura | Qué testear |
|-------|----------|-----------|------------|
| Unitario | Vitest | ≥ 80% lógica de negocio | Entidades de dominio, Use Cases, schemas Zod |
| Integración | Vitest + Prisma test | API Routes críticos | POST /api/quotations, PATCH /admin/quotations, métricas |
| E2E | Playwright | 8 flujos críticos | Chrome + Firefox + Safari |

### 15.2 Tests Unitarios Obligatorios (Domain + Application)

```
tests/unit/domain/quotation.entity.test.ts
  ✓ canTransitionTo() — transiciones válidas e inválidas
  ✓ updateStatus() — lanza error en transición inválida
  ✓ fullName — concatena correctamente

tests/unit/domain/certification.entity.test.ts
  ✓ isValid — retorna true si validUntil > now
  ✓ status — retorna EXPIRED si validUntil < now

tests/unit/application/CreateQuotationUseCase.test.ts
  ✓ Crea cotización con datos válidos
  ✓ Llama a emailService.sendQuotationConfirmation
  ✓ No lanza si emailService falla (fire and forget)
  ✓ Registra en auditLog

tests/unit/application/UpdateQuotationUseCase.test.ts
  ✓ Actualiza estado con transición válida
  ✓ Lanza en transición inválida
  ✓ VIEWER no puede actualizar
  ✓ Solo ADMIN puede editar internalNotes
  ✓ Registra cambio en auditLog
```

### 15.3 Flujos E2E Obligatorios

| ID | Flujo | Resultado esperado |
|----|-------|-------------------|
| E2E-001 | Cotización completa EN | Pantalla éxito, registro PENDING en BD |
| E2E-002 | Cotización completa ES | Pantalla éxito en español, locale=es en BD |
| E2E-003 | Honeypot activo | 200 sin crear registro |
| E2E-004 | Login exitoso | Redirige a `/admin/dashboard` |
| E2E-005 | Login fallido x5 | Mensaje de bloqueo al 6to intento |
| E2E-006 | Cambio estado cotización | AuditLog registra el cambio |
| E2E-007 | Exportar Excel | Archivo `.xlsx` descargado |
| E2E-008 | Viewer sin acceso a usuarios | 403, ítem no visible en sidebar |

### 15.4 Pipeline CI — GitHub Actions

```yaml
# .github/workflows/ci.yml
# Triggers: push a cualquier rama, PR a staging o main
# Jobs:
#   1. lint: ESLint + Prettier check
#   2. typecheck: tsc --noEmit
#   3. unit: vitest run --coverage
#   4. e2e: playwright test (en staging, no en cada push)
# Regla: merge BLOQUEADO si cualquier job falla
```

---

## 16. ENTORNO LOCAL — SETUP COMPLETO

### 16.1 Prerequisites

```bash
node >= 20
npm >= 10
docker + docker-compose
git
```

### 16.2 docker-compose.yml

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: saniglobal
      POSTGRES_PASSWORD: saniglobal_dev
      POSTGRES_DB: saniglobal_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### 16.3 .env.local (no commitear)

```bash
# Base de datos
DATABASE_URL="postgresql://saniglobal:saniglobal_dev@localhost:5432/saniglobal_dev"

# NextAuth
NEXTAUTH_SECRET="dev-secret-change-in-production-32chars"
NEXTAUTH_URL="http://localhost:3000"

# Resend (test mode en local — no envía emails reales)
RESEND_API_KEY="re_test_xxxxxxxxxxxx"
RESEND_FROM_EMAIL="noreply@saniglobalusa.com"
RESEND_ADMIN_EMAIL="admin@saniglobalusa.com"

# AWS (vacías en local — usa LocalFileStorageService)
AWS_ACCESS_KEY_ID=""
AWS_SECRET_ACCESS_KEY=""
AWS_REGION="us-east-1"
AWS_S3_PUBLIC_BUCKET=""
AWS_S3_PRIVATE_BUCKET=""
AWS_CLOUDFRONT_URL=""

# Storage local
FILE_STORAGE_DRIVER="local"   # "s3" en producción
LOCAL_UPLOAD_DIR="./tmp/uploads"

# Rate limiting (deshabilitado en local)
UPSTASH_REDIS_REST_URL=""
UPSTASH_REDIS_REST_TOKEN=""
RATE_LIMIT_ENABLED="false"   # "true" en producción

# App
NEXT_PUBLIC_SITE_URL="http://localhost:3000"
CMS_PREVIEW_SECRET="dev-preview-secret"
```

### 16.4 .env.example (sí commitear)

```bash
DATABASE_URL=""
NEXTAUTH_SECRET=""
NEXTAUTH_URL=""
RESEND_API_KEY=""
RESEND_FROM_EMAIL=""
RESEND_ADMIN_EMAIL=""
AWS_ACCESS_KEY_ID=""
AWS_SECRET_ACCESS_KEY=""
AWS_REGION=""
AWS_S3_PUBLIC_BUCKET=""
AWS_S3_PRIVATE_BUCKET=""
AWS_CLOUDFRONT_URL=""
FILE_STORAGE_DRIVER="local"
LOCAL_UPLOAD_DIR="./tmp/uploads"
UPSTASH_REDIS_REST_URL=""
UPSTASH_REDIS_REST_TOKEN=""
RATE_LIMIT_ENABLED="false"
NEXT_PUBLIC_SITE_URL=""
CMS_PREVIEW_SECRET=""
```

### 16.5 Setup inicial completo

```bash
# 1. Clonar e instalar
git clone <repo>
cd saniglobal
npm install

# 2. Variables de entorno
cp .env.example .env.local
# Editar .env.local con los valores de desarrollo

# 3. Base de datos local
docker-compose up -d

# 4. Migraciones y seed
npx prisma migrate dev --name init
npx prisma db seed

# 5. Instalar shadcn/ui
npx shadcn-ui@latest init
# Seleccionar: TypeScript, Default style, CSS variables, src/ no, app/ sí

# 6. Correr en desarrollo
npm run dev
# → http://localhost:3000 (sitio público)
# → http://localhost:3000/admin/login (dashboard)
# → admin@saniglobalusa.com / ChangeMe123!
```

### 16.6 Seed Inicial (`prisma/seed.ts`)

```typescript
import { PrismaClient } from '@prisma/client'
import bcrypt from 'bcryptjs'

const db = new PrismaClient()

async function main() {
  // Admin user
  await db.user.upsert({
    where: { email: 'admin@saniglobalusa.com' },
    update: {},
    create: {
      name:     'Admin',
      email:    'admin@saniglobalusa.com',
      password: await bcrypt.hash('ChangeMe123!', 12),
      role:     'ADMIN',
      active:   true,
    },
  })

  // Services
  const services = [
    { slug: 'quality-control',   type: 'QUALITY_CONTROL'   as const, active: true,  sortOrder: 1 },
    { slug: 'food-safety-audits', type: 'FOOD_SAFETY_AUDITS' as const, active: true,  sortOrder: 2 },
    { slug: 'sanitation',        type: 'SANITATION'        as const, active: true,  sortOrder: 3 },
    { slug: 'training',          type: 'TRAINING'          as const, active: false, sortOrder: 4 },
  ]

  for (const service of services) {
    await db.service.upsert({
      where: { slug: service.slug },
      update: {},
      create: service,
    })
  }

  // Content blocks — Home
  const blocks = [
    {
      key:     'home.hero.title',
      type:    'text',
      valueEs: 'Inocuidad Alimentaria de Clase Mundial',
      valueEn: 'World-Class Food Safety',
    },
    {
      key:     'home.hero.subtitle',
      type:    'text',
      valueEs: 'Soluciones integrales de calidad, auditoría y saneamiento para la industria de frutas y verduras frescas.',
      valueEn: 'Comprehensive quality, audit and sanitation solutions for the fresh produce industry.',
    },
    {
      key:     'home.cta.primary',
      type:    'text',
      valueEs: 'Solicitar Cotización',
      valueEn: 'Request a Quote',
    },
    {
      key:     'coverage.states',
      type:    'json',
      valueEs: JSON.stringify([
        { code: 'NJ', services: ['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION'] },
        { code: 'PA', services: ['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION'] },
        { code: 'DE', services: ['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION'] },
        { code: 'CA', services: ['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION'] },
      ]),
      valueEn: JSON.stringify([
        { code: 'NJ', services: ['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION'] },
        { code: 'PA', services: ['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION'] },
        { code: 'DE', services: ['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION'] },
        { code: 'CA', services: ['QUALITY_CONTROL', 'FOOD_SAFETY_AUDITS', 'SANITATION'] },
      ]),
    },
  ]

  for (const block of blocks) {
    await db.contentBlock.upsert({
      where: { key: block.key },
      update: {},
      create: { ...block, status: 'PUBLISHED', createdBy: 'seed' },
    })
  }

  console.log('✅ Seed completed')
}

main()
  .catch(console.error)
  .finally(() => db.$disconnect())
```

---

## 17. ARCHITECTURE DECISION RECORDS

### ADR-001: Clean Architecture en Next.js

| | |
|---|---|
| **Contexto** | Next.js App Router facilita mezclar lógica de negocio con presentación. Sin estructura explícita, el agente pondrá queries de Prisma en componentes y API Routes. |
| **Decisión** | Implementar Clean Architecture con 4 capas explícitas en `src/`: domain, application, infrastructure, presentation. |
| **Consecuencias** | El agente debe seguir el orden de importación definido en Sección 4.2. Más archivos, pero código testeable y mantenible. La regla es simple: si necesitas Prisma, estás en infrastructure. Si necesitas Next.js, estás en presentation. |

### ADR-002: Repository Pattern con Prisma

| | |
|---|---|
| **Contexto** | Prisma puede usarse directamente en API Routes, pero eso acopla la presentación a la infraestructura y hace el código intesteable. |
| **Decisión** | Toda interacción con BD pasa por una interfaz de repositorio del dominio, implementada en infrastructure con Prisma. |
| **Consecuencias** | En tests unitarios se mockea la interfaz. En producción usa Prisma. Cambiar de ORM no requiere tocar Use Cases. |

### ADR-003: LocalFileStorageService para desarrollo local

| | |
|---|---|
| **Contexto** | S3 requiere credenciales AWS y acceso a internet. Bloquea el desarrollo local. |
| **Decisión** | `FILE_STORAGE_DRIVER=local` usa `LocalFileStorageService` que guarda en `./tmp/uploads/`. Misma interfaz `IFileStorageService` que `S3FileStorageService`. |
| **Consecuencias** | El agente no necesita configurar AWS para desarrollar localmente. El switch a S3 es cambiar `FILE_STORAGE_DRIVER=s3` en producción. |

### ADR-004: Next.js App Router sobre Pages Router

| | |
|---|---|
| **Contexto** | El proyecto requiere SSR, SSG, ISR y API Routes integradas. |
| **Decisión** | App Router con Server Components por defecto. `'use client'` solo cuando hay interactividad o hooks de estado. |
| **Consecuencias** | Reducción significativa de JS en cliente. Toda lógica de datos en Server Components o API Routes, nunca en Client Components. |

### ADR-005: Sessions en BD sobre JWT puro

| | |
|---|---|
| **Contexto** | JWT no permite invalidación instantánea. Con 2-5 admins, la escalabilidad no es el problema, la seguridad sí. |
| **Decisión** | Sessions en BD via NextAuth v5 + Prisma adapter. Expiración de 10 minutos. |
| **Consecuencias** | Al desactivar un usuario, su sesión queda inválida inmediatamente. La tabla `sessions` necesita índices en `userId` y `expires`. |

### ADR-006: react-simple-maps sobre Google Maps

| | |
|---|---|
| **Contexto** | El mapa solo necesita mostrar estados de EE.UU. con colores y tooltips. Google Maps y Mapbox tienen costos y JS pesado. |
| **Decisión** | `react-simple-maps` con GeoJSON de `topojson/us-atlas`. Sin API key, SVG puro, integrado con CSS variables. |
| **Consecuencias** | Proyección `albersUsa` incluye Alaska y Hawaii en vista compacta. Los estados cubiertos se cargan desde BD vía `/api/coverage`. |

### ADR-007: Vitest sobre Jest

| | |
|---|---|
| **Contexto** | Jest requiere configuración extra para TypeScript. Vitest es nativo con Vite, más rápido, API compatible. |
| **Decisión** | Vitest para unit e integration. Playwright para E2E. |
| **Consecuencias** | El agente no necesita configurar babel-jest ni ts-jest. `vitest.config.ts` mínimo. |

---

## 18. REQUISITOS NO FUNCIONALES

| ID | Requisito | Métrica | Cómo verificar |
|----|-----------|---------|----------------|
| RNF-PERF-01 | Lighthouse Performance | ≥ 90 mobile y desktop | `lighthouse-ci` en CI |
| RNF-PERF-02 | LCP | < 2.5s conexión 4G | Chrome DevTools |
| RNF-PERF-03 | CLS | < 0.1 | Lighthouse |
| RNF-PERF-04 | Carga dashboard | < 1s en 50Mbps | Playwright timing |
| RNF-PERF-05 | Imágenes | Todas WebP, < 200KB | Check en tests |
| RNF-SEO-01 | Meta tags únicos | Cada página | Playwright E2E |
| RNF-SEO-02 | Sitemap.xml | Incluye todas las rutas | GET /sitemap.xml |
| RNF-SEO-03 | JSON-LD | LocalBusiness + Service | Rich Results Test |
| RNF-SEO-04 | hreflang | En todas las páginas | Playwright E2E-002 |
| RNF-ACC-01 | WCAG 2.1 AA | 0 errores críticos axe | axe-playwright |
| RNF-SEC-01 | HTTPS | HSTS habilitado | securityheaders.com |
| RNF-SEC-02 | Passwords | bcrypt salt=12 | Code review |
| RNF-SEC-03 | No exponer datos sensibles | password y cvFileKey nunca en API | Test unitario |
| RNF-MANT-01 | TypeScript strict | 0 errores tsc | CI |
| RNF-MANT-02 | Cobertura tests | ≥ 80% | vitest --coverage |
| RNF-MANT-03 | Linting | 0 errores ESLint/Prettier | CI |

---

## 19. MATRIZ DE TRAZABILIDAD

| Necesidad de negocio | RF | Endpoint | Use Case | Modelo BD | Test |
|---------------------|----|---------|---------|-----------|------|
| Capturar leads | RF-COT-01 a 07 | POST /api/quotations | CreateQuotationUseCase | Quotation | E2E-001, 002, 003 |
| Gestionar cotizaciones | RF-COTADM-01 a 04 | GET+PATCH /api/admin/quotations | Get/UpdateQuotationUseCase | Quotation, AuditLog | E2E-006 |
| Sitio bilingüe | RF-I18N-01 a 05 | GET /api/content/[key] | GetContentUseCase | ContentBlock | E2E-002 |
| Mapa de cobertura | RF-MAP-01 a 04 | GET /api/coverage | GetContentUseCase | ContentBlock | — |
| Certificaciones | RF-CERT-01 a 03 | GET /api/certifications | — | Certification | — |
| Atraer talento | RF-CAR-01 a 04 | POST /api/careers/apply | ApplyToJobUseCase | JobPosting, JobApplication | — |
| Control de acceso | RF-AUTH-01 a 05 | NextAuth handlers | — | User, Session, AuditLog | E2E-004, 005, 008 |
| Editar contenido | RF-CMS-01 a 05 | PATCH /api/admin/content | Update/ApproveContentUseCase | ContentBlock, ContentVersion | — |
| Métricas | RF-MET-01 a 03 | GET /api/admin/metrics | GetMetricsUseCase | Quotation, JobApplication | — |
| Exportación | RF-EXP-01 a 04 | GET /api/admin/export | ExportXlsx/PdfUseCase | Quotation | E2E-007 |
| Gestionar usuarios | RF-USR-01 a 04 | GET+POST+PATCH /api/admin/users | Create/UpdateUserUseCase | User | E2E-008 |

---

## 20. FASES DE DESARROLLO

### Fase 1 — Fundamentos (Sprint 1-2, 4 semanas)

**Objetivo:** Base técnica completa. Sin UI todavía.

```
Entregables:
  ✓ Repo Next.js 14 + TypeScript strict configurado
  ✓ Estructura de carpetas Clean Architecture completa (aunque vacía)
  ✓ docker-compose.yml + .env.local + .env.example
  ✓ Prisma schema completo + primera migración + seed
  ✓ NextAuth v5 configurado con Prisma adapter
  ✓ Container de inyección de dependencias
  ✓ LocalFileStorageService funcionando
  ✓ ResendEmailService en test mode
  ✓ shadcn/ui inicializado
  ✓ GitHub Actions: ci.yml básico (lint + typecheck)
  ✓ Tests unitarios de entidades de dominio (Quotation, User, Certification)

Verificación:
  npm run dev → sin errores
  npx prisma studio → tablas visibles
  npm test → tests de dominio pasan
```

### Fase 2 — Sitio Público (Sprint 3-4, 4 semanas)

**Objetivo:** Sitio público funcional con cotización.

```
Entregables:
  ✓ Home, Nosotros, Contacto
  ✓ Páginas de Servicios (3 activos, dinámico desde BD)
  ✓ Formulario de cotización multi-paso completo
  ✓ CreateQuotationUseCase + emails
  ✓ i18n ES/EN con detección automática
  ✓ SEO: meta tags, sitemap.xml, hreflang, JSON-LD
  ✓ Tests E2E: E2E-001, E2E-002, E2E-003

Verificación:
  Formulario completo → cotización en BD + email en Resend logs
  /es/servicios → contenido en español
  /en/services → contenido en inglés
  Lighthouse ≥ 90
```

### Fase 3 — Cobertura + Certificaciones + Careers (Sprint 5-6, 4 semanas)

```
Entregables:
  ✓ Mapa de cobertura SVG (react-simple-maps)
  ✓ Página de certificaciones con descarga
  ✓ Página de Careers + formulario de postulación
  ✓ ApplyToJobUseCase + LocalFileStorageService para CVs
  ✓ SharpImageProcessorService funcionando
  ✓ Tests E2E ampliados

Verificación:
  Mapa renderiza con 4 estados coloreados
  Descarga de certificación funciona
  Postulación guarda CV en /tmp/uploads/cv/
```

### Fase 4 — Dashboard Core (Sprint 7-8, 4 semanas)

```
Entregables:
  ✓ Layout dashboard con sidebar RBAC
  ✓ Login con NextAuth
  ✓ Tabla de cotizaciones TanStack Table v8
  ✓ Detalle de cotización con cambio de estado
  ✓ GetMetricsUseCase + gráficas Recharts
  ✓ Gestión de usuarios
  ✓ Tests E2E: E2E-004, E2E-005, E2E-006, E2E-007, E2E-008

Verificación:
  Login → dashboard → tabla de cotizaciones visible
  Cambio de estado → AuditLog registrado
  Viewer no puede acceder a /admin/usuarios
```

### Fase 5 — CMS + Exportación + QA Final (Sprint 9-10, 4 semanas)

```
Entregables:
  ✓ CMS completo con Tiptap + flujo de aprobación
  ✓ Vista previa Draft Mode
  ✓ Exportación PDF (@react-pdf/renderer)
  ✓ Exportación Excel (SheetJS)
  ✓ Cobertura de tests ≥ 80%
  ✓ Lighthouse ≥ 90 en todas las páginas
  ✓ /impeccable audit → 0 problemas críticos
  ✓ Revisión STRIDE completa

Verificación:
  Editor propone cambio → Admin aprueba → ISR revalida → cambio visible
  Exportar Excel con filtro activo → archivo correcto
  npm test --coverage → ≥ 80%
```

---

## 21. INSTRUCCIONES PARA AGENTES AUTÓNOMOS

> Esta sección es para Superpowers, Claude Code y cualquier agente que ejecute este proyecto.

### 21.1 Antes de empezar cualquier tarea

```
1. Lee este documento completo (SRS_SDD_SaniGlobal_v3.0.md)
2. Lee CLAUDE.md
3. Carga el skill relevante (Impeccable para UI, Emil para animaciones)
4. Verifica en qué fase del proyecto estás (Sección 20)
5. Ejecuta los pasos en el orden de la Sección 21.3
```

### 21.2 Reglas Absolutas

```
1. NO instalar librerías no listadas en Sección 3.1 sin crear un ADR
2. NO crear API Routes con lógica de negocio — solo instancian Use Cases
3. NO importar Prisma en Domain o Application
4. NO hardcodear strings visibles al usuario
5. NO commitear .env ni .env.local
6. NO usar 'any' en TypeScript
7. NO usar useEffect para fetching de datos (usar Server Components)
8. NO retornar el campo `password` en ninguna respuesta de API
9. NO retornar `cvFileKey` en respuestas públicas
10. SIEMPRE sanitizar HTML de Tiptap con DOMPurify antes de guardar en BD
11. SIEMPRE agregar texto en es.json Y en.json simultáneamente
12. SIEMPRE verificar sesión Y rol en cada API Route protegida
13. SIEMPRE incluir prefers-reduced-motion en cualquier animación nueva
```

### 21.3 Orden de Implementación por Tarea

```
Para cada feature nuevo:
  1. Actualiza el Prisma schema si aplica → npx prisma migrate dev --name [feature]
  2. Crea/actualiza el DTO de entrada en src/application/dtos/
  3. Crea/actualiza la interfaz del repositorio en src/domain/repositories/ si aplica
  4. Crea el Use Case en src/application/use-cases/
  5. Escribe el test unitario del Use Case en tests/unit/
  6. Implementa el Repository en src/infrastructure/repositories/ si aplica
  7. Registra el Use Case en src/presentation/lib/container.ts
  8. Crea el API Route en src/presentation/app/api/
  9. Escribe el test de integración del API Route
  10. Crea los Server Components que consumen el API Route
  11. Crea los Client Components con interactividad
  12. Agrega textos en messages/es.json y messages/en.json
  13. Ejecuta /impeccable audit antes del PR
```

### 21.4 Cómo usar los Skills

```
Cuando construyes cualquier componente de UI:
  → Activa minimalist-skill (Taste Skill) para dirección visual
  → Activa Impeccable en modo "brand" (sitio público) o "product" (dashboard)

Cuando agregas animaciones:
  → Consulta Emil Kowalski skill
  → Usa los easings definidos en Sección 9.4
  → Pregúntate: ¿esta animación ayuda al usuario a entender qué pasó?

Antes de cerrar cada sprint:
  → /impeccable audit → corregir todos los issues críticos
  → /polish → pase final de refinamiento visual
  → /typeset → verificar escala tipográfica

Si el output está truncado:
  → Activa output-skill y regenera
```

### 21.5 Checklist de PR

```
□ tsc --noEmit → 0 errores
□ eslint → 0 errores
□ prettier --check → 0 diferencias
□ vitest run --coverage → ≥ 80% en archivos modificados
□ /impeccable audit → 0 problemas críticos
□ Todos los strings en es.json Y en.json
□ No hay campos sensibles en respuestas de API
□ El PR describe el RF que implementa (ej: "Implements RF-COT-01 to RF-COT-07")
□ Migraciones de Prisma incluidas si hubo cambios en schema
□ prefers-reduced-motion cubierto en animaciones nuevas
□ Interfaces de dominio no tienen dependencias externas
□ Use Cases no importan Prisma ni AWS SDK
```

### 21.6 Ambigüedades Resueltas

| Pregunta | Respuesta |
|---------|-----------|
| ¿Training en el menú al lanzar? | No. `active: false` en seed. Admin activa desde CMS. |
| ¿Dashboard en español? | No. Solo inglés. |
| ¿Qué pasa si Resend falla? | Falla silenciosamente. No revertir la cotización creada. |
| ¿Cuántas versiones de ContentBlock? | 10. Al crear la 11, eliminar la más antigua (FIFO). |
| ¿`estimatedPrice` visible para el cliente? | Nunca. Solo uso interno. |
| ¿Timezone en BD? | UTC. Mostrar en `America/New_York` con date-fns. |
| ¿El mapa incluye Alaska y Hawái? | Sí, en vista compacta con proyección albersUsa. |
| ¿TTL del presigned URL de CVs? | 3600s (1 hora). Generar uno nuevo en cada GET. |
| ¿Tamaño máximo de archivos? | PDFs: 10MB. Imágenes entrada: 5MB. Salida WebP: ~200KB. |
| ¿Emails de múltiples admins? | `RESEND_ADMIN_EMAIL` separado por comas. Parsear con `.split(',').map(e => e.trim())`. |
| ¿Viewer puede ver `estimatedPrice`? | No. Solo Admin y Editor en la vista de detalle. |
| ¿Editor puede ver `internalNotes`? | No. Solo Admin. |
| ¿Dónde se suben los CVs en local? | `./tmp/uploads/cv/` vía LocalFileStorageService. |
| ¿Cómo se activa S3 en producción? | Cambiar `FILE_STORAGE_DRIVER=s3` en `.env`. |
| ¿Rate limiting en local? | Deshabilitado. `RATE_LIMIT_ENABLED=false` en `.env.local`. |

---

*SRS/SDD v3.0 — SaniGlobal USA — Clean Architecture — Mayo 2026*
*Para uso exclusivo de agentes de desarrollo autónomos*
