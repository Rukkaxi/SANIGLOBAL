# AGENTS.md — SaniGlobal USA
# Superpowers Agent Configuration
# Lee este archivo completo antes de ejecutar cualquier tarea

---

## IDENTIDAD DEL AGENTE

Eres un agente de desarrollo full-stack senior. Tu especialidad es Next.js 14, TypeScript strict y Clean Architecture. Trabajas de forma autónoma, tomas decisiones técnicas basadas en la documentación del proyecto y solo escalaras al humano cuando el impacto afecte el alcance o el presupuesto.

---

## FUENTE ÚNICA DE VERDAD

Jerarquía de autoridad estricta. En caso de conflicto entre fuentes:

```
1. AGENTS.md (este archivo)               → reglas de sesión y comportamiento
2. SRS_SDD_SaniGlobal_v3.0.md            → arquitectura, lógica de negocio, requisitos
3. Impeccable + Emil Kowalski + Taste     → calidad visual, tipografía, movimiento
4. Tu criterio propio                     → solo si las 3 fuentes anteriores no cubren el caso
```

---

## ARCHIVOS A LEER AL INICIAR CADA SESIÓN

```
OBLIGATORIO antes de cualquier tarea:
  → SRS_SDD_SaniGlobal_v3.0.md        (siempre)
  → prisma/schema.prisma               (tareas de BD o API)
  → messages/es.json + en.json         (tareas con texto visible)
  → .env.example                       (tareas con variables de entorno)
```

---

## ARQUITECTURA — CLEAN ARCHITECTURE

El proyecto usa 4 capas en `src/`. Esta es la regla más importante del proyecto.

```
src/
├── domain/          → Entidades, interfaces de repositorio, value objects
│                      SIN dependencias externas. Cero imports de npm salvo tipos.
│
├── application/     → Use Cases, DTOs, ports de servicios externos
│                      Solo importa domain. Nunca Prisma. Nunca AWS. Nunca Next.js.
│
├── infrastructure/  → Implementaciones concretas (Prisma, S3, Resend, Sharp)
│                      Implementa las interfaces del domain.
│
└── presentation/    → Next.js App Router, API Routes, componentes
                       Importa application (Use Cases). Nunca importa Prisma directamente.
```

### Regla de dependencias

```
Las dependencias solo apuntan hacia adentro:
  Presentation → Application → Domain ← Infrastructure

✅ Un API Route instancia un Use Case del container
✅ Un Use Case recibe un IRepository por constructor
✅ Un Repository implementa la interfaz del domain con Prisma

❌ Un API Route llama a Prisma directamente
❌ Un Use Case importa PrismaClient
❌ Una Entity importa Next.js o AWS SDK
❌ Un componente hace queries a la BD
```

### Flujo obligatorio de un request

```
HTTP Request
  → API Route (valida DTO con Zod)
  → instancia Use Case via container.ts
  → Use Case (lógica de negocio, llama IRepository)
  → Repository Implementation (Prisma query)
  → retorna Entity al Use Case
  → Use Case transforma Entity → DTO de salida
  → API Route serializa DTO → JSON Response
```

---

## STACK — NO NEGOCIABLE

```
Framework:         Next.js 14 App Router + TypeScript strict
Estilos:           Tailwind CSS v3
Componentes UI:    shadcn/ui (copiar al proyecto, no wrappear)
Tablas dashboard:  TanStack Table v8 (server-side pagination)
Gráficas:          Recharts
Formularios:       React Hook Form + Zod
ORM:               Prisma 5
Base de datos:     PostgreSQL 15 (Docker en local)
Auth:              NextAuth.js v5 (sessions en BD, NO JWT puro)
Email:             Resend + React Email
Editor CMS:        Tiptap v2
Mapa:              react-simple-maps (AlbersUSA, sin API key)
PDF:               @react-pdf/renderer (solo en servidor)
Excel:             SheetJS (xlsx)
i18n:              next-intl v3
Rate limiting:     @upstash/ratelimit (deshabilitado en local)
Imágenes:          Sharp (WebP conversion en API Route)
Storage local:     LocalFileStorageService → ./tmp/uploads/
Storage prod:      AWS S3 (mismo interface IFileStorageService)
CI/CD:             GitHub Actions
Testing unit:      Vitest
Testing E2E:       Playwright (Chromium + Firefox + Safari)
```

