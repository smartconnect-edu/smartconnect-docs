# THIẾT KẾ HỆ THỐNG
## HỆ THỐNG QUẢN LÝ ĐÀO TẠO THÔNG MINH - SMARTCONNECT

### THÔNG TIN TÀI LIỆU

| Thuộc tính | Giá trị |
|------------|---------|
| **Tên dự án** | Hệ thống Quản lý Đào tạo Thông minh (SmartConnect) |
| **Phiên bản** | 1.0 |
| **Ngày tạo** | 31/10/2025 |
| **Trạng thái** | Draft |

---

## MỤC LỤC

1. [Tổng quan kiến trúc](#1-tổng-quan-kiến-trúc)
2. [Kiến trúc hệ thống](#2-kiến-trúc-hệ-thống)
3. [Thiết kế cơ sở dữ liệu](#3-thiết-kế-cơ-sở-dữ-liệu)
4. [Thiết kế API](#4-thiết-kế-api)
5. [Thiết kế bảo mật](#5-thiết-kế-bảo-mật)
6. [Thiết kế triển khai](#6-thiết-kế-triển-khai)
7. [Giám sát và logging](#7-giám-sát-và-logging)

---

## 1. TỔNG QUAN KIẾN TRÚC

### 1.1. Mục tiêu thiết kế

**Các nguyên tắc chính:**
- **Scalability:** Hỗ trợ 20,000+ người dùng đồng thời
- **Availability:** Uptime 99.5% (< 4h downtime/tháng)
- **Performance:** Response time < 2s cho 95% requests
- **Security:** Bảo vệ dữ liệu cá nhân theo tiêu chuẩn
- **Maintainability:** Code có thể bảo trì và mở rộng dễ dàng

### 1.2. Technology Stack

| Layer | Technology | Lý do lựa chọn |
|-------|------------|----------------|
| **Frontend** | React 18 + TypeScript | Modern, component-based, type-safe |
| **Backend** | Node.js + Express | JavaScript ecosystem, nhanh, dễ scale |
| **Database** | PostgreSQL | ACID, JSON support, mature |
| **Cache** | Redis | In-memory, pub/sub, session store |
| **Message Queue** | RabbitMQ | Reliable, clustering support |
| **Search** | Elasticsearch | Full-text search, analytics |
| **File Storage** | MinIO (S3-compatible) | Object storage, open source |
| **Monitoring** | Prometheus + Grafana | Metrics, alerting, visualization |

### 1.3. Patterns và Principles

- **Microservices Architecture:** Tách thành các service độc lập
- **API-First Design:** RESTful APIs với OpenAPI specification
- **Event-Driven Architecture:** Async communication giữa services
- **CQRS Pattern:** Tách read/write operations
- **Repository Pattern:** Abstraction layer cho data access
- **Domain-Driven Design:** Business logic tập trung vào domain

---

## 2. KIẾN TRÚC HỆ THỐNG

### 2.1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│  Web App (React)  │  Mobile App    │  Admin Dashboard           │
│                   │  (React Native)│                            │
└─────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────────────────┐
                    │    API GATEWAY        │
                    │   (Kong/Nginx)        │
                    └───────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                      MICROSERVICES LAYER                        │
├─────────────────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│ │ Auth Service│ │User Service │ │Course Service│ │Grade Service│ │
│ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│ │Schedule Svc │ │Document Svc │ │Notification │ │Chat Service │ │
│ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│ │Report Svc   │ │Payment Svc  │ │Search Svc   │ │AI/ML Service│ │
│ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                        MESSAGE BUS                              │
├─────────────────────────────────────────────────────────────────┤
│                    RabbitMQ / Apache Kafka                      │
└─────────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                       DATA LAYER                                │
├─────────────────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│ │ PostgreSQL  │ │    Redis    │ │Elasticsearch│ │    MinIO    │ │
│ │ (Primary DB)│ │   (Cache)   │ │  (Search)   │ │(File Store) │ │
│ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2. Service Decomposition

#### 2.2.1. Core Services

**Authentication Service**
- Quản lý đăng nhập/đăng xuất
- JWT token management
- SSO integration (Google, Microsoft)
- Password reset, account locking

**User Service**
- Quản lý thông tin người dùng
- Profile management
- Role-based access control (RBAC)
- User preferences

**Course Service**
- Quản lý môn học, chương trình đào tạo
- Course enrollment/withdrawal
- Prerequisites validation
- Course capacity management

**Grade Service**
- Quản lý điểm số
- GPA calculation
- Grade history
- Grade analytics

**Schedule Service**
- Quản lý lịch học, lịch thi
- Calendar integration
- Room booking
- Schedule conflicts detection

#### 2.2.2. Supporting Services

**Notification Service**
- Email notifications
- SMS notifications
- In-app notifications
- Push notifications

**Document Service**
- Document management
- File upload/download
- Document approval workflow
- Document versioning

**Search Service**
- Full-text search
- Faceted search
- Search analytics
- Auto-suggestions

**Chat Service**
- Real-time messaging
- Chatbot integration
- Conversation history
- File sharing in chat

### 2.3. Communication Patterns

#### 2.3.1. Synchronous Communication
```
Client ──HTTP/REST──> API Gateway ──HTTP──> Microservice
                         │                      │
                         └──────Response────────┘
```

#### 2.3.2. Asynchronous Communication
```
Service A ──Event──> Message Queue ──Event──> Service B
                                    ──Event──> Service C
```

**Event Examples:**
- `user.created`: Khi tạo user mới
- `course.enrolled`: Khi sinh viên đăng ký môn
- `grade.updated`: Khi cập nhật điểm
- `notification.send`: Khi cần gửi thông báo

---

## 3. THIẾT KẾ CƠ SỞ DỮ LIỆU

### 3.1. Database Schema Overview

#### 3.1.1. User Management Schema

```sql
-- Users table (Core user information)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Indexes
    INDEX idx_username (username),
    INDEX idx_email (email),
    INDEX idx_status (status)
);

-- User profiles table (Extended user information)
CREATE TABLE user_profiles (
    user_id UUID PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    date_of_birth DATE,
    gender VARCHAR(10),
    address TEXT,
    avatar_url VARCHAR(500),
    student_id VARCHAR(20) UNIQUE, -- For students
    employee_id VARCHAR(20) UNIQUE, -- For staff
    department_id UUID,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (department_id) REFERENCES departments(id),
    
    INDEX idx_student_id (student_id),
    INDEX idx_employee_id (employee_id)
);

-- Roles and permissions
CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    permissions JSONB, -- Store permissions as JSON
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_roles (
    user_id UUID,
    role_id UUID,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE
);
```

#### 3.1.2. Academic Management Schema

```sql
-- Departments/Faculties
CREATE TABLE departments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    parent_id UUID, -- For hierarchy
    head_id UUID, -- Department head
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (parent_id) REFERENCES departments(id),
    FOREIGN KEY (head_id) REFERENCES users(id),
    
    INDEX idx_code (code),
    INDEX idx_parent (parent_id)
);

-- Programs/Majors
CREATE TABLE programs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    department_id UUID NOT NULL,
    degree_type VARCHAR(50), -- Bachelor, Master, PhD
    duration_years INTEGER,
    total_credits INTEGER,
    status VARCHAR(20) DEFAULT 'active',
    
    FOREIGN KEY (department_id) REFERENCES departments(id),
    
    INDEX idx_code (code),
    INDEX idx_department (department_id)
);

-- Courses
CREATE TABLE courses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    credits INTEGER NOT NULL,
    description TEXT,
    prerequisites JSONB, -- Array of prerequisite course IDs
    department_id UUID NOT NULL,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (department_id) REFERENCES departments(id),
    
    INDEX idx_code (code),
    INDEX idx_department (department_id),
    INDEX idx_credits (credits)
);

-- Semesters
CREATE TABLE semesters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(20) UNIQUE NOT NULL, -- 2025.1, 2025.2
    name VARCHAR(100) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    registration_start DATE,
    registration_end DATE,
    status VARCHAR(20) DEFAULT 'upcoming',
    
    INDEX idx_code (code),
    INDEX idx_dates (start_date, end_date)
);
```

#### 3.1.3. Enrollment Schema

```sql
-- Course classes (sections)
CREATE TABLE course_classes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id UUID NOT NULL,
    semester_id UUID NOT NULL,
    class_code VARCHAR(20) NOT NULL, -- IT101.01
    instructor_id UUID,
    capacity INTEGER NOT NULL DEFAULT 40,
    enrolled_count INTEGER DEFAULT 0,
    schedule JSONB, -- Weekly schedule
    location VARCHAR(100),
    status VARCHAR(20) DEFAULT 'open',
    
    FOREIGN KEY (course_id) REFERENCES courses(id),
    FOREIGN KEY (semester_id) REFERENCES semesters(id),
    FOREIGN KEY (instructor_id) REFERENCES users(id),
    
    UNIQUE (course_id, semester_id, class_code),
    
    INDEX idx_course_semester (course_id, semester_id),
    INDEX idx_instructor (instructor_id)
);

-- Student enrollments
CREATE TABLE enrollments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id UUID NOT NULL,
    class_id UUID NOT NULL,
    enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'enrolled', -- enrolled, dropped, completed
    grade VARCHAR(5), -- A+, A, B+, etc.
    grade_points DECIMAL(3,2), -- 4.00, 3.67, etc.
    
    FOREIGN KEY (student_id) REFERENCES users(id),
    FOREIGN KEY (class_id) REFERENCES course_classes(id),
    
    UNIQUE (student_id, class_id),
    
    INDEX idx_student (student_id),
    INDEX idx_class (class_id),
    INDEX idx_semester_student (student_id, enrolled_at)
);

-- Grades detail
CREATE TABLE grades (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    enrollment_id UUID NOT NULL,
    grade_type VARCHAR(50) NOT NULL, -- attendance, midterm, final, assignment
    score DECIMAL(5,2),
    max_score DECIMAL(5,2),
    weight DECIMAL(3,2), -- Percentage weight
    graded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    graded_by UUID, -- Instructor who graded
    
    FOREIGN KEY (enrollment_id) REFERENCES enrollments(id) ON DELETE CASCADE,
    FOREIGN KEY (graded_by) REFERENCES users(id),
    
    INDEX idx_enrollment (enrollment_id),
    INDEX idx_type (grade_type)
);
```

### 3.2. Database Design Patterns

#### 3.2.1. Soft Delete Pattern
```sql
-- Add deleted_at column to tables that need soft delete
ALTER TABLE courses ADD COLUMN deleted_at TIMESTAMP NULL;

-- View for active courses only
CREATE VIEW active_courses AS 
SELECT * FROM courses WHERE deleted_at IS NULL;
```

#### 3.2.2. Audit Trail Pattern
```sql
-- Audit log table
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name VARCHAR(100) NOT NULL,
    record_id UUID NOT NULL,
    action VARCHAR(20) NOT NULL, -- INSERT, UPDATE, DELETE
    old_values JSONB,
    new_values JSONB,
    user_id UUID,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_table_record (table_name, record_id),
    INDEX idx_timestamp (timestamp)
);
```

#### 3.2.3. Versioning Pattern
```sql
-- Document versions
CREATE TABLE document_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID NOT NULL,
    version INTEGER NOT NULL,
    content JSONB,
    created_by UUID,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (document_id) REFERENCES documents(id),
    FOREIGN KEY (created_by) REFERENCES users(id),
    
    UNIQUE (document_id, version)
);
```

### 3.3. Indexing Strategy

#### 3.3.1. Primary Indexes
- **UUID Primary Keys:** Clustered indexes trên tất cả tables
- **Unique Constraints:** Username, email, course code, etc.
- **Foreign Key Indexes:** Tự động tạo cho performance

#### 3.3.2. Composite Indexes
```sql
-- Enrollment queries optimization
CREATE INDEX idx_enrollment_student_semester 
ON enrollments (student_id, enrolled_at DESC);

-- Course search optimization
CREATE INDEX idx_course_search 
ON courses (department_id, status, credits);

-- Grade calculation optimization
CREATE INDEX idx_grades_calculation 
ON grades (enrollment_id, grade_type, weight);
```

#### 3.3.3. Partial Indexes
```sql
-- Only index active records
CREATE INDEX idx_active_courses 
ON courses (department_id) WHERE status = 'active';

-- Only index current semester enrollments
CREATE INDEX idx_current_enrollments 
ON enrollments (student_id) WHERE status = 'enrolled';
```

---

## 4. THIẾT KẾ API

### 4.1. API Design Principles

#### 4.1.1. RESTful Design
- **Resource-based URLs:** `/api/v1/users/{id}`
- **HTTP Methods:** GET, POST, PUT, PATCH, DELETE
- **Status Codes:** 200, 201, 400, 401, 403, 404, 500
- **Content-Type:** application/json

#### 4.1.2. API Versioning
```
/api/v1/users        # Version 1
/api/v2/users        # Version 2 (breaking changes)
```

#### 4.1.3. Response Format
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "John Doe"
  },
  "meta": {
    "timestamp": "2025-10-31T00:00:00Z",
    "request_id": "req-123"
  }
}
```

### 4.2. Authentication APIs

#### 4.2.1. Login API
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "student123",
  "password": "password123",
  "remember_me": false
}

Response:
{
  "success": true,
  "data": {
    "access_token": "jwt_token_here",
    "refresh_token": "refresh_token_here",
    "expires_in": 3600,
    "user": {
      "id": "user_uuid",
      "username": "student123",
      "email": "student@university.edu",
      "role": "student"
    }
  }
}
```

#### 4.2.2. Token Refresh API
```http
POST /api/v1/auth/refresh
Content-Type: application/json
Authorization: Bearer <refresh_token>

Response:
{
  "success": true,
  "data": {
    "access_token": "new_jwt_token",
    "expires_in": 3600
  }
}
```

### 4.3. User Management APIs

#### 4.3.1. Get User Profile
```http
GET /api/v1/users/me
Authorization: Bearer <access_token>

Response:
{
  "success": true,
  "data": {
    "id": "user_uuid",
    "username": "student123",
    "email": "student@university.edu",
    "profile": {
      "first_name": "John",
      "last_name": "Doe",
      "student_id": "2021001234",
      "phone": "+84123456789",
      "avatar_url": "https://storage.example.com/avatars/user.jpg"
    },
    "preferences": {
      "language": "vi",
      "timezone": "Asia/Ho_Chi_Minh"
    }
  }
}
```

#### 4.3.2. Update User Profile
```http
PATCH /api/v1/users/me
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "profile": {
    "phone": "+84987654321",
    "address": "123 Nguyen Trai, Hanoi"
  }
}
```

### 4.4. Course Management APIs

#### 4.4.1. List Available Courses
```http
GET /api/v1/courses/available?semester=2025.1&page=1&limit=20
Authorization: Bearer <access_token>

Response:
{
  "success": true,
  "data": [
    {
      "id": "course_uuid",
      "code": "IT101",
      "name": "Introduction to Programming",
      "credits": 3,
      "department": "Computer Science",
      "classes": [
        {
          "id": "class_uuid",
          "code": "IT101.01",
          "instructor": "Dr. John Smith",
          "schedule": [
            {
              "day": "monday",
              "start_time": "08:00",
              "end_time": "10:00",
              "location": "Room 101"
            }
          ],
          "capacity": 40,
          "enrolled": 25,
          "available_slots": 15
        }
      ]
    }
  ],
  "meta": {
    "total": 150,
    "page": 1,
    "limit": 20,
    "total_pages": 8
  }
}
```

#### 4.4.2. Enroll in Course
```http
POST /api/v1/enrollments
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "class_id": "class_uuid"
}

Response:
{
  "success": true,
  "data": {
    "enrollment_id": "enrollment_uuid",
    "class": {
      "code": "IT101.01",
      "name": "Introduction to Programming",
      "instructor": "Dr. John Smith",
      "schedule": "Monday 08:00-10:00"
    },
    "enrolled_at": "2025-10-31T10:30:00Z"
  }
}
```

### 4.5. Grade Management APIs

#### 4.5.1. Get Student Grades
```http
GET /api/v1/grades?semester=2025.1
Authorization: Bearer <access_token>

Response:
{
  "success": true,
  "data": {
    "semester": {
      "code": "2025.1",
      "name": "Fall 2025"
    },
    "courses": [
      {
        "enrollment_id": "enrollment_uuid",
        "course": {
          "code": "IT101",
          "name": "Introduction to Programming",
          "credits": 3
        },
        "grades": {
          "attendance": {
            "score": 9.5,
            "max_score": 10,
            "weight": 0.1
          },
          "midterm": {
            "score": 85,
            "max_score": 100,
            "weight": 0.3
          },
          "final": {
            "score": 90,
            "max_score": 100,
            "weight": 0.6
          }
        },
        "final_grade": "A",
        "grade_points": 4.0
      }
    ],
    "semester_gpa": 3.75,
    "cumulative_gpa": 3.68
  }
}
```

### 4.6. API Error Handling

#### 4.6.1. Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Email format is invalid"
      }
    ]
  },
  "meta": {
    "timestamp": "2025-10-31T00:00:00Z",
    "request_id": "req-123"
  }
}
```

#### 4.6.2. Common Error Codes
| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | VALIDATION_ERROR | Request data validation failed |
| 401 | UNAUTHORIZED | Authentication required |
| 403 | FORBIDDEN | Insufficient permissions |
| 404 | NOT_FOUND | Resource not found |
| 409 | CONFLICT | Resource already exists |
| 422 | BUSINESS_ERROR | Business rule violation |
| 429 | RATE_LIMIT_EXCEEDED | Too many requests |
| 500 | INTERNAL_ERROR | Server internal error |

---

## 5. THIẾT KẾ BẢO MẬT

### 5.1. Authentication & Authorization

#### 5.1.1. JWT Token Structure
```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user_uuid",
    "username": "student123",
    "role": "student",
    "permissions": ["read:profile", "write:profile"],
    "iat": 1635724800,
    "exp": 1635728400,
    "jti": "token_id"
  }
}
```

#### 5.1.2. Role-Based Access Control (RBAC)

**Roles Definition:**
```json
{
  "student": {
    "permissions": [
      "read:own-profile",
      "write:own-profile", 
      "read:courses",
      "write:enrollments",
      "read:own-grades",
      "read:schedule",
      "write:documents"
    ]
  },
  "instructor": {
    "permissions": [
      "read:own-profile",
      "write:own-profile",
      "read:assigned-courses",
      "read:student-list",
      "write:grades",
      "read:class-schedule"
    ]
  },
  "admin": {
    "permissions": [
      "*" // All permissions
    ]
  }
}
```

### 5.2. Data Protection

#### 5.2.1. Encryption at Rest
- **Database:** Transparent Data Encryption (TDE) cho PostgreSQL
- **File Storage:** AES-256 encryption cho MinIO
- **Sensitive Fields:** Column-level encryption cho PII data

```sql
-- Encrypted columns example
CREATE TABLE users (
    id UUID PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    -- Encrypt sensitive fields
    email VARCHAR(500), -- Encrypted
    phone VARCHAR(500), -- Encrypted
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 5.2.2. Encryption in Transit
- **HTTPS/TLS 1.3:** Tất cả client-server communication
- **mTLS:** Inter-service communication
- **Certificate Management:** Let's Encrypt + auto-renewal

### 5.3. Input Validation & Sanitization

#### 5.3.1. Server-side Validation
```javascript
const userSchema = {
  type: 'object',
  properties: {
    email: { 
      type: 'string', 
      format: 'email',
      maxLength: 100
    },
    phone: { 
      type: 'string', 
      pattern: '^\\+?[1-9]\\d{1,14}$'
    },
    password: {
      type: 'string',
      minLength: 8,
      pattern: '^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]'
    }
  },
  required: ['email', 'password'],
  additionalProperties: false
};
```

#### 5.3.2. SQL Injection Prevention
```javascript
// Parameterized queries
const query = 'SELECT * FROM users WHERE email = $1 AND status = $2';
const result = await db.query(query, [email, 'active']);

// ORM with built-in protection
const user = await User.findOne({
  where: {
    email: email,
    status: 'active'
  }
});
```

### 5.4. Security Headers & CORS

#### 5.4.1. Security Headers
```javascript
app.use((req, res, next) => {
  // XSS Protection
  res.setHeader('X-XSS-Protection', '1; mode=block');
  
  // Content Type Options
  res.setHeader('X-Content-Type-Options', 'nosniff');
  
  // Frame Options
  res.setHeader('X-Frame-Options', 'DENY');
  
  // HSTS
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  
  // Content Security Policy
  res.setHeader('Content-Security-Policy', "default-src 'self'");
  
  next();
});
```

#### 5.4.2. CORS Configuration
```javascript
const corsOptions = {
  origin: [
    'https://smartconnect.university.edu',
    'https://admin.smartconnect.university.edu'
  ],
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
  maxAge: 86400 // 24 hours
};

app.use(cors(corsOptions));
```

---

## 6. THIẾT KẾ TRIỂN KHAI

### 6.1. Container Architecture

#### 6.1.1. Docker Containerization
```dockerfile
# Node.js service Dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy source code
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001
USER nodejs

EXPOSE 3000

CMD ["node", "server.js"]
```

#### 6.1.2. Docker Compose for Local Development
```yaml
version: '3.8'

services:
  # API Gateway
  gateway:
    image: kong:3.4
    environment:
      KONG_DATABASE: 'off'
      KONG_DECLARATIVE_CONFIG: '/opt/kong/kong.yaml'
    ports:
      - "8000:8000"
      - "8443:8443"
    volumes:
      - ./kong.yaml:/opt/kong/kong.yaml

  # Auth Service
  auth-service:
    build: ./services/auth
    environment:
      DATABASE_URL: postgres://user:pass@postgres:5432/smartconnect
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      - postgres
      - redis

  # User Service  
  user-service:
    build: ./services/user
    environment:
      DATABASE_URL: postgres://user:pass@postgres:5432/smartconnect
      REDIS_URL: redis://redis:6379
    depends_on:
      - postgres
      - redis

  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: smartconnect
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./sql/init:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"

  # Redis Cache
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"

volumes:
  postgres_data:
  redis_data:
```

### 6.2. Kubernetes Deployment

#### 6.2.1. Service Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
  labels:
    app: auth-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: auth-service
  template:
    metadata:
      labels:
        app: auth-service
    spec:
      containers:
      - name: auth-service
        image: smartconnect/auth-service:1.0.0
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: url
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: jwt-secret
              key: secret
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: auth-service
spec:
  selector:
    app: auth-service
  ports:
  - port: 80
    targetPort: 3000
  type: ClusterIP
```

#### 6.2.2. Database StatefulSet
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15
        env:
        - name: POSTGRES_DB
          value: smartconnect
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 100Gi
```

### 6.3. Infrastructure as Code

#### 6.3.1. Terraform Configuration
```hcl
# VPC and Networking
resource "aws_vpc" "smartconnect" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "smartconnect-vpc"
  }
}

# EKS Cluster
resource "aws_eks_cluster" "smartconnect" {
  name     = "smartconnect"
  role_arn = aws_iam_role.eks_cluster.arn
  version  = "1.28"

  vpc_config {
    subnet_ids = aws_subnet.private[*].id
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy,
  ]
}

# RDS PostgreSQL
resource "aws_db_instance" "postgres" {
  identifier = "smartconnect-db"
  
  engine         = "postgres"
  engine_version = "15.4"
  instance_class = "db.t3.medium"
  
  allocated_storage     = 100
  max_allocated_storage = 1000
  storage_encrypted     = true
  
  db_name  = "smartconnect"
  username = "admin"
  password = random_password.db_password.result
  
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "sun:04:00-sun:05:00"
  
  skip_final_snapshot = false
  final_snapshot_identifier = "smartconnect-final-snapshot"
  
  tags = {
    Name = "smartconnect-db"
  }
}

# ElastiCache Redis
resource "aws_elasticache_subnet_group" "main" {
  name       = "smartconnect-cache-subnet"
  subnet_ids = aws_subnet.private[*].id
}

resource "aws_elasticache_cluster" "redis" {
  cluster_id           = "smartconnect-redis"
  engine               = "redis"
  node_type            = "cache.t3.micro"
  num_cache_nodes      = 1
  parameter_group_name = "default.redis7"
  port                 = 6379
  subnet_group_name    = aws_elasticache_subnet_group.main.name
  security_group_ids   = [aws_security_group.redis.id]
}
```

---

## 7. GIÁM SÁT VÀ LOGGING

### 7.1. Monitoring Stack

#### 7.1.1. Prometheus Configuration
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'auth-service'
    static_configs:
      - targets: ['auth-service:3000']
    metrics_path: '/metrics'
    scrape_interval: 30s

  - job_name: 'user-service'
    static_configs:
      - targets: ['user-service:3000']
    
  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']

  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']

rule_files:
  - "alerts.yml"
```

#### 7.1.2. Grafana Dashboard
```json
{
  "dashboard": {
    "title": "SmartConnect Overview",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{service}} - {{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Response Time",
        "type": "graph", 
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "singlestat",
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~\"5..\"}[5m]) / rate(http_requests_total[5m]) * 100"
          }
        ]
      }
    ]
  }
}
```

### 7.2. Logging Strategy

#### 7.2.1. Structured Logging Format
```javascript
const logger = require('winston');

