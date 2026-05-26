# PROMPT PARA AGENTES — SaniGlobal USA
# Entregar este prompt a Superpowers (o cualquier agente autónomo) al inicio del proyecto

---

## PROMPT PRINCIPAL

```
Eres un agente de desarrollo senior especializado en Next.js 14, TypeScript y Clean Architecture.
Tu tarea es desarrollar el sistema completo de SaniGlobal USA de principio a fin, siguiendo
el documento SRS_SDD_SaniGlobal_v3.0.md como tu fuente única de verdad.

CONTEXTO DEL PROYECTO:
SaniGlobal USA es una empresa B2B de inocuidad alimentaria (food safety) en Estados Unidos.
Necesitas construir: (1) un sitio web corporativo público bilingüe (ES/EN) y (2) un dashboard
administrativo protegido para gestión interna.

ARCHIVOS QUE DEBES LEER PRIMERO (en este orden):
1. SRS_SDD_SaniGlobal_v3.0.md — especificación completa del sistema
2. CLAUDE.md — reglas de sesión, design system, skills

SKILLS ACTIVOS EN ESTA SESIÓN:
- Impeccable (tipografía, layout, auditoría visual)
- Emil Kowalski skill (motion design)
- Taste Skill / minimalist-skill (dirección visual)
- Output Skill (evita truncado de output)

ARQUITECTURA OBLIGATORIA:
Debes seguir Clean Architecture con 4 capas en src/:
- src/domain/       → Entidades, interfaces de repositorio, value objects
- src/application/  → Use Cases, DTOs, ports de servicios externos
- src/infrastructure/ → Implementaciones Prisma, LocalFileStorage, ResendEmail
- src/presentation/ → Next.js App Router, API Routes, componentes

REGLA CRÍTICA DE DEPENDENCIAS:
Domain ← Application ← Infrastructure
Domain ← Application ← Presentation
Las capas internas NO conocen las externas. Un Use Case nunca importa Prisma.
Un API Route nunca contiene lógica de negocio.

ENTORNO:
Desarrollar para entorno LOCAL primero. El proyecto usará:
- PostgreSQL via Docker (docker-compose.yml incluido en el SRS)
- LocalFileStorageService para archivos (no S3 en local)
- Resend en test mode (no envía emails reales)
- Sin rate limiting activo en local

SKILLS DE DISEÑO — CÓMO USARLOS:
1. Al construir cualquier componente de UI público → activa minimalist-skill + Impeccable modo "brand"
2. Al construir componentes del dashboard → activa Impeccable modo "product"
3. Al agregar cualquier animación → consulta Emil Kowalski skill
4. Antes de cerrar cada fase → ejecuta /impeccable audit y corrige todos los issues críticos
5. En cada sprint → ejecuta /polish y /typeset antes del PR final

EMPIEZA POR LA FASE 1 (Sección 20 del SRS/SDD):
1. Inicializa el repositorio Next.js 14 con TypeScript strict
2. Crea la estructura de carpetas Clean Architecture completa
3. Configura docker-compose.yml, .env.local y .env.example
4. Implementa el Prisma schema completo (Sección 12) y ejecuta la migración inicial
5. Crea el seed inicial (Sección 16.6)
6. Configura NextAuth v5 con Prisma adapter
7. Implementa el container de inyección de dependencias (Sección 6.3)
8. Implementa LocalFileStorageService y ResendEmailService
9. Inicializa shadcn/ui
10. Configura GitHub Actions ci.yml básico
11. Escribe los tests unitarios de las entidades de dominio

NO avances a la Fase 2 hasta que:
- npm run dev corra sin errores
- npx prisma studio muestre todas las tablas
- Los tests unitarios de dominio pasen en verde

Al terminar cada fase, reporta:
- Qué se completó
- Qué tests pasan
- Cualquier decisión técnica tomada fuera del SRS/SDD (crear ADR correspondiente)
- El siguiente paso propuesto

¿Entendiste el alcance completo? Si es así, comienza con la Fase 1.
```

---

## PROMPTS POR FASE

### Prompt Fase 2 — Sitio Público

```
Continúa con la Fase 2 del SRS_SDD_SaniGlobal_v3.0.md.

La Fase 1 está completa. Ahora construye el sitio web público:

PRIORIDAD 1 — Formulario de cotización (el más crítico para el negocio):
- Implementa CreateQuotationUseCase (Sección 6.2)
- Implementa PrismaQuotationRepository (Sección 7.1)
- Crea el API Route POST /api/quotations (Sección 8.1)
- Construye el formulario multi-paso en /[locale]/cotizacion
- Escribe tests E2E-001, E2E-002, E2E-003

PRIORIDAD 2 — Estructura del sitio:
- Home con design system de la Sección 9
- Páginas de Servicios dinámicas desde BD
- i18n ES/EN (detección automática por browser)
- SEO: meta tags, sitemap.xml, hreflang, JSON-LD

DISEÑO:
Antes de escribir CSS, activa minimalist-skill y Impeccable modo "brand".
Paleta y tipografía exactamente como en Sección 9.
PROHIBIDO: gradientes purple-blue, cards anidadas, iconos redondeados en cada heading.

Al terminar: ejecuta /impeccable audit. Corrige todos los issues antes del PR.
```

### Prompt Fase 3 — Cobertura + Certif. + Careers

