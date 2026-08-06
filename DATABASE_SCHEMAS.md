# Database Schema Examples

Choose the database and schema that best fits your project!

---

## MongoDB + Mongoose

### Install

```bash
npm install mongoose
```

### Schema (models/User.ts)

```typescript
import mongoose, { Schema, Document } from 'mongoose'
import bcrypt from 'bcrypt'

export interface IUser extends Document {
  fullName: string
  email: string
  password: string
  createdAt: Date
  updatedAt: Date
  comparePassword(password: string): Promise<boolean>
}

const userSchema = new Schema<IUser>(
  {
    fullName: {
      type: String,
      required: [true, 'Please provide a full name'],
      trim: true,
      maxlength: 50,
    },
    email: {
      type: String,
      required: [true, 'Please provide an email'],
      unique: true,
      lowercase: true,
      match: [
        /^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/,
        'Please provide a valid email',
      ],
    },
    password: {
      type: String,
      required: [true, 'Please provide a password'],
      minlength: 8,
      select: false, // Don't return password by default
    },
  },
  {
    timestamps: true,
  }
)

// Hash password before saving
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) {
    return next()
  }

  try {
    const salt = await bcrypt.genSalt(10)
    this.password = await bcrypt.hash(this.password, salt)
    next()
  } catch (error) {
    next(error as Error)
  }
})

// Compare password method
userSchema.methods.comparePassword = async function (
  password: string
): Promise<boolean> {
  return await bcrypt.compare(password, this.password)
}

export default mongoose.model<IUser>('User', userSchema)
```

### Usage in API Route

```typescript
import { NextRequest, NextResponse } from 'next/server'
import mongoose from 'mongoose'
import User, { IUser } from '@/models/User'

export async function POST(request: NextRequest) {
  try {
    await mongoose.connect(process.env.MONGODB_URI!)

    const { email, password } = await request.json()

    // Find user
    const user = await User.findOne({ email }).select('+password')
    if (!user) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Compare passwords
    const isPasswordValid = await user.comparePassword(password)
    if (!isPasswordValid) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Generate token
    const token = generateToken(user.email)

    return NextResponse.json({
      success: true,
      user: { email: user.email, fullName: user.fullName },
      token,
    })
  } catch (error) {
    return NextResponse.json(
      { error: 'Server error' },
      { status: 500 }
    )
  } finally {
    await mongoose.disconnect()
  }
}
```

---

## PostgreSQL + Prisma

### Install

```bash
npm install @prisma/client
npx prisma init
```

### Schema (prisma/schema.prisma)

```prisma
// prisma/schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        Int     @id @default(autoincrement())
  fullName  String  @db.VarChar(50)
  email     String  @unique
  password  String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### Setup

```bash
# Create database and run migrations
npx prisma migrate dev --name init

# Generate Prisma Client
npx prisma generate
```

### Usage in API Route

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { PrismaClient } from '@prisma/client'
import bcrypt from 'bcrypt'
import jwt from 'jsonwebtoken'

const prisma = new PrismaClient()

export async function POST(request: NextRequest) {
  try {
    const { email, password } = await request.json()

    // Find user
    const user = await prisma.user.findUnique({
      where: { email },
    })

    if (!user) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Compare passwords
    const isPasswordValid = await bcrypt.compare(password, user.password)
    if (!isPasswordValid) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Generate token
    const token = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET!,
      { expiresIn: '7d' }
    )

    return NextResponse.json({
      success: true,
      user: { email: user.email, fullName: user.fullName },
      token,
    })
  } catch (error) {
    console.error('Error:', error)
    return NextResponse.json(
      { error: 'Server error' },
      { status: 500 }
    )
  } finally {
    await prisma.$disconnect()
  }
}
```

---

## PostgreSQL + pg (Raw SQL)

### Install

```bash
npm install pg
```

### Usage in API Route

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { Pool } from 'pg'
import bcrypt from 'bcrypt'
import jwt from 'jsonwebtoken'

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
})

export async function POST(request: NextRequest) {
  const client = await pool.connect()

  try {
    const { email, password } = await request.json()

    // Query user
    const result = await client.query(
      'SELECT * FROM users WHERE email = $1',
      [email]
    )

    if (result.rows.length === 0) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    const user = result.rows[0]

    // Compare passwords
    const isPasswordValid = await bcrypt.compare(password, user.password)
    if (!isPasswordValid) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Generate token
    const token = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET!,
      { expiresIn: '7d' }
    )

    return NextResponse.json({
      success: true,
      user: { email: user.email, fullName: user.full_name },
      token,
    })
  } catch (error) {
    console.error('Error:', error)
    return NextResponse.json(
      { error: 'Server error' },
      { status: 500 }
    )
  } finally {
    client.release()
  }
}
```

---

## SQLite + better-sqlite3

### Install

```bash
npm install better-sqlite3
npm install -D @types/better-sqlite3
```

### Usage in API Route

```typescript
import { NextRequest, NextResponse } from 'next/server'
import Database from 'better-sqlite3'
import bcrypt from 'bcrypt'
import jwt from 'jsonwebtoken'

// Initialize database
const db = new Database(process.env.DATABASE_PATH || './app.db')

// Create table if not exists
db.exec(`
  CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    fullName TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    password TEXT NOT NULL,
    createdAt DATETIME DEFAULT CURRENT_TIMESTAMP
  )
`)

