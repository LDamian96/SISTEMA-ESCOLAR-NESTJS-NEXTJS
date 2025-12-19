# Guia de Conexion Frontend-Backend

## Sistema de Gestion Escolar

Este documento detalla como conectar `escuela-frontend` (Next.js) con `escuela-backend` (NestJS).

---

## RESUMEN EJECUTIVO

| Aspecto | Detalle |
|---------|---------|
| **Backend** | NestJS + Prisma + PostgreSQL + Redis |
| **Frontend** | Next.js 14 App Router |
| **Base URL API** | `http://localhost:4000/api/v1` |
| **Autenticacion** | JWT con HTTP-Only Cookies |
| **WebSocket** | Socket.IO (chat y notificaciones) |
| **Estado Actual** | Frontend usa mock data en `mock-data.ts` |

---

## 1. CONFIGURACION INICIAL

### 1.1 Variables de Entorno Frontend

Crear/modificar `escuela-frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
NEXT_PUBLIC_WS_URL=ws://localhost:4000
```

### 1.2 Cambio Critico en Auth Context

**Archivo:** `escuela-frontend/src/lib/auth-context.tsx`

```typescript
// CAMBIAR de:
const USE_MOCK_AUTH = true;

// A:
const USE_MOCK_AUTH = false;
```

### 1.3 Configuracion de Cookies

El backend usa HTTP-Only cookies para tokens:
- `accessToken`: JWT de acceso (15 min)
- `refreshToken`: Token de refresco (7 dias)

El cliente Axios debe incluir `withCredentials: true`.

---

## 2. MAPEO COMPLETO DE ENDPOINTS

### 2.1 Autenticacion (`/api/v1/auth`)

| Frontend Service | Backend Endpoint | Metodo | Body/Params |
|-----------------|------------------|--------|-------------|
| `login(email, password)` | `/api/v1/auth/login` | POST | `{ email, password }` |
| `logout()` | `/api/v1/auth/logout` | POST | - |
| `getCurrentUser()` | `/api/v1/auth/me` | GET | - |
| `refreshToken()` | `/api/v1/auth/refresh` | POST | Cookie automatico |
| `changePassword()` | `/api/v1/auth/change-password` | POST | `{ currentPassword, newPassword }` |

**Respuesta Login:**
```typescript
{
  success: true,
  data: {
    user: {
      id: string,
      email: string,
      firstName: string,
      lastName: string,
      role: 'ADMIN' | 'TEACHER' | 'STUDENT' | 'PARENT',
      schoolId: string | null,
      teacherId?: string,  // Solo si role === 'TEACHER'
      studentId?: string,  // Solo si role === 'STUDENT'
      parentId?: string    // Solo si role === 'PARENT'
    },
    accessToken: string  // Tambien en cookie HttpOnly
  }
}
```

---

### 2.2 Usuarios (`/api/v1/users`)

| Accion | Endpoint | Metodo | Roles |
|--------|----------|--------|-------|
| Listar usuarios | `/api/v1/users` | GET | ADMIN |
| Ver usuario | `/api/v1/users/:id` | GET | ADMIN |
| Crear usuario | `/api/v1/users` | POST | ADMIN |
| Actualizar usuario | `/api/v1/users/:id` | PATCH | ADMIN |
| Eliminar usuario | `/api/v1/users/:id` | DELETE | ADMIN |

**DTO Crear Usuario:**
```typescript
{
  email: string,
  password: string,
  firstName: string,
  lastName: string,
  role: 'ADMIN' | 'TEACHER' | 'STUDENT' | 'PARENT',
  phone?: string,
  address?: string,
  schoolId?: string
}
```

---

### 2.3 Escuelas (`/api/v1/schools`)

| Accion | Endpoint | Metodo | Roles |
|--------|----------|--------|-------|
| Listar escuelas | `/api/v1/schools` | GET | ADMIN |
| Ver escuela | `/api/v1/schools/:id` | GET | ADMIN, TEACHER |
| Crear escuela | `/api/v1/schools` | POST | ADMIN |
| Actualizar escuela | `/api/v1/schools/:id` | PATCH | ADMIN |
| Eliminar escuela | `/api/v1/schools/:id` | DELETE | ADMIN |

---

### 2.4 Anos Academicos (`/api/v1/academic-years`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar anos | `/api/v1/academic-years` | GET | `?schoolId=` |
| Ano actual | `/api/v1/academic-years/current/:schoolId` | GET | - |
| Crear ano | `/api/v1/academic-years` | POST | - |
| Actualizar ano | `/api/v1/academic-years/:id` | PATCH | - |
| Establecer actual | `/api/v1/academic-years/:id/set-current` | PUT | - |

---

### 2.5 Secciones/Grados (`/api/v1/grade-sections`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar secciones | `/api/v1/grade-sections` | GET | `?schoolId=&academicYearId=` |
| Ver seccion | `/api/v1/grade-sections/:id` | GET | - |
| Estudiantes de seccion | `/api/v1/grade-sections/:id/students` | GET | - |
| Cursos de seccion | `/api/v1/grade-sections/:id/courses` | GET | - |
| Crear seccion | `/api/v1/grade-sections` | POST | - |
| Actualizar seccion | `/api/v1/grade-sections/:id` | PATCH | - |

**DTO:**
```typescript
{
  grade: string,        // "1", "2", etc.
  section: string,      // "A", "B", etc.
  level: 'PRIMARY' | 'SECONDARY',
  capacity: number,
  schoolId: string,
  academicYearId: string
}
```

---

### 2.6 Materias (`/api/v1/subjects`)

| Accion | Endpoint | Metodo |
|--------|----------|--------|
| Listar materias | `/api/v1/subjects` | GET |
| Ver materia | `/api/v1/subjects/:id` | GET |
| Cursos de materia | `/api/v1/subjects/:id/courses` | GET |
| Crear materia | `/api/v1/subjects` | POST |
| Actualizar materia | `/api/v1/subjects/:id` | PATCH |
| Eliminar materia | `/api/v1/subjects/:id` | DELETE |

---

### 2.7 Profesores (`/api/v1/teachers`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar profesores | `/api/v1/teachers` | GET | `?schoolId=` |
| Ver profesor | `/api/v1/teachers/:id` | GET | - |
| Cursos del profesor | `/api/v1/teachers/:id/courses` | GET | - |
| Crear profesor | `/api/v1/teachers` | POST | - |
| Actualizar profesor | `/api/v1/teachers/:id` | PATCH | - |
| Eliminar profesor | `/api/v1/teachers/:id` | DELETE | - |

