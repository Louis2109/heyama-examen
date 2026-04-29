# Heyama Web App — Technical Architecture & System Design

## 📋 Project Overview

**Objective**: Build a functional full-stack web application for managing "Objects" with real-time synchronization.

**Timeline**: 1 day (target: 5-6 hours of active development)

**Scope**: Web application only (Next.js frontend + NestJS backend)

---

## 🏗️ System Architecture

### High-Level Design

```
┌─────────────────────────────────────────────────────────────┐
│                        USER BROWSER                         │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         Next.js Web Application (Frontend)           │   │
│  │  - React Components with shadcn/ui                   │   │
│  │  - TypeScript for type safety                        │   │
│  │  - Socket.io client for real-time                    │   │
│  │  - Tailwind CSS for styling                          │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                  │
│                          ├─ HTTP REST API Calls             │
│                          └─ WebSocket Connection            │
└─────────────────────────────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
    ┌─────────┐      ┌──────────┐      ┌─────────────┐
    │ REST    │      │ WebSocket│      │   Upload    │
    │ API     │      │ Connection      │   Endpoint  │
    │ Calls   │      │ (Socket.io)     │  (Multipart)│
    └─────────┘      └──────────┘      └─────────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
        ┌──────────────────▼──────────────────┐
        │                                     │
        │  NestJS Backend API (localhost:3001)│
        │                                     │
        │  ┌────────────────────────────────┐ │
        │  │   NestJS Application           │ │
        │  │  - REST Controllers            │ │
        │  │  - WebSocket Gateway           │ │
        │  │  - Services (Business Logic)   │ │
        │  │  - Middleware & Guards         │ │
        │  │  - Error Handling              │ │
        │  └────────────────────────────────┘ │
        │                                     │
        │  ┌────────────────────────────────┐ │
        │  │   Multer (File Upload)         │ │
        │  │  - Handle multipart form data  │ │
        │  │  - Validate file types         │ │
        │  └────────────────────────────────┘ │
        │                                     │
        └──────────────────┬──────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
    ┌─────────┐      ┌──────────┐      ┌─────────────┐
    │MongoDB  │      │Firebase  │      │Socket.io    │
    │Atlas    │      │Storage   │      │Broadcasting│
    │(Database)      │(Image    │      │(Real-time)  │
    │         │      │Bucket)   │      │             │
    └─────────┘      └──────────┘      └─────────────┘
```

---

## 📂 Project Structure

```
heyama/
├── README.md                           # This file
├── process.md                          # Work progress tracker
│
├── heyama-api/                         # NestJS Backend
│   ├── src/
│   │   ├── main.ts                     # Application entry point
│   │   ├── app.module.ts               # Root module
│   │   │
│   │   ├── objects/
│   │   │   ├── objects.module.ts
│   │   │   ├── objects.controller.ts   # REST endpoints
│   │   │   ├── objects.service.ts      # Business logic
│   │   │   ├── objects.gateway.ts      # WebSocket events
│   │   │   ├── dto/
│   │   │   │   ├── create-object.dto.ts
│   │   │   │   └── update-object.dto.ts
│   │   │   ├── schemas/
│   │   │   │   └── object.schema.ts    # Mongoose schema
│   │   │   └── interfaces/
│   │   │       └── object.interface.ts
│   │   │
│   │   ├── storage/
│   │   │   ├── storage.module.ts
   │   │   ├── storage.service.ts      # Firebase Storage integration
│   │   │   └── storage.interface.ts
│   │   │
│   │   ├── config/
│   │   │   └── database.config.ts      # MongoDB connection
│   │   │
│   │   └── common/
│   │       ├── filters/
│   │       │   └── http-exception.filter.ts
│   │       └── pipes/
│   │           └── validation.pipe.ts
│   │
│   ├── .env.example
│   ├── .gitignore
│   ├── package.json
│   ├── tsconfig.json
│   └── nest-cli.json
│
└── heyama-web/                         # Next.js Frontend
    ├── app/
    │   ├── layout.tsx                  # Root layout
    │   ├── page.tsx                    # Home page (objects list)
    │   ├── create/
    │   │   └── page.tsx                # Create object page
    │   ├── objects/
    │   │   └── [id]/
    │   │       └── page.tsx            # Single object detail
    │   ├── api/
    │   │   └── [...routes].ts          # API client utilities
    │   └── globals.css
    │
    ├── components/
    │   ├── layout/
    │   │   ├── Navbar.tsx
    │   │   ├── Container.tsx
    │   │   └── Footer.tsx
    │   │
    │   ├── objects/
    │   │   ├── ObjectCard.tsx          # Display single object
    │   │   ├── ObjectList.tsx          # Display all objects
    │   │   ├── ObjectForm.tsx          # Create form
    │   │   ├── ImageUpload.tsx         # Image picker/upload
    │   │   └── ObjectDetail.tsx        # Detail view
    │   │
    │   └── common/
    │       ├── LoadingSpinner.tsx
    │       ├── ErrorMessage.tsx
    │       └── ConfirmDialog.tsx
    │
    ├── lib/
    │   ├── api-client.ts               # HTTP request utility
    │   ├── socket-client.ts            # Socket.io client
    │   ├── hooks/
    │   │   ├── useObjects.ts           # Custom hook for objects
    │   │   ├── useSocket.ts            # Custom hook for WebSocket
    │   │   └── useForm.ts              # Form state management
    │   └── types.ts                    # TypeScript interfaces
    │
    ├── .env.example
    ├── .gitignore
    ├── package.json
    ├── tsconfig.json
    ├── tailwind.config.ts
    └── next.config.ts
```