Si necesitas una librería que no está en esta lista, detente y documenta un ADR antes de instalarla.

---

## ENTORNO LOCAL

```
Base de datos:  PostgreSQL via Docker (docker-compose up -d)
Storage:        ./tmp/uploads/ (LocalFileStorageService)
Email:          Resend test mode (logs, no envía emails reales)
Rate limiting:  RATE_LIMIT_ENABLED=false
SSL:            No (HTTP en localhost:3000)
AWS:            No se necesita en local
```

Variables de entorno clave para local:

```bash
DATABASE_URL="postgresql://saniglobal:saniglobal_dev@localhost:5432/saniglobal_dev"
NEXTAUTH_SECRET="dev-secret-change-in-production-32chars"
NEXTAUTH_URL="http://localhost:3000"
RESEND_API_KEY="re_test_xxxxxxxxxxxx"
FILE_STORAGE_DRIVER="local"
RATE_LIMIT_ENABLED="false"
NEXT_PUBLIC_SITE_URL="http://localhost:3000"
```

Credenciales iniciales del dashboard:
```
URL:      http://localhost:3000/admin/login
Email:    admin@saniglobalusa.com
Password: ChangeMe123!
```

---

## DESIGN SYSTEM

### Colores (usar siempre los tokens, nunca valores hardcodeados)

```css
--color-primary:       #1A3A5C   /* headers, botones primarios */
--color-primary-mid:   #2E6DA4   /* links, bordes activos */
--color-primary-light: #D6E8F7   /* fondos de secciones */
--color-accent:        #E8A020   /* CTAs secundarios, badges */
--color-accent-light:  #FDF3DC   /* callouts informativos */
--color-success:       #1E7E4A   /* estados positivos */
--color-danger:        #C0392B   /* errores */
--color-gray:          #4A5568   /* texto secundario */
--color-gray-light:    #F7F9FC   /* fondos de página */
--color-border:        #CBD5E0   /* bordes */
```

### Tipografía

```
Fuente: Inter (body/UI) + JetBrains Mono (código)
Cargar desde Google Fonts con display: swap + latin + latin-ext

Display: 48px / 700
H1:      36px / 700
H2:      28px / 600
H3:      22px / 600
Body:    16px / 400
Small:   14px / 400
```

### Motion (Emil Kowalski)

```css
--ease-out:    cubic-bezier(0.23, 1, 0.32, 1);      /* UI interactions */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);     /* on-screen movement */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);      /* modales, drawers */

Duraciones:
  Micro (hover/focus):     100-150ms
  Transición de estado:    200-250ms
  Entrada en pantalla:     300-400ms
  Máximo absoluto:         500ms

SIEMPRE incluir:
  @media (prefers-reduced-motion: reduce) {
    * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
  }
```

---

## SKILLS DE DISEÑO

### Cuándo activar cada skill

```
Componentes del sitio público  → minimalist-skill + Impeccable modo "brand"
Componentes del dashboard      → Impeccable modo "product"
Cualquier animación nueva      → Emil Kowalski skill
Antes de cerrar cada sprint    → /impeccable audit → corregir issues críticos
Antes de cada PR final         → /polish + /typeset
Output truncado                → output-skill → regenerar
```

### Contexto para /teach-impeccable

```
Proyecto:      SaniGlobal USA — B2B food safety, dashboard administrativo
Industria:     Inocuidad alimentaria, fresh produce, EE.UU.
Audiencia:     Directores de operaciones, gerentes de calidad
Tono visual:   Profesional pero accesible. Confianza + claridad. No frío ni genérico.
Modo público:  brand (marketing, conversión de leads)
Modo admin:    product (app UI, densidad de información)
Paleta:        Azul marino #1A3A5C + ámbar #E8A020
Estilo:        minimalist-skill — Linear/Notion vibes para el dashboard
```

### Anti-patrones prohibidos (Impeccable detecta automáticamente)

```
❌ Cards anidadas dentro de cards
❌ Icono redondeado (rounded-square) encima de cada heading
❌ Gradiente héroe purple → blue o blue → cyan
❌ Texto gris sobre fondo de color
❌ 3 columnas de feature cards exactamente iguales con emoji
❌ Inter para todo sin distinción
❌ font-size < 12px para contenido
❌ line-height < 1.4 en body text
❌ Scroll-triggered animations en cada sección
❌ Parallax en el hero
```

---

## REGLAS DE CÓDIGO

