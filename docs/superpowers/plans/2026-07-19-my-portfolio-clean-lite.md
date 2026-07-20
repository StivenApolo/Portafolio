# My Portfolio Clean Lite Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Construir y publicar un portafolio profesional bilingüe, administrable y seguro para Stiven Alexander Apolo Parra.

**Architecture:** Monolito modular Next.js organizado con Clean Lite por feature. Cada feature mantiene juntas sus reglas, casos de uso, adaptadores y presentación; las dependencias apuntan desde infraestructura y presentación hacia contratos y lógica pura, sin imponer capas vacías a módulos simples.

**Tech Stack:** Next.js App Router, TypeScript, Tailwind CSS, Supabase PostgreSQL/Auth/Storage, Zod, Resend, Vitest, Testing Library, Playwright, GitHub y Vercel.

## Global Constraints

- Node.js 20 y npm.
- TypeScript estricto y alias `@/*`.
- Idiomas `es` y `en`; español es el predeterminado.
- Diseño claro minimalista con azul profundo como único acento principal.
- WCAG AA, navegación por teclado y diseño responsive desde móvil.
- Un único administrador identificado mediante `ADMIN_USER_ID`.
- Ninguna clave real se versiona ni se expone al navegador.
- Foto y CV reales se integran; solo se precargan datos verificables del CV.
- El repositorio remoto será público: `StivenApolo/My_Portfolio`.
- TDD para reglas, casos de uso, validaciones, endpoints y flujos críticos.

## Architectural Boundaries

```text
src/
├── app/                         # Composition root: rutas, layouts, route handlers
├── features/
│   ├── profile/
│   ├── projects/
│   ├── skills/
│   ├── experience/
│   ├── education/
│   ├── contact/
│   └── auth/
├── shared/
│   ├── domain/                  # Result, errores y tipos transversales
│   ├── infrastructure/          # Supabase, Resend, env y logging
│   ├── presentation/            # UI realmente reutilizable
│   └── i18n/                    # Locale y diccionarios del sistema
└── types/                       # Tipos generados de base de datos
```

Cada feature podrá contener `domain`, `application`, `infrastructure` y `presentation`. Una carpeta se crea solo si tiene responsabilidad real. Las mutaciones y operaciones con reglas usan casos de uso; las lecturas públicas simples usan servicios de consulta tipados. `domain` no importa React, Next.js, Supabase ni Resend. `app` solo compone dependencias y traduce HTTP/sesión hacia casos de uso.

---

### Task 1: Project foundation and quality gates

**Files:**
- Create: `package.json`, `next.config.ts`, `tsconfig.json`, `vitest.config.ts`, `playwright.config.ts`
- Create: `src/app/layout.tsx`, `src/app/globals.css`, `src/app/page.tsx`
- Create: `.env.example`, `.gitignore`, `src/test/setup.ts`
- Move: `StivenApolo.jpg` → `public/images/stiven-apolo.jpg`
- Move: `Apolo_Stiven_CV2026.pdf` → `public/documents/stiven-apolo-cv-2026.pdf`

**Interfaces:**
- Produces scripts `dev`, `lint`, `typecheck`, `test`, `test:e2e` y `build`.
- Produces alias `@/*` → `src/*`.

- [ ] **Step 1: Scaffold Next.js** con App Router, TypeScript, Tailwind, ESLint, `src/` y npm sin sobrescribir `docs/` ni los activos.
- [ ] **Step 2: Add failing smoke tests** para el layout raíz y la redirección futura de `/` a `/es`.
- [ ] **Step 3: Configure Vitest and Playwright** con entorno jsdom, Testing Library y servidor local de Next.js.
- [ ] **Step 4: Add environment contract** con nombres vacíos para Supabase, Resend, administrador y URL pública; validar que `.env.local` esté ignorado.
- [ ] **Step 5: Normalize assets** a nombres web estables y comprobar MIME, dimensiones de imagen y apertura del PDF.
- [ ] **Step 6: Run quality gates:** `npm run lint`, `npm run typecheck`, `npm run test`, `npm run build`; todos deben finalizar con código 0.
- [ ] **Step 7: Commit:** `chore: initialize Next.js portfolio foundation`.

### Task 2: Shared kernel, environment and i18n

**Files:**
- Create: `src/shared/domain/result.ts`, `src/shared/domain/app-error.ts`
- Create: `src/shared/infrastructure/env.ts`
- Create: `src/shared/i18n/config.ts`, `src/shared/i18n/dictionaries/es.ts`, `src/shared/i18n/dictionaries/en.ts`
- Create: `src/app/[locale]/layout.tsx`, `src/middleware.ts`
- Test: `src/shared/**/*.test.ts`, `src/middleware.test.ts`