**DTO Crear Profesor:**
```typescript
{
  // Datos de usuario
  email: string,
  password: string,
  firstName: string,
  lastName: string,
  phone?: string,
  // Datos de profesor
  employeeCode?: string,
  specialization?: string,
  schoolId: string
}
```

---

### 2.8 Estudiantes (`/api/v1/students`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar estudiantes | `/api/v1/students` | GET | `?schoolId=&gradeSectionId=` |
| Ver estudiante | `/api/v1/students/:id` | GET | - |
| Padres del estudiante | `/api/v1/students/:id/parents` | GET | - |
| Matriculas del estudiante | `/api/v1/students/:id/enrollments` | GET | - |
| Crear estudiante | `/api/v1/students` | POST | - |
| Actualizar estudiante | `/api/v1/students/:id` | PATCH | - |
| Asignar padres | `/api/v1/students/:id/parents` | PUT | - |
| Cambiar seccion | `/api/v1/students/:id/section/:sectionId` | PUT | - |
| Eliminar estudiante | `/api/v1/students/:id` | DELETE | - |

**DTO Crear Estudiante:**
```typescript
{
  email: string,
  password: string,
  firstName: string,
  lastName: string,
  phone?: string,
  studentCode?: string,
  dateOfBirth?: string,  // ISO date
  schoolId: string,
  gradeSectionId: string
}
```

---

### 2.9 Padres/Tutores (`/api/v1/parents`)

| Accion | Endpoint | Metodo |
|--------|----------|--------|
| Listar padres | `/api/v1/parents` | GET |
| Ver padre | `/api/v1/parents/:id` | GET |
| Hijos del padre | `/api/v1/parents/:id/children` | GET |
| Crear padre | `/api/v1/parents` | POST |
| Actualizar padre | `/api/v1/parents/:id` | PATCH |
| Asignar hijos | `/api/v1/parents/:id/children` | PUT |
| Eliminar padre | `/api/v1/parents/:id` | DELETE |

---

### 2.10 Cursos (`/api/v1/courses`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar cursos | `/api/v1/courses` | GET | `?teacherId=&gradeSectionId=` |
| Ver curso | `/api/v1/courses/:id` | GET | - |
| Estudiantes del curso | `/api/v1/courses/:id/students` | GET | - |
| Crear curso | `/api/v1/courses` | POST | - |
| Actualizar curso | `/api/v1/courses/:id` | PATCH | - |
| Matricular estudiantes | `/api/v1/courses/:id/enroll` | POST | - |
| Matricular seccion completa | `/api/v1/courses/:id/enroll-section` | POST | - |
| Eliminar estudiante | `/api/v1/courses/:id/students/:studentId` | DELETE | - |
| Eliminar curso | `/api/v1/courses/:id` | DELETE | - |

**DTO Crear Curso:**
```typescript
{
  name: string,
  description?: string,
  subjectId: string,
  teacherId: string,
  gradeSectionId: string,
  academicYearId: string
}
```

---

### 2.11 Matriculas (`/api/v1/enrollments`)

| Accion | Endpoint | Metodo |
|--------|----------|--------|
| Listar matriculas | `/api/v1/enrollments` | GET |
| Matriculas de estudiante | `/api/v1/enrollments/student/:studentId` | GET |
| Ver matricula | `/api/v1/enrollments/:id` | GET |
| Crear matricula | `/api/v1/enrollments` | POST |
| Eliminar matricula | `/api/v1/enrollments/:id` | DELETE |

**DTO:**
```typescript
{
  studentId: string,
  courseId: string
}
```

---

### 2.12 Tareas (`/api/v1/tasks`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar tareas | `/api/v1/tasks` | GET | `?courseId=&teacherId=&status=` |
| Ver tarea | `/api/v1/tasks/:id` | GET | - |
| Entregas de tarea | `/api/v1/tasks/:id/submissions` | GET | - |
| Estadisticas | `/api/v1/tasks/:id/stats` | GET | - |
| Crear tarea | `/api/v1/tasks` | POST | - |
| Actualizar tarea | `/api/v1/tasks/:id` | PATCH | - |
| Publicar tarea | `/api/v1/tasks/:id/publish` | PUT | - |
| Entregar tarea | `/api/v1/tasks/:id/submit/:studentId` | POST | FormData |
| Ver entrega | `/api/v1/tasks/:id/submission/:studentId` | GET | - |
| Calificar entrega | `/api/v1/tasks/submissions/:submissionId/grade` | PUT | - |
| Eliminar tarea | `/api/v1/tasks/:id` | DELETE | - |

**DTO Crear Tarea:**
```typescript
{
  title: string,
  description?: string,
  instructions?: string,
  dueDate: string,        // ISO date
  maxScore: number,       // default: 20
  weight: number,         // default: 1
  isPublished: boolean,   // default: false
  courseId: string,
  teacherId: string
}
```

**DTO Calificar:**
```typescript
{
  score: number,
  feedback?: string
}
```

---

### 2.13 Examenes (`/api/v1/exams`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar examenes | `/api/v1/exams` | GET | `?courseId=&teacherId=&isPublished=` |
| Ver examen | `/api/v1/exams/:id` | GET | - |
| Intentos del examen | `/api/v1/exams/:id/attempts` | GET | - |
| Estadisticas | `/api/v1/exams/:id/stats` | GET | - |
| Crear examen | `/api/v1/exams` | POST | - |
| Actualizar examen | `/api/v1/exams/:id` | PATCH | - |
| Publicar examen | `/api/v1/exams/:id/publish` | PATCH | - |
| Eliminar examen | `/api/v1/exams/:id` | DELETE | - |
| Agregar pregunta | `/api/v1/exams/:id/questions` | POST | - |
| Actualizar pregunta | `/api/v1/exams/questions/:id` | PATCH | - |
| Eliminar pregunta | `/api/v1/exams/questions/:id` | DELETE | - |
| Iniciar intento | `/api/v1/exams/:id/start` | POST | - |
| Responder pregunta | `/api/v1/exams/attempts/:id/answer` | POST | - |
| Finalizar intento | `/api/v1/exams/attempts/:id/finish` | POST | - |
| Ver intento estudiante | `/api/v1/exams/:id/attempt/:studentId` | GET | - |

**DTO Crear Examen:**
```typescript
{
  title: string,
  description?: string,
  instructions?: string,
  duration: number,       // minutos, default: 60
  maxScore: number,       // default: 20
  weight: number,         // default: 1
  startDate: string,      // ISO datetime
  endDate: string,        // ISO datetime
  isPublished: boolean,
  showResults: boolean,
  shuffleQuestions: boolean,
  courseId: string,
  teacherId: string
}
```

