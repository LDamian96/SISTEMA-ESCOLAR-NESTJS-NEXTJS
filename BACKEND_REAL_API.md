# Backend Real API - Sistema de Gestion Escolar

## Documento de Referencia para Frontend

**Nota:** Este documento refleja la implementacion REAL del backend, no la especificacion original.
**Stack:** NestJS + Prisma ORM + PostgreSQL + Redis + Socket.IO
**Base URL:** `http://localhost:4000/api/v1`

---

## TABLA DE CONTENIDOS

1. [Diferencias con la Especificacion Original](#diferencias-con-la-especificacion-original)
2. [Modelos de Base de Datos](#modelos-de-base-de-datos)
3. [Enums](#enums)
4. [Endpoints por Modulo](#endpoints-por-modulo)
5. [DTOs de Entrada](#dtos-de-entrada)
6. [Respuestas del Backend](#respuestas-del-backend)

---

## 1. DIFERENCIAS CON LA ESPECIFICACION ORIGINAL

### Modelos que EXISTEN en la implementacion pero NO estaban en la especificacion:
- **School** - Modelo completo con relaciones
- **AcademicYear** - Anos academicos
- **Grade** - Calificaciones (modelo separado)
- **Enrollment** - Matriculas
- **Upload** - Archivos subidos
- **PaymentConcept** - Conceptos de pago (separado de Payment)

### Modelos en la especificacion que fueron MODIFICADOS:
- **User** - Ahora tiene `schoolId`, `avatar`, `deletedAt` (sin `code`, sin `status` enum)
- **Student** - Usa `ParentStudent` para relacion many-to-many (no `parentId` directo)
- **Teacher** - Tiene `specialties[]` array (no `specialization` string)
- **Parent** - Relacion many-to-many con Students via `ParentStudent`
- **GradeSection** - Tiene `academicYearId` (no `turnoId`, no `tutorId`)
- **Subject** - Solo tiene `schoolId` (no `gradeSectionId`, no `teacherId`)
- **Course** - Tiene `academicYearId`, `name`, `description`, `hoursPerWeek`, `gradeScale`
- **Task** - Tiene `type`, `submissionType`, `weight`, `allowLate`, `latePenalty`, `isPublished`
- **Exam** - Tiene `ExamQuestion[]`, `duration`, `startDate/endDate`, `showResults`, `shuffleQuestions`
- **Attendance** - Relacion con `gradeSectionId` (no con `courseId`)
- **Payment** - Tiene `conceptId`, `schoolId`, `metadata` (no `concept` string, no `parentId`)
- **Notification** - Tiene `userId` requerido, `schoolId`, `link`, `metadata`

### Modelos en la especificacion que NO EXISTEN:
- **RefreshToken** - Se usa Redis para tokens
- **TurnoConfig** - No implementado
- **Group** - Parcialmente implementado (tabla existe pero endpoints basicos)
- **TaskAttachment/SubmissionAttachment** - Se usan `attachments: String[]`
- **AttendanceSessionFile** - No implementado

---

## 2. MODELOS DE BASE DE DATOS

### School
```typescript
{
  id: string (uuid)
  name: string
  code: string (unique)
  address?: string
  phone?: string
  email?: string
  logo?: string
  isActive: boolean
  createdAt: DateTime
  updatedAt: DateTime
}
```

### User
```typescript
{
  id: string (uuid)
  email: string (unique)
  password: string (hashed)
  role: Role (ADMIN | TEACHER | STUDENT | PARENT)
  firstName: string
  lastName: string
  phone?: string
  avatar?: string
  isActive: boolean
  lastLoginAt?: DateTime
  createdAt: DateTime
  updatedAt: DateTime
  deletedAt?: DateTime
  schoolId: string (FK)
}
```

### Student
```typescript
{
  id: string (uuid)
  studentCode: string (unique)
  dni?: string
  birthDate?: DateTime
  gender?: Gender (MALE | FEMALE | OTHER)
  address?: string
  emergencyPhone?: string
  bloodType?: string
  allergies?: string
  medicalNotes?: string
  enrollmentDate: DateTime
  isActive: boolean
  createdAt: DateTime
  updatedAt: DateTime
  userId: string (FK unique)
  schoolId: string (FK)
  gradeSectionId?: string (FK)
}
```

### Teacher
```typescript
{
  id: string (uuid)
  teacherCode: string (unique)
  dni?: string
  birthDate?: DateTime
  gender?: Gender
  address?: string
  phone?: string
  specialties: string[] (array)
  hireDate: DateTime
  isActive: boolean
  createdAt: DateTime
  updatedAt: DateTime
  userId: string (FK unique)
  schoolId: string (FK)
}
```

### Parent
```typescript
{
  id: string (uuid)
  dni?: string
  occupation?: string
  workPhone?: string
  workAddress?: string
  relationship?: string  // "Padre", "Madre", "Tutor"
  isActive: boolean
  createdAt: DateTime
  updatedAt: DateTime
  userId: string (FK unique)
  schoolId: string (FK)
}
```

### ParentStudent (Relacion Many-to-Many)
```typescript
{
  id: string (uuid)
  isPrimary: boolean  // Contacto principal
  createdAt: DateTime
  parentId: string (FK)
  studentId: string (FK)
}
```

### AcademicYear
```typescript
{
  id: string (uuid)
  name: string  // "2024", "2024-2025"
  startDate: DateTime
  endDate: DateTime
  isCurrent: boolean
  createdAt: DateTime
  updatedAt: DateTime
  schoolId: string (FK)
}
```

### GradeSection
```typescript
{
  id: string (uuid)
  grade: number  // 1, 2, 3, 4, 5, 6
  section: string  // "A", "B", "C"
  level: Level  // INICIAL | PRIMARIA | SECUNDARIA
  capacity: number (default 30)
  classroom?: string
  isActive: boolean
  createdAt: DateTime
  updatedAt: DateTime
  schoolId: string (FK)
  academicYearId: string (FK)
}
```

### Subject
```typescript
{
  id: string (uuid)
  name: string
  code: string
  description?: string
  color?: string  // Para UI
  isActive: boolean
  createdAt: DateTime
  updatedAt: DateTime
  schoolId: string (FK)
}
```

### Course
```typescript
{
  id: string (uuid)
  name: string
  description?: string
  hoursPerWeek: number (default 2)
  gradeScale: GradeScale (NUMERIC | LETTER)
  isActive: boolean
  createdAt: DateTime
  updatedAt: DateTime
  teacherId: string (FK)
  gradeSectionId: string (FK)
  subjectId: string (FK)
  academicYearId: string (FK)
}
```

### Enrollment
```typescript
{
  id: string (uuid)
  enrolledAt: DateTime
  isActive: boolean
  createdAt: DateTime
  updatedAt: DateTime
  studentId: string (FK)
  courseId: string (FK)
}
```

### Task
```typescript
{
  id: string (uuid)
  title: string
  description?: string
  instructions?: string
  type: TaskType (HOMEWORK | EXAM | PROJECT | QUIZ)
  submissionType: SubmissionType (PHYSICAL | DIGITAL)
  maxScore: number (default 20)
  weight: number (default 1)  // Peso en calificacion
  dueDate: DateTime
  allowLate: boolean (default true)
  latePenalty: number (default 0)  // % penalizacion
  attachments: string[]
  isPublished: boolean (default false)
  createdAt: DateTime
  updatedAt: DateTime
  courseId: string (FK)
  teacherId: string (FK)
}
```

### TaskSubmission
```typescript
{
  id: string (uuid)
  content?: string
  attachments: string[]
  score?: number
  feedback?: string
  status: SubmissionStatus (PENDING | SUBMITTED | LATE | GRADED | NOT_SUBMITTED)
  submittedAt?: DateTime
  gradedAt?: DateTime
  createdAt: DateTime
  updatedAt: DateTime
  taskId: string (FK)
  studentId: string (FK)
}
```

### Exam
```typescript
{
  id: string (uuid)
  title: string
  description?: string
  instructions?: string
  duration: number (default 60)  // Minutos
  maxScore: number (default 20)
  weight: number (default 1)
  startDate: DateTime
  endDate: DateTime
  isPublished: boolean (default false)
  showResults: boolean (default false)
  shuffleQuestions: boolean (default false)
  createdAt: DateTime
  updatedAt: DateTime
  courseId: string (FK)
  teacherId: string (FK)
}
```

### ExamQuestion
```typescript
{
  id: string (uuid)
  question: string
  type: string  // "multiple_choice", "true_false", "short_answer", "essay"
  options?: JSON  // Opciones para multiple choice
  correctAnswer?: string
  points: number (default 1)
  order: number (default 0)
  createdAt: DateTime
  updatedAt: DateTime
  examId: string (FK)
}
```

### ExamAttempt
```typescript
{
  id: string (uuid)
  startedAt: DateTime
  finishedAt?: DateTime
  score?: number
  feedback?: string
  isCompleted: boolean (default false)
  createdAt: DateTime
  updatedAt: DateTime
  examId: string (FK)
  studentId: string (FK)
}
```

### Grade
```typescript
{
  id: string (uuid)
  value: number
  letter?: string  // AD, A, B, C
  period: number  // Bimestre: 1, 2, 3, 4
  type: string  // "task", "exam", "participation", "final"
  comment?: string
  createdAt: DateTime
  updatedAt: DateTime
  studentId: string (FK)
  courseId: string (FK)
}
```

### Attendance
```typescript
{
  id: string (uuid)
  date: DateTime
  status: AttendanceStatus (PRESENT | ABSENT | LATE | EXCUSED)
  notes?: string
  createdAt: DateTime
  updatedAt: DateTime
  studentId: string (FK)
  gradeSectionId: string (FK)
  teacherId: string (FK)
}
```

### Schedule
```typescript
{
  id: string (uuid)
  dayOfWeek: number  // 0=Domingo, 1=Lunes, ..., 6=Sabado
  startTime: string  // "08:00"
  endTime: string  // "09:30"
  room?: string
  createdAt: DateTime
  updatedAt: DateTime
  courseId: string (FK)
  gradeSectionId: string (FK)
}
```

### PaymentConcept
```typescript
{
  id: string (uuid)
  name: string
  description?: string
  amount: number
  isRecurrent: boolean (default false)
  dueDay?: number  // Dia del mes
  isActive: boolean (default true)
  createdAt: DateTime
  updatedAt: DateTime
}
```

### Payment
```typescript
{
  id: string (uuid)
  amount: number
  status: PaymentStatus (PENDING | PAID | OVERDUE | CANCELLED | REFUNDED)
  method?: PaymentMethod (CASH | TRANSFER | MERCADOPAGO | CARD)
  transactionId?: string
  receiptNumber?: string
  dueDate: DateTime
  paidAt?: DateTime
  notes?: string
  metadata?: JSON
  createdAt: DateTime
  updatedAt: DateTime
  studentId: string (FK)
  schoolId: string (FK)
  conceptId: string (FK)
}
```

### Notification
```typescript
{
  id: string (uuid)
  title: string
  message: string
  type: NotificationType (INFO | WARNING | SUCCESS | ERROR | REMINDER)
  isRead: boolean (default false)
  readAt?: DateTime
  link?: string
  metadata?: JSON
  createdAt: DateTime
  userId: string (FK)
  schoolId: string (FK)
}
```

### Conversation
```typescript
{
  id: string (uuid)
  studentId?: string
  studentName?: string
  gradeSection?: string
  lastMessage?: string
  lastMessageAt: DateTime
  lastMessageSenderId?: string
  createdBy: string
  createdAt: DateTime
  updatedAt: DateTime
}
```

### Message
```typescript
{
  id: string (uuid)
  content: string
  senderId: string
  senderName: string
  senderRole: ParticipantRole (TEACHER | PARENT)
  createdAt: DateTime
  conversationId: string (FK)
}
```

---

## 3. ENUMS

```typescript
enum Role {
  ADMIN
  TEACHER
  STUDENT
  PARENT
}

enum Gender {
  MALE
  FEMALE
  OTHER
}

enum Level {
  INICIAL
  PRIMARIA
  SECUNDARIA
}

enum AttendanceStatus {
  PRESENT
  ABSENT
  LATE
  EXCUSED
}

enum TaskType {
  HOMEWORK
  EXAM
  PROJECT
  QUIZ
}

enum SubmissionType {
  PHYSICAL
  DIGITAL
}

enum SubmissionStatus {
  PENDING
  SUBMITTED
  LATE
  GRADED
  NOT_SUBMITTED
}

enum PaymentStatus {
  PENDING
  PAID
  OVERDUE
  CANCELLED
  REFUNDED
}

enum PaymentMethod {
  CASH
  TRANSFER
  MERCADOPAGO
  CARD
}

enum GradeScale {
  NUMERIC
  LETTER
}

enum NotificationType {
  INFO
  WARNING
  SUCCESS
  ERROR
  REMINDER
}

enum ParticipantRole {
  TEACHER
  PARENT
}
```

---

## 4. ENDPOINTS POR MODULO

### 4.1 Auth (`/auth`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | /login | Public | Login (retorna cookies + tokens) |
| POST | /logout | All | Cerrar sesion |
| POST | /refresh | Public | Refrescar tokens |
| GET | /me | All | Obtener perfil actual |
| POST | /change-password | All | Cambiar contrasena |

**Login Response:**
```json
{
  "message": "Login exitoso",
  "user": {
    "sub": "uuid",
    "email": "user@test.com",
    "role": "ADMIN",
    "schoolId": "uuid",
    "firstName": "Nombre",
    "lastName": "Apellido"
  },
  "tokens": {
    "accessToken": "jwt...",
    "refreshToken": "jwt..."
  }
}
```

---

### 4.2 Users (`/users`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear usuario |
| GET | / | ADMIN | Listar usuarios (?schoolId, ?role, ?search, ?isActive) |
| GET | /:id | ADMIN | Obtener usuario |
| PUT | /:id | ADMIN | Actualizar usuario |
| DELETE | /:id | ADMIN | Eliminar usuario |

---

### 4.3 Students (`/students`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear estudiante (incluye crear User) |
| GET | / | ADMIN, TEACHER | Listar (?schoolId, ?gradeSectionId, ?search, ?isActive) |
| GET | /:id | ADMIN, TEACHER, PARENT | Obtener estudiante |
| GET | /:id/parents | ADMIN, TEACHER | Obtener padres |
| GET | /:id/enrollments | ALL | Obtener inscripciones |
| PUT | /:id | ADMIN | Actualizar estudiante |
| PUT | /:id/parents | ADMIN | Asignar padres |
| PUT | /:id/section/:sectionId | ADMIN | Asignar a seccion |
| DELETE | /:id | ADMIN | Eliminar estudiante |

**CreateStudentDto:**
```typescript
{
  // User data
  email: string
  password: string
  firstName: string
  lastName: string
  phone?: string

  // Student data
  studentCode: string
  dni?: string
  birthDate?: string (ISO)
  gender?: Gender
  address?: string
  emergencyPhone?: string
  bloodType?: string
  allergies?: string
  medicalNotes?: string
  schoolId: string
  gradeSectionId?: string
  parentIds?: string[]
}
```

---

### 4.4 Teachers (`/teachers`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear profesor |
| GET | / | ADMIN | Listar (?schoolId, ?search, ?isActive) |
| GET | /:id | ADMIN, TEACHER | Obtener profesor |
| GET | /:id/courses | ADMIN, TEACHER | Obtener cursos del profesor |
| PUT | /:id | ADMIN | Actualizar profesor |
| DELETE | /:id | ADMIN | Eliminar profesor |

**CreateTeacherDto:**
```typescript
{
  email: string
  password: string
  firstName: string
  lastName: string
  phone?: string
  teacherCode: string
  dni?: string
  birthDate?: string
  gender?: Gender
  address?: string
  specialties?: string[]
  schoolId: string
}
```

---

### 4.5 Parents (`/parents`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear padre |
| GET | / | ADMIN | Listar (?schoolId, ?search) |
| GET | /:id | ADMIN, PARENT | Obtener padre |
| GET | /:id/children | ADMIN, PARENT | Obtener hijos |
| PUT | /:id | ADMIN | Actualizar padre |
| PUT | /:id/children | ADMIN | Asignar hijos |
| DELETE | /:id | ADMIN | Eliminar padre |

**CreateParentDto:**
```typescript
{
  email: string
  password: string
  firstName: string
  lastName: string
  phone?: string
  dni?: string
  occupation?: string
  workPhone?: string
  workAddress?: string
  relationship?: string
  schoolId: string
  studentIds?: string[]
}
```

---

### 4.6 Courses (`/courses`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear curso |
| GET | / | ADMIN, TEACHER | Listar (?teacherId, ?gradeSectionId, ?academicYearId) |
| GET | /:id | ALL | Obtener curso |
| GET | /:id/students | ADMIN, TEACHER | Obtener estudiantes del curso |
| PUT | /:id | ADMIN | Actualizar curso |
| POST | /:id/enroll | ADMIN | Inscribir estudiante |
| POST | /:id/enroll-section | ADMIN | Inscribir toda la seccion |
| DELETE | /:id/students/:studentId | ADMIN | Remover estudiante |
| DELETE | /:id | ADMIN | Eliminar curso |

**CreateCourseDto:**
```typescript
{
  name: string
  description?: string
  hoursPerWeek?: number
  gradeScale?: GradeScale
  teacherId: string
  gradeSectionId: string
  subjectId: string
  academicYearId: string
}
```

---

### 4.7 Tasks (`/tasks`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN, TEACHER | Crear tarea |
| GET | / | ADMIN, TEACHER, STUDENT | Listar (?courseId, ?teacherId, ?isPublished) |
| GET | /:id | ADMIN, TEACHER, STUDENT | Obtener tarea |
| GET | /:id/submissions | ADMIN, TEACHER | Obtener entregas (?status) |
| GET | /:id/stats | ADMIN, TEACHER | Estadisticas |
| PUT | /:id | ADMIN, TEACHER | Actualizar tarea |
| PUT | /:id/publish | ADMIN, TEACHER | Publicar tarea |
| POST | /:id/submit/:studentId | ADMIN, STUDENT | Entregar tarea |
| GET | /:id/submission/:studentId | ALL | Ver entrega de estudiante |
| PUT | /submissions/:submissionId/grade | ADMIN, TEACHER | Calificar entrega |
| DELETE | /:id | ADMIN, TEACHER | Eliminar tarea |

**CreateTaskDto:**
```typescript
{
  title: string
  description?: string
  instructions?: string
  type?: TaskType
  submissionType?: SubmissionType
  maxScore?: number
  weight?: number
  dueDate: string (ISO)
  allowLate?: boolean
  latePenalty?: number
  attachments?: string[]
  isPublished?: boolean
  courseId: string
  teacherId: string
}
```

---

### 4.8 Exams (`/exams`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN, TEACHER | Crear examen |
| GET | / | ADMIN, TEACHER, STUDENT | Listar (?courseId, ?teacherId, ?isPublished) |
| GET | /:id | ADMIN, TEACHER, STUDENT | Obtener examen |
| GET | /:id/attempts | ADMIN, TEACHER | Obtener intentos |
| GET | /:id/stats | ADMIN, TEACHER | Estadisticas |
| PUT | /:id | ADMIN, TEACHER | Actualizar examen |
| PUT | /:id/publish | ADMIN, TEACHER | Publicar examen |
| DELETE | /:id | ADMIN, TEACHER | Eliminar examen |
| POST | /:id/questions | ADMIN, TEACHER | Agregar pregunta |
| PUT | /questions/:questionId | ADMIN, TEACHER | Actualizar pregunta |
| DELETE | /questions/:questionId | ADMIN, TEACHER | Eliminar pregunta |
| POST | /:id/start/:studentId | ADMIN, STUDENT | Iniciar intento |
| POST | /attempts/:attemptId/answer | ADMIN, STUDENT | Enviar respuesta |
| POST | /attempts/:attemptId/finish | ADMIN, STUDENT | Finalizar examen |
| GET | /:id/attempt/:studentId | ALL | Ver intento de estudiante |

**CreateExamDto:**
```typescript
{
  title: string
  description?: string
  instructions?: string
  duration?: number  // minutos
  maxScore?: number
  weight?: number
  startDate: string (ISO)
  endDate: string (ISO)
  isPublished?: boolean
  showResults?: boolean
  shuffleQuestions?: boolean
  courseId: string
  teacherId: string
}
```

---

### 4.9 Attendance (`/attendance`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN, TEACHER | Registrar asistencia individual |
| GET | / | ALL | Listar (?gradeSectionId, ?date, ?studentId) |
| GET | /course/:courseId | ADMIN, TEACHER | Por curso (?date) |
| GET | /student/:studentId | ALL | Por estudiante (?startDate, ?endDate) |
| GET | /summary/:studentId | ALL | Resumen de estudiante |
| GET | /section/:gradeSectionId | ADMIN, TEACHER | Por seccion (?date requerido) |
| GET | /:id | ALL | Obtener registro |
| PUT | /:id | ADMIN, TEACHER | Actualizar registro |
| DELETE | /:id | ADMIN, TEACHER | Eliminar registro |
| POST | /mark-all | ADMIN, TEACHER | Marcar multiples estudiantes |

**CreateAttendanceDto:**
```typescript
{
  date: string (ISO)
  status: AttendanceStatus
  notes?: string
  studentId: string
  gradeSectionId: string
  teacherId: string
}
```

**MarkAllAttendanceDto:**
```typescript
{
  date: string (ISO)
  gradeSectionId: string
  teacherId: string
  records: Array<{
    studentId: string
    status: AttendanceStatus
    notes?: string
  }>
}
```

---

### 4.10 Grades (`/grades`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN, TEACHER | Registrar calificacion |
| GET | / | ADMIN, TEACHER | Listar (?courseId, ?studentId, ?period, ?type) |
| GET | /student/:studentId | ALL | Por estudiante (?courseId) |
| GET | /student/:studentId/report | ALL | Reporte del estudiante |
| GET | /course/:courseId | ADMIN, TEACHER | Por curso (?period) |
| GET | /course/:courseId/stats | ADMIN, TEACHER | Estadisticas del curso |
| GET | /:id | ALL | Obtener calificacion |
| PUT | /:id | ADMIN, TEACHER | Actualizar calificacion |
| DELETE | /:id | ADMIN, TEACHER | Eliminar calificacion |

**CreateGradeDto:**
```typescript
{
  value: number
  letter?: string
  period: number  // 1-4
  type: string  // 'task' | 'exam' | 'participation' | 'final'
  comment?: string
  studentId: string
  courseId: string
}
```

---

### 4.11 Payments (`/payments`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | /concepts | ADMIN | Crear concepto |
| GET | /concepts | ADMIN | Listar conceptos (?isActive) |
| GET | /concepts/:id | ADMIN | Obtener concepto |
| PUT | /concepts/:id | ADMIN | Actualizar concepto |
| DELETE | /concepts/:id | ADMIN | Desactivar concepto |
| POST | / | ADMIN | Crear pago |
| GET | / | ADMIN, PARENT | Listar pagos (?status, ?schoolId) |
| GET | /stats/:schoolId | ADMIN | Estadisticas de pagos |
| GET | /student/:studentId | ADMIN, PARENT | Pagos de estudiante |
| GET | /parent/:parentId | ADMIN, PARENT | Pagos de hijos |
| GET | /:id | ADMIN, PARENT | Obtener pago |
| PUT | /:id | ADMIN | Actualizar pago |
| DELETE | /:id | ADMIN | Eliminar pago |
| POST | /:id/pay | ADMIN, PARENT | Marcar como pagado |
| POST | /mercadopago/create | ADMIN, PARENT | Crear preferencia MP |
| POST | /mercadopago/webhook | Public | Webhook de MP |

**CreatePaymentDto:**
```typescript
{
  amount: number
  dueDate: string (ISO)
  notes?: string
  studentId: string
  schoolId: string
  conceptId: string
}
```

**MarkPaidDto:**
```typescript
{
  method: PaymentMethod
  receiptNumber?: string
  notes?: string
}
```

---

### 4.12 Notifications (`/notifications`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear notificacion |
| POST | /bulk | ADMIN | Enviar masiva |
| GET | / | ALL | Mis notificaciones (?unreadOnly) |
| GET | /unread-count | ALL | Conteo de no leidas |
| GET | /all | ADMIN | Todas las notificaciones (?schoolId, ?type) |
| GET | /:id | ALL | Obtener notificacion |
| PUT | /:id/read | ALL | Marcar como leida |
| PUT | /read-all | ALL | Marcar todas como leidas |
| DELETE | /:id | ADMIN | Eliminar notificacion |
| DELETE | /cleanup/old | ADMIN | Limpiar antiguas (?daysOld) |

**CreateNotificationDto:**
```typescript
{
  title: string
  message: string
  type?: NotificationType
  link?: string
  metadata?: object
  userId: string
  schoolId: string
}
```

**SendBulkNotificationDto:**
```typescript
{
  title: string
  message: string
  type?: NotificationType
  link?: string
  schoolId: string
  targetRole?: Role
  userIds?: string[]
}
```

---

### 4.13 Messages (`/messages`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | /conversations | TEACHER, PARENT | Crear conversacion |
| GET | /conversations | TEACHER, PARENT | Listar conversaciones (?unreadOnly) |
| GET | /conversations/:id | TEACHER, PARENT | Obtener conversacion |
| GET | /conversations/:id/messages | TEACHER, PARENT | Obtener mensajes |
| GET | /unread-count | TEACHER, PARENT | Conteo de no leidos |
| POST | / | TEACHER, PARENT | Enviar mensaje |
| POST | /conversations/:id/read | TEACHER, PARENT | Marcar como leido |
| DELETE | /conversations/:id | ADMIN | Eliminar conversacion |

---

### 4.14 Otros Modulos

#### Academic Years (`/academic-years`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear ano academico |
| GET | / | ALL | Listar (?schoolId) |
| GET | /current/:schoolId | ALL | Obtener ano actual |
| GET | /:id | ALL | Obtener ano |
| PUT | /:id | ADMIN | Actualizar ano |
| PUT | /:id/set-current | ADMIN | Establecer como actual |
| DELETE | /:id | ADMIN | Eliminar ano |

#### Grade Sections (`/grade-sections`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear seccion |
| GET | / | ALL | Listar (?schoolId, ?academicYearId, ?level) |
| GET | /:id | ALL | Obtener seccion |
| GET | /:id/students | ADMIN, TEACHER | Obtener estudiantes |
| GET | /:id/courses | ALL | Obtener cursos |
| PUT | /:id | ADMIN | Actualizar seccion |
| DELETE | /:id | ADMIN | Eliminar seccion |

#### Subjects (`/subjects`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear materia |
| GET | / | ALL | Listar (?schoolId, ?isActive) |
| GET | /:id | ALL | Obtener materia |
| GET | /:id/courses | ALL | Obtener cursos de la materia |
| PUT | /:id | ADMIN | Actualizar materia |
| DELETE | /:id | ADMIN | Eliminar materia |

#### Schedules (`/schedules`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear horario |
| GET | / | ALL | Listar (?gradeSectionId, ?teacherId) |
| GET | /:id | ALL | Obtener horario |
| GET | /grade-section/:id | ALL | Por seccion |
| GET | /teacher/:id | ADMIN, TEACHER | Por profesor |
| PUT | /:id | ADMIN | Actualizar horario |
| DELETE | /:id | ADMIN | Eliminar horario |

#### Enrollments (`/enrollments`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear inscripcion |
| GET | / | ADMIN | Listar |
| GET | /student/:studentId | ALL | Por estudiante |
| GET | /:id | ALL | Obtener inscripcion |
| DELETE | /:id | ADMIN | Eliminar inscripcion |

#### Schools (`/schools`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN | Crear escuela |
| GET | / | ADMIN | Listar escuelas |
| GET | /:id | ALL | Obtener escuela |
| PUT | /:id | ADMIN | Actualizar escuela |
| DELETE | /:id | ADMIN | Eliminar escuela |

#### Audit Logs (`/audit-logs`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| GET | / | ADMIN | Listar logs (?userId, ?action, ?resource) |
| GET | /:id | ADMIN | Obtener log |
| GET | /stats/:schoolId | ADMIN | Estadisticas |
| GET | /login-history/:schoolId | ADMIN | Historial de logins |
| GET | /user/:userId | ADMIN | Logs de usuario |

#### Curriculum (`/curriculum`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ADMIN, TEACHER | Crear tema |
| GET | / | ALL | Listar (?courseId, ?teacherId, ?month) |
| GET | /:id | ALL | Obtener tema |
| GET | /course/:courseId | ALL | Por curso |
| GET | /course/:courseId/progress | ALL | Progreso del curso |
| PUT | /:id | ADMIN, TEACHER | Actualizar tema |
| DELETE | /:id | ADMIN, TEACHER | Eliminar tema |

#### Uploads (`/uploads`)
| Metodo | Endpoint | Roles | Descripcion |
|--------|----------|-------|-------------|
| POST | / | ALL | Subir metadatos |
| POST | /file | ALL | Subir archivo (FormData) |
| GET | / | ADMIN | Listar uploads |
| GET | /:id | ALL | Obtener upload |
| GET | /stats/:schoolId | ADMIN | Estadisticas |
| DELETE | /:id | ADMIN | Eliminar upload |

---

## 5. RESPUESTAS DEL BACKEND

### Formato Estandar de Respuesta Exitosa
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "2024-12-18T...",
    "path": "/api/v1/...",
    "version": "1.0.0"
  }
}
```

### Formato de Error
```json
{
  "success": false,
  "error": {
    "statusCode": 400,
    "message": "Mensaje de error",
    "error": "Bad Request",
    "timestamp": "2024-12-18T...",
    "path": "/api/v1/..."
  }
}
```

### Respuestas Paginadas
```json
{
  "success": true,
  "data": {
    "data": [ ... ],
    "meta": {
      "total": 100,
      "page": 1,
      "limit": 20,
      "totalPages": 5
    }
  }
}
```

---

## 6. CREDENCIALES DE PRUEBA (SEED)

Todas las cuentas usan la contrasena: `password123`

| Email | Rol |
|-------|-----|
| admin@escuela.com | ADMIN |
| profesor1@escuela.com | TEACHER |
| profesor2@escuela.com | TEACHER |
| estudiante1@escuela.com | STUDENT |
| estudiante2@escuela.com | STUDENT |
| padre1@escuela.com | PARENT |

---

---

## 7. RESPUESTAS DETALLADAS CON RELACIONES

Esta seccion muestra exactamente que datos relacionados se incluyen en cada respuesta.

### 7.1 Students

#### GET /students (findAll)
```typescript
{
  id: string
  studentCode: string
  dni: string | null
  birthDate: DateTime | null
  gender: Gender | null
  isActive: boolean
  enrollmentDate: DateTime
  user: {
    id: string
    email: string
    firstName: string
    lastName: string
    phone: string | null
    avatar: string | null
  }
  gradeSection: {
    id: string
    grade: number
    section: string
    level: Level
  } | null
  _count: {
    parents: number
    enrollments: number
  }
}
```

#### GET /students/:id (findOne)
```typescript
{
  // ... todos los campos del modelo Student ...
  user: {
    id: string
    email: string
    firstName: string
    lastName: string
    phone: string | null
    avatar: string | null
    isActive: boolean
    lastLoginAt: DateTime | null
    createdAt: DateTime
  }
  school: {
    id: string
    name: string
  }
  gradeSection: {
    id: string
    grade: number
    section: string
    level: Level
    academicYear: {
      id: string
      name: string
      isCurrent: boolean
    }
  }
  parents: Array<{
    isPrimary: boolean
    parent: {
      id: string
      relationship: string | null
      user: {
        firstName: string
        lastName: string
        phone: string | null
        email: string
      }
    }
  }>
}
```

#### GET /students/:id/parents
```typescript
Array<{
  isPrimary: boolean
  createdAt: DateTime
  parent: {
    id: string
    relationship: string | null
    occupation: string | null
    workPhone: string | null
    user: {
      firstName: string
      lastName: string
      email: string
      phone: string | null
    }
  }
}>
```

#### GET /students/:id/enrollments
```typescript
Array<{
  id: string
  enrolledAt: DateTime
  course: {
    id: string
    name: string
    subject: {
      name: string
      code: string
    }
    teacher: {
      user: {
        firstName: string
        lastName: string
      }
    }
  }
}>
```

---

### 7.2 Courses

#### GET /courses (findAll)
```typescript
Array<{
  id: string
  name: string
  description: string | null
  hoursPerWeek: number
  gradeScale: GradeScale
  isActive: boolean
  teacher: {
    id: string
    user: {
      firstName: string
      lastName: string
    }
  }
  subject: {
    id: string
    name: string
    code: string
    color: string | null
  }
  gradeSection: {
    id: string
    grade: number
    section: string
    level: Level
  }
  academicYear: {
    id: string
    name: string
    isCurrent: boolean
  }
  _count: {
    enrollments: number
    tasks: number
    exams: number
  }
}>
```

#### GET /courses/:id (findOne)
```typescript
{
  // ... todos los campos del modelo Course ...
  teacher: {
    id: string
    teacherCode: string
    user: {
      firstName: string
      lastName: string
      email: string
    }
  }
  subject: {
    id: string
    name: string
    code: string
    color: string | null
    description: string | null
  }
  gradeSection: {
    id: string
    grade: number
    section: string
    level: Level
    classroom: string | null
    school: {
      id: string
      name: string
    }
  }
  academicYear: {
    id: string
    name: string
    isCurrent: boolean
    startDate: DateTime
    endDate: DateTime
  }
  _count: {
    enrollments: number
    tasks: number
    exams: number
    grades: number
  }
}
```

#### GET /courses/:id/students
```typescript
Array<{
  id: string
  enrolledAt: DateTime
  student: {
    id: string
    studentCode: string
    user: {
      firstName: string
      lastName: string
      email: string
      avatar: string | null
    }
  }
}>
```

---

### 7.3 Tasks

#### GET /tasks (findAll)
```typescript
Array<{
  id: string
  title: string
  type: TaskType
  submissionType: SubmissionType
  maxScore: number
  weight: number
  dueDate: DateTime
  allowLate: boolean
  isPublished: boolean
  createdAt: DateTime
  course: {
    id: string
    name: string
  }
  teacher: {
    user: {
      firstName: string
      lastName: string
    }
  }
  _count: {
    submissions: number
  }
}>
```

#### GET /tasks/:id (findOne)
```typescript
{
  // ... todos los campos del modelo Task ...
  course: {
    id: string
    name: string
    gradeSection: {
      grade: number
      section: string
      level: Level
    }
  }
  teacher: {
    user: {
      firstName: string
      lastName: string
    }
  }
  _count: {
    submissions: number
  }
}
```

#### GET /tasks/:id/submissions
```typescript
Array<{
  id: string
  content: string | null
  attachments: string[]
  score: number | null
  feedback: string | null
  status: SubmissionStatus
  submittedAt: DateTime | null
  gradedAt: DateTime | null
  student: {
    id: string
    studentCode: string
    user: {
      firstName: string
      lastName: string
    }
  }
}>
```

#### GET /tasks/:id/stats
```typescript
{
  taskId: string
  title: string
  maxScore: number
  totalEnrolled: number
  totalSubmitted: number
  pending: number
  byStatus: {
    PENDING?: number
    SUBMITTED?: number
    LATE?: number
    GRADED?: number
    NOT_SUBMITTED?: number
  }
  grades: {
    average: number | null
    max: number | null
    min: number | null
  }
}
```

---

### 7.4 Grades

#### GET /grades/student/:studentId/report
```typescript
{
  student: {
    id: string
    name: string
    gradeSection: GradeSection
  }
  courses: Array<{
    courseId: string
    subject: string
    periodAverages: {
      1?: number
      2?: number
      3?: number
      4?: number
    }
    average: number
    letterGrade: string
    totalGrades: number
  }>
  overallAverage: number
  overallLetter: string
}
```

#### GET /grades/course/:courseId/stats
```typescript
{
  course: {
    id: string
    subject: string
    teacher: string | null
  }
  period: number | 'all'
  stats: {
    totalGrades: number
    average: number
    max: number
    min: number
    passRate: number
    distribution: {
      AD: number  // >= 18
      A: number   // >= 14 < 18
      B: number   // >= 11 < 14
      C: number   // < 11
    }
  } | null
  message?: string
}
```

---

### 7.5 Payments

#### GET /payments/:id (findOne)
```typescript
{
  // ... todos los campos del modelo Payment ...
  student: {
    id: string
    studentCode: string
    user: {
      firstName: string
      lastName: string
    }
  }
  concept: {
    id: string
    name: string
    description: string | null
  }
  school: {
    id: string
    name: string
  }
}
```

#### GET /payments/stats/:schoolId
```typescript
{
  counts: {
    total: number
    pending: number
    paid: number
    overdue: number
  }
  amounts: {
    total: number
    paid: number
    pending: number
  }
  collectionRate: number  // Porcentaje
}
```

---

### 7.6 Attendance

#### GET /attendance/summary/:studentId
```typescript
{
  student: {
    id: string
    name: string
    gradeSection: GradeSection
  }
  summary: {
    total: number
    present: number
    absent: number
    late: number
    excused: number
  }
  attendanceRate: number  // Porcentaje
}
```

#### GET /attendance/section/:gradeSectionId?date=YYYY-MM-DD
```typescript
Array<{
  studentId: string
  name: string
  attendance: {
    id: string
    status: AttendanceStatus
    notes: string | null
  } | null
}>
```

---

### 7.7 Teachers

#### GET /teachers/:id/courses
```typescript
Array<{
  id: string
  name: string
  subject: {
    name: string
    code: string
  }
  gradeSection: {
    grade: number
    section: string
    level: Level
  }
  _count: {
    enrollments: number
  }
}>
```

---

### 7.8 Parents

#### GET /parents/:id/children
```typescript
Array<{
  isPrimary: boolean
  student: {
    id: string
    studentCode: string
    user: {
      firstName: string
      lastName: string
    }
    gradeSection: {
      grade: number
      section: string
      level: Level
    } | null
  }
}>
```

---

## 8. NOTAS IMPORTANTES PARA FRONTEND

### 8.1 Wrapper de Respuestas
El backend envuelve TODAS las respuestas en:
```typescript
{
  success: true,
  data: { /* respuesta real aqui */ },
  meta: { timestamp, path, version }
}
```

El frontend debe extraer `response.data.data` o configurar un interceptor.

### 8.2 Paginacion
Los endpoints que soportan paginacion retornan:
```typescript
{
  data: Array<...>,
  meta: {
    total: number
    page: number
    limit: number
    totalPages: number
  }
}
```

### 8.3 Autenticacion
- Cookies HTTP-Only para web (`accessToken`, `refreshToken`)
- También retorna tokens en body para apps móviles
- Token expira en 15 min, refresh en 7 días

### 8.4 Roles y Permisos
- `ADMIN`: Acceso completo
- `TEACHER`: Gestión de cursos propios, tareas, exámenes, asistencia
- `STUDENT`: Ver tareas, entregar trabajos, ver notas propias
- `PARENT`: Ver info de hijos, pagos, comunicación con profesores

### 8.5 IDs Importantes en Login Response
```typescript
{
  user: {
    sub: string      // userId (usar para localStorage)
    schoolId: string // Para filtrar datos
    // Para obtener teacherId/studentId/parentId,
    // llamar a GET /auth/me despues del login
  }
}
```

---

**Documento generado:** 2024
**Version:** 2.0 - Documentacion Real de la API con Respuestas Detalladas
