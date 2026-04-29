# Heyama Web App — Work Process & Progress Tracker

**Start Date**: April 24, 2026

**Target Completion**: April 24, 2026 (same day)

**Duration**: ~5-6 hours active development

---

## 📊 Work Status Overview

| Phase | Status | Start Time | End Time | Duration | Notes |
|-------|--------|-----------|----------|----------|-------|
| Phase 1: Setup | ⏳ In Progress | 00:00 | - | 30 min | Step 1.1 ✅ + Step 1.2 ✅ + Step 1.3 (Firebase) |
| Phase 2: Backend API | ⏳ Not Started | - | - | 45 min | |
| Phase 3: WebSocket | ⏳ Not Started | - | - | 20 min | |
| Phase 4: Frontend UI | ⏳ Not Started | - | - | 30 min | |
| Phase 5: Integration | ⏳ Not Started | - | - | 40 min | |
| Phase 6: Polish & Test | ⏳ Not Started | - | - | 30 min | |

---

## 🔴 PHASE 1: Setup & Infrastructure (30 min)

**Objective**: Create project structure, initialize both apps, setup environment

### 1.1 Initialize Git & Folder Structure
- [x] Create git repo in `/home/david/Desktop/Projet/heyama`
- [x] Initialize git: `git init`
- [x] Create `.gitignore` for root
- [x] Create subdirectories: `heyama-api/` and `heyama-web/`
- [x] Create `README.md` and `process.md` (this file)

**Status**: ✅ COMPLETE
**Notes**: Gitignore properly configured for Node/NestJS/Next.js. Repo connected to GitHub.

---

### 1.2 Setup MongoDB Atlas
- [x] Go to https://www.mongodb.com/cloud/atlas
- [x] Create free account (or login if exists)
- [x] Create new project: "heyama"
- [x] Create cluster (free tier, M0)
- [x] Wait for cluster to initialize (~5-10 min)
- [x] Create database user (username/password)
- [x] Create database: "heyama"
- [x] Whitelist IP (allow all for development: 0.0.0.0/0)
- [x] Get connection string: `mongodb+srv://username:password@cluster.mongodb.net/heyama`
- [x] Save connection string → will use in `.env`
- [x] Created `heyama-api/.env.example` (template)
- [x] Created `heyama-api/.env` (with MongoDB credentials)
- [x] Created `heyama-web/.env.local` (frontend config)

**Status**: ✅ COMPLETE
**Notes**: MongoDB Atlas cluster active in Belgium region. Database user: heyama_db_user. Connection string saved in .env

---

### 1.3 Setup Firebase Storage
- [ ] Go to https://console.firebase.google.com/
- [ ] Create/Login with Google account
- [ ] Create new Firebase project: "heyama"
- [ ] Enable Cloud Storage for project
- [ ] Create storage bucket: "heyama-objects" (default location is fine)
- [ ] Create service account credentials (JSON file)
- [ ] Download credentials JSON file → save locally
- [ ] Save credentials path → will use in `.env`
- [ ] Update `heyama-api/.env.example` with Firebase variables
- [ ] Update `heyama-api/.env` with actual Firebase credentials

**Status**: ⏳
**Notes**: Firebase Storage is free tier (1GB), no credit card required. Perfect for students!

---

### 1.4 Initialize NestJS Project
- [ ] In `heyama-api/` directory
- [ ] Run: `npm i -g @nestjs/cli` (global install)
- [ ] Run: `nest new . --skip-git --package-manager npm`
- [ ] Wait for npm install to complete
- [ ] Test: `npm run start:dev` → should run on port 3000
- [ ] Kill process (Ctrl+C)

**Status**: ⏳
**Notes**:

---