**DTO Pregunta:**
```typescript
{
  question: string,
  type: 'MULTIPLE_CHOICE' | 'TRUE_FALSE' | 'SHORT_ANSWER' | 'ESSAY',
  options?: string[],     // Para MULTIPLE_CHOICE
  correctAnswer?: string,
  points: number,
  order?: number
}
```

---

### 2.14 Asistencia (`/api/v1/attendance`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar asistencia | `/api/v1/attendance` | GET | `?gradeSectionId=&date=&studentId=` |
| Ver registro | `/api/v1/attendance/:id` | GET | - |
| Por curso | `/api/v1/attendance/course/:courseId` | GET | `?date=` |
| Por estudiante | `/api/v1/attendance/student/:studentId` | GET | `?startDate=&endDate=` |
| Resumen estudiante | `/api/v1/attendance/summary/:studentId` | GET | `?startDate=&endDate=` |
| Por seccion | `/api/v1/attendance/grade-section/:id` | GET | `?date=` |
| Crear registro | `/api/v1/attendance` | POST | - |
| Actualizar registro | `/api/v1/attendance/:id` | PATCH | - |
| Eliminar registro | `/api/v1/attendance/:id` | DELETE | - |
| Marcar todos | `/api/v1/attendance/mark-all` | POST | - |

**DTO Crear Asistencia:**
```typescript
{
  date: string,           // ISO date
  status: 'PRESENT' | 'ABSENT' | 'LATE' | 'EXCUSED',
  notes?: string,
  studentId: string,
  gradeSectionId: string,
  teacherId: string
}
```

**DTO Marcar Todos:**
```typescript
{
  date: string,
  gradeSectionId: string,
  teacherId: string,
  records: Array<{
    studentId: string,
    status: 'PRESENT' | 'ABSENT' | 'LATE' | 'EXCUSED',
    notes?: string
  }>
}
```

---

### 2.15 Calificaciones (`/api/v1/grades`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar notas | `/api/v1/grades` | GET | `?studentId=&courseId=` |
| Ver nota | `/api/v1/grades/:id` | GET | - |
| Notas de estudiante | `/api/v1/grades/student/:studentId` | GET | - |
| Reporte estudiante | `/api/v1/grades/student/:studentId/report` | GET | `?academicYearId=` |
| Notas de curso | `/api/v1/grades/course/:courseId` | GET | - |
| Estadisticas curso | `/api/v1/grades/course/:courseId/stats` | GET | - |
| Crear nota | `/api/v1/grades` | POST | - |
| Actualizar nota | `/api/v1/grades/:id` | PATCH | - |
| Eliminar nota | `/api/v1/grades/:id` | DELETE | - |

**DTO:**
```typescript
{
  score: number,
  maxScore: number,       // default: 20
  weight: number,         // default: 1
  type: 'EXAM' | 'TASK' | 'PARTICIPATION' | 'PROJECT' | 'OTHER',
  description?: string,
  studentId: string,
  courseId: string,
  gradedById: string      // teacherId
}
```

---

### 2.16 Horarios (`/api/v1/schedules`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar horarios | `/api/v1/schedules` | GET | `?gradeSectionId=&teacherId=` |
| Ver horario | `/api/v1/schedules/:id` | GET | - |
| Horario seccion | `/api/v1/schedules/grade-section/:id` | GET | - |
| Horario profesor | `/api/v1/schedules/teacher/:id` | GET | - |
| Crear horario | `/api/v1/schedules` | POST | - |
| Actualizar horario | `/api/v1/schedules/:id` | PATCH | - |
| Eliminar horario | `/api/v1/schedules/:id` | DELETE | - |

**DTO:**
```typescript
{
  dayOfWeek: 0 | 1 | 2 | 3 | 4 | 5 | 6,  // 0=Domingo
  startTime: string,      // "08:00"
  endTime: string,        // "09:30"
  classroom?: string,
  courseId: string
}
```

---

### 2.17 Pagos (`/api/v1/payments`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar pagos | `/api/v1/payments` | GET | `?status=&schoolId=` |
| Ver pago | `/api/v1/payments/:id` | GET | - |
| Pagos de estudiante | `/api/v1/payments/student/:studentId` | GET | - |
| Pagos de padre | `/api/v1/payments/parent/:parentId` | GET | - |
| Estadisticas | `/api/v1/payments/stats/:schoolId` | GET | - |
| Crear pago | `/api/v1/payments` | POST | - |
| Actualizar pago | `/api/v1/payments/:id` | PATCH | - |
| Eliminar pago | `/api/v1/payments/:id` | DELETE | - |
| Marcar pagado | `/api/v1/payments/:id/pay` | POST | - |

**Conceptos de Pago:**

| Accion | Endpoint | Metodo |
|--------|----------|--------|
| Listar conceptos | `/api/v1/payments/concepts` | GET |
| Ver concepto | `/api/v1/payments/concepts/:id` | GET |
| Crear concepto | `/api/v1/payments/concepts` | POST |
| Actualizar concepto | `/api/v1/payments/concepts/:id` | PATCH |
| Eliminar concepto | `/api/v1/payments/concepts/:id` | DELETE |

**MercadoPago:**

| Accion | Endpoint | Metodo |
|--------|----------|--------|
| Crear preferencia | `/api/v1/payments/:id/mercadopago` | POST |
| Webhook | `/api/v1/payments/webhook/mercadopago` | POST |

**DTO Crear Pago:**
```typescript
{
  amount: number,
  dueDate: string,
  notes?: string,
  studentId: string,
  schoolId: string,
  conceptId: string
}
```

**DTO Marcar Pagado:**
```typescript
{
  method: 'CASH' | 'TRANSFER' | 'CARD' | 'MERCADOPAGO',
  receiptNumber?: string,
  notes?: string
}
```

---

### 2.18 Notificaciones (`/api/v1/notifications`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Mis notificaciones | `/api/v1/notifications` | GET | `?unreadOnly=&page=&limit=` |
| Ver notificacion | `/api/v1/notifications/:id` | GET | - |
| Contador no leidas | `/api/v1/notifications/unread-count` | GET | - |
| Todas (admin) | `/api/v1/notifications/all` | GET | - |
| Marcar leida | `/api/v1/notifications/:id/read` | PUT | - |
| Marcar todas leidas | `/api/v1/notifications/read-all` | PUT | - |
| Crear notificacion | `/api/v1/notifications` | POST | ADMIN |
| Crear en lote | `/api/v1/notifications/bulk` | POST | ADMIN |
| Eliminar | `/api/v1/notifications/:id` | DELETE | ADMIN |
| Limpiar antiguas | `/api/v1/notifications/cleanup/old` | DELETE | ADMIN |