**Interfaces:**
- Produces `type Locale = "es" | "en"`.
- Produces `Result<T, E> = { ok: true; value: T } | { ok: false; error: E }`.
- Produces `getDictionary(locale: Locale)` y `isLocale(value: string): value is Locale`.

- [ ] **Step 1: Write failing tests** para `Result`, locales válidos, diccionarios completos y redirección `/` → `/es`.
- [ ] **Step 2: Implement the shared contracts** sin dependencias de framework en `shared/domain`.
- [ ] **Step 3: Implement typed dictionaries** con las mismas claves en español e inglés.
- [ ] **Step 4: Implement locale routing** rechazando segmentos no soportados con `notFound()`.
- [ ] **Step 5: Implement server-only env validation** separando variables públicas de secretos y permitiendo repositorios simulados solo fuera de producción.
- [ ] **Step 6: Run focused tests and quality gates.**
- [ ] **Step 7: Commit:** `feat: add shared contracts and bilingual routing`.

### Task 3: Public design system and shell

**Files:**
- Create: `src/shared/presentation/components/{button,badge,section-heading,loading-state,empty-state,error-message,confirm-dialog}.tsx`
- Create: `src/shared/presentation/layout/{header,footer,language-switcher}.tsx`
- Create: `src/app/[locale]/layout.tsx`, `src/app/[locale]/page.tsx`
- Test: colocated `*.test.tsx` and `tests/e2e/public-shell.spec.ts`

**Interfaces:**
- Produces componentes accesibles sin dependencias de Supabase.
- Consumes `Locale` y diccionarios de Task 2.

- [ ] **Step 1: Write accessibility-focused component tests** para roles, labels, foco y navegación de idioma.
- [ ] **Step 2: Define visual tokens** para fondo claro, grafito, azul profundo, tipografía, radios, sombras y focus ring.
- [ ] **Step 3: Implement reusable primitives** con variantes tipadas y estados disabled/loading.
- [ ] **Step 4: Implement responsive shell** con navegación móvil accesible, selector que conserva la ruta equivalente y footer.
- [ ] **Step 5: Implement the initial hero** usando la fotografía real, botones a proyectos/CV y disponibilidad preparada para datos.
- [ ] **Step 6: Verify at 360, 768, 1280 and 1536 px** sin scroll horizontal.
- [ ] **Step 7: Commit:** `feat: build accessible public design system`.

### Task 4: Database schema, RLS and storage

**Files:**
- Create: `supabase/migrations/001_core_schema.sql`, `002_rls_policies.sql`, `003_storage.sql`, `004_contact_rate_limits.sql`
- Create: `supabase/seed.sql`, `src/types/database.ts`
- Test: `supabase/tests/rls.test.sql`

**Interfaces:**
- Produces tablas `admin_users`, `profile`, `projects`, `project_images`, `skills`, `experiences`, `education`, `contact_messages`, `contact_rate_limits`.
- Produces buckets `profile`, `projects`, `documents`.

- [ ] **Step 1: Write failing SQL security tests** para lectura pública visible, bloqueo de borradores, mensajes privados y escritura administrativa.
- [ ] **Step 2: Define schema** con UUID, campos bilingües obligatorios para publicación, orden, visibilidad, URLs, tecnologías y timestamps.
- [ ] **Step 3: Add project detail fields** para problema, solución, contenido extenso y capturas ordenadas.
- [ ] **Step 4: Implement RLS helper** mediante una tabla privada `admin_users(user_id uuid primary key references auth.users)` y una función `is_admin()` `security definer`; ninguna política pública permitirá consultar o modificar la lista administrativa.
- [ ] **Step 5: Implement storage policies** limitando lectura, escritura administrativa, MIME y tamaño: imágenes 5 MB y PDF 10 MB.
- [ ] **Step 6: Add idempotent verified seed shape** sin datos inventados ni secretos.
- [ ] **Step 7: Run migrations and SQL tests** contra Supabase local o proyecto de prueba.
- [ ] **Step 8: Commit:** `feat: define secure portfolio database`.

### Task 5: Supabase adapters and repository composition

**Files:**
- Create: `src/shared/infrastructure/supabase/{browser,server,admin}.ts`
- Create per feature: `domain/*-repository.ts`, `infrastructure/supabase-*-repository.ts`, `infrastructure/mock-*-repository.ts`
- Create: `src/shared/infrastructure/repositories.ts`
- Test: repository contract tests per feature

**Interfaces:**
- Query contracts: `getProfile`, `listVisibleProjects`, `getProjectBySlug`, `listVisibleSkills`, `listVisibleExperiences`, `listVisibleEducation`.
- Mutation contracts return `Promise<Result<T, AppError>>`.

