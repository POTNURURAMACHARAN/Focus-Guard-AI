# Backend API Integration Guide

## Overview

Your authentication page is now fully integrated with Next.js API routes! This guide explains how the APIs work and how to extend them for production use.

---

## API Endpoints

### 1. **Sign In Endpoint**
**URL:** `/api/auth/signin`  
**Method:** `POST`  
**Content-Type:** `application/json`

#### Request Body
```json
{
  "email": "user@example.com",
  "password": "MyPassword123"
}
```

#### Response (Success - 200)
```json
{
  "success": true,
  "message": "Sign in successful",
  "user": {
    "email": "user@example.com",
    "fullName": "John Doe"
  },
  "token": "eyJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJpYXQiOjE2OTA5Njc5MDB9"
}
```

#### Response (Error - 401)
```json
{
  "error": "Invalid email or password"
}
```

---

### 2. **Sign Up Endpoint**
**URL:** `/api/auth/signup`  
**Method:** `POST`  
**Content-Type:** `application/json`

#### Request Body
```json
{
  "fullName": "John Doe",
  "email": "john@example.com",
  "password": "MyPassword123",
  "confirmPassword": "MyPassword123"
}
```

#### Response (Success - 201)
```json
{
  "success": true,
  "message": "Account created successfully",
  "user": {
    "email": "john@example.com",
    "fullName": "John Doe"
  },
  "token": "eyJlbWFpbCI6ImpvaG5AZXhhbXBsZS5jb20iLCJpYXQiOjE2OTA5Njc5MDB9"
}
```

#### Response (Error - 400 or 409)
```json
{
  "error": "Email already registered"
}
```

---

### 3. **Logout Endpoint**
**URL:** `/api/auth/logout`  
**Method:** `POST`

#### Response (Success - 200)
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

---

## API Files Location

```
src/app/api/auth/
├── signin/
│   └── route.ts      # Sign in logic
├── signup/
│   └── route.ts      # Sign up logic
└── logout/
    └── route.ts      # Logout logic
```

---

## How It Works

### Sign In Flow

1. **User enters credentials** in the form
2. **Form validation** happens client-side
3. **POST request** to `/api/auth/signin` with email & password
4. **Server validates** credentials against database
5. **Token generated** and stored in HTTP-only cookie
6. **Token sent** in response body (for localStorage backup)
7. **Client stores** token in localStorage
8. **Success toast** displayed to user
9. **User redirected** to dashboard (TODO)

### Sign Up Flow

1. **User fills** registration form (name, email, password, confirm)
2. **Form validation** ensures strong password
3. **POST request** to `/api/auth/signup`
4. **Server validates** all fields + checks for duplicate email
5. **Password hashed** (basic encoding in demo, use bcrypt in production)
6. **User created** in database
7. **Token generated**
8. **Success response** sent with token
9. **Form cleared** and switched to sign in mode

---

## Current Implementation Details

### Password Handling (DEMO)

⚠️ **IMPORTANT:** The current implementation uses basic Base64 encoding for demo purposes.

```typescript
// Current (DEMO ONLY - DO NOT USE IN PRODUCTION)
const hashPassword = (password: string) => {
  return Buffer.from(password).toString('base64')
}
```

### What You Need to Change for Production

**Install bcrypt:**
```bash
npm install bcrypt
npm install -D @types/bcrypt
```

**Use proper hashing:**
```typescript
import bcrypt from 'bcrypt'

const hashPassword = async (password: string) => {
  const saltRounds = 10
  return await bcrypt.hash(password, saltRounds)
}

const verifyPassword = async (plainPassword: string, hashedPassword: string) => {
  return await bcrypt.compare(plainPassword, hashedPassword)
}
```

### Token Implementation (DEMO)

Current token is a simple Base64-encoded JSON object.

```typescript
// Current (DEMO)
const generateToken = (email: string) => {
  const payload = { email, iat: Date.now() }
  return Buffer.from(JSON.stringify(payload)).toString('base64')
}
```