---

### 2.19 Mensajes (`/api/v1/messages`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar conversaciones | `/api/v1/messages/conversations` | GET | `?unreadOnly=&page=&limit=` |
| Ver conversacion | `/api/v1/messages/conversations/:id` | GET | - |
| Mensajes de conversacion | `/api/v1/messages/conversations/:id/messages` | GET | `?page=&limit=` |
| Contador no leidos | `/api/v1/messages/unread-count` | GET | - |
| Crear conversacion | `/api/v1/messages/conversations` | POST | - |
| Enviar mensaje | `/api/v1/messages` | POST | - |
| Marcar leidos | `/api/v1/messages/conversations/:id/read` | POST | - |
| Eliminar conversacion | `/api/v1/messages/conversations/:id` | DELETE | - |

**DTO Crear Conversacion:**
```typescript
{
  studentId?: string,
  studentName?: string,
  gradeSection?: string,
  participants: Array<{
    role: 'TEACHER' | 'PARENT',
    teacherId?: string,
    parentId?: string
  }>,
  initialMessage?: string
}
```

**DTO Enviar Mensaje:**
```typescript
{
  conversationId: string,
  content: string,
  senderName: string,
  senderRole: 'TEACHER' | 'PARENT',
  attachments?: Array<{
    name: string,
    type: string,
    url: string,
    size: number
  }>
}
```

---

### 2.20 Curriculum (`/api/v1/curriculum`)

| Accion | Endpoint | Metodo |
|--------|----------|--------|
| Listar temas | `/api/v1/curriculum` | GET |
| Ver tema | `/api/v1/curriculum/:id` | GET |
| Curriculum de curso | `/api/v1/curriculum/course/:courseId` | GET |
| Progreso de curso | `/api/v1/curriculum/course/:courseId/progress` | GET |
| Crear tema | `/api/v1/curriculum` | POST |
| Actualizar tema | `/api/v1/curriculum/:id` | PATCH |
| Eliminar tema | `/api/v1/curriculum/:id` | DELETE |
| Crear tema mensual | `/api/v1/curriculum/monthly-topics` | POST |
| Actualizar tema mensual | `/api/v1/curriculum/monthly-topics/:id` | PATCH |

---

### 2.21 Grupos (`/api/v1/groups`)

| Accion | Endpoint | Metodo |
|--------|----------|--------|
| Listar grupos | `/api/v1/groups` | GET |
| Ver grupo | `/api/v1/groups/:id` | GET |
| Estudiantes del grupo | `/api/v1/groups/:id/students` | GET |
| Estadisticas | `/api/v1/groups/stats/:schoolId` | GET |
| Crear grupo | `/api/v1/groups` | POST |
| Actualizar grupo | `/api/v1/groups/:id` | PUT |
| Eliminar grupo | `/api/v1/groups/:id` | DELETE |

---

### 2.22 Auditoria (`/api/v1/audit-logs`)

| Accion | Endpoint | Metodo | Query Params |
|--------|----------|--------|--------------|
| Listar logs | `/api/v1/audit-logs` | GET | `?userId=&action=&entity=&page=&limit=` |
| Ver log | `/api/v1/audit-logs/:id` | GET | - |
| Estadisticas | `/api/v1/audit-logs/stats/:schoolId` | GET | - |
| Historial login | `/api/v1/audit-logs/login-history/:schoolId` | GET | - |
| Historial recurso | `/api/v1/audit-logs/resource/:resource/:resourceId` | GET | - |
| Actividad usuario | `/api/v1/audit-logs/user/:userId` | GET | - |
| Crear log | `/api/v1/audit-logs` | POST | - |
| Limpiar logs | `/api/v1/audit-logs/cleanup` | DELETE | - |

---

### 2.23 Uploads (`/api/v1/uploads`)

| Accion | Endpoint | Metodo |
|--------|----------|--------|
| Listar uploads | `/api/v1/uploads` | GET |
| Ver upload | `/api/v1/uploads/:id` | GET |
| Estadisticas | `/api/v1/uploads/stats/:schoolId` | GET |
| Registrar upload | `/api/v1/uploads` | POST |
| Subir archivo | `/api/v1/uploads/file` | POST |
| Eliminar upload | `/api/v1/uploads/:id` | DELETE |

---

## 3. WEBSOCKET - CONEXION EN TIEMPO REAL

### 3.1 Gateway de Notificaciones

**URL:** `ws://localhost:4000/notifications`

```typescript
import { io } from 'socket.io-client';

const socket = io('http://localhost:4000/notifications', {
  auth: {
    token: accessToken  // JWT token
  },
  withCredentials: true
});

// Unirse a sala de escuela
socket.emit('join-school', { schoolId: 'school-uuid' });

// Escuchar notificaciones
socket.on('notification:new', (data) => {
  console.log('Nueva notificacion:', data);
  // { id, type, title, message, data, createdAt }
});

// Escuchar conteo de no leidas
socket.on('notification:unread-count', (count: number) => {
  console.log('Notificaciones no leidas:', count);
});
```

### 3.2 Gateway de Chat

**URL:** `ws://localhost:4000/chat`

```typescript
const chatSocket = io('http://localhost:4000/chat', {
  auth: { token: accessToken },
  withCredentials: true
});

// Unirse a conversacion
chatSocket.emit('join-conversation', { conversationId: 'conv-uuid' });

// Enviar mensaje
chatSocket.emit('message:send', {
  conversationId: 'conv-uuid',
  content: 'Hola!',
  senderName: 'Juan Perez',
  senderRole: 'TEACHER'
});

// Recibir mensajes
chatSocket.on('message:new', (message) => {
  console.log('Nuevo mensaje:', message);
});

// Indicador de escritura
chatSocket.emit('typing:start', { conversationId });
chatSocket.emit('typing:stop', { conversationId });
chatSocket.on('user-typing', ({ conversationId, userId, isTyping }) => {
  // Mostrar indicador
});
```

---

## 4. FORMATO DE RESPUESTAS

### 4.1 Respuesta Exitosa

```typescript
{
  success: true,
  data: T,            // Objeto o array
  meta?: {            // Solo en listas paginadas
    total: number,
    page: number,
    limit: number,
    totalPages: number
  }
}
```

### 4.2 Respuesta de Error

```typescript
{
  statusCode: number,
  message: string | string[],
  error: string
}
```

### 4.3 Codigos de Estado Comunes