- [ ] **Step 1: Write shared repository contract tests** que se ejecuten contra adaptadores mock y Supabase.
- [ ] **Step 2: Implement three isolated Supabase clients** garantizando que `admin.ts` sea server-only.
- [ ] **Step 3: Define feature-owned repository interfaces** con modelos de dominio independientes de filas Supabase.
- [ ] **Step 4: Implement row/domain mappers** para fechas, arrays y contenido bilingüe.
- [ ] **Step 5: Implement Supabase adapters** con errores normalizados y consultas ordenadas.
- [ ] **Step 6: Implement development adapters** usando únicamente contenido verificado del CV.
- [ ] **Step 7: Compose repositories by environment**; producción falla de forma explícita si Supabase no está configurado.
- [ ] **Step 8: Commit:** `feat: add feature-owned data adapters`.

### Task 6: Public feature pages

**Files:**
- Create presentation/query modules under `src/features/{profile,projects,skills,experience,education}/`
- Create routes under `src/app/[locale]/{sobre-mi,proyectos,proyectos/[slug],contacto,cv}/`
- Test: colocated unit/integration tests and `tests/e2e/public-pages.spec.ts`

**Interfaces:**
- Consumes query repositories from Task 5.
- Produces metadata and JSON-LD inputs for Task 10.

- [ ] **Step 1: Write failing page tests** para ambos idiomas, orden, contenido vacío y slug inexistente.
- [ ] **Step 2: Build profile presentation** con biografía, ubicación, intereses y enlaces verificados.
- [ ] **Step 3: Build project list/detail** con imágenes, tecnologías, problema, solución y enlaces condicionales.
- [ ] **Step 4: Build skills and timeline views** agrupando y ordenando los registros visibles.
- [ ] **Step 5: Build stable CV route** con descarga del PDF real y nombre correcto.
- [ ] **Step 6: Add loading, empty, error and not-found states** bilingües.
- [ ] **Step 7: Run page tests and responsive E2E checks.**
- [ ] **Step 8: Commit:** `feat: deliver bilingual public portfolio`.

### Task 7: Authentication and protected admin shell

**Files:**
- Create: `src/features/auth/{domain,application,infrastructure,presentation}/`
- Create: `src/app/admin/{login,forgot-password,reset-password}/page.tsx`, `src/app/admin/(protected)/layout.tsx`
- Test: auth unit/integration tests and `tests/e2e/admin-auth.spec.ts`

**Interfaces:**
- Produces use cases `signIn`, `signOut`, `requestPasswordReset`, `updatePassword`, `requireAdmin`.
- `requireAdmin` valida sesión y coincidencia exacta con `ADMIN_USER_ID`.

- [ ] **Step 1: Write failing auth use-case tests** para éxito, credenciales inválidas, usuario no administrador y sesión ausente.
- [ ] **Step 2: Implement Supabase auth gateway** detrás de un contrato propiedad de la feature.
- [ ] **Step 3: Implement use cases** sin exponer mensajes internos de Supabase.
- [ ] **Step 4: Build accessible forms** con validación Zod y errores por campo.
- [ ] **Step 5: Protect all admin routes** en servidor y redirigir al login preservando destino seguro.
- [ ] **Step 6: Verify no signup or social login route exists.**
- [ ] **Step 7: Commit:** `feat: secure single-admin access`.

### Task 8: Admin CRUD by feature

**Files:**
- Create application commands and presentation under each content feature
- Create routes under `src/app/admin/(protected)/{profile,projects,skills,experience,education}/`
- Test: command tests, adapter integration tests and `tests/e2e/admin-content.spec.ts`

**Interfaces:**
- Commands use Zod inputs and return `Result<Entity, ValidationError | AppError>`.
- Produces create/update/delete/reorder/toggle use cases and upload services.

- [ ] **Step 1: Write failing command tests** para autorización, validación bilingüe, slug, URLs, orden y visibilidad.
- [ ] **Step 2: Implement dashboard queries** para perfil, proyectos visibles y mensajes no leídos.
- [ ] **Step 3: Implement profile commands and form** incluyendo foto, CV y disponibilidad.
- [ ] **Step 4: Implement project commands and forms** incluyendo slug único, tecnologías, imágenes y confirmación de eliminación.
- [ ] **Step 5: Implement skills, experience and education commands** con orden y visibilidad.
- [ ] **Step 6: Implement validated upload service** con nombres aleatorios, MIME real, límites y limpieza del archivo reemplazado.
- [ ] **Step 7: Revalidate affected `/es` and `/en` routes** solo después de una mutación exitosa.
- [ ] **Step 8: Run complete admin E2E flow.**
- [ ] **Step 9: Commit:** `feat: add feature-based content administration`.