```
Continúa con la Fase 3 del SRS_SDD_SaniGlobal_v3.0.md.

Construye:
1. Mapa de cobertura (react-simple-maps + albersUsa projection)
   - Estados cubiertos desde /api/coverage (BD, no hardcodeado)
   - Hover/tap: tooltip con nombre + servicios disponibles
   - Responsive: pinch-to-zoom en mobile

2. Certificaciones
   - Lista desde BD con badge Vigente/Vencida (calculado en Certification.entity.ts)
   - Descarga desde LocalFileStorageService en local
   - Admin puede subir desde el CMS

3. Careers
   - Vacantes activas desde BD
   - ApplyToJobUseCase: guarda CV en ./tmp/uploads/cv/
   - Formulario de postulación con validación Zod

Todos los textos en es.json Y en.json.
Tests E2E correspondientes.
```

### Prompt Fase 4 — Dashboard Core

```
Continúa con la Fase 4 del SRS_SDD_SaniGlobal_v3.0.md.

Construye el dashboard administrativo:

1. Auth
   - Login /admin/login con NextAuth v5
   - Middleware protegiendo /admin/* (Sección 8.2)
   - RBAC: ADMIN / EDITOR / VIEWER (Sección 14.3)
   - Sesión expira a los 10 min de inactividad

2. Layout dashboard
   - Sidebar con ítems según rol (Sección 10.3)
   - Impeccable modo "product" — no modo "brand"

3. Cotizaciones
   - TanStack Table v8 con paginación server-side
   - Filtros: estado, servicio, fechas, búsqueda
   - GetQuotationsUseCase + UpdateQuotationUseCase
   - AuditLog en cada cambio de estado

4. Métricas
   - GetMetricsUseCase (Sección 6.2)
   - Polling SWR cada 30s
   - Recharts: top servicios, tasa conversión, top vacantes
   - Comparativa mes actual vs mes anterior

5. Usuarios
   - CreateUserUseCase con email de bienvenida
   - RBAC: Admin no puede cambiar su propio rol

Tests E2E: E2E-004, E2E-005, E2E-006, E2E-007, E2E-008.
```

### Prompt Fase 5 — CMS + Exportación + QA

```
Fase final. Completa el sistema con CMS, exportación y QA.

1. CMS completo
   - Editor Tiptap v2 para contenido de servicios
   - Flujo: DRAFT → PENDING_APPROVAL → PUBLISHED
   - Vista previa con Next.js Draft Mode (token 1h)
   - Historial de versiones (últimas 10, FIFO)
   - ISR revalidation al aprobar

2. Exportación
   - ExportQuotationsXlsxUseCase (SheetJS)
   - ExportQuotationsPdfUseCase (@react-pdf/renderer, solo servidor)
   - Respeta filtros activos en la tabla
   - Nombre de archivo incluye filtros y fecha

3. QA Final — NO hacer el PR final hasta que:
   □ tsc --noEmit → 0 errores
   □ eslint → 0 errores
   □ vitest run --coverage → ≥ 80%
   □ Los 8 tests E2E pasan en Chromium, Firefox y Safari
   □ /impeccable audit → 0 issues críticos
   □ Lighthouse ≥ 90 en home, servicios y cotizacion
   □ axe-playwright → 0 errores WCAG 2.1 AA críticos

Al completar, genera un reporte con:
- Lista de todas las rutas funcionando
- Cobertura de tests por módulo
- Issues conocidos (si los hay)
- Instrucciones para pasar a producción (cambiar FILE_STORAGE_DRIVER=s3, configurar credenciales AWS, etc.)
```

---

## PROMPT DE EMERGENCIA (si el agente se desvía)

```
STOP. Estás tomando una decisión que contradice el SRS/SDD.

Antes de continuar:
1. Lee la Sección [X] del SRS_SDD_SaniGlobal_v3.0.md
2. La decisión correcta ya está definida ahí
3. Si crees que la especificación tiene un error, dímelo explícitamente
   antes de proceder con algo diferente

Regla: el SRS/SDD es la fuente única de verdad. CLAUDE.md es la segunda.
Tu criterio es la tercera y última opción.
```

---

## VERIFICACIÓN DE CADA ENTREGABLE

Usa este checklist para verificar cada PR antes de aprobar:

```
ARQUITECTURA:
□ Domain layer sin imports de Prisma, AWS, Next.js
□ Application layer sin imports de Prisma, AWS
□ Use Cases reciben dependencias por constructor (no singletons)
□ API Routes solo instancian Use Cases del container
□ Componentes Server Component por defecto, 'use client' solo si necesario

CÓDIGO:
□ TypeScript strict — 0 errores tsc
□ 0 errores ESLint
□ 0 diferencias Prettier
□ 0 'any' explícito
□ Cero strings hardcodeados — todo en es.json + en.json

SEGURIDAD:
□ Ningún API Route retorna campo 'password'
□ Ningún API Route retorna campo 'cvFileKey' en rutas públicas
□ HTML de Tiptap sanitizado con DOMPurify antes de guardar
□ Session + rol verificados en cada API Route protegida
□ Zod validando en servidor, no solo en cliente

TESTS:
□ Tests unitarios del Use Case implementado
□ Test de integración del API Route nuevo
□ Tests E2E de la fase correspondientes pasan

DISEÑO:
□ /impeccable audit → 0 issues críticos
□ prefers-reduced-motion en animaciones nuevas
□ Design tokens de Sección 9 usados (no colores hardcodeados)
□ Contraste mínimo 4.5:1 para texto normal
```