| Codigo | Significado |
|--------|-------------|
| 200 | OK - Operacion exitosa |
| 201 | Created - Recurso creado |
| 400 | Bad Request - Datos invalidos |
| 401 | Unauthorized - No autenticado |
| 403 | Forbidden - Sin permisos |
| 404 | Not Found - No encontrado |
| 409 | Conflict - Conflicto (duplicado) |
| 429 | Too Many Requests - Rate limit |

---

## 5. TRANSFORMACION DE DATOS

### 5.1 Diferencias Clave entre Mock y Backend

| Mock Data | Backend | Accion |
|-----------|---------|--------|
| `id` numerico | `id` UUID string | Usar string |
| `name` completo | `firstName` + `lastName` | Concatenar |
| Fechas string | Fechas ISO | Parsear con `new Date()` |
| Sin paginacion | Con paginacion | Implementar meta |
| Arrays locales | API responses | Esperar `response.data.data` |

### 5.2 Ejemplo de Transformacion

```typescript
// Mock actual
const mockStudent = {
  id: 1,
  name: "Juan Perez",
  grade: "3ro A"
};

// Respuesta real del backend
const apiStudent = {
  id: "uuid-here",
  user: {
    firstName: "Juan",
    lastName: "Perez"
  },
  gradeSection: {
    grade: "3",
    section: "A"
  }
};

// Funcion de transformacion
function transformStudent(api: ApiStudent): DisplayStudent {
  return {
    id: api.id,
    name: `${api.user.firstName} ${api.user.lastName}`,
    grade: `${api.gradeSection.grade}ro ${api.gradeSection.section}`
  };
}
```

---

## 6. CONFIGURACION DEL CLIENTE API

### 6.1 Archivo api.ts Actualizado

```typescript
// src/services/api.ts
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:4000/api/v1',
  withCredentials: true,  // Importante para cookies
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor - anadir token si existe
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('school_access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor - manejar refresh y errores
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        const response = await axios.post(
          `${process.env.NEXT_PUBLIC_API_URL}/auth/refresh`,
          {},
          { withCredentials: true }
        );

        const newToken = response.data.data?.accessToken;
        if (newToken) {
          localStorage.setItem('school_access_token', newToken);
        }

        return api(originalRequest);
      } catch (refreshError) {
        localStorage.removeItem('school_access_token');
        window.location.href = '/login';
        return Promise.reject(refreshError);
      }
    }

    return Promise.reject(error);
  }
);

export default api;
```

---

## 7. ESTRUCTURA DE SERVICIOS RECOMENDADA

```
escuela-frontend/src/services/
├── api.ts                 # Cliente Axios base
├── auth.service.ts        # Autenticacion
├── users.service.ts       # Usuarios
├── schools.service.ts     # Escuelas
├── academic-years.service.ts # Anos academicos
├── grade-sections.service.ts # Secciones
├── subjects.service.ts    # Materias
├── teachers.service.ts    # Profesores
├── students.service.ts    # Estudiantes
├── parents.service.ts     # Padres
├── courses.service.ts     # Cursos
├── enrollments.service.ts # Matriculas
├── tasks.service.ts       # Tareas
├── exams.service.ts       # Examenes
├── attendance.service.ts  # Asistencia
├── grades.service.ts      # Calificaciones
├── schedules.service.ts   # Horarios
├── payments.service.ts    # Pagos
├── messages.service.ts    # Mensajes
├── notifications.service.ts # Notificaciones
├── curriculum.service.ts  # Curriculum
├── groups.service.ts      # Grupos
├── audit-logs.service.ts  # Auditoria
├── uploads.service.ts     # Archivos
└── index.ts               # Export all
```

---

## 8. EJEMPLO DE SERVICIO COMPLETO

```typescript
// src/services/students.service.ts
import api from './api';

export interface Student {
  id: string;
  studentCode: string;
  dateOfBirth?: string;
  user: {
    id: string;
    firstName: string;
    lastName: string;
    email: string;
    phone?: string;
  };
  gradeSection: {
    id: string;
    grade: string;
    section: string;
    level: string;
  };
  school: {
    id: string;
    name: string;
  };
}

export interface CreateStudentDto {
  email: string;
  password: string;
  firstName: string;
  lastName: string;
  phone?: string;
  studentCode?: string;
  dateOfBirth?: string;
  schoolId: string;
  gradeSectionId: string;
}

export const studentsService = {
  async getAll(params?: { schoolId?: string; gradeSectionId?: string }) {
    const response = await api.get('/students', { params });
    return response.data.data;
  },

  async getById(id: string) {
    const response = await api.get(`/students/${id}`);
    return response.data.data;
  },

  async create(data: CreateStudentDto) {
    const response = await api.post('/students', data);
    return response.data.data;
  },

  async update(id: string, data: Partial<CreateStudentDto>) {
    const response = await api.patch(`/students/${id}`, data);
    return response.data.data;
  },

  async delete(id: string) {
    await api.delete(`/students/${id}`);
  },

  async getParents(id: string) {
    const response = await api.get(`/students/${id}/parents`);
    return response.data.data;
  },

  async assignParents(id: string, parentIds: string[]) {
    const response = await api.put(`/students/${id}/parents`, { parentIds });
    return response.data.data;
  },

  async getEnrollments(id: string) {
    const response = await api.get(`/students/${id}/enrollments`);
    return response.data.data;
  },

  async changeSection(id: string, sectionId: string) {
    const response = await api.put(`/students/${id}/section/${sectionId}`);
    return response.data.data;
  }
};

export default studentsService;
```

---

## 9. NOTIFICACIONES AUTOMATICAS

El backend genera notificaciones automaticas para:

### 9.1 Tareas
- **Al crear/publicar**: Notifica a estudiantes y padres del curso
- **Al calificar**: Notifica al estudiante y sus padres
- **Tarea no entregada**: Notifica al estudiante y padres (scheduler diario)

### 9.2 Examenes
- **Al crear/publicar**: Notifica a estudiantes y padres del curso
- **Al calificar**: Notifica al estudiante y sus padres

### 9.3 Asistencia
- **Al registrar**: Notifica a padres segun estado (presente, tarde, ausente, justificado)

### 9.4 Pagos
- **Recordatorios**: 7 dias, 3 dias, dia de vencimiento, vencido (scheduler diario)
- **Pago confirmado**: Notifica a padres y admin

### 9.5 Mensajes
- **Nuevo mensaje**: Notifica a todos los participantes de la conversacion

---

## 10. MIGRACION PASO A PASO

### Fase 1: Configuracion Base
1. Actualizar `.env.local` con URLs correctas
2. Cambiar `USE_MOCK_AUTH = false` en auth-context.tsx
3. Actualizar `api.ts` con interceptors