---

## 🛠️ Technology Stack

### Backend (NestJS)

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | NestJS | Type-safe, modular backend framework |
| **Runtime** | Node.js + TypeScript | JavaScript with static typing |
| **Database** | MongoDB + Mongoose | NoSQL database + ODM |
| **Storage** | Firebase Storage SDK | Cloud image storage (Google) |
| **Real-time** | Socket.io | WebSocket communication |
| **File Upload** | Multer | Multipart form data handling |
| **Validation** | class-validator | DTO validation |
| **HTTP** | @nestjs/common | Built-in HTTP functionality |

### Frontend (Next.js)

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | Next.js 14 | React meta-framework with SSR/SSG |
| **React** | React 18 | UI component library |
| **Language** | TypeScript | Type-safe JavaScript |
| **Styling** | Tailwind CSS | Utility-first CSS framework |
| **Components** | shadcn/ui | Pre-built, accessible UI components |
| **Real-time** | Socket.io client | WebSocket client |
| **HTTP** | Fetch API | REST API communication |
| **State** | React Hooks | State management |

### Infrastructure (Cloud Services)

| Service | Provider | Purpose |
|---------|----------|---------|
| **Database** | MongoDB Atlas | Cloud MongoDB hosting |
| **Image Storage** | Firebase Storage | Cloud image storage (Google) |
| **Local Testing** | Localhost | Development environment |

---

## 💾 Data Model

### Object Schema (MongoDB)

```typescript
interface IObject {
  _id: ObjectId;                    // MongoDB auto-generated ID
  title: string;                    // Required, max 255 chars
  description: string;              // Required, max 2000 chars
  imageUrl: string;                 // Firebase Storage URL
  createdAt: Date;                  // Auto-timestamp
  updatedAt?: Date;                 // Optional update timestamp
}
```

### API Request/Response Types

```typescript
// CREATE REQUEST (POST /objects)
interface CreateObjectRequest {
  title: string;
  description: string;
  file: File;                       // Multipart form data
}

// API RESPONSE
interface ObjectResponse {
  _id: string;
  title: string;
  description: string;
  imageUrl: string;
  createdAt: string;
}

// LIST RESPONSE
interface ObjectsListResponse {
  data: ObjectResponse[];
  total: number;
  timestamp: string;
}
```

---

## 🔌 API Endpoints

### REST Endpoints

```
POST   /api/objects
       Request:  multipart form data (title, description, file)
       Response: { _id, title, description, imageUrl, createdAt }
       Status:   201 Created | 400 Bad Request | 500 Server Error

GET    /api/objects
       Response: { data: ObjectResponse[], total: number }
       Status:   200 OK | 500 Server Error

GET    /api/objects/:id
       Response: { _id, title, description, imageUrl, createdAt }
       Status:   200 OK | 404 Not Found

DELETE /api/objects/:id
       Response: { message: "Object deleted successfully" }
       Status:   200 OK | 404 Not Found | 500 Server Error

PATCH  /api/objects/:id
       Request:  multipart form data (title, description, file - all optional)
       Response: { _id, title, description, imageUrl, createdAt }
       Status:   200 OK | 404 Not Found | 400 Bad Request | 500 Server Error
```