export async function POST(request: NextRequest) {
  try {
    const { email, password } = await request.json()

    // Query user
    const statement = db.prepare('SELECT * FROM users WHERE email = ?')
    const user = statement.get(email)

    if (!user) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Compare passwords
    const isPasswordValid = await bcrypt.compare(password, user.password)
    if (!isPasswordValid) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Generate token
    const token = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET!,
      { expiresIn: '7d' }
    )

    return NextResponse.json({
      success: true,
      user: { email: user.email, fullName: user.fullName },
      token,
    })
  } catch (error) {
    console.error('Error:', error)
    return NextResponse.json(
      { error: 'Server error' },
      { status: 500 }
    )
  }
}
```

---

## Firebase Firestore

### Install

```bash
npm install firebase-admin
```

### Setup (initialize in your backend)

```typescript
import admin from 'firebase-admin'

admin.initializeApp({
  credential: admin.credential.cert(JSON.parse(process.env.FIREBASE_KEY!)),
  databaseURL: process.env.FIREBASE_URL,
})

const db = admin.firestore()
```

### Usage in API Route

```typescript
import { NextRequest, NextResponse } from 'next/server'
import admin from 'firebase-admin'
import bcrypt from 'bcrypt'
import jwt from 'jsonwebtoken'

const db = admin.firestore()

export async function POST(request: NextRequest) {
  try {
    const { email, password } = await request.json()

    // Query user
    const snapshot = await db.collection('users').where('email', '==', email).get()

    if (snapshot.empty) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    const user = snapshot.docs[0].data()

    // Compare passwords
    const isPasswordValid = await bcrypt.compare(password, user.password)
    if (!isPasswordValid) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Generate token
    const token = jwt.sign(
      { userId: snapshot.docs[0].id, email: user.email },
      process.env.JWT_SECRET!,
      { expiresIn: '7d' }
    )

    return NextResponse.json({
      success: true,
      user: { email: user.email, fullName: user.fullName },
      token,
    })
  } catch (error) {
    console.error('Error:', error)
    return NextResponse.json(
      { error: 'Server error' },
      { status: 500 }
    )
  }
}
```

---

## Supabase (PostgreSQL Hosted)

### Install

```bash
npm install @supabase/supabase-js
```

### Setup Tables in Supabase UI

```sql
-- Create users table
create table users (
  id bigint primary key generated always as identity,
  full_name text not null,
  email text unique not null,
  password text not null,
  created_at timestamp default current_timestamp
)

-- Create policy
alter table users enable row level security
```

### Usage in API Route

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@supabase/supabase-js'
import bcrypt from 'bcrypt'
import jwt from 'jsonwebtoken'

const supabase = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_KEY!
)

export async function POST(request: NextRequest) {
  try {
    const { email, password } = await request.json()

    // Query user
    const { data: users, error } = await supabase
      .from('users')
      .select('*')
      .eq('email', email)

    if (error || !users || users.length === 0) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    const user = users[0]

    // Compare passwords
    const isPasswordValid = await bcrypt.compare(password, user.password)
    if (!isPasswordValid) {
      return NextResponse.json(
        { error: 'Invalid credentials' },
        { status: 401 }
      )
    }

    // Generate token
    const token = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET!,
      { expiresIn: '7d' }
    )

    return NextResponse.json({
      success: true,
      user: { email: user.email, fullName: user.full_name },
      token,
    })
  } catch (error) {
    console.error('Error:', error)
    return NextResponse.json(
      { error: 'Server error' },
      { status: 500 }
    )
  }
}
```

---

## Comparison Table

| Database | Pros | Cons | Best For |
|----------|------|------|----------|
| MongoDB | Flexible schema, scalable | No ACID transactions | Rapid prototyping |
| PostgreSQL | Powerful, reliable | More complex | Production apps |
| SQLite | Simple, no server | Limited concurrency | Development, small apps |
| Firebase | Managed, real-time | Expensive at scale | Real-time features |
| Supabase | PostgreSQL + APIs | Limited free tier | Startups, MVPs |

---

## Environment Variables

Add to `.env.local`:

```env
# MongoDB
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/dbname

# PostgreSQL (Prisma)
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname

# PostgreSQL (pg)
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname

# SQLite
DATABASE_PATH=./app.db

# Firebase
FIREBASE_KEY='{"type":"service_account",...}'
FIREBASE_URL=https://project.firebaseio.com

# Supabase
SUPABASE_URL=https://project.supabase.co
SUPABASE_KEY=your_anon_key

# JWT
JWT_SECRET=your_super_secret_key_here_minimum_32_characters

# Node environment
NODE_ENV=development
```

---

## Quick Decision Guide

**Choose MongoDB if:**
- You need flexible schemas
- Rapid development is priority
- You're using Mongoose

**Choose PostgreSQL if:**
- Building production app
- Need complex queries
- Data integrity is important

**Choose SQLite if:**
- Development/testing
- Small dataset
- Single server deployment

**Choose Firebase/Supabase if:**
- Want fully managed solution
- Need real-time features
- Don't want server management

---

## Migration from Demo In-Memory to Database

**Current (Demo):**
```typescript
const users: Record<string, UserData> = {}
```

**Step 1: Choose database** - Pick from options above

**Step 2: Update signin/route.ts:**
```typescript
// Replace
const user = users[email.toLowerCase()]

// With (MongoDB example)
const user = await User.findOne({ email })
```

**Step 3: Update signup/route.ts:**
```typescript
// Replace
users[email.toLowerCase()] = { email, password, fullName }

// With (MongoDB example)
const user = await User.create({ email, password, fullName })
```

That's it! Your auth system is now persistent!

---

Ready to choose and implement your database? Pick one from above and follow the examples!