### Fase 2: Autenticacion
1. Implementar servicio de autenticacion
2. Probar login/logout/refresh
3. Manejar cookies HttpOnly

### Fase 3: Servicios por Modulo (orden recomendado)
1. Auth (login, logout, me)
2. Users, Schools
3. AcademicYears, GradeSections, Subjects
4. Teachers, Students, Parents
5. Courses, Enrollments
6. Tasks, Exams
7. Attendance, Grades, Schedules
8. Payments
9. Messages, Notifications
10. Curriculum, Groups, AuditLogs, Uploads

### Fase 4: WebSocket
1. Crear hook `useNotifications`
2. Crear hook `useChat`
3. Integrar con contexto global

---

## 11. CREDENCIALES DE PRUEBA

```
Admin:      admin@escuela.com      / password123
Profesor:   profesor@escuela.com   / password123
Estudiante: estudiante@escuela.com / password123
Padre:      padre@escuela.com      / password123
```

---

## 12. COMANDOS UTILES

```bash
# Backend
cd escuela-backend
npm run start:dev          # Desarrollo (puerto 4000)
npm run prisma:studio      # Ver base de datos
npm run prisma:reset       # Resetear DB + seed

# Frontend
cd escuela-frontend
npm run dev               # Desarrollo (puerto 3000)
npm run build             # Build produccion
```

---

## 13. PLAN DE IMPLEMENTACION DETALLADO

### FASE 1: Configuracion Base (Prerequisitos)

#### 1.1 Crear archivo de entorno
**Archivo:** `escuela-frontend/.env.local`

```env
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
NEXT_PUBLIC_WS_URL=ws://localhost:4000
```

#### 1.2 Actualizar cliente API
**Archivo:** `escuela-frontend/src/services/api.ts`

**Cambios a realizar:**
- Agregar `withCredentials: true` para cookies
- Agregar request interceptor para token Authorization
- Agregar response interceptor para refresh automatico en 401
- Manejar redireccion a login cuando refresh falla

#### 1.3 Desactivar mock auth
**Archivo:** `escuela-frontend/src/lib/auth-context.tsx`

**Cambio:**
```typescript
const USE_MOCK_AUTH = false;  // Cambiar de true a false
```

---

### FASE 2: Servicio de Autenticacion

#### 2.1 Crear auth.service.ts
**Archivo:** `escuela-frontend/src/services/auth.service.ts`

**Funciones a implementar:**
```typescript
- login(email, password) -> POST /auth/login
- logout() -> POST /auth/logout
- me() -> GET /auth/me
- refresh() -> POST /auth/refresh
- changePassword(current, new) -> POST /auth/change-password
```

#### 2.2 Actualizar AuthContext
**Archivo:** `escuela-frontend/src/lib/auth-context.tsx`

**Cambios:**
- Reemplazar llamadas mock por auth.service
- Manejar respuesta del backend (user con teacherId/studentId/parentId)
- Guardar token en localStorage para WebSocket
- Implementar refresh automatico

#### 2.3 Actualizar pagina de login
**Archivo:** `escuela-frontend/src/app/login/page.tsx`

**Cambios:**
- Usar auth.service.login()
- Manejar errores del backend
- Redirigir segun rol del usuario

---

### FASE 3: Servicios Base (Admin)

#### 3.1 users.service.ts
**Endpoints:**
- GET /users - Listar usuarios
- GET /users/:id - Ver usuario
- POST /users - Crear usuario
- PATCH /users/:id - Actualizar usuario
- DELETE /users/:id - Eliminar usuario

**Paginas a actualizar:**
- `/admin/usuarios/*`

#### 3.2 schools.service.ts
**Endpoints:**
- GET /schools - Listar escuelas
- GET /schools/:id - Ver escuela
- POST /schools - Crear escuela
- PATCH /schools/:id - Actualizar
- DELETE /schools/:id - Eliminar

**Paginas a actualizar:**
- `/admin/escuelas/*` (si existe)

#### 3.3 academic-years.service.ts
**Endpoints:**
- GET /academic-years?schoolId= - Listar anos
- GET /academic-years/current/:schoolId - Ano actual
- POST /academic-years - Crear ano
- PATCH /academic-years/:id - Actualizar
- PUT /academic-years/:id/set-current - Establecer actual

**Paginas a actualizar:**
- `/admin/configuracion/*`

---

### FASE 4: Estructura Academica

#### 4.1 grade-sections.service.ts
**Endpoints:**
- GET /grade-sections?schoolId=&academicYearId=
- GET /grade-sections/:id
- GET /grade-sections/:id/students
- GET /grade-sections/:id/courses
- POST /grade-sections
- PATCH /grade-sections/:id

**Paginas a actualizar:**
- `/admin/estructura/*`
- `/admin/secciones/*`

#### 4.2 subjects.service.ts
**Endpoints:**
- GET /subjects
- GET /subjects/:id
- GET /subjects/:id/courses
- POST /subjects
- PATCH /subjects/:id
- DELETE /subjects/:id

**Paginas a actualizar:**
- `/admin/materias/*`

---

### FASE 5: Gestion de Personas

#### 5.1 teachers.service.ts
**Endpoints:**
- GET /teachers?schoolId=
- GET /teachers/:id
- GET /teachers/:id/courses
- POST /teachers
- PATCH /teachers/:id
- DELETE /teachers/:id

**Paginas a actualizar:**
- `/admin/profesores/*`

#### 5.2 students.service.ts
**Endpoints:**
- GET /students?schoolId=&gradeSectionId=
- GET /students/:id
- GET /students/:id/parents
- GET /students/:id/enrollments
- POST /students
- PATCH /students/:id
- PUT /students/:id/parents
- PUT /students/:id/section/:sectionId
- DELETE /students/:id

**Paginas a actualizar:**
- `/admin/estudiantes/*`
- `/teacher/estudiantes/*`

#### 5.3 parents.service.ts
**Endpoints:**
- GET /parents
- GET /parents/:id
- GET /parents/:id/children
- POST /parents
- PATCH /parents/:id
- PUT /parents/:id/children
- DELETE /parents/:id

**Paginas a actualizar:**
- `/admin/tutores/*`

---

### FASE 6: Cursos y Matriculas

#### 6.1 courses.service.ts
**Endpoints:**
- GET /courses?teacherId=&gradeSectionId=
- GET /courses/:id
- GET /courses/:id/students
- POST /courses
- PATCH /courses/:id
- POST /courses/:id/enroll
- POST /courses/:id/enroll-section
- DELETE /courses/:id/students/:studentId
- DELETE /courses/:id