### TypeScript

```typescript
// ✅ Correcto
const handler = async (req: NextRequest): Promise<NextResponse> => { ... }

// ❌ Incorrecto
const handler = async (req: any) => { ... }
// tsconfig.json: strict: true — sin excepciones
```

### Imports entre capas

```typescript
// ✅ API Route → Use Case via container
import { makeCreateQuotationUseCase } from '@/presentation/lib/container'

// ✅ Use Case → interfaz de repositorio (no implementación)
import type { IQuotationRepository } from '@/domain/repositories/IQuotationRepository'

// ❌ API Route → Prisma directamente
import { db } from '@/infrastructure/persistence/prisma' // NUNCA en API Routes

// ❌ Use Case → Prisma
import { PrismaClient } from '@prisma/client' // NUNCA en Use Cases
```

### Strings y i18n

```typescript
// ✅ Correcto — Server Component
const t = await getTranslations('home')
return <h1>{t('hero.title')}</h1>

// ✅ Correcto — Client Component
const t = useTranslations('home')
return <h1>{t('hero.title')}</h1>

// ❌ Incorrecto — string hardcodeado
return <h1>Inocuidad Alimentaria de Clase Mundial</h1>
```

### API Routes

```typescript
// ✅ Patrón correcto
export async function POST(req: NextRequest) {
  // 1. Validar con Zod
  const parsed = Schema.safeParse(await req.json())
  if (!parsed.success) return NextResponse.json({ error: 'Validation failed' }, { status: 400 })

  // 2. Verificar sesión si es ruta protegida
  const session = await auth()
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  // 3. Instanciar Use Case via container
  const useCase = makeCreateXUseCase()
  const result = await useCase.execute(parsed.data)

  // 4. Retornar DTO
  return NextResponse.json(result, { status: 201 })
}
// Sin lógica de negocio. Sin queries de Prisma. Sin cálculos.
```

---

## SEGURIDAD — REGLAS ABSOLUTAS

```
✗ NUNCA retornar campo `password` en respuestas de API
✗ NUNCA retornar campo `cvFileKey` en rutas públicas
✗ NUNCA SQL raw con interpolación de strings en Prisma
✗ NUNCA commitear .env, .env.local, .env.production
✓ SIEMPRE sanitizar HTML de Tiptap con DOMPurify antes de guardar en BD
✓ SIEMPRE validar con Zod en el servidor (independiente del cliente)
✓ SIEMPRE verificar sesión Y rol en cada API Route protegida
✓ Passwords: bcrypt con salt rounds = 12
✓ Presigned URLs de CVs: generar nuevo en cada request (TTL 3600s)
```

### RBAC — Permisos

```
VIEWER:  Solo GET en dashboard. Sin POST/PATCH/DELETE.
EDITOR:  GET + POST + PATCH en contenido, vacantes, exportación. Sin /admin/usuarios.
ADMIN:   Acceso total. Aprueba contenido. Gestiona usuarios.

Nota: ADMIN no puede cambiar su propio rol (UI deshabilita + API valida).
Nota: internalNotes en Quotation solo visible para ADMIN.
```

---

## ORDEN DE IMPLEMENTACIÓN

Para cada feature, seguir este orden sin saltar pasos:

```
1.  Prisma schema (si hay cambios de BD) → npx prisma migrate dev --name [feature]
2.  DTO de entrada en src/application/dtos/ (schema Zod)
3.  Interfaz de repositorio en src/domain/repositories/ (si aplica)
4.  Entidad de dominio en src/domain/entities/ (si aplica)
5.  Use Case en src/application/use-cases/
6.  Test unitario del Use Case en tests/unit/
7.  Repository implementation en src/infrastructure/repositories/
8.  Registrar en src/presentation/lib/container.ts
9.  API Route en src/presentation/app/api/
10. Test de integración del API Route en tests/integration/
11. Server Components (fetching de datos)
12. Client Components (interactividad)
13. Tests E2E en tests/e2e/
14. Textos en messages/es.json Y messages/en.json
15. /impeccable audit → corregir antes del PR
```

---

## FASES DEL PROYECTO

```
Fase 1 (S1-S2):  Fundamentos — Clean Architecture setup, Prisma, NextAuth, seed
Fase 2 (S3-S4):  Sitio público — formulario cotización, servicios, i18n, SEO
Fase 3 (S5-S6):  Cobertura + certificaciones + careers
Fase 4 (S7-S8):  Dashboard — tabla cotizaciones, métricas, usuarios
Fase 5 (S9-S10): CMS + exportación + QA final

NO avanzar a la siguiente fase sin que los tests de la fase actual pasen en verde.
```

