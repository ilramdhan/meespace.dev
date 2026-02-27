# Laporan Analisis Mendalam Repository: meyspace.dev (bsa-mee-porto)

> **Tanggal Analisis:** 27 Februari 2026  
> **Tipe Proyek:** Portfolio Website Full-Stack + Headless CMS  
> **Stack:** Next.js 16 · React 19 · Supabase · Tailwind CSS v4 · TypeScript  
> **Skala:** ~96 file TypeScript/TSX · 16 API Routes · 26 Tabel Database · 14 Admin Pages  

---

## Daftar Isi

1. [Executive Summary](#1-executive-summary)
2. [Struktur Repository](#2-struktur-repository)
3. [Analisis Arsitektur](#3-analisis-arsitektur)
4. [Analisis Database](#4-analisis-database)
5. [Analisis API Layer](#5-analisis-api-layer)
6. [Analisis Authentication & Authorization](#6-analisis-authentication--authorization)
7. [Analisis Frontend](#7-analisis-frontend)
8. [Analisis Keamanan (Security)](#8-analisis-keamanan-security)
9. [Analisis Performa](#9-analisis-performa)
10. [Analisis Kualitas Kode](#10-analisis-kualitas-kode)
11. [Analisis Testing](#11-analisis-testing)
12. [Analisis CI/CD & Deployment](#12-analisis-cicd--deployment)
13. [Analisis Dependencies](#13-analisis-dependencies)
14. [Analisis Logging & Observability](#14-analisis-logging--observability)
15. [Analisis Dokumentasi](#15-analisis-dokumentasi)
16. [Matriks Temuan Lengkap](#16-matriks-temuan-lengkap)
17. [Roadmap Perbaikan](#17-roadmap-perbaikan)

---

## 1. Executive Summary

Repository ini adalah portfolio website profesional dengan sistem admin CMS yang dibangun dengan Next.js App Router dan Supabase. Arsitektur dasarnya **sudah benar** — pemisahan public/admin, server components, OAuth-only admin, dan RLS di Supabase semuanya merupakan pilihan yang tepat.

Namun terdapat **27 temuan** yang perlu ditangani sebelum repo ini layak disebut production-grade atau industrial-grade. Temuan paling kritis adalah:

- **Authorization bypass** melalui `?admin=true` query parameter di 13 API routes
- **Zero input validation** — Zod terinstall tapi tidak digunakan di satu pun API route
- **Tidak ada `middleware.ts`** — session tidak ter-refresh otomatis
- **0% test coverage** — tidak ada satu pun file test
- **Rate limiting in-memory** yang tidak bekerja di serverless/multi-instance
- **72 instance `(supabase as any)`** — TypeScript type-safety hilang di hampir semua DB operations

Severity breakdown:
| Level | Jumlah |
|-------|--------|
| CRITICAL | 4 |
| HIGH | 6 |
| MEDIUM | 9 |
| LOW | 8 |

---

## 2. Struktur Repository

### 2.1 Layout Direktori Aktual

```
root/
├── .git/
├── .gitignore
├── .idea/                         # JetBrains IDE config (sebaiknya di .gitignore)
├── CONTRIBUTING.md
├── README.md
├── ANALYSIS_REPORT.md             # File ini
├── database/
│   └── schema.sql                 # Master DB schema — 848 baris
├── docs/
│   ├── BACKEND_REQ_ABOUT.md
│   ├── BACKEND_REQ_HOME.md
│   ├── BACKEND_REQ_INSIGHT_DETAIL.md
│   ├── BACKEND_REQ_PROJECT_DETAIL.md
│   ├── FIX_CONTACT_FORM_RLS.md
│   ├── SUPABASE_SETUP.md
│   └── UI_GUIDELINES.md
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── public/                        # Static assets
├── src/
│   ├── app/
│   │   ├── (public)/              # Route group: halaman publik
│   │   │   ├── about/page.tsx
│   │   │   ├── insights/
│   │   │   │   ├── [slug]/page.tsx
│   │   │   │   └── page.tsx
│   │   │   ├── projects/
│   │   │   │   ├── [slug]/page.tsx
│   │   │   │   └── page.tsx
│   │   │   ├── layout.tsx
│   │   │   └── page.tsx           # Homepage
│   │   ├── admin/
│   │   │   ├── (protected)/       # Route group: dilindungi requireAdmin()
│   │   │   │   ├── about/page.tsx
│   │   │   │   ├── blogs/page.tsx
│   │   │   │   ├── certifications/page.tsx
│   │   │   │   ├── comments/page.tsx
│   │   │   │   ├── dashboard/page.tsx
│   │   │   │   ├── education/page.tsx
│   │   │   │   ├── experiences/page.tsx
│   │   │   │   ├── home/page.tsx
│   │   │   │   ├── messages/page.tsx
│   │   │   │   ├── projects/page.tsx
│   │   │   │   ├── settings/page.tsx
│   │   │   │   ├── skills/page.tsx
│   │   │   │   ├── stats/page.tsx
│   │   │   │   ├── tech-stack/page.tsx
│   │   │   │   └── layout.tsx     # ← requireAdmin() guard
│   │   │   ├── login/page.tsx
│   │   │   └── register/page.tsx  # ⚠️ UI tanpa fungsi
│   │   ├── api/
│   │   │   └── v1/                # 16 route groups
│   │   │       ├── about/route.ts
│   │   │       ├── auth/
│   │   │       │   ├── callback/route.ts
│   │   │       │   └── signout/route.ts
│   │   │       ├── blog/
│   │   │       │   ├── route.ts
│   │   │       │   └── [slug]/
│   │   │       │       ├── route.ts
│   │   │       │       └── comments/route.ts
│   │   │       ├── certifications/route.ts
│   │   │       ├── contact/route.ts
│   │   │       ├── dashboard/route.ts
│   │   │       ├── education/route.ts
│   │   │       ├── experiences/route.ts
│   │   │       ├── profile/route.ts
│   │   │       ├── projects/
│   │   │       │   ├── route.ts
│   │   │       │   └── [slug]/route.ts
│   │   │       ├── settings/route.ts
│   │   │       ├── skills/route.ts
│   │   │       ├── stats/route.ts
│   │   │       ├── tech-stack/route.ts
│   │   │       ├── tools/route.ts
│   │   │       └── upload/route.ts
│   │   ├── favicon.ico
│   │   ├── globals.css
│   │   └── layout.tsx
│   ├── components/
│   │   ├── admin/
│   │   │   ├── auth/              # 6 komponen auth
│   │   │   └── ui/                # 13 komponen admin UI
│   │   ├── public/                # 12 komponen halaman publik
│   │   └── shared/                # 10 komponen bersama
│   ├── data/                      # ⚠️ 16 file JSON mock — tidak dipakai
│   ├── hooks/
│   │   └── useApi.ts
│   ├── lib/
│   │   ├── api/
│   │   │   ├── index.ts
│   │   │   └── utils.ts           # Rate limiting, security headers, auth check
│   │   ├── auth.ts                # requireAdmin(), getAuthUser(), getAdminUser()
│   │   ├── supabase/
│   │   │   ├── client.ts          # Browser Supabase client
│   │   │   └── server.ts          # Server Supabase client + Admin client
│   │   └── utils.ts               # cn() class helper
│   ├── types/
│   │   ├── data.ts                # Frontend static types
│   │   └── database.types.ts      # Supabase-generated DB types — 1217 baris
│   └── supabase/migrations/
│       ├── add_missing_columns.sql
│       └── fix_contact_inquiries_rls.sql
├── supabase/                      # ⚠️ Folder migrations di dua lokasi
├── tailwind.config.ts
└── tsconfig.json
```

### 2.2 Temuan Struktural

| # | Temuan | Severity |
|---|--------|----------|
| S-1 | Folder `migrations` ada di dua lokasi (`src/supabase/` dan `supabase/`) — inkonsisten | LOW |
| S-2 | `src/data/*.json` — 16 file JSON mock yang tidak digunakan di mana pun (dead code) | LOW |
| S-3 | `.idea/` folder ter-commit ke repository | LOW |
| S-4 | Tidak ada `src/middleware.ts` | CRITICAL |
| S-5 | Tidak ada `.env.example` | MEDIUM |

---

## 3. Analisis Arsitektur

### 3.1 Overview Arsitektur

```
┌─────────────────────────────────────────────────────────────────┐
│                        BROWSER                                   │
│  Public Site: /, /about, /insights, /projects                   │
│  Admin CMS: /admin/*                                            │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP
┌──────────────────────────▼──────────────────────────────────────┐
│                  NEXT.JS 16 APP ROUTER                          │
│                                                                  │
│  Server Components (default)                                     │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Public Pages: fetch() → own /api/v1/* → Supabase       │    │
│  │  Admin Pages: requireAdmin() → direct DB call           │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  API Routes (/api/v1/*)                                         │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  withApiMiddleware(rate limit + auth) → Supabase SDK     │    │
│  └─────────────────────────────────────────────────────────┘    │
└──────────────────────────┬──────────────────────────────────────┘
                           │ Supabase SDK
┌──────────────────────────▼──────────────────────────────────────┐
│                         SUPABASE                                 │
│  PostgreSQL + GoTrue Auth + S3 Storage + Realtime               │
│  RLS Policies protecting 26 tables                              │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Masalah Arsitektur

#### [MEDIUM] Self-Fetch Antipattern

Public pages memanggil own API via HTTP instead of Supabase SDK langsung:

```typescript
// src/app/(public)/page.tsx — lines 17-27
async function getProfile() {
  const baseUrl = process.env.NEXT_PUBLIC_BASE_URL || 'http://localhost:3000';
  const res = await fetch(`${baseUrl}/api/v1/profile`, { cache: 'no-store' }); // ← HTTP hop tidak perlu
  // ...
}

// Homepage memanggil 7 fungsi ini sekaligus:
const [profile, projects, techStack, posts, skills, stats, settings] = await Promise.all([
  getProfile(),     // → HTTP → /api/v1/profile → Supabase
  getProjects(),    // → HTTP → /api/v1/projects → Supabase
  getTechStack(),   // → HTTP → /api/v1/tech-stack → Supabase
  // ... 4 lagi
]);
```

**Yang seharusnya dilakukan:**
```typescript
// Server Component langsung pakai Supabase SDK — tidak perlu HTTP hop
import { createClient } from '@/lib/supabase/server';

async function getProfile() {
  const supabase = await createClient();
  const { data } = await supabase.from('profile').select('*').single();
  return data;
}
```

Setiap request ke public pages menghasilkan 7+ HTTP round-trips ke own server yang semuanya bisa dieliminasi.

#### [MEDIUM] Tidak Ada Caching Strategy yang Konsisten

```typescript
// Homepage — semua no-store (tidak ada cache)
const res = await fetch(`${baseUrl}/api/v1/profile`, { cache: 'no-store' });

// Layout — revalidate 60 detik
const res = await fetch(`${baseUrl}/api/v1/settings`, { next: { revalidate: 60 } });

// About page — no-store
const res = await fetch(`${baseUrl}/api/v1/experiences`, { cache: 'no-store' });
```

Tidak ada strategi caching yang terdefinisi. Data statis seperti `profile`, `skills`, `tech-stack`, `stats` tidak pernah berubah kecuali admin mengubahnya — idealnya di-cache dengan ISR (Incremental Static Regeneration) dan on-demand revalidation via `revalidatePath()` saat admin melakukan CRUD.

---

## 4. Analisis Database

### 4.1 Schema Overview

Schema (`database/schema.sql`, 848 baris) mendefinisikan **26 tabel** yang terorganisir dengan baik:

| Kategori | Tabel |
|----------|-------|
| Admin | `admin_users`, `activity_log`, `analytics_daily` |
| Site Config | `site_settings`, `profile` |
| Content | `about_content`, `skills`, `stats`, `tools`, `tech_stack` |
| Projects | `projects`, `project_tags`, `project_tag_relations`, `project_deliverables`, `project_outcomes`, `project_tech_stack`, `project_navigation`, `project_images` |
| Experience | `experiences`, `education`, `certifications` |
| Blog | `blog_categories`, `blog_posts`, `blog_tags`, `blog_post_tags`, `blog_comments` |
| Communication | `contact_inquiries`, `newsletter_subscribers` |
| Media | `media_files` |
| Navigation | `sidebar_links`, `sidebar_cta` |

### 4.2 Yang Sudah Baik

- UUID primary keys di semua tabel
- `TIMESTAMPTZ` (bukan `TIMESTAMP`) untuk semua kolom waktu
- Auto-update trigger `update_updated_at_column()` di semua tabel yang relevan
- Index yang tepat untuk slug, status, category, created_at
- JSONB untuk data fleksibel (social_links, highlights, achievements)
- Nested comments dengan self-referencing `parent_comment_id` dan `depth` tracking
- RLS (Row Level Security) diaktifkan di semua 26 tabel
- `is_admin()` function SECURITY DEFINER di DB sebagai double protection
- Foreign key dari `admin_users.id` ke `auth.users(id)` dengan CASCADE DELETE

### 4.3 Temuan Database

#### [MEDIUM] `uuid-ossp` Extension Usang

```sql
-- database/schema.sql, line 12
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

Supabase modern (PostgreSQL 13+) memiliki `gen_random_uuid()` bawaan tanpa memerlukan extension `uuid-ossp`. Selain itu, semua tabel masih menggunakan `uuid_generate_v4()` dari extension lama:

```sql
-- Sebaiknya diganti:
id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
```

#### [LOW] `project_navigation` Desain Fragile

```sql
-- database/schema.sql, lines 283-290
CREATE TABLE IF NOT EXISTS project_navigation (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    prev_project_id UUID REFERENCES projects(id),
    next_project_id UUID REFERENCES projects(id),
    -- ...
);
```

Tabel ini harus diupdate **secara manual** setiap kali project baru dibuat, diubah urutan, atau dihapus. Ini sangat fragile. Seharusnya prev/next project dihitung secara dinamis dari `display_order` menggunakan `LAG()` dan `LEAD()` window functions PostgreSQL:

```sql
-- Contoh query yang lebih robust:
SELECT 
  p.*,
  LAG(p.id) OVER (ORDER BY p.display_order) as prev_project_id,
  LEAD(p.id) OVER (ORDER BY p.display_order) as next_project_id
FROM projects p
WHERE p.status = 'published';
```

#### [LOW] `analytics_daily` Tidak Pernah Di-populate

Tabel `analytics_daily` ada di schema namun tidak ada mekanisme apapun yang mengisi datanya dari kode aplikasi. Tabel ini effectively dead.

#### [LOW] Seed Data Menggunakan Nama Placeholder Spesifik

```sql
-- database/schema.sql, line 761
INSERT INTO site_settings (site_name, site_tagline, seo_description)
VALUES ('Sarah Jenkins Portfolio', 'Bridging Business Needs...', 'Business System Analyst...')
```

Nama "Sarah Jenkins" ini adalah placeholder yang akan ter-seed ke database production jika schema dijalankan as-is.

#### [MEDIUM] RLS Policy untuk Comment & Contact Tidak Punya Validasi

```sql
-- database/schema.sql, lines 703-705
CREATE POLICY "Public can create contact inquiries" ON contact_inquiries FOR INSERT WITH CHECK (true);
CREATE POLICY "Public can create comments" ON blog_comments FOR INSERT WITH CHECK (true);
```

`WITH CHECK (true)` artinya siapapun bisa menginsert data apapun ke tabel ini tanpa validasi di level database. Tidak ada constraint seperti `author_name IS NOT NULL` atau `content <> ''` di level DB policy.

---

## 5. Analisis API Layer

### 5.1 16 API Route Groups

Semua routes berada di `/api/v1/` dan menggunakan wrapper `withApiMiddleware` yang menyediakan:
- Rate limiting (in-memory, 60 req/menit per IP)
- Auth check (via Supabase session + admin_users table)
- Security headers (X-Content-Type-Options, X-Frame-Options, dll.)

### 5.2 CRITICAL: Authorization Bypass via Query Parameter

**File:** `src/app/api/v1/blog/route.ts:20`, `src/app/api/v1/projects/route.ts:20`, dan 11 file lainnya.

```typescript
// VULNERABILITY — siapapun bisa menambahkan ?admin=true ke URL
const isAdmin = url.searchParams.get('admin') === 'true';  // ← TIDAK ADA auth check

if (!isAdmin) {
    query = query.eq('status', 'published');
}
// Jika ?admin=true, SEMUA data (termasuk draft) dikembalikan ke siapapun!
```

**13 routes yang terdampak:**

| Route | Data yang bocor |
|-------|----------------|
| `GET /api/v1/blog?admin=true` | Semua blog posts termasuk draft |
| `GET /api/v1/projects?admin=true` | Semua projects termasuk draft |
| `GET /api/v1/blog/[slug]?admin=true` | Blog post draft by slug |
| `GET /api/v1/projects/[slug]?admin=true` | Project draft by slug |
| `GET /api/v1/experiences?admin=true` | Semua experiences termasuk inactive |
| `GET /api/v1/skills?admin=true` | Semua skills termasuk inactive |
| `GET /api/v1/stats?admin=true` | Semua stats termasuk inactive |
| `GET /api/v1/tools?admin=true` | Semua tools termasuk inactive |
| `GET /api/v1/tech-stack?admin=true` | Semua tech stack termasuk inactive |
| `GET /api/v1/about?admin=true` | Semua about sections termasuk inactive |
| `GET /api/v1/certifications?admin=true` | Semua certifications termasuk inactive |
| `GET /api/v1/education?admin=true` | Semua education termasuk inactive |
| `GET /api/v1/blog/[slug]/comments?admin=true` | Semua comments (dead code) |

**Fix yang diperlukan:**
```typescript
// Verifikasi session terlebih dahulu sebelum menggunakan flag admin
const adminResult = await checkIsAdmin();
const isAdmin = adminResult !== null; // ← hanya true jika benar-benar authenticated admin
```

### 5.3 CRITICAL: Zero Input Validation di API Routes

Zod (`^4.3.5`) terinstall sebagai dependency namun **tidak digunakan di satu pun API route**.

Hampir semua POST/PUT routes melakukan insert/update langsung dari raw body:

```typescript
// src/app/api/v1/projects/route.ts:106-110 — NO VALIDATION
const { data: project, error: projectError } = await (supabase as any)
    .from('projects')
    .insert(projectData)  // ← raw body dari req.json()
    .select()
    .single();
```

```typescript
// src/app/api/v1/experiences/route.ts (pattern serupa)
const body = await req.json();
const { data, error } = await (supabase as any)
    .from('experiences')
    .insert(body)  // ← raw body langsung ke DB
```

**Routes yang terdampak (POST/PUT tanpa Zod):**

| Route | Operasi |
|-------|---------|
| `POST /api/v1/blog` | Insert blog post |
| `PUT /api/v1/blog/[slug]` | Update blog post |
| `POST /api/v1/projects` | Insert project |
| `PUT /api/v1/projects/[slug]` | Update project |
| `POST /api/v1/experiences` | Insert experience |
| `PUT /api/v1/experiences` | Update experience |
| `POST/PUT /api/v1/skills` | Skills CRUD |
| `POST/PUT /api/v1/stats` | Stats CRUD |
| `POST/PUT /api/v1/tools` | Tools CRUD |
| `POST/PUT /api/v1/tech-stack` | Tech stack CRUD |
| `POST/PUT /api/v1/certifications` | Certifications CRUD |
| `POST/PUT /api/v1/education` | Education CRUD |
| `PUT /api/v1/profile` | Update profile |
| `PUT /api/v1/settings` | Update settings |
| `PUT /api/v1/about` | Update about |

**Satu-satunya route dengan validasi** adalah `contact/route.ts` — tapi hanya validasi manual:
```typescript
if (!body.name || !body.email || !body.message) { ... }
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
```

**Risiko mass assignment:** Admin yang ter-compromise bisa mengirim field-field arbitrary, seperti:
```json
{ 
  "title": "Test",
  "view_count": 999999,
  "published_at": "1900-01-01",
  "is_featured": true
}
```

### 5.4 HIGH: `(supabase as any)` Type Casting — 72 Instance

```typescript
// Pola yang berulang di hampir semua route:
const { data } = await (supabase as any)  // ← TypeScript type-safety hilang
    .from('contact_inquiries')
    .select('*');
```

Root cause: `database.types.ts` mendefinisikan `Database.public.Tables` tapi beberapa tabel tidak memiliki type export via `Tables<'nama_tabel'>` helper. Akibatnya developer terpaksa casting ke `any`.

Tabel yang menggunakan `any` cast (tidak ada di type helper):
- `contact_inquiries`
- `newsletter_subscribers`
- `media_files`
- `sidebar_links`
- `sidebar_cta`
- `blog_comments`
- `blog_categories`
- `blog_tags`
- `blog_post_tags`
- `project_tags`
- `project_tag_relations`
- `project_deliverables`
- `project_outcomes`
- `project_tech_stack`

### 5.5 MEDIUM: Rate Limiting Tidak Efektif di Serverless

```typescript
// src/lib/api/utils.ts, lines 4-8
// Rate limiting store (in-memory, consider Redis for production)
const rateLimitStore = new Map<string, { count: number; resetTime: number }>();
```

Komentar di kode sendiri mengakui ini bukan solusi untuk production. Di Vercel (serverless), setiap function invocation memiliki memory process sendiri yang terpisah. Ini berarti:
1. Rate limiting praktis tidak berfungsi karena setiap request bisa mengenai instance berbeda
2. Map tidak pernah dibersihkan → memory leak di long-running instances
3. Tidak persist antar server restarts

### 5.6 MEDIUM: Database Error Messages Diteruskan ke Client

```typescript
// src/app/api/v1/contact/route.ts:84
return errorResponse(error.message, 400, rateLimitInfo);

// src/app/api/v1/blog/route.ts:71
return errorResponse(error.message, 400, rateLimitInfo);
```

`error.message` dari Supabase bisa berisi informasi internal schema, seperti:
```
"insert or update on table \"blog_posts\" violates foreign key constraint 
\"blog_posts_category_id_fkey\" on table \"blog_categories\""
```

Ini leak informasi schema internal ke client.

### 5.7 MEDIUM: N+1 Query di Tag/Deliverable Creation

```typescript
// src/app/api/v1/projects/route.ts:117-161
// N+1: satu query per tag, satu query per deliverable, satu query per outcome
for (const tagName of tags) {
    const tag = await getOrCreateTag('project_tags', tagName);    // Query 1 per tag
    await supabase.from('project_tag_relations').insert({ ... }); // Query 2 per tag
}

for (let i = 0; i < deliverables.length; i++) {
    await supabase.from('project_deliverables').insert({ ... }); // Query per deliverable
}
```

Untuk project dengan 5 tags + 5 deliverables + 5 outcomes = **30+ sequential queries**. Seharusnya menggunakan bulk insert.

---

## 6. Analisis Authentication & Authorization

### 6.1 Mekanisme Auth

```
Provider: Supabase Auth (GoTrue)
Method: OAuth Only — Google + GitHub
Session: Cookie-based via @supabase/ssr
Admin Check: JWT verify → admin_users table lookup
```

### 6.2 Yang Sudah Baik

**Double-layer admin verification** di `src/lib/auth.ts`:
```typescript
// Layer 1: Verify JWT
const { data: { user }, error: authError } = await supabase.auth.getUser();
if (authError || !user) { redirect('/admin/login'); }

// Layer 2: Verify admin registration
const { data: adminUser } = await supabase
    .from('admin_users')
    .select('id, email, full_name, role, is_active')
    .eq('id', user.id)
    .eq('is_active', true)
    .single();

// Auto sign-out non-admins
if (!adminUser) {
    await supabase.auth.signOut();
    redirect('/admin/login?error=not_admin');
}
```

**Protected layout guard** di `src/app/admin/(protected)/layout.tsx`:
```typescript
export default async function AdminProtectedLayout({ children }) {
    await requireAdmin();  // ← Server Component, berjalan di server sebelum render
    return <AdminLayoutClient>{children}</AdminLayoutClient>;
}
```

### 6.3 CRITICAL: Tidak Ada `middleware.ts`

```bash
# File ini tidak ada:
src/middleware.ts
```

Tanpa middleware:
1. **Session token tidak otomatis ter-refresh** — Supabase session perlu di-refresh secara berkala; tanpa middleware, token bisa expired di tengah sesi admin
2. **Route protection tidak konsisten** — hanya terjadi di Server Components, bukan di setiap request
3. **Client-side navigation bisa bypass** — jika user sudah memiliki cached page di browser, navigasi client-side tidak trigger server-side auth check baru

**Implementasi `middleware.ts` yang diperlukan:**
```typescript
// src/middleware.ts
import { createServerClient } from '@supabase/ssr';
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
    const response = NextResponse.next({ request });
    const supabase = createServerClient(
        process.env.NEXT_PUBLIC_SUPABASE_URL!,
        process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
        {
            cookies: { /* ... cookie handlers */ }
        }
    );
    
    // Refresh session — ini yang paling penting
    await supabase.auth.getUser();
    
    return response;
}

export const config = {
    matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
};
```

### 6.4 HIGH: `checkIsAdmin()` Menggunakan `select('*')`

```typescript
// src/lib/api/utils.ts:149-154
const { data: adminUser, error: adminError } = await supabase
    .from('admin_users')
    .select('*')  // ← Mengambil semua kolom termasuk data sensitif
```

Seharusnya hanya select kolom yang diperlukan untuk verifikasi:
```typescript
.select('id, role, is_active')
```

### 6.5 MEDIUM: `createAdminClient()` Tidak Perlu Cookie

```typescript
// src/lib/supabase/server.ts:40-62
export async function createAdminClient() {
    const cookieStore = await cookies();  // ← TIDAK DIPERLUKAN untuk service role
    return createServerClient<Database>(
        process.env.NEXT_PUBLIC_SUPABASE_URL!,
        process.env.SUPABASE_SERVICE_ROLE_KEY!,
        { cookies: { getAll() { return cookieStore.getAll(); }, ... } }
    );
}
```

Service role key tidak memerlukan session/cookie — ia mem-bypass RLS secara otomatis. Seharusnya:
```typescript
import { createClient } from '@supabase/supabase-js';

export function createAdminClient() {
    return createClient<Database>(
        process.env.NEXT_PUBLIC_SUPABASE_URL!,
        process.env.SUPABASE_SERVICE_ROLE_KEY!,
        { auth: { autoRefreshToken: false, persistSession: false } }
    );
}
```

### 6.6 MEDIUM: `last_login_at` Update Bisa Gagal Silent

```typescript
// src/app/api/v1/auth/callback/route.ts:34-38
await (supabase as any)
    .from('admin_users')
    .update({ last_login_at: new Date().toISOString() })
    .eq('id', user.id);
// Error tidak di-check, bisa gagal silent jika RLS policy tidak mengizinkan self-update
```

### 6.7 LOW: Register Page Tidak Berfungsi

```typescript
// src/app/admin/register/page.tsx:24
<form action="#" method="POST" className="space-y-5">
```

Form submit ke `#` — tidak terhubung ke server action atau API apapun. Ini adalah UI placeholder yang akan membingungkan user karena terlihat seperti fitur yang berfungsi.

---

## 7. Analisis Frontend

### 7.1 Server Components vs Client Components

Distribusi yang baik — kebanyakan pages adalah Server Components:

| Tipe | Komponen |
|------|----------|
| Server Component | Semua `page.tsx` di `(public)/` dan admin layout |
| Client Component | Header, ContactForm, BlogComments, SkillsCarousel, TechMarquee, admin modals |

### 7.2 HIGH: XSS via `dangerouslySetInnerHTML`

```typescript
// src/app/(public)/about/page.tsx:436
<span dangerouslySetInnerHTML={{ __html: highlight }} />
```

Nilai `highlight` berasal dari field JSONB `experiences.highlights` di database. Jika konten mengandung HTML/script (dimasukkan oleh admin atau jika akun admin ter-compromise), ini akan di-render langsung ke DOM.

Meskipun hanya admin yang bisa input, ini tetap merupakan **stored XSS** jika akun admin diambil alih.

**Fix:** Gunakan library sanitizer atau gunakan `react-markdown` untuk render konten:
```typescript
import DOMPurify from 'isomorphic-dompurify';

<span dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(highlight) }} />
// atau lebih baik, hindari dangerouslySetInnerHTML sama sekali
```

### 7.3 MEDIUM: Header.tsx Fetch Tanpa Caching

```typescript
// src/components/public/Header.tsx
useEffect(() => {
    setMounted(true);
    fetch('/api/v1/settings')  // ← Tidak ada cache, setiap mount = 1 API call
        .then(res => res.json())
        .then(data => setSettings(data.data || {}))
        .catch(() => setSettings({}));
}, []);
```

`Header` digunakan di setiap halaman public. Setiap page navigation memuat ulang settings dari API. SWR sudah terinstall sebagai dependency:

```typescript
// Yang seharusnya dilakukan:
import useSWR from 'swr';
const { data: settings } = useSWR('/api/v1/settings', fetcher, {
    revalidateOnFocus: false,
    dedupingInterval: 60000,  // 1 menit cache
});
```

### 7.4 MEDIUM: AdminSidebar Membuat Supabase Client Baru per Render

```typescript
// src/components/admin/ui/AdminSidebar.tsx (atau serupa)
const supabase = createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!  // ← Instance baru setiap render
);
```

Seharusnya menggunakan `createClient()` dari `@/lib/supabase/client` yang di-memoize oleh `createBrowserClient`.

### 7.5 LOW: Hardcoded Fallback Content Spesifik

```typescript
// src/app/(public)/page.tsx:115-118
const defaultStats = [
  { value: "5+", label: "Years of Experience in FinTech & SaaS", icon: "verified", color: "blue" },
  { value: "20+", label: "Successful Enterprise Projects Delivered", icon: "deployed_code", color: "green" },
];
```

Data fallback ini sangat spesifik untuk persona "Sarah Jenkins" dan akan muncul di site jika database kosong. Di production, fallback data seharusnya generic.

### 7.6 LOW: Penggunaan `<img>` Biasa Melewati Next.js Image Optimization

```typescript
// src/app/(public)/insights/[slug]/page.tsx
const heroImage = p.featured_image_url || 'https://images.unsplash.com/...';
<img src={heroImage} alt={p.title} className="..." />
```

Menggunakan HTML `<img>` biasa (bukan Next.js `<Image>`) untuk URL eksternal dari database. Ini:
- Melewati optimisasi gambar Next.js
- Melewati validasi `remotePatterns` di `next.config.ts`
- Tidak ada lazy loading otomatis
- Tidak ada WebP conversion

---

## 8. Analisis Keamanan (Security)

### 8.1 Security Headers (Existing)

Security headers sudah diimplementasi di `src/lib/api/utils.ts`:

```
✅ X-Content-Type-Options: nosniff
✅ X-Frame-Options: DENY
✅ X-XSS-Protection: 1; mode=block
✅ Referrer-Policy: strict-origin-when-cross-origin
✅ Permissions-Policy: camera=(), microphone=(), geolocation=()
```

Namun header-header ini hanya diterapkan pada **API routes**, bukan pada HTML responses dari pages.

### 8.2 Ringkasan Vulnerabilitas Keamanan

#### [CRITICAL] Authorization Bypass — `?admin=true` Query Parameter

Sudah dibahas di Section 5.2. Bisa bocorkan draft content, inactive records ke siapapun.

**Attack scenario:**
```bash
curl https://meyspace.dev/api/v1/blog?admin=true
# Returns ALL posts including drafts — no auth required!

curl https://meyspace.dev/api/v1/projects?admin=true  
# Returns ALL projects including drafts!
```

#### [HIGH] Tidak Ada Content-Security-Policy (CSP)

CSP tidak dikonfigurasi baik di API headers maupun di `next.config.ts`. CSP adalah pertahanan paling efektif terhadap XSS.

```typescript
// next.config.ts — TIDAK ADA headers() configuration
const nextConfig: NextConfig = {
  images: { remotePatterns: [...] },
  // ← Tidak ada headers() untuk CSP, HSTS, dll.
};
```

**Fix di `next.config.ts`:**
```typescript
async headers() {
  return [
    {
      source: '/(.*)',
      headers: [
        {
          key: 'Content-Security-Policy',
          value: [
            "default-src 'self'",
            "script-src 'self' 'unsafe-eval' 'unsafe-inline'",  // Sesuaikan untuk Next.js
            "style-src 'self' 'unsafe-inline'",
            "img-src 'self' data: https://*.supabase.co https://lh3.googleusercontent.com",
            "font-src 'self' https://fonts.gstatic.com",
            "connect-src 'self' https://*.supabase.co",
          ].join('; ')
        },
        {
          key: 'Strict-Transport-Security',
          value: 'max-age=31536000; includeSubDomains'
        },
      ]
    }
  ];
}
```

#### [HIGH] No CSRF Protection

API routes tidak memvalidasi Origin header atau CSRF token. Untuk public endpoints (contact form, blog comments), ini memungkinkan Cross-Site Request Forgery dari domain lain.

#### [MEDIUM] Auto-Approve Comments Tanpa Moderasi

```typescript
// src/app/api/v1/blog/[slug]/comments/route.ts:126
is_approved: true, // Auto-approve comments
```

Semua komentar langsung diapprove. Ini membuka potensi spam, harassment, dan content abuse di blog.

#### [MEDIUM] Rate Limiting Tidak Efektif di Serverless

Sudah dibahas di Section 5.5. Di Vercel, rate limiting in-memory praktis tidak berfungsi.

**Fix:** Gunakan Vercel KV (Redis) atau Upstash untuk rate limiting yang persisten:
```typescript
import { Redis } from '@upstash/redis';
import { Ratelimit } from '@upstash/ratelimit';

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(60, '1 m'),
});
```

#### [MEDIUM] XSS via `dangerouslySetInnerHTML`

Sudah dibahas di Section 7.2.

#### [LOW] Service Role Key Harus Dipisah dari Cookie-Based Client

Sudah dibahas di Section 6.5. Meskipun tidak langsung berbahaya, ini adalah anti-pattern yang meningkatkan kompleksitas dan potensi kesalahan konfigurasi.

#### [LOW] No HTTPS Enforcement

`next.config.ts` tidak memiliki redirect HTTP → HTTPS. Meskipun Vercel menanganinya secara default, ini seharusnya eksplisit di konfigurasi untuk portabilitas.

---

## 9. Analisis Performa

### 9.1 Self-Fetch HTTP Overhead

Sudah dibahas di Section 3.2. Homepage membuat 7 HTTP requests ke own server yang semuanya bisa dieliminasi dengan direct Supabase SDK calls dari Server Components.

**Overhead per homepage request:**
- 7 HTTP connections (latency overhead)
- 7 headers parsing (CPU overhead)
- 7 JSON parse/stringify cycles (CPU overhead)
- Semua dengan `cache: 'no-store'` → tidak ada caching sama sekali

### 9.2 N+1 Query di Tags/Deliverables

Sudah dibahas di Section 5.7.

```typescript
// Untuk project dengan 5 tags + 5 deliverables + 5 outcomes:
// getOrCreateTag('project_tags', tagName) × 5 = 5 SELECT + potensial 5 INSERT
// insert project_tag_relations × 5 = 5 INSERT
// insert project_deliverables × 5 = 5 INSERT
// insert project_outcomes × 5 = 5 INSERT
// TOTAL: hingga ~30 queries sekuensial

// Fix: gunakan bulk insert
await supabase.from('project_tag_relations').insert(
    tagIds.map(tagId => ({ project_id: project.id, tag_id: tagId }))
);
```

### 9.3 Tidak Ada Image Optimization di Blog/Project Pages

```typescript
// src/app/(public)/insights/[slug]/page.tsx
<img src={heroImage} alt={p.title} className="w-full h-full object-cover" />
```

Menggunakan `<img>` biasa menghasilkan full-size image download tanpa optimisasi. Next.js `<Image>` menyediakan:
- Automatic WebP/AVIF conversion (ukuran 30-50% lebih kecil)
- Lazy loading
- Blur placeholder
- Responsive sizing

### 9.4 `rateLimitStore` Memory Leak

```typescript
// src/lib/api/utils.ts:5
const rateLimitStore = new Map<string, { count: number; resetTime: number }>();

// Entry yang sudah expired tidak pernah dihapus
// Di long-running process, map akan terus bertumbuh
```

Solusi minimal: tambahkan cleanup periodik atau gunakan TTL-aware store.

---

## 10. Analisis Kualitas Kode

### 10.1 Yang Sudah Baik

| Praktik Baik | Implementasi |
|-------------|-------------|
| TypeScript strict mode | `tsconfig.json: "strict": true` |
| Route group separation | `(public)` dan `(protected)` |
| Server Components by default | Semua pages adalah async Server Components |
| `cn()` utility | Digunakan konsisten di seluruh komponen |
| Semantic HTML | `<article>`, `<nav>`, `<aside>`, `<main>` |
| Dark mode support | Class-based, konsisten |
| Consistent API response format | `{ success, data }` atau `{ success, error }` |
| `withApiMiddleware` wrapper | DRY pattern untuk semua routes |

### 10.2 Anti-Patterns & Code Smells

#### [HIGH] Zod Terinstall Tapi Tidak Digunakan

`zod: ^4.3.5` ada di `package.json` dan CONTRIBUTING.md menyebutnya sebagai "core tech", tapi tidak ada satu pun schema Zod di codebase. Ini adalah waste dependency dan menyebabkan semua API menerima raw unvalidated input.

#### [HIGH] SWR Terinstall Tapi Tidak Digunakan Dengan Benar

`swr: ^2.3.8` terinstall tapi `useApi.ts` mengimplementasi custom fetch hooks yang menduplikasi fungsionalitas SWR:

```typescript
// src/hooks/useApi.ts — ini adalah implementasi manual SWR
export function useFetch<T>(url: string): FetchState<T> {
    const [data, setData] = useState<T | null>(null);
    const [isLoading, setIsLoading] = useState(true);
    // ... manual fetch implementation
    // SWR sudah menyediakan semua ini dengan caching, deduplication, revalidation
}
```

#### [MEDIUM] Dead Code — `buildNestedComments` Duplikat

Fungsi identik ada di dua file:

```typescript
// src/app/api/v1/blog/[slug]/route.ts:107-133
function buildNestedComments(comments: Comment[]): NestedComment[] { ... }

// src/app/api/v1/blog/[slug]/comments/route.ts:198-221  
function buildNestedComments(comments: Comment[]): NestedComment[] { ... }
```

Seharusnya di-extract ke `src/lib/api/utils.ts` atau file utility terpisah.

#### [MEDIUM] Dead Code — `if (!isAdmin)` Block Kosong

```typescript
// src/app/api/v1/blog/[slug]/comments/route.ts:44-47
if (!isAdmin) {
    // Show all comments (no approval needed)
    // ← Block ini KOSONG, tidak melakukan apa-apa
}
```

#### [MEDIUM] Inconsistent Supabase Error Forwarding

Di beberapa route, Supabase error diteruskan langsung:
```typescript
return errorResponse(error.message, 400, rateLimitInfo);  // Leak internal info
```

Di beberapa route lain, generic message digunakan:
```typescript
return errorResponse('Internal server error', 500, rateLimitInfo);
```

Standarnya seharusnya: **selalu gunakan generic message untuk user, log detail error di server.**

#### [LOW] 20+ Instance `eslint-disable-next-line @typescript-eslint/no-explicit-any`

Setiap kali TypeScript type inference tidak bekerja, developer menggunakan `eslint-disable` daripada memperbaiki type definitions yang menjadi root cause.

#### [LOW] `package.json` Script `lint` Tidak Lengkap

```json
"scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"  // ← Tanpa target path, berperilaku tidak predictable
}
```

Seharusnya:
```json
"lint": "eslint src/ --ext .ts,.tsx",
"typecheck": "tsc --noEmit",
"format": "prettier --write src/"
```

#### [LOW] Tidak Ada `engines` di `package.json`

Tidak ada constraint Node.js version:
```json
// Seharusnya ada:
"engines": {
    "node": ">=20.0.0"
}
```

#### [LOW] `src/data/*.json` — 16 File Dead Code

16 file JSON mock data di `src/data/` tidak di-import di mana pun dalam codebase. Semua data sudah menggunakan API calls. File-file ini adalah sisa development awal yang belum dibersihkan.

---

## 11. Analisis Testing

### 11.1 Status Testing

```
Test files: 0
Test coverage: 0%
Testing framework: None
```

Tidak ada satu pun file test di seluruh repository. Tidak ada Jest, Vitest, Playwright, atau Cypress. Tidak ada `@testing-library/react`. Tidak ada test scripts di `package.json`.

### 11.2 Risiko Zero Coverage

Tanpa automated tests:
- Setiap perubahan kode bisa break functionality tanpa terdeteksi
- Tidak ada regression protection
- Deploy ke production = gambling
- Refactoring sangat berisiko

### 11.3 Rekomendasi Testing Strategy

**Prioritas 1 — Unit Tests (Vitest):**
```
src/lib/api/utils.ts        → test generateSlug(), rate limiting logic
src/lib/auth.ts             → test requireAdmin() behavior
API route handlers          → test request/response transformations
```

**Prioritas 2 — Integration Tests:**
```
Auth flow: OAuth → callback → admin check → redirect
API routes: request → middleware → DB → response
Form submissions: validate → sanitize → insert
```

**Prioritas 3 — E2E Tests (Playwright):**
```
Public site: homepage → projects → insights
Admin flow: login → create content → publish → visible di public
Contact form: submit → appear di admin messages
```

---

## 12. Analisis CI/CD & Deployment

### 12.1 Status CI/CD

```
Dockerfile: Tidak ada
.github/workflows/: Tidak ada
vercel.json: Tidak ada
CI pipeline: Tidak ada
CD pipeline: Tidak ada (kemungkinan auto-deploy dari Vercel Git integration)
```

### 12.2 Risiko Deployment Tanpa CI/CD

Setiap push ke `main` kemungkinan langsung trigger deployment ke production tanpa:
- Type checking (`tsc --noEmit`)
- Lint check
- Test execution
- Build verification
- Preview deployment review

### 12.3 Rekomendasi CI/CD Pipeline

**GitHub Actions workflow minimal:**
```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run typecheck
      - run: npm run lint
      - run: npm run test
      - run: npm run build
```

---

## 13. Analisis Dependencies

### 13.1 Daftar Dependencies

| Package | Version | Status |
|---------|---------|--------|
| `next` | **16.1.3** | ⚠️ Non-standard version |
| `react` | **19.2.3** | ⚠️ Bleeding edge |
| `@supabase/ssr` | ^0.8.0 | ✅ Latest |
| `@supabase/supabase-js` | ^2.90.1 | ✅ Latest |
| `@vercel/analytics` | ^1.6.1 | ✅ OK |
| `clsx` | ^2.1.1 | ✅ OK |
| `lucide-react` | ^0.562.0 | ✅ OK |
| `next-themes` | ^0.4.6 | ✅ OK |
| `react-markdown` | ^10.1.0 | ✅ OK |
| `rehype-raw` | ^7.0.0 | ✅ OK |
| `remark-gfm` | ^4.0.1 | ✅ OK |
| `swr` | ^2.3.8 | ⚠️ Terinstall tapi tidak dipakai properly |
| `tailwind-merge` | ^3.4.0 | ✅ OK |
| `zod` | ^4.3.5 | ⚠️ Terinstall tapi tidak digunakan |
| `tailwindcss` | ^4 | ✅ Latest |
| `typescript` | ^5 | ✅ OK |

### 13.2 Temuan Dependencies

#### [MEDIUM] `next: 16.1.3` — Version Non-Standard

Next.js resmi memiliki versi:
- **14.x** — LTS (Long Term Support)
- **15.x** — Latest stable

Version `16.1.3` tidak ada di semua releases resmi Next.js. Kemungkinan:
1. Ini adalah beta/canary release
2. Typo (harusnya `15.1.3`)
3. Custom fork

Apapun alasannya, ini perlu di-clarify. Menggunakan version yang tidak jelas sumber atau statusnya adalah risiko keamanan dan stabilitas.

#### [LOW] `swr` Redundan

SWR sudah terinstall tapi tidak digunakan. `useApi.ts` mengimplementasi ulang apa yang SWR sudah sediakan. Pilih salah satu:
- Gunakan SWR dengan benar (hapus custom hooks di `useApi.ts`)
- Hapus SWR dari dependencies dan pertahankan custom hooks

#### [LOW] Missing Dependencies untuk Production

Untuk production-grade, dependencies berikut perlu ditambahkan:
```json
"@upstash/ratelimit": "^2.0.0",    // Rate limiting berbasis Redis
"@upstash/redis": "^1.34.0",       // Redis client
"isomorphic-dompurify": "^2.21.0", // XSS sanitization
"pino": "^9.0.0",                  // Structured logging
"pino-pretty": "^11.0.0"           // Log formatting (dev only)
```

---

## 14. Analisis Logging & Observability

### 14.1 Status Logging Saat Ini

```
Logging strategy: console.error only
Log count: 74 instances console.error/console.log
Structured logging: Tidak ada
Error reporting: Tidak ada (Sentry, DataDog, dll.)
Performance monitoring: Tidak ada
Request tracing: Tidak ada
Activity audit log: Ada di DB schema, tapi TIDAK PERNAH digunakan dari kode
```

### 14.2 Masalah Logging

#### Activity Log Tidak Pernah Di-populate

Tabel `activity_log` ada di schema dengan struktur yang baik:
```sql
CREATE TABLE IF NOT EXISTS activity_log (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    admin_user_id UUID REFERENCES admin_users(id),
    action VARCHAR(100) NOT NULL,   -- e.g., 'created', 'updated', 'deleted'
    resource_type VARCHAR(100),      -- e.g., 'blog_post', 'project'
    resource_id UUID,
    changes JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

Namun tidak satu pun API route yang mengisi tabel ini. Setiap kali admin membuat, mengubah, atau menghapus konten — tidak ada audit trail.

#### `console.error` Bukan Solusi Logging Production

```typescript
// Pola ini berulang 74 kali:
console.error('Error fetching blog posts:', err);
```

Di production Vercel:
- Log tersebar di berbagai invocation instances
- Tidak ada correlation ID per request
- Tidak bisa di-query atau di-alert
- Tidak ada log retention yang terkontrol

### 14.3 Rekomendasi Logging

**Minimal viabel (structured console logging):**
```typescript
// src/lib/logger.ts
import pino from 'pino';

export const logger = pino({
    level: process.env.LOG_LEVEL || 'info',
    base: { service: 'meyspace-api' },
});

// Penggunaan:
logger.error({ err, route: '/api/v1/blog', method: 'GET' }, 'Error fetching blog posts');
```

**Production-grade (Sentry):**
```typescript
import * as Sentry from '@sentry/nextjs';

// Di error boundaries dan API routes:
Sentry.captureException(err, {
    extra: { route: '/api/v1/blog', method: 'GET', userId: user?.id }
});
```

---

## 15. Analisis Dokumentasi

### 15.1 Dokumentasi yang Ada

| File | Kualitas | Catatan |
|------|----------|---------|
| `README.md` | ✅ Baik | Overview, setup, tech stack |
| `CONTRIBUTING.md` | ✅ Baik | 531 baris, panduan developer lengkap |
| `docs/UI_GUIDELINES.md` | ✅ Baik | Panduan UI konsisten |
| `docs/SUPABASE_SETUP.md` | ✅ Baik | Setup guide detail |
| `docs/FIX_CONTACT_FORM_RLS.md` | ✅ Baik | Dokumentasi hotfix |
| `docs/BACKEND_REQ_*.md` | ✅ Baik | Requirements per halaman |

### 15.2 Gap Dokumentasi

| Yang Kurang | Severity |
|-------------|----------|
| Tidak ada `.env.example` — developer baru harus nebak env vars yang diperlukan | MEDIUM |
| Tidak ada API documentation (OpenAPI/Swagger spec) | MEDIUM |
| Tidak ada CHANGELOG.md | LOW |
| `CONTRIBUTING.md` menyebut `src/actions/` directory yang tidak ada di codebase | LOW |
| Tidak ada instruksi cara menambah admin user baru (manual SQL harus dijalankan) | MEDIUM |
| `database.types.ts` menyebut CLI regeneration command tapi tidak ada script di `package.json` | LOW |

---

## 16. Matriks Temuan Lengkap

### 16.1 CRITICAL (Perbaiki Segera — Security/Correctness Breaking)

| ID | Temuan | File | Line | Dampak |
|----|--------|------|------|--------|
| C-1 | Authorization bypass `?admin=true` — 13 routes bocorkan draft/inactive data | Multiple API routes | :20 | Data leakage ke public |
| C-2 | Zero input validation di semua POST/PUT routes — raw `req.json()` langsung ke DB | Multiple API routes | Multiple | Mass assignment, data corruption |
| C-3 | Tidak ada `middleware.ts` — session tidak di-refresh, token bisa expired mid-session | — | — | Auth bypass, session issues |
| C-4 | 0% test coverage — tidak ada satu pun automated test | — | — | Regression risk setiap deploy |

### 16.2 HIGH (Perbaiki Dalam Sprint Ini)

| ID | Temuan | File | Line | Dampak |
|----|--------|------|------|--------|
| H-1 | XSS via `dangerouslySetInnerHTML` dari data DB | `about/page.tsx` | :436 | Stored XSS jika admin ter-compromise |
| H-2 | 72 instance `(supabase as any)` — TypeScript safety hilang | Multiple | Multiple | Type errors tidak terdeteksi |
| H-3 | Tidak ada Content-Security-Policy header | `next.config.ts` | — | XSS amplification |
| H-4 | Rate limiting in-memory tidak bekerja di serverless | `lib/api/utils.ts` | :5 | DDoS / abuse tanpa proteksi |
| H-5 | Zod terinstall tapi tidak digunakan — 0 Zod schemas | All API routes | — | Unvalidated user input |
| H-6 | Auto-approve semua komentar tanpa moderasi | `comments/route.ts` | :126 | Spam dan content abuse |

### 16.3 MEDIUM (Perbaiki Dalam Iterasi Berikutnya)

| ID | Temuan | File | Line | Dampak |
|----|--------|------|------|--------|
| M-1 | Self-fetch HTTP overhead — 7+ HTTP calls per page | `(public)/page.tsx` | :212 | Latency tinggi, waste resource |
| M-2 | `cache: 'no-store'` semua public pages — tidak ada caching | Multiple pages | — | DB overload, lambat |
| M-3 | N+1 query di tags/deliverables creation | `projects/route.ts` | :117 | Performance degradasi saat insert |
| M-4 | `createAdminClient()` tidak perlu cookies | `lib/supabase/server.ts` | :40 | Anti-pattern, kompleksitas tidak perlu |
| M-5 | Database error messages diteruskan ke client | Multiple API routes | Multiple | Schema info leakage |
| M-6 | Activity log tidak pernah di-populate | All admin routes | — | Tidak ada audit trail |
| M-7 | Tidak ada `.env.example` | — | — | DX buruk, onboarding sulit |
| M-8 | `project_navigation` tabel fragile | `schema.sql` | :283 | Data tidak sinkron jika project berubah |
| M-9 | Header.tsx fetch tanpa caching | `Header.tsx` | — | API call berulang per navigasi |

### 16.4 LOW (Perbaiki Saat Ada Kesempatan)

| ID | Temuan | File | Line | Dampak |
|----|--------|------|------|--------|
| L-1 | Register page UI tanpa fungsi | `admin/register/page.tsx` | :24 | Confusing UX |
| L-2 | `buildNestedComments` duplikat di 2 file | `blog/[slug]/route.ts`, `comments/route.ts` | :107,:198 | Code duplication |
| L-3 | Dead code — `if (!isAdmin)` block kosong | `comments/route.ts` | :44 | Confusing code |
| L-4 | `src/data/*.json` — 16 file tidak digunakan | `src/data/` | — | Repo bloat |
| L-5 | `.idea/` folder ter-commit | `.idea/` | — | IDE config di repo |
| L-6 | Seed data menggunakan nama "Sarah Jenkins" | `schema.sql` | :761 | Placeholder di production |
| L-7 | `uuid_generate_v4()` usang, gunakan `gen_random_uuid()` | `schema.sql` | Multiple | Unnecessary extension dependency |
| L-8 | Missing scripts: `test`, `typecheck`, `format` | `package.json` | :5 | DX buruk, CI tidak bisa jalan |

---

## 17. Roadmap Perbaikan

Roadmap ini disusun berdasarkan prioritas bisnis dan teknis, dengan pendekatan iteratif.

---

### Phase 1 — Security Hardening (Sprint 1, ~3-5 hari)

> **Tujuan:** Menutup semua celah keamanan sebelum traffic nyata masuk.

#### 1.1 Fix Authorization Bypass (C-1)

Ganti semua `url.searchParams.get('admin') === 'true'` dengan verifikasi session nyata di 13 routes:

```typescript
// Sebelum (VULNERABLE):
const isAdmin = url.searchParams.get('admin') === 'true';

// Sesudah (SECURE):
const adminResult = await checkIsAdmin();
const isAdmin = adminResult !== null;
```

**Files yang perlu diubah:**
- `src/app/api/v1/blog/route.ts`
- `src/app/api/v1/projects/route.ts`
- `src/app/api/v1/blog/[slug]/route.ts`
- `src/app/api/v1/projects/[slug]/route.ts`
- `src/app/api/v1/experiences/route.ts`
- `src/app/api/v1/skills/route.ts`
- `src/app/api/v1/stats/route.ts`
- `src/app/api/v1/tools/route.ts`
- `src/app/api/v1/tech-stack/route.ts`
- `src/app/api/v1/about/route.ts`
- `src/app/api/v1/certifications/route.ts`
- `src/app/api/v1/education/route.ts`
- `src/app/api/v1/blog/[slug]/comments/route.ts`

#### 1.2 Tambahkan `middleware.ts` (C-3)

```typescript
// src/middleware.ts
import { createServerClient } from '@supabase/ssr';
import { NextResponse, type NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
    let supabaseResponse = NextResponse.next({ request });

    const supabase = createServerClient(
        process.env.NEXT_PUBLIC_SUPABASE_URL!,
        process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
        {
            cookies: {
                getAll() { return request.cookies.getAll(); },
                setAll(cookiesToSet) {
                    cookiesToSet.forEach(({ name, value }) => 
                        request.cookies.set(name, value));
                    supabaseResponse = NextResponse.next({ request });
                    cookiesToSet.forEach(({ name, value, options }) =>
                        supabaseResponse.cookies.set(name, value, options));
                },
            },
        }
    );

    // PENTING: Refresh session di setiap request
    await supabase.auth.getUser();

    return supabaseResponse;
}

export const config = {
    matcher: ['/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)'],
};
```

#### 1.3 Fix XSS via `dangerouslySetInnerHTML` (H-1)

Tambahkan `isomorphic-dompurify`:

```bash
npm install isomorphic-dompurify
npm install --save-dev @types/dompurify
```

```typescript
// src/app/(public)/about/page.tsx:436
import DOMPurify from 'isomorphic-dompurify';

// Sebelum:
<span dangerouslySetInnerHTML={{ __html: highlight }} />

// Sesudah:
<span dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(highlight) }} />
```

#### 1.4 Tambahkan Security Headers di `next.config.ts` (H-3)

```typescript
// next.config.ts
const nextConfig: NextConfig = {
  images: { remotePatterns: [...] },
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          {
            key: 'Content-Security-Policy',
            value: [
              "default-src 'self'",
              "script-src 'self' 'unsafe-eval' 'unsafe-inline' https://va.vercel-scripts.com",
              "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
              "img-src 'self' data: blob: https://*.supabase.co https://lh3.googleusercontent.com",
              "font-src 'self' https://fonts.gstatic.com",
              "connect-src 'self' https://*.supabase.co wss://*.supabase.co",
              "frame-ancestors 'none'",
            ].join('; ')
          },
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=31536000; includeSubDomains; preload'
          },
          { key: 'X-Frame-Options', value: 'DENY' },
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
        ],
      },
    ];
  },
};
```

---

### Phase 2 — Input Validation & Type Safety (Sprint 2, ~3-4 hari)

> **Tujuan:** Implementasikan Zod schemas, perbaiki TypeScript type safety.

#### 2.1 Buat Zod Schemas untuk Semua API Routes (C-2, H-5)

Buat file `src/lib/api/schemas.ts`:

```typescript
import { z } from 'zod';

export const BlogPostSchema = z.object({
    title: z.string().min(1).max(255),
    slug: z.string().regex(/^[a-z0-9-]+$/).optional(),
    content: z.string().min(1),
    excerpt: z.string().max(500).optional(),
    status: z.enum(['draft', 'published', 'archived']).default('draft'),
    category_id: z.string().uuid().optional(),
    featured_image_url: z.string().url().optional().nullable(),
    is_featured: z.boolean().default(false),
    read_time_minutes: z.number().int().positive().optional(),
    tags: z.array(z.string()).optional(),
    categoryName: z.string().optional(),
    meta_title: z.string().max(60).optional(),
    meta_description: z.string().max(160).optional(),
});

export const ProjectSchema = z.object({
    title: z.string().min(1).max(255),
    slug: z.string().regex(/^[a-z0-9-]+$/).optional(),
    subtitle: z.string().max(500).optional(),
    short_description: z.string().max(1000).optional(),
    description: z.string().optional(),
    status: z.enum(['draft', 'published', 'archived']).default('draft'),
    category: z.string().optional(),
    featured_image_url: z.string().url().optional().nullable(),
    is_featured: z.boolean().default(false),
    year: z.string().regex(/^\d{4}$/).optional(),
    display_order: z.number().int().min(0).default(0),
    tags: z.array(z.string()).optional(),
    deliverables: z.array(z.object({
        title: z.string(),
        description: z.string().optional(),
    })).optional(),
    outcomes: z.array(z.object({
        metric: z.string(),
        value: z.string(),
        description: z.string().optional(),
    })).optional(),
    techStack: z.array(z.string().uuid()).optional(),
});

export const ContactSchema = z.object({
    name: z.string().min(1).max(100),
    email: z.string().email(),
    subject: z.string().max(200).optional(),
    message: z.string().min(10).max(5000),
    company: z.string().max(100).optional(),
});

export const CommentSchema = z.object({
    author_name: z.string().min(1).max(100),
    author_email: z.string().email(),
    content: z.string().min(1).max(2000),
    parent_comment_id: z.string().uuid().optional().nullable(),
});

// ... dan seterusnya untuk semua entity
```

**Penggunaan di API routes:**
```typescript
// src/app/api/v1/blog/route.ts — POST handler
const body = await req.json();
const parseResult = BlogPostSchema.safeParse(body);

if (!parseResult.success) {
    return errorResponse(
        parseResult.error.issues.map(i => `${i.path.join('.')}: ${i.message}`).join(', '),
        400,
        rateLimitInfo
    );
}

const validatedData = parseResult.data;
// Sekarang gunakan validatedData, bukan body mentah
```

#### 2.2 Perbaiki `database.types.ts` — Regenerate Type Definitions (H-2)

Tambahkan script di `package.json`:

```json
"scripts": {
    "db:types": "npx supabase gen types typescript --project-id $SUPABASE_PROJECT_ID > src/types/database.types.ts"
}
```

Jalankan regenerasi untuk memastikan semua 26 tabel memiliki type definitions yang benar, sehingga tidak perlu `(supabase as any)` lagi.

Untuk tabel yang tidak ada di type file (seperti `contact_inquiries`, `newsletter_subscribers`), tambahkan manual ke `database.types.ts` atau regenerate dari Supabase CLI.

---

### Phase 3 — Performance & Caching (Sprint 3, ~2-3 hari)

> **Tujuan:** Eliminasi self-fetch antipattern, implementasikan caching yang proper.

#### 3.1 Eliminasi Self-Fetch di Public Pages (M-1, M-2)

Buat data fetching functions yang memanggil Supabase langsung:

```typescript
// src/lib/data-fetchers.ts — NEW FILE
import { createClient } from '@/lib/supabase/server';

export async function getProfileData() {
    const supabase = await createClient();
    const { data } = await supabase
        .from('profile')
        .select('*')
        .single();
    return data;
}

export async function getPublishedProjects(limit = 50) {
    const supabase = await createClient();
    const { data } = await supabase
        .from('projects')
        .select(`
            *,
            project_tag_relations(project_tags(*)),
            project_deliverables(*),
            project_outcomes(*)
        `)
        .eq('status', 'published')
        .order('display_order')
        .limit(limit);
    return data;
}

// ... dll untuk semua public data
```

#### 3.2 Implementasikan ISR dengan On-Demand Revalidation (M-2)

```typescript
// src/app/(public)/page.tsx
// Hapus fetch() calls, ganti dengan data fetchers:
export default async function Home() {
    const [profile, projects, techStack, posts, skills, stats, settings] = await Promise.all([
        getProfileData(),
        getPublishedProjects(4),
        getTechStackData(),
        getPublishedPosts(4),
        getSkillsData(),
        getStatsData(),
        getSiteSettings(),
    ]);
    // ...
}

// Aktifkan ISR dengan revalidasi per 60 detik
export const revalidate = 60;
```

```typescript
// Di admin API routes, tambahkan revalidation setelah CRUD:
import { revalidatePath } from 'next/cache';

// Setelah successful POST/PUT/DELETE:
revalidatePath('/');
revalidatePath('/projects');
revalidatePath('/insights');
```

#### 3.3 Fix N+1 Query di Tags/Deliverables (M-3)

```typescript
// src/app/api/v1/projects/route.ts — POST handler
// Ganti sequential loop dengan bulk insert:
if (tags && tags.length > 0) {
    const tagIds = await Promise.all(
        tags.map(tagName => getOrCreateTag('project_tags', tagName))
    );
    
    // Bulk insert semua sekaligus
    await supabase.from('project_tag_relations').insert(
        tagIds.map(tag => ({ project_id: project.id, tag_id: tag.id }))
    );
}

if (deliverables && deliverables.length > 0) {
    await supabase.from('project_deliverables').insert(
        deliverables.map((d, i) => ({ project_id: project.id, ...d, display_order: i }))
    );
}
```

---

### Phase 4 — Rate Limiting & Logging Production-Grade (Sprint 4, ~2-3 hari)

> **Tujuan:** Implementasikan rate limiting dan logging yang benar-benar bekerja.

#### 4.1 Rate Limiting Berbasis Redis (H-4)

Install Upstash:
```bash
npm install @upstash/ratelimit @upstash/redis
```

```typescript
// src/lib/rate-limiter.ts — NEW FILE
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

// Berbeda limits untuk endpoint berbeda
export const apiRatelimit = new Ratelimit({
    redis: Redis.fromEnv(),
    limiter: Ratelimit.slidingWindow(60, '1 m'),
    analytics: true,
    prefix: 'api',
});

export const authRatelimit = new Ratelimit({
    redis: Redis.fromEnv(),
    limiter: Ratelimit.slidingWindow(5, '1 m'),  // Lebih ketat untuk auth
    analytics: true,
    prefix: 'auth',
});

export const contactRatelimit = new Ratelimit({
    redis: Redis.fromEnv(),
    limiter: Ratelimit.slidingWindow(3, '10 m'),  // Max 3 contact per 10 menit
    prefix: 'contact',
});
```

Tambahkan env vars:
```env
UPSTASH_REDIS_REST_URL=...
UPSTASH_REDIS_REST_TOKEN=...
```

#### 4.2 Structured Logging (M-6)

```typescript
// src/lib/logger.ts — NEW FILE
const isDev = process.env.NODE_ENV === 'development';

interface LogContext {
    route?: string;
    method?: string;
    userId?: string;
    duration?: number;
    [key: string]: unknown;
}

export const logger = {
    info: (context: LogContext, message: string) => {
        console.log(JSON.stringify({ level: 'info', ...context, message, timestamp: new Date().toISOString() }));
    },
    error: (context: LogContext & { err?: unknown }, message: string) => {
        const errInfo = context.err instanceof Error 
            ? { errorMessage: context.err.message, stack: isDev ? context.err.stack : undefined }
            : { errorRaw: context.err };
        console.error(JSON.stringify({ level: 'error', ...context, ...errInfo, message, timestamp: new Date().toISOString() }));
    },
    warn: (context: LogContext, message: string) => {
        console.warn(JSON.stringify({ level: 'warn', ...context, message, timestamp: new Date().toISOString() }));
    },
};
```

#### 4.3 Implementasikan Activity Log (M-6)

```typescript
// src/lib/activity-logger.ts — NEW FILE
import { createAdminClient } from '@/lib/supabase/server';

export async function logActivity(params: {
    adminUserId: string;
    action: 'created' | 'updated' | 'deleted' | 'viewed' | 'published' | 'archived';
    resourceType: string;
    resourceId?: string;
    changes?: Record<string, unknown>;
    ipAddress?: string;
}) {
    try {
        const supabase = createAdminClient();
        await supabase.from('activity_log').insert({
            admin_user_id: params.adminUserId,
            action: params.action,
            resource_type: params.resourceType,
            resource_id: params.resourceId,
            changes: params.changes,
            ip_address: params.ipAddress,
        });
    } catch (err) {
        // Log to console but don't throw — audit log failure shouldn't break main operation
        console.error('[ActivityLog] Failed to log activity:', err);
    }
}
```

---

### Phase 5 — Testing Infrastructure (Sprint 5, ~3-4 hari)

> **Tujuan:** Bangun dasar testing dari nol.

#### 5.1 Setup Vitest

```bash
npm install --save-dev vitest @vitejs/plugin-react @testing-library/react @testing-library/jest-dom
```

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [react()],
    test: {
        environment: 'jsdom',
        setupFiles: ['./src/test/setup.ts'],
        globals: true,
    },
    resolve: {
        alias: { '@': '/src' },
    },
});
```

#### 5.2 Priority Test Cases

```typescript
// src/lib/api/__tests__/utils.test.ts
describe('generateSlug', () => {
    it('converts spaces to hyphens', () => {
        expect(generateSlug('Hello World')).toBe('hello-world');
    });
    it('removes special characters', () => {
        expect(generateSlug('Hello, World!')).toBe('hello-world');
    });
    it('handles accented characters', () => {
        expect(generateSlug('Café au lait')).toBe('cafe-au-lait');
    });
});

describe('checkRateLimit', () => {
    it('allows requests under limit', () => {
        const result = checkRateLimit('127.0.0.1');
        expect(result.allowed).toBe(true);
    });
    it('blocks after limit exceeded', () => {
        const ip = '192.168.1.1';
        for (let i = 0; i < 60; i++) checkRateLimit(ip);
        const result = checkRateLimit(ip);
        expect(result.allowed).toBe(false);
    });
});
```

```typescript
// src/app/api/v1/blog/__tests__/route.test.ts
describe('POST /api/v1/blog', () => {
    it('rejects request without auth', async () => {
        const req = new Request('http://localhost/api/v1/blog', {
            method: 'POST',
            body: JSON.stringify({ title: 'Test' }),
        });
        const res = await POST(req);
        expect(res.status).toBe(401);
    });
    
    it('validates required fields with Zod', async () => {
        // Mock admin auth
        // Submit empty body
        // Expect 400 with validation error
    });
});
```

#### 5.3 Setup Playwright untuk E2E

```bash
npm install --save-dev @playwright/test
npx playwright install
```

```typescript
// tests/e2e/public-site.spec.ts
test('homepage loads and shows content', async ({ page }) => {
    await page.goto('/');
    await expect(page.locator('h2')).toBeVisible();
    await expect(page.locator('[id="projects"]')).toBeVisible();
});

test('contact form submits successfully', async ({ page }) => {
    await page.goto('/#contact');
    await page.fill('[name="name"]', 'Test User');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="message"]', 'Test message yang cukup panjang');
    await page.click('[type="submit"]');
    await expect(page.locator('[role="status"]')).toContainText('success');
});
```

---

### Phase 6 — CI/CD & Developer Experience (Sprint 6, ~1-2 hari)

#### 6.1 Buat `.env.example`

```env
# .env.example — Template untuk environment variables
# Copy ke .env.local dan isi dengan nilai yang sesuai

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Application
NEXT_PUBLIC_BASE_URL=http://localhost:3000
NEXT_PUBLIC_SUPABASE_STORAGE_BUCKET=meyspace.dev

# Rate Limiting (Upstash Redis)
UPSTASH_REDIS_REST_URL=https://your-redis.upstash.io
UPSTASH_REDIS_REST_TOKEN=your-token

# API Rate Limit (requests per minute)
API_RATE_LIMIT=60

# Logging
LOG_LEVEL=info

# Optional: Error Reporting
SENTRY_DSN=https://your-sentry-dsn
```

#### 6.2 Update `package.json` Scripts

```json
"scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint src/ --ext .ts,.tsx",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test",
    "test:coverage": "vitest run --coverage",
    "format": "prettier --write src/",
    "db:types": "npx supabase gen types typescript --project-id $SUPABASE_PROJECT_ID > src/types/database.types.ts"
}
```

#### 6.3 GitHub Actions CI/CD

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  quality-check:
    name: Type Check, Lint & Test
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Type check
        run: npm run typecheck
      
      - name: Lint
        run: npm run lint
      
      - name: Run tests
        run: npm run test
      
      - name: Build
        run: npm run build
        env:
          NEXT_PUBLIC_SUPABASE_URL: ${{ secrets.NEXT_PUBLIC_SUPABASE_URL }}
          NEXT_PUBLIC_SUPABASE_ANON_KEY: ${{ secrets.NEXT_PUBLIC_SUPABASE_ANON_KEY }}
          NEXT_PUBLIC_BASE_URL: http://localhost:3000
```

---

### Summary Roadmap

| Phase | Fokus | Durasi | Prioritas |
|-------|-------|--------|-----------|
| Phase 1 | Security Hardening | 3-5 hari | CRITICAL — Lakukan pertama |
| Phase 2 | Input Validation & Types | 3-4 hari | CRITICAL/HIGH |
| Phase 3 | Performance & Caching | 2-3 hari | HIGH/MEDIUM |
| Phase 4 | Rate Limiting & Logging | 2-3 hari | HIGH/MEDIUM |
| Phase 5 | Testing Infrastructure | 3-4 hari | HIGH (long-term) |
| Phase 6 | CI/CD & DX | 1-2 hari | MEDIUM |

**Total estimasi:** 14-21 hari kerja untuk mencapai production/industrial-grade.

---

## Appendix: Quick Wins (Bisa Dilakukan dalam 1 Jam)

Tasks berikut sangat mudah dan berimpact tinggi:

1. **Tambahkan `.env.example`** — Copy dari docs/SUPABASE_SETUP.md, tambahkan semua vars
2. **Hapus `src/data/*.json`** — 16 file yang tidak dipakai
3. **Hapus `.idea/`** dari repo dan tambahkan ke `.gitignore`
4. **Fix `package.json` scripts** — tambahkan `typecheck` dan `lint` yang benar
5. **Fix dead code** di `comments/route.ts` — hapus empty `if (!isAdmin)` block
6. **Fix register page** — tambahkan notice "Coming soon" atau hapus link ke halaman ini
7. **Fix `checkIsAdmin`** — ganti `select('*')` dengan `select('id, role, is_active')`
8. **Fix `createAdminClient`** — gunakan `createClient` biasa dari `@supabase/supabase-js`

---

*Laporan ini dihasilkan dari analisis statis lengkap pada 27 Februari 2026. Total: 27 temuan, 4 Critical, 6 High, 9 Medium, 8 Low.*