**Paginas a actualizar:**
- `/admin/cursos/*`
- `/teacher/cursos/*`
- `/student/dashboard`

#### 6.2 enrollments.service.ts
**Endpoints:**
- GET /enrollments
- GET /enrollments/student/:studentId
- GET /enrollments/:id
- POST /enrollments
- DELETE /enrollments/:id

**Paginas a actualizar:**
- `/admin/matriculas/*`

---

### FASE 7: Tareas y Examenes

#### 7.1 tasks.service.ts
**Endpoints:**
- GET /tasks?courseId=&teacherId=&status=
- GET /tasks/:id
- GET /tasks/:id/submissions
- GET /tasks/:id/stats
- POST /tasks
- PATCH /tasks/:id
- PUT /tasks/:id/publish
- POST /tasks/:id/submit/:studentId (FormData)
- GET /tasks/:id/submission/:studentId
- PUT /tasks/submissions/:submissionId/grade
- DELETE /tasks/:id

**Paginas a actualizar:**
- `/admin/tareas/*`
- `/teacher/tareas/*`
- `/student/tareas/*`
- `/parent/tareas/*`

#### 7.2 exams.service.ts
**Endpoints:**
- GET /exams?courseId=&teacherId=&isPublished=
- GET /exams/:id
- GET /exams/:id/attempts
- GET /exams/:id/stats
- POST /exams
- PATCH /exams/:id
- PATCH /exams/:id/publish
- DELETE /exams/:id
- POST /exams/:id/questions
- PATCH /exams/questions/:id
- DELETE /exams/questions/:id
- POST /exams/:id/start
- POST /exams/attempts/:id/answer
- POST /exams/attempts/:id/finish
- GET /exams/:id/attempt/:studentId

**Paginas a actualizar:**
- `/admin/examenes/*`
- `/teacher/examenes/*`
- `/student/examenes/*`
- `/parent/examenes/*`

---

### FASE 8: Asistencia, Calificaciones y Horarios

#### 8.1 attendance.service.ts
**Endpoints:**
- GET /attendance?gradeSectionId=&date=&studentId=
- GET /attendance/:id
- GET /attendance/course/:courseId
- GET /attendance/student/:studentId
- GET /attendance/summary/:studentId
- GET /attendance/grade-section/:id
- POST /attendance
- PATCH /attendance/:id
- DELETE /attendance/:id
- POST /attendance/mark-all

**Paginas a actualizar:**
- `/admin/asistencia/*`
- `/teacher/asistencia/*`
- `/student/asistencia/*`
- `/parent/asistencia/*`

#### 8.2 grades.service.ts
**Endpoints:**
- GET /grades?studentId=&courseId=
- GET /grades/:id
- GET /grades/student/:studentId
- GET /grades/student/:studentId/report
- GET /grades/course/:courseId
- GET /grades/course/:courseId/stats
- POST /grades
- PATCH /grades/:id
- DELETE /grades/:id

**Paginas a actualizar:**
- `/student/calificaciones/*`
- `/parent/calificaciones/*`
- `/teacher/calificaciones/*`

#### 8.3 schedules.service.ts
**Endpoints:**
- GET /schedules?gradeSectionId=&teacherId=
- GET /schedules/:id
- GET /schedules/grade-section/:id
- GET /schedules/teacher/:id
- POST /schedules
- PATCH /schedules/:id
- DELETE /schedules/:id

**Paginas a actualizar:**
- `/admin/horarios/*`
- `/teacher/horarios/*`
- `/student/horarios/*`

---

### FASE 9: Pagos

#### 9.1 payments.service.ts
**Endpoints Conceptos:**
- GET /payments/concepts
- GET /payments/concepts/:id
- POST /payments/concepts
- PATCH /payments/concepts/:id
- DELETE /payments/concepts/:id

**Endpoints Pagos:**
- GET /payments?status=&schoolId=
- GET /payments/:id
- GET /payments/student/:studentId
- GET /payments/parent/:parentId
- GET /payments/stats/:schoolId
- POST /payments
- PATCH /payments/:id
- DELETE /payments/:id
- POST /payments/:id/pay

**Endpoints MercadoPago:**
- POST /payments/:id/mercadopago

**Paginas a actualizar:**
- `/admin/pagos/*`
- `/parent/pagos/*`

---

### FASE 10: Mensajes y Notificaciones

#### 10.1 messages.service.ts
**Endpoints:**
- GET /messages/conversations?unreadOnly=&page=&limit=
- GET /messages/conversations/:id
- GET /messages/conversations/:id/messages
- GET /messages/unread-count
- POST /messages/conversations
- POST /messages
- POST /messages/conversations/:id/read
- DELETE /messages/conversations/:id

**Paginas a actualizar:**
- `/admin/mensajes/*`
- `/teacher/mensajes/*`
- `/parent/mensajes/*`

#### 10.2 notifications.service.ts
**Endpoints:**
- GET /notifications?unreadOnly=&page=&limit=
- GET /notifications/:id
- GET /notifications/unread-count
- GET /notifications/all (admin)
- PUT /notifications/:id/read
- PUT /notifications/read-all
- POST /notifications (admin)
- POST /notifications/bulk (admin)
- DELETE /notifications/:id (admin)

**Paginas a actualizar:**
- Componente de notificaciones en header (todos los roles)
- `/admin/notificaciones/*`

---

### FASE 11: Modulos Adicionales

#### 11.1 curriculum.service.ts
**Endpoints:**
- GET /curriculum
- GET /curriculum/:id
- GET /curriculum/course/:courseId
- GET /curriculum/course/:courseId/progress
- POST /curriculum
- PATCH /curriculum/:id
- DELETE /curriculum/:id

**Paginas a actualizar:**
- `/admin/malla-curricular/*`

#### 11.2 groups.service.ts
**Endpoints:**
- GET /groups
- GET /groups/:id
- GET /groups/:id/students
- GET /groups/stats/:schoolId
- POST /groups
- PUT /groups/:id
- DELETE /groups/:id

#### 11.3 audit-logs.service.ts
**Endpoints:**
- GET /audit-logs?userId=&action=&entity=
- GET /audit-logs/:id
- GET /audit-logs/stats/:schoolId
- GET /audit-logs/login-history/:schoolId
- GET /audit-logs/user/:userId

**Paginas a actualizar:**
- `/admin/auditoria/*`

#### 11.4 uploads.service.ts
**Endpoints:**
- GET /uploads
- GET /uploads/:id
- GET /uploads/stats/:schoolId
- POST /uploads
- POST /uploads/file
- DELETE /uploads/:id