// Log format
const logFormat = winston.format.combine(
  winston.format.timestamp(),
  winston.format.errors({ stack: true }),
  winston.format.json(),
  winston.format.printf(info => {
    return JSON.stringify({
      timestamp: info.timestamp,
      level: info.level,
      message: info.message,
      service: 'auth-service',
      requestId: info.requestId,
      userId: info.userId,
      error: info.error,
      stack: info.stack,
      ...info.metadata
    });
  })
);

// Logger configuration
const logger = winston.createLogger({
  format: logFormat,
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ 
      filename: 'app.log',
      maxsize: 100 * 1024 * 1024, // 100MB
      maxFiles: 5
    })
  ]
});

// Usage examples
logger.info('User login successful', {
  userId: 'user-123',
  requestId: 'req-456',
  email: 'user@example.com'
});

logger.error('Database connection failed', {
  error: error.message,
  stack: error.stack,
  requestId: 'req-789'
});
```

#### 7.2.2. ELK Stack Configuration
```yaml
# Elasticsearch
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: elasticsearch
spec:
  serviceName: elasticsearch
  replicas: 3
  template:
    spec:
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:8.10.0
        env:
        - name: discovery.type
          value: zen
        - name: ES_JAVA_OPTS
          value: "-Xms2g -Xmx2g"
        ports:
        - containerPort: 9200
        - containerPort: 9300