### 1.5 Initialize Next.js Project
- [ ] In `heyama-web/` directory
- [ ] Run: `npx create-next-app@latest . --typescript --tailwind --eslint --no-git`
- [ ] Options: Yes to all recommended options
- [ ] Wait for npm install to complete
- [ ] Test: `npm run dev` → should run on port 3000
- [ ] Kill process (Ctrl+C)
- [ ] **Note**: NestJS will run on 3001 instead (we'll change it)

**Status**: ⏳
**Notes**:

---

### 1.6 Configure Environment Variables
- [ ] Create `heyama-api/.env` (copy from `.env.example`)
  ```
  NODE_ENV=development
  PORT=3001
  MONGODB_URI=mongodb+srv://[user]:[password]@[cluster].mongodb.net/heyama
  FIREBASE_PROJECT_ID=your_project_id
  FIREBASE_STORAGE_BUCKET=your_bucket_name.appspot.com
  FIREBASE_CREDENTIALS_PATH=./firebase-credentials.json
  FRONTEND_URL=http://localhost:3000
  ```
- [ ] Create `heyama-web/.env.local`
  ```
  NEXT_PUBLIC_API_URL=http://localhost:3001
  NEXT_PUBLIC_SOCKET_URL=http://localhost:3001
  ```
- [ ] Verify `.gitignore` includes `.env` (never commit secrets!)

**Status**: ⏳
**Notes**:

---

### 1.7 Install Common Dependencies
- [ ] In `heyama-api/`:
  ```bash
  npm install mongoose @nestjs/mongoose
  npm install multer @types/multer
  npm install firebase-admin
  npm install class-validator class-transformer
  npm install @nestjs/websockets socket.io
  npm install dotenv
  ```
- [ ] In `heyama-web/`:
  ```bash
  npm install socket.io-client
  npm install axios (or use fetch)
  ```

**Status**: ⏳
**Notes**:

---

### 1.8 Git Initial Commit
- [ ] Stage all files: `git add .`
- [ ] Commit: `git commit -m "Initial project setup"`
- [ ] Verify: `git log` shows commit

**Status**: ⏳
**Notes**:

---

### ✅ Phase 1 Completion Checklist
- [ ] Both `heyama-api` and `heyama-web` folders created
- [ ] MongoDB Atlas cluster running with connection string
- [ ] Firebase Storage bucket created with credentials
- [ ] `.env` files configured in both projects
- [ ] NestJS app can start (port 3001)
- [ ] Next.js app can start (port 3000)
- [ ] Git initialized with initial commit
- [ ] All `.env` files in `.gitignore`

**Status**: ⏳ Not Started
**Issues**: None yet
**Notes**:

---



## 🟡 PHASE 2: Backend - API & Database (45 min)

**Objective**: Build complete REST API with MongoDB integration

### 2.1 Setup MongoDB Connection
- [ ] Create `src/config/database.config.ts`
- [ ] Configure Mongoose connection in `app.module.ts`
- [ ] Test connection (logs should show success)

**Status**: ⏳
**Notes**:

---

### 2.2 Create Object Schema & Model
- [ ] Create `src/objects/schemas/object.schema.ts`
  - Fields: `title`, `description`, `imageUrl`, `createdAt`, `updatedAt`
  - Validation: title and description required, imageUrl starts with "https"
  - Indexes: createdAt descending for list queries
- [ ] Create `src/objects/interfaces/object.interface.ts`
  - TypeScript interface for type safety

**Status**: ⏳
**Notes**:

---

### 2.3 Create DTOs (Data Transfer Objects)
- [ ] Create `src/objects/dto/create-object.dto.ts`
  ```typescript
  export class CreateObjectDto {
    @IsString()
    @IsNotEmpty()
    @MaxLength(255)
    title: string;

    @IsString()
    @IsNotEmpty()
    @MaxLength(2000)
    description: string;
  }
  ```
- [ ] Create `src/objects/dto/update-object.dto.ts` (optional for now)

**Status**: ⏳
**Notes**:

---

### 2.4 Create Storage Service (Firebase Integration)
- [ ] Create `src/storage/storage.service.ts`
- [ ] Implement methods:
  - `uploadFile(file: Express.Multer.File): Promise<string>` → returns Firebase Storage URL
  - `deleteFile(filename: string): Promise<void>`
- [ ] Configure Firebase Admin SDK with credentials
- [ ] Add error handling for storage operations

**Status**: ⏳
**Notes**:

---

### 2.5 Create Objects Service
- [ ] Create `src/objects/objects.service.ts`
- [ ] Implement methods:
  - `create(createObjectDto, file): Promise<Object>` → saves to DB + S3
  - `findAll(): Promise<Object[]>` → returns all objects (sorted by createdAt desc)
  - `findOne(id): Promise<Object>` → returns single object
  - `remove(id): Promise<void>` → deletes from DB + S3
- [ ] Add proper error handling

**Status**: ⏳
**Notes**:

---

### 2.6 Create Objects Controller
- [ ] Create `src/objects/objects.controller.ts`
- [ ] Setup routes:
  ```
  POST   /objects          → @Post() / create()
  GET    /objects          → @Get() / findAll()
  GET    /objects/:id      → @Get(':id') / findOne()
  DELETE /objects/:id      → @Delete(':id') / remove()
  ```
- [ ] Configure Multer for file upload on POST
- [ ] Add validation pipes

**Status**: ⏳
**Notes**:

---

### 2.7 Configure CORS
- [ ] In `main.ts`, add CORS middleware:
  ```typescript
  app.enableCors({
    origin: process.env.FRONTEND_URL || 'http://localhost:3000',
    credentials: true,
  });
  ```

**Status**: ⏳
**Notes**:

---

### 2.8 Test API with Postman Client
- [ ] Start backend: `npm run start:dev` (port 3001)
- [ ] Test GET /objects → should return empty array `[]`
- [ ] Test POST /objects (create with file)
  - Use form-data in Postman
  - Fields: title (text), description (text), file (file)
  - Should return: `{ _id, title, description, imageUrl, createdAt }`
- [ ] Test GET /objects/:id → should return the object
- [ ] Test PATCH /objects/:id → should update object (if edit feature added)
- [ ] Test DELETE /objects/:id → should return success message
- [ ] Verify image appears in Firebase Storage bucket
- [ ] Verify object record in MongoDB Atlas

**Status**: ⏳
**Notes**:

---

### ✅ Phase 2 Completion Checklist
- [ ] MongoDB connected successfully
- [ ] Object schema & interface created
- [ ] Storage service integrated with Firebase Storage
- [ ] All 5 REST endpoints working (POST, GET, GET/:id, PATCH, DELETE)
- [ ] File uploads working (appears in Firebase Storage)
- [ ] Database records saved correctly
- [ ] CORS configured
- [ ] Tested in Postman (all happy path + some errors)

**Status**: ⏳ Not Started

**Issues**: None yet

**Notes**:



---

## 🟡 PHASE 3: Backend - WebSocket & Real-time (20 min)

**Objective**: Setup Socket.io for real-time synchronization

### 3.1 Create Objects WebSocket Gateway
- [ ] Create `src/objects/objects.gateway.ts`
- [ ] Configure Socket.io namespace (or default)
- [ ] Handle events:
  - `connect` → log when client connects
  - `disconnect` → log when client disconnects

**Status**: ⏳
**Notes**:

---

### 3.2 Implement Broadcast Events
- [ ] After object creation (in controller):
  - Emit `object:created` with new object data to all clients
- [ ] After object deletion (in controller):
  - Emit `object:deleted` with object ID to all clients

**Status**: ⏳
**Notes**:

---

### 3.3 Enable WebSocket in app.module.ts
- [ ] Import WebSocketGateway provider
- [ ] Configure gateway initialization

**Status**: ⏳
**Notes**:

---

### 3.4 Test WebSocket Connection
- [ ] Start backend
- [ ] Create simple test client (in browser console)
  ```javascript
  const socket = io('http://localhost:3001');
  socket.on('connect', () => console.log('Connected'));
  socket.on('object:created', (data) => console.log('New object:', data));
  ```
- [ ] Create object via Postman → should see event in browser

**Status**: ⏳

**Notes**:

---

### ✅ Phase 3 Completion Checklist
- [ ] WebSocket gateway created
- [ ] `object:created` broadcast working
- [ ] `object:deleted` broadcast working
- [ ] Connection/disconnect handlers working
- [ ] Tested with browser console

**Status**: ⏳ Not Started
**Issues**: None yet
**Notes**:



---

## 🟡 PHASE 4: Frontend - UI Components (30 min)

**Objective**: Create UI structure and components

### 4.1 Create Layout Components
- [ ] Create `components/layout/Navbar.tsx`
  - Logo, title, nav links to home & create
- [ ] Create `components/layout/Container.tsx`
  - Wrapper component for page content
- [ ] Create `components/layout/Footer.tsx` (minimal)
- [ ] Update `app/layout.tsx` to use these components

**Status**: ⏳
**Notes**:

---

### 4.2 Create Object Components
- [ ] Create `components/objects/ObjectCard.tsx`
  - Display: image, title, description, date, delete button
  - Props: object data, onDelete callback
  - Styling with Tailwind
- [ ] Create `components/objects/ObjectList.tsx`
  - Display array of ObjectCard components
  - Loading state handling
  - Empty state message
- [ ] Create `components/objects/ObjectDetail.tsx`
  - Full page view of single object
  - Display all fields, delete button, back link

**Status**: ⏳
**Notes**:

---

### 4.3 Create Form Components
- [ ] Create `components/objects/ImageUpload.tsx`
  - File input or drag-drop area
  - Show preview of selected image
  - Validation (file type, size)
  - Return selected file to parent
- [ ] Create `components/objects/ObjectForm.tsx`
  - Form fields: title (input), description (textarea), image (ImageUpload)
  - Submit button
  - Validation & error display
  - Props: onSubmit callback

**Status**: ⏳
**Notes**:

---

### 4.4 Create Common Components
- [ ] Create `components/common/LoadingSpinner.tsx`
  - Simple spinner or skeleton loader
- [ ] Create `components/common/ErrorMessage.tsx`
  - Display error text with styling
- [ ] Create `components/common/ConfirmDialog.tsx`
  - Modal for delete confirmation

**Status**: ⏳
**Notes**:

---

### 4.5 Create Pages & Routes
- [ ] Update `app/page.tsx` (home / objects list)
  - Display ObjectList component
  - Link to /create
- [ ] Create `app/create/page.tsx` (create object)
  - Display ObjectForm component
  - Form submission handling (will wire in Phase 5)
  - Redirect to home on success
- [ ] Create `app/objects/[id]/page.tsx` (object detail)
  - Display ObjectDetail component
  - Fetch object data by ID (will wire in Phase 5)

**Status**: ⏳
**Notes**:

---

### 4.6 Add shadcn/ui Components (Optional)
- [ ] Run: `npx shadcn-ui@latest add button`
- [ ] Run: `npx shadcn-ui@latest add input`
- [ ] Run: `npx shadcn-ui@latest add textarea`
- [ ] Use these in forms for consistency

**Status**: ⏳
**Notes**:

---

### 4.7 Visual Check
- [ ] Start dev server: `npm run dev`
- [ ] Check home page (should show empty list or placeholder)
- [ ] Check /create page (should show form)
- [ ] Check /objects/123 page (will show placeholder until wired)
- [ ] Verify styling looks coherent

**Status**: ⏳
**Notes**:

---

### ✅ Phase 4 Completion Checklist
- [ ] All layout components created
- [ ] All object display components created
- [ ] Form components created
- [ ] Common utilities created
- [ ] All pages created with routing
- [ ] UI looks functional and coherent
- [ ] No major styling issues

**Status**: ⏳ Not Started
**Issues**: None yet
**Notes**:



---

## 🟡 PHASE 5: Frontend - API Integration & Real-time (40 min)

**Objective**: Wire up API calls and Socket.io events

### 5.1 Create API Client Utilities
- [ ] Create `lib/api-client.ts`
  - Base URL from env
  - Helper functions:
    - `apiGet(endpoint)` → returns JSON
    - `apiPost(endpoint, data)` → returns JSON
    - `apiDelete(endpoint)` → returns JSON
    - `apiPostForm(endpoint, formData)` → for file upload
  - Error handling (throw errors, catch in components)

**Status**: ⏳
**Notes**:

---

### 5.2 Create Socket.io Client
- [ ] Create `lib/socket-client.ts`
  - Initialize Socket.io connection to backend
  - Export socket instance
  - Connection listeners (connect, disconnect, errors)

**Status**: ⏳
**Notes**:

---

### 5.3 Create Custom Hooks
- [ ] Create `lib/hooks/useObjects.ts`
  - State: objects array, loading, error
  - Methods: fetchObjects(), createObject(), deleteObject()
  - Listen to Socket.io events (`object:created`, `object:deleted`)
  - Auto-update local state when events received
  
- [ ] Create `lib/hooks/useSocket.ts`
  - State: socket instance, connected status
  - Return socket for component use

- [ ] Create `lib/types.ts`
  - TypeScript interfaces: `Object`, `CreateObjectRequest`, etc.

**Status**: ⏳
**Notes**:

---

### 5.4 Wire Home Page (List)
- [ ] Update `app/page.tsx`
  - Use `useObjects()` hook
  - Call `fetchObjects()` on mount
  - Handle loading & error states
  - Display ObjectList with current objects
  - Test: Page should load objects from API

**Status**: ⏳
**Notes**:

---

### 5.5 Wire Create Page
- [ ] Update `app/create/page.tsx`
  - Use `useObjects()` hook
  - ObjectForm `onSubmit` handler:
    - Call `createObject(title, description, file)`
    - Show loading state
    - On success: redirect to home
    - On error: display error message
  - Test: Form should create object in API

**Status**: ⏳
**Notes**:

---

### 5.6 Wire Detail Page
- [ ] Update `app/objects/[id]/page.tsx`
  - Get `id` from params
  - Fetch single object from API: `GET /objects/:id`
  - Display ObjectDetail component
  - Delete button: call `deleteObject(id)` → redirect to home
  - Test: Should load object and allow delete

**Status**: ⏳
**Notes**:

---

### 5.7 Test Real-time Synchronization
- [ ] Open 2 browser tabs:
  - Tab A: `http://localhost:3000`
  - Tab B: `http://localhost:3000`
- [ ] In Tab A: Create new object
- [ ] In Tab B: Should see new object appear without refresh ✨
- [ ] In Tab A: Delete object
- [ ] In Tab B: Object should disappear without refresh ✨
- [ ] **This is the real-time magic!**

**Status**: ⏳
**Notes**:

---

### 5.8 Test End-to-End Flow
- [ ] Create object (via form)
  - Image uploads to Firebase Storage
  - Object appears in MongoDB
  - Home page shows new object
  - Real-time sync works
- [ ] View object detail
  - Page loads data from API
  - All fields display correctly
- [ ] Delete object
  - Image deletes from Firebase Storage
  - Object deletes from MongoDB
  - Home page updates
  - Real-time sync works

**Status**: ⏳
**Notes**:

---

### ✅ Phase 5 Completion Checklist
- [ ] API client utilities working
- [ ] Socket.io client initialized
- [ ] Custom hooks created
- [ ] Home page loads objects
- [ ] Create page creates objects
- [ ] Detail page loads single object
- [ ] Delete works from detail page
- [ ] Real-time sync works (2 tabs)
- [ ] No console errors
- [ ] All user flows work end-to-end

**Status**: ⏳ Not Started
**Issues**: None yet
**Notes**:



---

## 🟡 PHASE 6: Polish, Testing & Finalization (30 min)

**Objective**: Ensure quality, fix bugs, prepare for submission

### 6.1 Code Cleanup
- [ ] Remove all `console.log` statements (keep only errors)
- [ ] Remove commented-out code
- [ ] Fix any linting errors: `npm run lint --fix`
- [ ] Ensure consistent formatting

**Status**: ⏳
**Notes**:

---

### 6.2 Error Handling & Edge Cases
- [ ] Test with network offline → should show error
- [ ] Test creating object with no title → should show validation error
- [ ] Test creating object with large file → should show size error
- [ ] Test deleting non-existent object → should handle 404
- [ ] Test MongoDB connection failure → should show error

**Status**: ⏳
**Notes**:

---

### 6.3 UX Improvements
- [ ] Add loading spinners during API calls
- [ ] Add delete confirmation dialog (prevent accidents)
- [ ] Add success notifications (toast messages)
- [ ] Add form validation messages (client-side)
- [ ] Add proper button states (disabled while loading)
- [ ] Add keyboard shortcuts (optional)

**Status**: ⏳
**Notes**:

---

### 6.4 Performance Checks
- [ ] Check for memory leaks (DevTools)
- [ ] Check for unnecessary re-renders
- [ ] Optimize images (compress if needed)
- [ ] Check bundle size

**Status**: ⏳
**Notes**:

---

### 6.5 Security Final Check
- [ ] Verify `.env` in `.gitignore` (never committed)
- [ ] Verify no secrets in code
- [ ] Verify CORS configured correctly
- [ ] Verify input validation on backend

**Status**: ⏳
**Notes**:

---

### 6.6 Final Manual Testing
- [ ] Full end-to-end flow (create → list → delete)
- [ ] Real-time sync (open 2 tabs)
- [ ] Navigate between pages
- [ ] Check mobile responsiveness (if time)
- [ ] Check images load correctly
- [ ] Check dates display correctly

**Status**: ⏳
**Notes**:

---

### 6.7 Documentation
- [ ] Update README.md with setup instructions
- [ ] Create SETUP_GUIDE.md for MongoDB Atlas & Scaleway setup
- [ ] Add comments to complex code sections
- [ ] Document API endpoints (already in README)

**Status**: ⏳
**Notes**:

---

### 6.8 Git & GitHub
- [ ] Final code review
- [ ] Commit all changes: `git add . && git commit -m "Final implementation"`
- [ ] Push to GitHub: `git push origin main`
- [ ] Verify GitHub shows all files
- [ ] Create GitHub README.md (if not exists)

**Status**: ⏳
**Notes**:

---

### 6.9 Prepare for Demo
- [ ] Create step-by-step demo script
- [ ] Test demo flow (same as above)
- [ ] Screenshot of app (optional)
- [ ] Record quick video walkthrough (optional)

**Status**: ⏳
**Notes**:

---

### ✅ Phase 6 Completion Checklist
- [ ] No console errors/warnings
- [ ] Error handling works
- [ ] UX is smooth (loading states, confirmations)
- [ ] Security verified
- [ ] All manual tests pass
- [ ] Code committed to GitHub
- [ ] Documentation complete
- [ ] Ready to present to Heyama team

**Status**: ⏳ Not Started
**Issues**: None yet
**Notes**:

---

---

## 📌 Final Checklist

### ✅ Must-Have Features
- [ ] REST API with 4 endpoints (POST, GET, GET/:id, DELETE)
- [ ] MongoDB database with objects stored
- [ ] Scaleway S3 image storage
- [ ] Web app with object list, create form, detail page
- [ ] Real-time sync with Socket.io
- [ ] Input validation
- [ ] Error handling

### ⭐ Nice-to-Have Features (if time)
- [ ] Pagination
- [ ] Search/filter
- [ ] Edit object
- [ ] Image preview before upload
- [ ] Dark mode
- [ ] Mobile responsive

---

## 🎯 Success Metrics

| Metric | Target | Actual |
|--------|--------|--------|
| Time Spent | < 6 hours | |
| API Endpoints Working | 4/4 | /4 |
| Frontend Pages Working | 3/3 | /3 |
| Real-time Sync | ✅ | ✅/❌ |
| GitHub Push | ✅ | ✅/❌ |
| Zero Critical Bugs | ✅ | ✅/❌ |

---

## 📝 Notes & Decisions

**Decision 1**: Skip authentication
- Reason: Reduce scope, focus on core functionality
- Can add later if needed

**Decision 2**: Use local NestJS + Next.js during dev
- Reason: No deployment needed, easier to debug
- Heyama will test on local PC

**Decision 3**: Real-time with Socket.io
- Reason: Battle-tested, widely used, simple integration
- Alternative: Polling (not real-time)

**Decision 4**: Firebase Storage instead of Scaleway S3
- Reason: No payment method required, free tier (1GB), perfect for students
- Google-managed, widely used in production

---

## 🆘 Troubleshooting Guide

### Issue: MongoDB connection fails
- Check connection string is correct
- Check IP whitelist (0.0.0.0/0)
- Check password doesn't have special chars (URL encode if needed)

### Issue: Firebase Storage upload fails
- Check Firebase credentials JSON file exists and is valid
- Check FIREBASE_CREDENTIALS_PATH points to correct file
- Check Firebase project ID is correct
- Check storage bucket name matches (.appspot.com suffix)
- Check Firebase permissions allow storage writes

### Issue: Real-time not working
- Check Socket.io server is running
- Check CORS configured for frontend
- Check frontend socket URL is correct
- Check no errors in browser console

### Issue: Form submission fails
- Check all required fields filled
- Check file is selected
- Check file size < 5MB
- Check server is running

---

## 📞 Contact & Support

If stuck, check:
1. Browser console (F12) for errors
2. Backend logs (terminal where `npm run start:dev` runs)
3. Network tab (F12) for failed requests
4. GitHub issues or chat history

---

**Last Updated**: April 24, 2026, 00:00
**Current Status**: 🟢 Ready to Start Phase 1