---

### FASE 12: WebSocket en Tiempo Real

#### 12.1 Hook useNotifications
**Archivo:** `escuela-frontend/src/hooks/useNotifications.ts`

**Funcionalidad:**
- Conectar a ws://localhost:4000/notifications
- Autenticar con JWT token
- Unirse a sala de escuela
- Escuchar evento `notification:new`
- Escuchar evento `notification:unread-count`
- Exponer estado: notifications, unreadCount, isConnected

#### 12.2 Hook useChat
**Archivo:** `escuela-frontend/src/hooks/useChat.ts`

**Funcionalidad:**
- Conectar a ws://localhost:4000/chat
- Autenticar con JWT token
- Unirse a conversacion especifica
- Emitir `message:send`
- Escuchar `message:new`
- Manejar indicadores de escritura

#### 12.3 Integrar en Layout
**Archivo:** `escuela-frontend/src/components/layout/*`

**Cambios:**
- Agregar NotificationProvider
- Mostrar contador de no leidas en header
- Mostrar toast en notificaciones nuevas

---

### FASE 13: Dashboards por Rol

#### 13.1 Dashboard Admin
**Archivo:** `escuela-frontend/src/app/(dashboard)/admin/page.tsx`

**Datos a cargar:**
- Estadisticas de estudiantes, profesores
- Pagos pendientes/pagados
- Asistencia del dia
- Ultimas actividades

#### 13.2 Dashboard Profesor
**Archivo:** `escuela-frontend/src/app/(dashboard)/teacher/page.tsx`

**Datos a cargar:**
- Mis cursos
- Tareas pendientes de calificar
- Proximos examenes
- Asistencia pendiente

#### 13.3 Dashboard Estudiante
**Archivo:** `escuela-frontend/src/app/(dashboard)/student/page.tsx`

**Datos a cargar:**
- Mis cursos
- Tareas pendientes
- Proximos examenes
- Mi asistencia

#### 13.4 Dashboard Padre
**Archivo:** `escuela-frontend/src/app/(dashboard)/parent/page.tsx`

**Datos a cargar:**
- Mis hijos
- Pagos pendientes
- Asistencia de hijos
- Calificaciones recientes

---

### FASE 14: Testing y Validacion

#### 14.1 Pruebas de Autenticacion
- [ ] Login con cada rol (admin, teacher, student, parent)
- [ ] Logout correcto
- [ ] Refresh token automatico
- [ ] Redireccion por rol

#### 14.2 Pruebas CRUD por Modulo
- [ ] Crear, leer, actualizar, eliminar cada entidad
- [ ] Validacion de permisos por rol
- [ ] Manejo de errores

#### 14.3 Pruebas de Flujos Completos
- [ ] Profesor crea tarea -> Estudiante entrega -> Profesor califica
- [ ] Profesor marca asistencia -> Padre recibe notificacion
- [ ] Admin crea pago -> Padre paga -> Notificacion enviada
- [ ] Profesor envia mensaje -> Padre recibe en tiempo real

#### 14.4 Pruebas WebSocket
- [ ] Notificaciones en tiempo real
- [ ] Chat entre profesor y padre
- [ ] Reconexion automatica

---

## 14. CHECKLIST DE MIGRACION

### Fase 1: Configuracion Base
- [ ] Crear `.env.local` con URLs
- [ ] Cambiar `USE_MOCK_AUTH = false`
- [ ] Actualizar `api.ts` con interceptors

### Fase 2: Autenticacion
- [ ] Crear `auth.service.ts`
- [ ] Actualizar `auth-context.tsx`
- [ ] Probar login/logout/refresh

### Fase 3-5: Servicios Base
- [ ] `users.service.ts`
- [ ] `schools.service.ts`
- [ ] `academic-years.service.ts`
- [ ] `grade-sections.service.ts`
- [ ] `subjects.service.ts`
- [ ] `teachers.service.ts`
- [ ] `students.service.ts`
- [ ] `parents.service.ts`

### Fase 6-7: Cursos y Evaluaciones
- [ ] `courses.service.ts`
- [ ] `enrollments.service.ts`
- [ ] `tasks.service.ts`
- [ ] `exams.service.ts`

### Fase 8: Asistencia y Notas
- [ ] `attendance.service.ts`
- [ ] `grades.service.ts`
- [ ] `schedules.service.ts`

### Fase 9-10: Pagos y Comunicacion
- [ ] `payments.service.ts`
- [ ] `messages.service.ts`
- [ ] `notifications.service.ts`

### Fase 11: Modulos Adicionales
- [ ] `curriculum.service.ts`
- [ ] `groups.service.ts`
- [ ] `audit-logs.service.ts`
- [ ] `uploads.service.ts`

### Fase 12: WebSocket
- [ ] `useNotifications` hook
- [ ] `useChat` hook
- [ ] Integrar en layout

### Fase 13: Dashboards
- [ ] Dashboard Admin
- [ ] Dashboard Profesor
- [ ] Dashboard Estudiante
- [ ] Dashboard Padre

### Fase 14: Testing
- [ ] Pruebas de autenticacion
- [ ] Pruebas CRUD
- [ ] Pruebas de flujos
- [ ] Pruebas WebSocket

---

## 15. RESUMEN DE ARCHIVOS A CREAR/MODIFICAR

### Archivos Nuevos (19 servicios)
```
escuela-frontend/src/services/
├── auth.service.ts
├── users.service.ts
├── schools.service.ts
├── academic-years.service.ts
├── grade-sections.service.ts
├── subjects.service.ts
├── teachers.service.ts
├── students.service.ts
├── parents.service.ts
├── courses.service.ts
├── enrollments.service.ts
├── tasks.service.ts
├── exams.service.ts
├── attendance.service.ts
├── grades.service.ts
├── schedules.service.ts
├── payments.service.ts
├── messages.service.ts
├── notifications.service.ts
├── curriculum.service.ts
├── groups.service.ts
├── audit-logs.service.ts
├── uploads.service.ts
└── index.ts
```

### Hooks Nuevos (2)
```
escuela-frontend/src/hooks/
├── useNotifications.ts
└── useChat.ts
```

### Archivos a Modificar
```
escuela-frontend/
├── .env.local                    # Crear
├── src/services/api.ts           # Agregar interceptors
├── src/lib/auth-context.tsx      # USE_MOCK_AUTH = false
└── src/app/**/*.tsx              # ~54 paginas a actualizar
```

---

**Documento actualizado:** 2024
**Version:** 3.0 - Plan de Implementacion Detallado