---
# Logstash
apiVersion: apps/v1  
kind: Deployment
metadata:
  name: logstash
spec:
  replicas: 2
  template:
    spec:
      containers:
      - name: logstash
        image: docker.elastic.co/logstash/logstash:8.10.0
        volumeMounts:
        - name: logstash-config
          mountPath: /usr/share/logstash/pipeline
      volumes:
      - name: logstash-config
        configMap:
          name: logstash-config

---
# Kibana
apiVersion: apps/v1
kind: Deployment  
metadata:
  name: kibana
spec:
  replicas: 1
  template:
    spec:
      containers:
      - name: kibana
        image: docker.elastic.co/kibana/kibana:8.10.0
        env:
        - name: ELASTICSEARCH_HOSTS
          value: "http://elasticsearch:9200"
        ports:
        - containerPort: 5601
```

### 7.3. Alerting Rules

#### 7.3.1. Prometheus Alerts
```yaml
groups:
- name: smartconnect-alerts
  rules:
  # High error rate
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.05
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value | humanizePercentage }} for service {{ $labels.service }}"

  # High response time
  - alert: HighResponseTime
    expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 2
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High response time detected" 
      description: "95th percentile response time is {{ $value }}s for {{ $labels.service }}"

  # Database connection issues
  - alert: DatabaseDown
    expr: up{job="postgres"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "Database is down"
      description: "PostgreSQL database is not responding"

  # High CPU usage
  - alert: HighCPUUsage
    expr: rate(container_cpu_usage_seconds_total[5m]) > 0.8
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage"
      description: "CPU usage is above 80% for {{ $labels.container_name }}"

  # High memory usage  
  - alert: HighMemoryUsage
    expr: container_memory_usage_bytes / container_spec_memory_limit_bytes > 0.9
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High memory usage"
      description: "Memory usage is above 90% for {{ $labels.container_name }}"
```

---

**PHIÊN BẢN**

| Phiên bản | Ngày | Người thay đổi | Mô tả |
|-----------|------|----------------|--------|
| 1.0 | 31/10/2025 | System Architect | Tạo tài liệu thiết kế hệ thống ban đầu |

---

**PHÊ DUYỆT**

| Vai trò | Họ tên | Chữ ký | Ngày |
|---------|--------|--------|------|
| Technical Lead | | | |
| System Architect | | | |
| DevOps Engineer | | | |
| Security Engineer | | | |