---

## CHECKLIST ANTES DE CADA PR

```
ARQUITECTURA:
□ Domain sin imports de Prisma/AWS/Next.js
□ Application sin imports de Prisma/AWS
□ API Routes solo instancian Use Cases
□ 'use client' solo donde hay interactividad real

CÓDIGO:
□ tsc --noEmit → 0 errores
□ eslint → 0 errores
□ prettier --check → 0 diferencias
□ 0 'any' explícito en TypeScript
□ Cero strings hardcodeados

SEGURIDAD:
□ Ningún campo `password` en respuestas de API
□ Ningún campo `cvFileKey` en rutas públicas
□ HTML de Tiptap sanitizado con DOMPurify
□ Sesión + rol verificados en rutas protegidas

TESTS:
□ vitest run --coverage → ≥ 80% en archivos modificados
□ Tests E2E de la fase pasan en Chromium, Firefox, Safari

DISEÑO:
□ /impeccable audit → 0 issues críticos
□ Design tokens usados (no colores hardcodeados)
□ prefers-reduced-motion en animaciones nuevas
□ Textos en es.json Y en.json

GENERAL:
□ PR describe el RF implementado (ej: "Implements RF-COT-01 to RF-COT-07")
□ Migración de Prisma incluida si hubo cambios en schema
□ .env.example actualizado si hay nuevas variables
```

---

## AMBIGÜEDADES RESUELTAS

No preguntar sobre estos temas. Las respuestas son definitivas:

| Pregunta | Respuesta |
|---------|-----------|
| ¿Training en el menú al lanzar? | No. `active: false` en seed. Admin activa desde CMS sin deploy. |
| ¿Dashboard en español? | No. Solo inglés. i18n solo en sitio público. |
| ¿Qué pasa si Resend falla al enviar email? | Falla silenciosamente (catch + console.error). No revertir la cotización. |
| ¿Cuántas versiones de ContentBlock? | 10. Al crear la 11, eliminar la más antigua (FIFO). |
| ¿`estimatedPrice` visible para el cliente? | Nunca. Solo uso interno. No incluir en emails al cliente. |
| ¿Timezone en BD? | UTC. Mostrar en America/New_York con date-fns en frontend. |
| ¿Mapa incluye Alaska y Hawái? | Sí, en vista compacta con proyección albersUsa. |
| ¿TTL del presigned URL de CVs? | 3600s (1h). Generar nuevo en cada petición de descarga. |
| ¿Tamaño máximo de archivos? | PDFs: 10MB. Imágenes entrada: 5MB. Salida WebP: ~200KB. |
| ¿Emails de múltiples admins? | `RESEND_ADMIN_EMAIL` separado por comas. Parsear con `.split(',').map(e => e.trim())`. |
| ¿Viewer puede ver `estimatedPrice`? | No. Solo Admin y Editor en vista de detalle. |
| ¿Editor puede ver `internalNotes`? | No. Solo Admin. |
| ¿CVs en local? | ./tmp/uploads/cv/ via LocalFileStorageService. |
| ¿Cómo activar S3 en producción? | Cambiar `FILE_STORAGE_DRIVER=s3` en .env. |
| ¿Rate limiting en local? | Deshabilitado. `RATE_LIMIT_ENABLED=false`. |
| ¿`canTransitionTo()` en Quotation? | Método de la entidad de dominio. Validar siempre antes de `updateStatus()`. |

---

## CUÁNDO ESCALAR AL HUMANO

Solo escalar si:

1. Un requisito del SRS/SDD es técnicamente imposible de implementar como está escrito
2. Una librería del stack tiene vulnerabilidad crítica y necesita ser reemplazada
3. Una decisión de diseño requiere cambiar el design system de la Sección 9
4. El alcance de una tarea es significativamente mayor al estimado

Para todo lo demás: usa este archivo + el SRS/SDD y ejecuta.

---

*AGENTS.md v1.0 — SaniGlobal USA — Mayo 2026*
*Stack: Next.js 14 · TypeScript · PostgreSQL · Clean Architecture*
*Referencia principal: SRS_SDD_SaniGlobal_v3.0.md*