### What You Need for Production

**Install jsonwebtoken:**
```bash
npm install jsonwebtoken
npm install -D @types/jsonwebtoken
```

**Use proper JWT:**
```typescript
import jwt from 'jsonwebtoken'

const generateToken = (email: string) => {
  return jwt.sign(
    { email, iat: Date.now() },
    process.env.JWT_SECRET!,
    { expiresIn: '7d' }
  )
}

const verifyToken = (token: string) => {
  return jwt.verify(token, process.env.JWT_SECRET!)
}
```

---

## Database Integration

### Current Storage

The current implementation uses an in-memory object for demo purposes:

```typescript
const users: Record<string, UserData> = {}
```

This data **DISAPPEARS when the server restarts!**

### Connect to MongoDB

**Install dependencies:**
```bash
npm install mongodb mongoose
```

**Example with Mongoose:**
```typescript
import mongoose from 'mongoose'

const userSchema = new mongoose.Schema({
  fullName: String,
  email: { type: String, unique: true },
  password: String,
  createdAt: { type: Date, default: Date.now },
})

const User = mongoose.model('User', userSchema)

// In your API route
export async function POST(request: NextRequest) {
  await mongoose.connect(process.env.MONGODB_URI!)
  
  const { email, password } = await request.json()
  
  const user = await User.findOne({ email })
  if (!user) {
    return NextResponse.json({ error: 'User not found' }, { status: 401 })
  }
  
  // Rest of logic...
}
```

### Connect to PostgreSQL

**Install dependencies:**
```bash
npm install @prisma/client
npx prisma init
```

**Schema (prisma/schema.prisma):**
```prisma
model User {
  id        Int     @id @default(autoincrement())
  email     String  @unique
  fullName  String
  password  String
  createdAt DateTime @default(now())
}
```

**Example usage:**
```typescript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

const user = await prisma.user.findUnique({
  where: { email },
})
```

---

## Environment Variables

Create `.env.local` with:

```env
# JWT Secret (generate a strong random string)
JWT_SECRET=your_super_secret_key_here_at_least_32_characters

# Database
DATABASE_URL=your_database_connection_string

# OAuth (Optional)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Email Service (Optional)
RESEND_API_KEY=your_resend_api_key
```

---

## Testing the APIs

### Using cURL

**Test Sign Up:**
```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "John Doe",
    "email": "john@example.com",
    "password": "Test@1234",
    "confirmPassword": "Test@1234"
  }'
```

**Test Sign In:**
```bash
curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "Test@1234"
  }'
```

### Using Postman

1. **Create new POST request**
2. **URL:** `http://localhost:3000/api/auth/signin`
3. **Headers:** `Content-Type: application/json`
4. **Body:**
```json
{
  "email": "test@example.com",
  "password": "TestPass123"
}
```

5. **Send** and check response

---

## Client-Side Usage

The AuthPage component now calls the API:

```typescript
// In AuthPage.tsx handleSubmit()
const response = await fetch('/api/auth/signin', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: formData.email,
    password: formData.password,
  }),
})

const data = await response.json()

if (response.ok) {
  localStorage.setItem('authToken', data.token)
  addToast('Sign in successful!', 'success')
} else {
  addToast(data.error, 'error')
}
```

---

## Token Storage & Usage

### Store Token

```typescript
// After successful authentication
localStorage.setItem('authToken', response.token)
```

### Retrieve Token

```typescript
const token = localStorage.getItem('authToken')
```

### Use in API Calls

```typescript
const response = await fetch('/api/protected-route', {
  headers: {
    'Authorization': `Bearer ${token}`,
  },
})
```

### Create Protected Routes (Middleware)