### Task 9: Contact and message management

**Files:**
- Create: `src/features/contact/{domain,application,infrastructure,presentation}/`
- Create: `src/app/api/contact/route.ts`, `src/app/admin/(protected)/messages/`
- Test: `src/features/contact/**/*.test.ts`, `tests/e2e/contact.spec.ts`

**Interfaces:**
- `ContactInput = { name: string; email: string; message: string; website: string }`.
- `POST /api/contact` returns `201`, `400`, `403`, `429` or sanitized `500` JSON.

- [ ] **Step 1: Write failing tests** para honeypot, email, longitudes, origen, rate limit, persistencia y fallo de Resend.
- [ ] **Step 2: Implement submit-contact use case** guardando antes de notificar.
- [ ] **Step 3: Implement persistent IP hash rate limiting** sin almacenar IP en texto plano.
- [ ] **Step 4: Implement Resend gateway** con texto escapado y dirección receptora server-only.
- [ ] **Step 5: Build accessible public form** con estados idle/submitting/success/error.
- [ ] **Step 6: Implement admin message list/detail** con marcado leído y eliminación confirmada.
- [ ] **Step 7: Verify visitors cannot list or fetch messages.**
- [ ] **Step 8: Commit:** `feat: add secure contact workflow`.

### Task 10: SEO, performance and accessibility

**Files:**
- Create: `src/app/{sitemap,robots}.ts`, metadata helpers and JSON-LD components
- Create: social image and favicon assets
- Test: metadata unit tests, `tests/e2e/seo-accessibility.spec.ts`

**Interfaces:**
- Produces localized canonical/alternate metadata from `NEXT_PUBLIC_SITE_URL`.
- Produces `Person` and `CreativeWork` JSON-LD from verified public data.

- [ ] **Step 1: Write failing metadata tests** para títulos, canonical, alternates, Open Graph y proyecto inexistente.
- [ ] **Step 2: Implement page metadata** en español e inglés.
- [ ] **Step 3: Implement sitemap, robots and structured data** excluyendo `/admin`.
- [ ] **Step 4: Optimize images and fonts** con tamaños explícitos y lazy loading secundario.
- [ ] **Step 5: Run automated accessibility checks** y corregir todas las violaciones críticas o serias.
- [ ] **Step 6: Run Lighthouse production build** con objetivos mínimos: Performance 90, Accessibility 95, Best Practices 95, SEO 95.
- [ ] **Step 7: Commit:** `feat: optimize discoverability and accessibility`.

### Task 11: Production verification and publication

**Files:**
- Modify: `README.md`, `.env.example`
- Create: `docs/deployment.md`

**Interfaces:**
- Documents variables, Supabase migrations, admin bootstrap, Resend and Vercel deployment.

- [ ] **Step 1: Run secret scan and full gates:** lint, typecheck, unit/integration, E2E and build.
- [ ] **Step 2: Create/configure Supabase production** y aplicar migraciones, RLS, buckets y usuario administrador sin publicar secretos.
- [ ] **Step 3: Replace development content** con datos verificados; confirmar que no queden ejemplos ni placeholders.
- [ ] **Step 4: Rename branch to `main`** y crear el repositorio público `StivenApolo/My_Portfolio` mediante integración autenticada.
- [ ] **Step 5: Push exact verified commit** y confirmar que no contenga `.env.local` ni claves.
- [ ] **Step 6: Import into Vercel** y configurar variables para Preview y Production.
- [ ] **Step 7: Configure Resend sender** y ejecutar un contacto real controlado.
- [ ] **Step 8: Verify production**: páginas bilingües, CV, login, CRUD, contacto, correo, sitemap, metadata y seguridad.
- [ ] **Step 9: Document domain setup** usando inicialmente la URL `vercel.app` si aún no existe dominio propio.
- [ ] **Step 10: Commit:** `docs: add production operations guide`.

## Final Acceptance

- Las rutas públicas `/es` y `/en` contienen datos reales verificados y funcionan en todos los tamaños objetivo.
- El administrador mantiene perfil, proyectos, habilidades, experiencia, educación y mensajes sin editar código.
- Las reglas de negocio son comprobables sin React, Next.js ni Supabase.
- Ningún componente visual importa el cliente administrativo.
- RLS y Storage bloquean lectura o escritura no autorizada.
- El formulario guarda mensajes aun si falla el correo y nunca expone errores internos.
- No existe registro público, contenido simulado en producción ni secretos versionados.
- El repositorio público y el despliegue de Vercel apuntan al mismo commit verificado.
