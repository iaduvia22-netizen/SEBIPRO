# 🏛️ SEBI PRO — BLUEPRINT MAESTRO

## Sistema Educativo Backoffice Integral PRO

> **Versión:** 1.0.0 | **Fecha:** Enero 2026 | **Arquitecto:** Google Product Specialist

---

## 📋 ÍNDICE

1. [Visión y Alcance](#1-visión-y-alcance)
2. [Stack Tecnológico](#2-stack-tecnológico)
3. [Estructura de Carpetas](#3-estructura-de-carpetas)
4. [Arquitectura del Sistema](#4-arquitectura-del-sistema)
5. [Flujo de Onboarding y Sesiones](#5-flujo-de-onboarding-y-sesiones)
6. [Estrategia de Documentación](#6-estrategia-de-documentación)
7. [Guía de Estilo y Voz](#7-guía-de-estilo-y-voz)
8. [Estándares de Calidad](#8-estándares-de-calidad)
9. [Roadmap de Implementación](#9-roadmap-de-implementación)

---

## 1. VISIÓN Y ALCANCE

### 1.1 Declaración de Producto

**SEBI PRO** es un ecosistema educativo integral cloud-native que unifica la gestión académica (SIS), aprendizaje digital (LMS) y administración financiera (ERP) en una única plataforma interoperable.

### 1.2 Principios Arquitectónicos

| Principio                            | Descripción                                        |
| ------------------------------------ | -------------------------------------------------- |
| **Single Source of Truth**           | Cada dato existe en UN solo lugar                  |
| **API-First**                        | Todo componente expone y consume APIs REST/GraphQL |
| **Event-Driven**                     | Los sistemas se comunican mediante eventos         |
| **Modular Monolith → Microservices** | Comenzar modular, extraer servicios según demanda  |
| **Security by Design**               | Autenticación/autorización en cada capa            |

### 1.3 Jerarquía de Funcionalidades

```
┌─────────────────────────────────────────────────────────────┐
│  TERCIARIAS: IA, Predictiva, Gamificación, Blockchain      │ → Diferenciación
├─────────────────────────────────────────────────────────────┤
│  SECUNDARIAS: Interoperabilidad, Automatización, Reportes  │ → Eficiencia
├─────────────────────────────────────────────────────────────┤
│  PRIMARIAS: SIS + LMS + ERP + Auth + Cloud                 │ → Operatividad
└─────────────────────────────────────────────────────────────┘
```

---

## 2. STACK TECNOLÓGICO

### 2.1 Frontend

| Tecnología                | Justificación                                                          |
| ------------------------- | ---------------------------------------------------------------------- |
| **React 18+**             | Componentes reutilizables, ecosistema maduro, soporte corporativo Meta |
| **Vite 5**                | Build 10-100x más rápido que CRA, HMR instantáneo                      |
| **TypeScript 5**          | Type-safety obligatorio, reduce bugs 40%, mejora DX                    |
| **TailwindCSS 3**         | Utilidades atómicas, consistencia visual, tree-shaking óptimo          |
| **React Router 6**        | Nested routes, loaders, acciones declarativas                          |
| **TanStack Query**        | Cache inteligente, sincronización servidor, offline-first              |
| **Zustand**               | Estado global ligero (2KB), sin boilerplate                            |
| **React Hook Form + Zod** | Formularios performantes + validación schema-driven                    |

### 2.2 Backend

| Tecnología                    | Justificación                                                     |
| ----------------------------- | ----------------------------------------------------------------- |
| **Firebase Suite**            | Auth, Firestore, Storage, Functions — escalabilidad automática    |
| **Cloud Functions (Node 20)** | Serverless, pay-per-use, integración nativa                       |
| **Firestore**                 | NoSQL tiempo real, offline sync, reglas de seguridad declarativas |
| **Firebase Auth**             | SSO, OAuth2, MFA, session management out-of-the-box               |

### 2.3 Infraestructura

| Tecnología           | Justificación                                  |
| -------------------- | ---------------------------------------------- |
| **Firebase Hosting** | CDN global, SSL automático, preview channels   |
| **Cloud Storage**    | Documentos estudiantiles, contenido multimedia |
| **BigQuery**         | Data warehouse para analítica avanzada         |
| **Pub/Sub**          | Comunicación async entre módulos               |

### 2.4 DevOps & QA

| Tecnología              | Justificación                                   |
| ----------------------- | ----------------------------------------------- |
| **GitHub Actions**      | CI/CD nativo, matrix builds, secrets management |
| **Vitest**              | Testing unitario/integración compatible Vite    |
| **Playwright**          | E2E testing cross-browser                       |
| **ESLint + Prettier**   | Consistencia de código automática               |
| **Husky + lint-staged** | Pre-commit hooks obligatorios                   |

### 2.5 Dependencias Clave

```json
{
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "react-router-dom": "^6.22.0",
    "@tanstack/react-query": "^5.20.0",
    "zustand": "^4.5.0",
    "firebase": "^10.8.0",
    "zod": "^3.22.0",
    "react-hook-form": "^7.50.0",
    "@hookform/resolvers": "^3.3.0",
    "date-fns": "^3.3.0",
    "recharts": "^2.12.0",
    "lucide-react": "^0.330.0",
    "framer-motion": "^11.0.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "vite": "^5.1.0",
    "@vitejs/plugin-react-swc": "^3.6.0",
    "tailwindcss": "^3.4.0",
    "eslint": "^8.56.0",
    "prettier": "^3.2.0",
    "vitest": "^1.2.0",
    "playwright": "^1.41.0"
  }
}
```

---

## 3. ESTRUCTURA DE CARPETAS

```
sebi-pro/
├── 📁 .github/
│   └── workflows/
│       ├── ci.yml                 # Lint, test, build
│       └── deploy.yml             # Deploy a Firebase
│
├── 📁 .husky/
│   ├── pre-commit                 # Lint-staged
│   └── commit-msg                 # Conventional commits
│
├── 📁 docs/
│   ├── BLUEPRINT.md               # ← ESTE DOCUMENTO
│   ├── DEV_LOG.md                 # Bitácora de desarrollo
│   ├── API_REFERENCE.md           # Documentación endpoints
│   └── CHANGELOG.md               # Historial de versiones
│
├── 📁 public/
│   ├── favicon.ico
│   ├── manifest.json
│   └── assets/
│       └── images/
│
├── 📁 src/
│   │
│   ├── 📁 app/                    # Configuración de aplicación
│   │   ├── App.tsx                # Componente raíz
│   │   ├── router.tsx             # Definición de rutas
│   │   └── providers.tsx          # Context providers
│   │
│   ├── 📁 core/                   # Núcleo compartido
│   │   ├── 📁 auth/               # Sistema de autenticación
│   │   │   ├── AuthContext.tsx
│   │   │   ├── AuthProvider.tsx
│   │   │   ├── useAuth.ts
│   │   │   └── guards/
│   │   │       ├── ProtectedRoute.tsx
│   │   │       └── RoleGuard.tsx
│   │   │
│   │   ├── 📁 api/                # Cliente API
│   │   │   ├── firebase.ts        # Configuración Firebase
│   │   │   ├── httpClient.ts      # Axios/Fetch wrapper
│   │   │   └── endpoints.ts       # Constantes de endpoints
│   │   │
│   │   ├── 📁 hooks/              # Hooks globales
│   │   │   ├── useDebounce.ts
│   │   │   ├── useMediaQuery.ts
│   │   │   └── useLocalStorage.ts
│   │   │
│   │   └── 📁 utils/              # Utilidades puras
│   │       ├── formatters.ts
│   │       ├── validators.ts
│   │       └── constants.ts
│   │
│   ├── 📁 modules/                # Módulos de dominio (Feature-based)
│   │   │
│   │   ├── 📁 sis/                # Sistema de Información Estudiantil
│   │   │   ├── 📁 components/
│   │   │   │   ├── StudentCard.tsx
│   │   │   │   ├── StudentList.tsx
│   │   │   │   └── StudentForm.tsx
│   │   │   ├── 📁 pages/
│   │   │   │   ├── StudentsPage.tsx
│   │   │   │   └── StudentDetailPage.tsx
│   │   │   ├── 📁 hooks/
│   │   │   │   ├── useStudents.ts
│   │   │   │   └── useStudentMutations.ts
│   │   │   ├── 📁 services/
│   │   │   │   └── studentService.ts
│   │   │   ├── 📁 types/
│   │   │   │   └── student.types.ts
│   │   │   └── index.ts           # Barrel export
│   │   │
│   │   ├── 📁 lms/                # Learning Management System
│   │   │   ├── 📁 components/
│   │   │   ├── 📁 pages/
│   │   │   ├── 📁 hooks/
│   │   │   ├── 📁 services/
│   │   │   ├── 📁 types/
│   │   │   └── index.ts
│   │   │
│   │   ├── 📁 erp/                # Enterprise Resource Planning
│   │   │   ├── 📁 billing/        # Facturación
│   │   │   ├── 📁 payroll/        # Nómina
│   │   │   └── 📁 reports/        # Reportes financieros
│   │   │
│   │   ├── 📁 admissions/         # Admisiones y Matrículas
│   │   │
│   │   ├── 📁 hr/                 # Recursos Humanos
│   │   │
│   │   └── 📁 analytics/          # Analítica y Dashboards
│   │
│   ├── 📁 shared/                 # Componentes compartidos
│   │   ├── 📁 ui/                 # Design System
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Table.tsx
│   │   │   ├── Card.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── 📁 layout/
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── MainLayout.tsx
│   │   │
│   │   └── 📁 feedback/
│   │       ├── LoadingSkeleton.tsx
│   │       ├── ErrorBoundary.tsx
│   │       └── Toast.tsx
│   │
│   ├── 📁 styles/
│   │   ├── globals.css            # Estilos base + Tailwind
│   │   └── theme.ts               # Tokens de diseño
│   │
│   ├── 📁 types/
│   │   ├── global.d.ts
│   │   └── api.types.ts
│   │
│   └── main.tsx                   # Entry point
│
├── 📁 functions/                  # Cloud Functions
│   ├── src/
│   │   ├── triggers/              # Firestore triggers
│   │   ├── scheduled/             # Cron jobs
│   │   ├── api/                   # HTTP endpoints
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── 📁 tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── .env.example                   # Variables de entorno template
├── .eslintrc.cjs
├── .prettierrc
├── firestore.rules
├── firebase.json
├── tailwind.config.js
├── tsconfig.json
├── vite.config.ts
└── package.json
```

---

## 4. ARQUITECTURA DEL SISTEMA

### 4.1 Diagrama de Alto Nivel

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           CAPA DE PRESENTACIÓN                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Portal     │  │  Portal     │  │  Portal     │  │  App Móvil  │    │
│  │  Admin      │  │  Docente    │  │  Estudiante │  │  (PWA)      │    │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘    │
└─────────┼────────────────┼────────────────┼────────────────┼───────────┘
          │                │                │                │
          ▼                ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           CAPA DE SEGURIDAD                             │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Firebase Auth (SSO) + Role-Based Access Control (RBAC)        │    │
│  │  • Roles: SUPER_ADMIN | ADMIN | TEACHER | STUDENT | PARENT     │    │
│  └────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        CAPA DE SERVICIOS (API)                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  SIS API    │  │  LMS API    │  │  ERP API    │  │ Comms API   │    │
│  │  /students  │  │  /courses   │  │  /billing   │  │ /notify     │    │
│  │  /grades    │  │  /content   │  │  /payroll   │  │ /messages   │    │
│  │  /attendance│  │  /assignments│ │  /reports   │  │             │    │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘    │
└─────────┼────────────────┼────────────────┼────────────────┼───────────┘
          │                │                │                │
          ▼                ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       CAPA DE EVENTOS (Pub/Sub)                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Event Bus: grade.updated | payment.completed | student.enrolled│   │
│  └────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          CAPA DE DATOS                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Firestore  │  │  Cloud      │  │  BigQuery   │  │  Redis      │    │
│  │  (OLTP)     │  │  Storage    │  │  (OLAP)     │  │  (Cache)    │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Modelo de Datos (Firestore Collections)

```
/institutions/{institutionId}
    ├── /users/{userId}
    │       ├── role: "admin" | "teacher" | "student" | "parent"
    │       ├── email, displayName, photoURL
    │       └── metadata: { createdAt, lastLogin }
    │
    ├── /students/{studentId}
    │       ├── personalInfo: { names, document, birthDate }
    │       ├── enrollmentStatus: "active" | "inactive" | "graduated"
    │       ├── currentPeriod, currentGrade
    │       └── /grades/{gradeId}
    │       └── /attendance/{attendanceId}
    │
    ├── /courses/{courseId}
    │       ├── title, description, teacherId
    │       ├── /content/{contentId}
    │       ├── /assignments/{assignmentId}
    │       └── /enrollments/{enrollmentId}
    │
    ├── /billing/{billingId}
    │       ├── studentId, concept, amount
    │       ├── status: "pending" | "paid" | "overdue"
    │       └── paymentDate, dueDate
    │
    └── /staff/{staffId}
            ├── personalInfo, contractType
            ├── salary, workload
            └── /evaluations/{evalId}
```

---

## 5. FLUJO DE ONBOARDING Y SESIONES

### 5.1 Experiencia del Primer Usuario (Admin Institucional)

```
┌──────────────────────────────────────────────────────────────────┐
│                    FLUJO DE PRIMER ACCESO                        │
└──────────────────────────────────────────────────────────────────┘

PASO 1: LANDING PAGE
─────────────────────
• Usuario llega a sebi-pro.edu
• CTA prominente: "Inicia Tu Prueba Gratuita"
• Skeleton loader mientras carga contenido

PASO 2: REGISTRO INSTITUCIONAL
─────────────────────────────────
┌─────────────────────────────────┐
│  📝 Crear Cuenta Institucional  │
├─────────────────────────────────┤
│  Nombre de la Institución: ___  │
│  Correo Administrador: ______   │
│  Contraseña: ________________   │
│  País/Región: _______________   │
│                                 │
│  ☑️ Acepto términos y privacidad │
│                                 │
│  [    Crear Mi Cuenta     ]     │
└─────────────────────────────────┘
• Validación en tiempo real (Zod)
• Feedback visual inmediato
• Envío de email de verificación

PASO 3: VERIFICACIÓN DE EMAIL
──────────────────────────────
• Pantalla de confirmación con animación
• Link mágico en correo
• Redirección automática post-verificación

PASO 4: WIZARD DE CONFIGURACIÓN (3 pasos)
──────────────────────────────────────────
┌─────────────────────────────────────────┐
│  ⚙️ Configura tu Institución (1/3)      │
├─────────────────────────────────────────┤
│  [●] Información Básica                 │
│  [ ] Períodos Académicos                │
│  [ ] Primeros Usuarios                  │
├─────────────────────────────────────────┤
│  Logo: [Subir imagen]                   │
│  Tipo: ○ Colegio ○ Universidad ○ Instituto│
│  Modalidad: ☑️ Presencial ☑️ Virtual     │
│                                         │
│  [Anterior]            [Siguiente →]    │
└─────────────────────────────────────────┘

PASO 5: TOUR INTERACTIVO (OPCIONAL)
────────────────────────────────────
• Tooltips guiados con Framer Motion
• Highlights en secciones clave
• Skip disponible pero no recomendado
• Finaliza con celebración (confetti)

PASO 6: DASHBOARD OPERATIVO
────────────────────────────
• Widgets vacíos con CTAs claros
• "Tu primera tarea: Agregar un estudiante"
• Checklist de progreso visible
```

### 5.2 Gestión de Sesiones y Rutas Protegidas

```typescript
// src/core/auth/AuthContext.tsx
interface AuthState {
  user: User | null;
  role: UserRole | null;
  institution: Institution | null;
  isLoading: boolean;
  isAuthenticated: boolean;
}

// Persistencia de sesión
const SESSION_CONFIG = {
  persistence: "LOCAL", // Persiste entre recargas
  sessionTimeout: 8 * 60 * 60 * 1000, // 8 horas
  refreshThreshold: 30 * 60 * 1000, // Refresh 30 min antes
};
```

```typescript
// src/app/router.tsx - Definición de Rutas
const router = createBrowserRouter([
  // RUTAS PÚBLICAS
  {
    path: '/',
    element: <PublicLayout />,
    children: [
      { index: true, element: <LandingPage /> },
      { path: 'login', element: <LoginPage /> },
      { path: 'register', element: <RegisterPage /> },
      { path: 'verify-email', element: <VerifyEmailPage /> },
      { path: 'forgot-password', element: <ForgotPasswordPage /> },
    ],
  },

  // RUTAS PROTEGIDAS
  {
    path: '/app',
    element: <ProtectedRoute><AppLayout /></ProtectedRoute>,
    children: [
      { index: true, element: <DashboardPage /> },

      // SIS
      {
        path: 'students',
        element: <RoleGuard roles={['admin', 'teacher']}><StudentsPage /></RoleGuard>,
      },

      // LMS
      { path: 'courses', element: <CoursesPage /> },
      { path: 'courses/:courseId', element: <CourseDetailPage /> },

      // ERP (Solo Admin)
      {
        path: 'finance',
        element: <RoleGuard roles={['admin']}><Outlet /></RoleGuard>,
        children: [
          { path: 'billing', element: <BillingPage /> },
          { path: 'payroll', element: <PayrollPage /> },
        ],
      },
    ],
  },

  // 404
  { path: '*', element: <NotFoundPage /> },
]);
```

### 5.3 Matriz de Permisos por Rol

| Funcionalidad          | Super Admin | Admin | Docente | Estudiante | Padre  |
| ---------------------- | :---------: | :---: | :-----: | :--------: | :----: |
| Ver Dashboard          |     ✅      |  ✅   |   ✅    |     ✅     |   ✅   |
| Gestionar Usuarios     |     ✅      |  ✅   |   ❌    |     ❌     |   ❌   |
| Ver Estudiantes        |     ✅      |  ✅   |   ✅    |     ❌     |  🔶\*  |
| Editar Calificaciones  |     ✅      |  ✅   |   ✅    |     ❌     |   ❌   |
| Ver Mis Calificaciones |     N/A     |  N/A  |   N/A   |     ✅     |   ✅   |
| Gestionar Cursos       |     ✅      |  ✅   |   ✅    |     ❌     |   ❌   |
| Acceder Contenido      |     ✅      |  ✅   |   ✅    |     ✅     |   ❌   |
| Facturación            |     ✅      |  ✅   |   ❌    |     ❌     | 🔶\*\* |
| Nómina                 |     ✅      |  ✅   |   ❌    |     ❌     |   ❌   |
| Reportes Globales      |     ✅      |  ✅   |   ❌    |     ❌     |   ❌   |

\*🔶 Solo sus hijos | \*\*🔶 Solo su cuenta

---

## 6. ESTRATEGIA DE DOCUMENTACIÓN

### 6.1 Archivos de Documentación

| Archivo            | Propósito                       | Actualización                |
| ------------------ | ------------------------------- | ---------------------------- |
| `BLUEPRINT.md`     | Arquitectura y decisiones macro | Por fase                     |
| `DEV_LOG.md`       | Bitácora diaria de desarrollo   | Cada commit significativo    |
| `CHANGELOG.md`     | Historial público de versiones  | Cada release                 |
| `API_REFERENCE.md` | Documentación de endpoints      | Con cada endpoint nuevo      |
| `CONTRIBUTING.md`  | Guía para colaboradores         | Inicial + revisar trimestral |

### 6.2 Formato de DEV_LOG.md

```markdown
# 📓 DEV LOG — SEBI PRO

## [2026-01-17] Inicialización del Proyecto

### ✅ Completado

- Creación de BLUEPRINT.md con arquitectura base
- Definición de stack tecnológico

### 🔧 En Progreso

- Setup inicial de Vite + React + TypeScript

### 🐛 Issues Encontrados

- Ninguno

### 📝 Decisiones Técnicas

| Decisión            | Alternativas Consideradas | Justificación                 |
| ------------------- | ------------------------- | ----------------------------- |
| Zustand sobre Redux | Redux, Jotai, Recoil      | Menor boilerplate, API simple |

### 🔮 Próximos Pasos

- [ ] Configurar Firebase
- [ ] Implementar AuthContext
```

---

## 7. GUÍA DE ESTILO Y VOZ

### 7.1 Tono de Comunicación (UX Writing)

| Contexto     | Tono                | Ejemplo ✅                                                  | Evitar ❌             |
| ------------ | ------------------- | ----------------------------------------------------------- | --------------------- |
| Éxito        | Celebratorio        | "¡Estudiante inscrito exitosamente!"                        | "Registro completado" |
| Error        | Empático + Solución | "No pudimos guardar. ¿Revisamos la conexión?"               | "Error 500"           |
| Carga        | Informativo         | "Preparando tu dashboard..."                                | "Loading..."          |
| Vacío        | Orientador          | "Aún no hay estudiantes. ¡Agrega el primero!"               | "Sin datos"           |
| Confirmación | Claro               | "¿Eliminar a Juan Pérez? Esta acción no se puede deshacer." | "¿Confirmar?"         |

### 7.2 Principios de Escritura

1. **Claridad sobre Creatividad**: "Guardar" no "Persistir"
2. **Voz Activa**: "Creaste un curso" no "Un curso fue creado"
3. **Brevedad**: Máximo 15 palabras por mensaje
4. **Humanidad**: "Algo salió mal" no "Exception thrown"
5. **Consistencia**: Mismo término siempre (Estudiante, no Alumno alternado)

### 7.3 Palabras Clave SEO (Permear en UI)

| Primarias          | Secundarias         | Long-tail                        |
| ------------------ | ------------------- | -------------------------------- |
| Sistema educativo  | Gestión escolar     | Software para colegios Colombia  |
| Plataforma LMS     | Control de notas    | Sistema de matrículas online     |
| ERP educativo      | Facturación escolar | Gestión académica en la nube     |
| Software académico | Asistencia digital  | Plataforma educativa todo en uno |

### 7.4 Paleta de Colores del Brand

```css
:root {
  /* Primarios */
  --color-primary-50: #eef2ff;
  --color-primary-500: #6366f1; /* Indigo */
  --color-primary-900: #312e81;

  /* Semánticos */
  --color-success: #10b981; /* Emerald */
  --color-warning: #f59e0b; /* Amber */
  --color-error: #ef4444; /* Red */
  --color-info: #3b82f6; /* Blue */

  /* Neutrales */
  --color-gray-50: #f9fafb;
  --color-gray-900: #111827;
}
```

---

## 8. ESTÁNDARES DE CALIDAD

### 8.1 Reglas de Clean Code

```typescript
// ✅ CORRECTO
function calculateStudentAverage(grades: Grade[]): number {
  if (grades.length === 0) return 0;

  const sum = grades.reduce((acc, grade) => acc + grade.value, 0);
  return sum / grades.length;
}

// ❌ INCORRECTO
function calc(g: any[]): any {
  let s = 0;
  for (let i = 0; i < g.length; i++) s += g[i].v;
  return s / g.length;
}
```

### 8.2 Configuración ESLint

```javascript
// .eslintrc.cjs
module.exports = {
  root: true,
  env: { browser: true, es2022: true },
  extends: [
    "eslint:recommended",
    "plugin:@typescript-eslint/strict",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "prettier",
  ],
  rules: {
    // Complejidad
    complexity: ["error", 10],
    "max-lines-per-function": ["warn", 50],
    "max-depth": ["error", 3],

    // TypeScript
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/explicit-function-return-type": "warn",

    // React
    "react/prop-types": "off",
    "react/react-in-jsx-scope": "off",

    // Imports
    "no-duplicate-imports": "error",
    "sort-imports": ["warn", { ignoreDeclarationSort: true }],
  },
};
```

### 8.3 Configuración Prettier

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "always"
}
```

### 8.4 Convención de Commits (Conventional Commits)

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

| Type       | Uso                        |
| ---------- | -------------------------- |
| `feat`     | Nueva funcionalidad        |
| `fix`      | Corrección de bug          |
| `docs`     | Documentación              |
| `style`    | Formato (no afecta lógica) |
| `refactor` | Refactorización            |
| `test`     | Agregar/modificar tests    |
| `chore`    | Tareas de mantenimiento    |

**Ejemplos:**

```
feat(sis): add student enrollment form
fix(auth): resolve session persistence issue
docs: update BLUEPRINT with API section
```

### 8.5 Checklist Pre-Commit

```bash
# .husky/pre-commit
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npx lint-staged
```

```json
// package.json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{css,json,md}": ["prettier --write"]
  }
}
```

---

## 9. ROADMAP DE IMPLEMENTACIÓN

### Fase 0: Foundation (Semana 1-2)

- [x] Crear BLUEPRINT.md
- [ ] Setup Vite + React + TypeScript
- [ ] Configurar TailwindCSS
- [ ] Configurar ESLint + Prettier + Husky
- [ ] Configurar Firebase (Auth + Firestore)
- [ ] Implementar AuthContext + ProtectedRoute
- [ ] Crear Layout base (Sidebar, Header)

### Fase 1: MVP Primario (Semana 3-6)

- [ ] **SIS Core**
  - [ ] CRUD Estudiantes
  - [ ] Gestión de Calificaciones
  - [ ] Control de Asistencia
- [ ] **LMS Básico**
  - [ ] Creación de Cursos
  - [ ] Subida de Contenido
  - [ ] Tareas y Evaluaciones
- [ ] **ERP Esencial**
  - [ ] Generación de Facturas
  - [ ] Registro de Pagos
  - [ ] Reporte básico

### Fase 2: Interoperabilidad (Semana 7-10)

- [ ] Event-driven sync entre SIS ↔ LMS ↔ ERP
- [ ] Automatización de Admisiones
- [ ] Sistema de Notificaciones
- [ ] Dashboards de Analítica

### Fase 3: Innovación (Semana 11-16)

- [ ] AI Assistant (Chatbot)
- [ ] Contenido generado con IA
- [ ] Analítica Predictiva
- [ ] Gamificación
- [ ] Credenciales Blockchain

---

## 📌 NOTAS FINALES

Este BLUEPRINT es un **documento vivo**. Debe evolucionar con el proyecto. Cualquier desviación significativa debe documentarse en el `DEV_LOG.md` con justificación.

**Mantra del Proyecto:**

> _"Si no está en el BLUEPRINT, no existe. Si cambia, se documenta."_

---

_Documento generado por el Arquitecto de Software Senior — Enero 2026_