### WebSocket Events (Socket.io)

```
CLIENT → SERVER
- connect              : New client connection
- disconnect           : Client disconnection

SERVER → CLIENT (Broadcast)
- object:created       : New object added
                         Payload: { object: ObjectResponse }
- object:deleted       : Object removed
                         Payload: { objectId: string }
- object:updated       : Object modified (future feature)
                         Payload: { object: ObjectResponse }
```

---

## 🔐 Security Considerations

### Input Validation
- ✅ Title: non-empty, max 255 characters
- ✅ Description: non-empty, max 2000 characters
- ✅ File: image only (jpg, png, webp), max 5MB

### File Upload Safety
- ✅ Filename sanitization (remove path traversal)
- ✅ MIME type validation
- ✅ File size limits
- ✅ Virus scan (optional, via Firebase)

### CORS Configuration
- ✅ Allow only frontend origin (`http://localhost:3000`)
- ✅ Credentials enabled for WebSocket

### Error Handling
- ✅ No sensitive info in error messages
- ✅ Proper HTTP status codes
- ✅ Structured error responses

### Environment Variables
- ✅ Store credentials in `.env` (never commit)
- ✅ `.env.example` as template

---

## 🚀 Real-time Flow

### Scenario: User creates object on web app

```
1. User fills form (title, description, image)
                           │
2. Frontend sends multipart POST to /api/objects
                           │
3. Backend receives request
   - Validate input
   - Upload image to Firebase Storage
   - Save object to MongoDB
                           │
4. Backend broadcasts "object:created" event via Socket.io
                           │
5. All connected clients (including creator) receive event
   - Receive new object data
   - Update local state
   - Re-render UI immediately (no page refresh needed)
                           │
6. Users see new object appear in real-time
```

---

## 📝 Environment Variables

### heyama-api/.env

```env
# Server
NODE_ENV=development
PORT=3001

# Database - MongoDB Atlas
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/heyama

# Firebase Storage
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_bucket_name.appspot.com
FIREBASE_CREDENTIALS_PATH=./firebase-credentials.json

# Frontend URL (CORS)
FRONTEND_URL=http://localhost:3000
```

### heyama-web/.env.local

```env
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_SOCKET_URL=http://localhost:3001
```

---

## 🧪 Testing Strategy

### What We'll Test

1. **Backend (Postman Client)**
   - POST /objects with valid data → 201 + returns object
   - GET /objects → returns list
   - GET /objects/:id → returns single object
   - PATCH /objects/:id → updates object (edit feature)
   - DELETE /objects/:id → removes object
   - Error cases (missing fields, invalid file, etc)

2. **Frontend**
   - List page loads and displays objects
   - Form validation works
   - Image upload works
   - Create object flow works end-to-end
   - Real-time sync works (open 2 browser tabs)
   - Edit object works (if implemented)
   - Delete object works
   - Navigation between pages works

---

## 🚨 Known Limitations & Trade-offs

| Issue | Decision | Reason |
|-------|----------|--------|
| No Authentication | Skip for now | Simplify scope, add later if needed |
| No Pagination | Skip for now | Start with all objects, optimize if needed |
| No Edit endpoint | Phase 7 (Bonus) | Add if time allows after core features |
| No Mobile app | Skip for now | Focus on web only as agreed |
| No Database Migrations | Manual for now | Small project, add if needed |
| No Unit Tests | Manual testing only | Time constraint, critical path only |
| No Logging | Console.log for now | Add Winston/Pino if needed |

---

## ✅ Success Criteria

At the end of the day:

- ✅ API fully functional (tested with Postman)
- ✅ Frontend loads and displays objects
- ✅ Create object flow works end-to-end
- ✅ Upload to Firebase Storage works
- ✅ Real-time sync works (Socket.io)
- ✅ Delete object works
- ✅ Code is clean and well-structured
- ✅ Everything pushed to GitHub
- ✅ Ready to show to Heyama team

---

## 📖 Next Steps

**Phase 1**: Setup & Infrastructure (30 min) → See `process.md`