**middleware.ts:**
```typescript
import { NextRequest, NextResponse } from 'next/server'
import jwt from 'jsonwebtoken'

export function middleware(request: NextRequest) {
  const token = request.headers.get('authorization')?.split(' ')[1]

  if (!token) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  try {
    jwt.verify(token, process.env.JWT_SECRET!)
    return NextResponse.next()
  } catch {
    return NextResponse.json({ error: 'Invalid token' }, { status: 401 })
  }
}

export const config = {
  matcher: '/api/protected/:path*',
}
```

---

## Error Handling

### Server-Side Validation

```typescript
// Check for required fields
if (!email || !password) {
  return NextResponse.json(
    { error: 'Email and password are required' },
    { status: 400 }
  )
}

// Check password strength
const isValidPassword = (password: string) => {
  return password.length >= 8 && /[A-Z]/.test(password)
}

if (!isValidPassword(password)) {
  return NextResponse.json(
    { error: 'Password must be at least 8 characters with uppercase' },
    { status: 400 }
  )
}

// Check for duplicate email
const existingUser = await User.findOne({ email })
if (existingUser) {
  return NextResponse.json(
    { error: 'Email already registered' },
    { status: 409 }
  )
}
```

### Client-Side Error Handling

```typescript
try {
  const response = await fetch('/api/auth/signin', {
    method: 'POST',
    body: JSON.stringify(formData),
  })

  if (!response.ok) {
    const data = await response.json()
    addToast(data.error, 'error')
  } else {
    const data = await response.json()
    localStorage.setItem('authToken', data.token)
    addToast('Success!', 'success')
  }
} catch (error) {
  addToast('Network error', 'error')
}
```

---

## Security Considerations

### ✅ Already Implemented

- HTTP-only cookies for token storage
- Server-side validation
- Password strength requirements
- Secure error messages
- CSRF protection (Next.js built-in)

### ⚠️ To Add in Production

- **Rate Limiting:** Prevent brute force attacks
- **Email Verification:** Verify email before account activation
- **Password Reset:** Secure password recovery flow
- **2FA/MFA:** Two-factor authentication
- **HTTPS Only:** Enforce SSL/TLS
- **CORS:** Configure allowed origins
- **Session Timeout:** Auto-logout after inactivity
- **Activity Logging:** Track authentication attempts

---

## Example: Add Email Verification

```typescript
// src/app/api/auth/verify-email/route.ts
import { NextRequest, NextResponse } from 'next/server'
import nodemailer from 'nodemailer'

export async function POST(request: NextRequest) {
  const { email } = await request.json()

  // Generate verification token
  const token = Math.random().toString(36).substring(2, 15)

  // Save token to database with expiration
  await db.verificationToken.create({
    email,
    token,
    expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24 hours
  })

  // Send email
  const transporter = nodemailer.createTransport({
    service: 'gmail',
    auth: {
      user: process.env.EMAIL_USER,
      pass: process.env.EMAIL_PASSWORD,
    },
  })

  await transporter.sendMail({
    from: process.env.EMAIL_USER,
    to: email,
    subject: 'Verify your email',
    html: `
      <p>Click <a href="${process.env.APP_URL}/verify?token=${token}">here</a> to verify</p>
    `,
  })

  return NextResponse.json({ message: 'Verification email sent' })
}
```

---

## Production Checklist

- [ ] Replace Base64 password hashing with bcrypt
- [ ] Use JWT with secrets from environment variables
- [ ] Connect to real database (MongoDB, PostgreSQL, etc.)
- [ ] Implement email verification
- [ ] Add password reset functionality
- [ ] Enable HTTPS/SSL
- [ ] Configure CORS
- [ ] Add rate limiting
- [ ] Set up error logging
- [ ] Test all error scenarios
- [ ] Add comprehensive security headers
- [ ] Implement 2FA/MFA
- [ ] Set up monitoring and alerts
- [ ] Regular security audits

---

## Next Steps

1. **Install bcrypt for password hashing**
2. **Connect to your database**
3. **Add JWT authentication**
4. **Implement email verification**
5. **Add forgot password flow**
6. **Deploy to production**

See individual sections above for implementation examples!
