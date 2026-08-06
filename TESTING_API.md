# Testing Your API Locally

Complete guide to test the Sign In and Sign Up APIs without any external tools.

---

## Quick Test Credentials

### Test Account (Already in System)

```
Email: test@example.com
Password: TestPass123
```

Use these to test the **Sign In** endpoint.

### Create New Account

Create a test account through the UI to populate the in-memory database, then use those credentials.

---

## Testing Methods

---

## 1. Using VS Code REST Client Extension

### Install Extension

Search for "REST Client" by Huachao Mao in VS Code extensions.

### Create test.rest File

Create `test.rest` in your project root:

```rest
@baseUrl = http://localhost:3000
@contentType = application/json

### Sign Up
POST {{baseUrl}}/api/auth/signup
Content-Type: {{contentType}}

{
  "fullName": "John Doe",
  "email": "john@example.com",
  "password": "Password123",
  "confirmPassword": "Password123"
}

### Sign In (Test Account)
POST {{baseUrl}}/api/auth/signin
Content-Type: {{contentType}}

{
  "email": "test@example.com",
  "password": "TestPass123"
}

### Sign In (New Account)
POST {{baseUrl}}/api/auth/signin
Content-Type: {{contentType}}

{
  "email": "john@example.com",
  "password": "Password123"
}

### Logout
POST {{baseUrl}}/api/auth/logout
Content-Type: {{contentType}}
```

### Run Tests

1. Open `test.rest` file
2. Click **"Send Request"** above any request
3. Response appears in new panel

**Advantages:**
- ✅ No external tools needed
- ✅ Works in VS Code
- ✅ Can save variables
- ✅ Pretty response formatting

---

## 2. Using cURL (Terminal)

### Sign Up

```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Jane Smith",
    "email": "jane@example.com",
    "password": "SecurePass123",
    "confirmPassword": "SecurePass123"
  }'
```

### Sign In

```bash
curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "TestPass123"
  }'
```

### With Pretty Formatting

```bash
# On Windows PowerShell
$data = @{
    email = "test@example.com"
    password = "TestPass123"
}
$json = $data | ConvertTo-Json
Invoke-WebRequest -Uri "http://localhost:3000/api/auth/signin" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $json | ConvertTo-Json
```

---

## 3. Using Postman

### Setup

1. **Download & Open Postman**
2. **Create new collection** (optional)
3. **Create new request**

### Sign Up Request

**Method:** POST  
**URL:** `http://localhost:3000/api/auth/signup`

**Headers Tab:**
```
Content-Type: application/json
```

**Body Tab** (select Raw, JSON):
```json
{
  "fullName": "Test User",
  "email": "testuser@example.com",
  "password": "TestPass123",
  "confirmPassword": "TestPass123"
}
```

**Click Send** → See response below

### Sign In Request

**Method:** POST  
**URL:** `http://localhost:3000/api/auth/signin`

**Headers Tab:**
```
Content-Type: application/json
```

**Body Tab** (Raw, JSON):
```json
{
  "email": "test@example.com",
  "password": "TestPass123"
}
```

**Click Send**

---

## 4. Using Thunder Client (VS Code)

### Install

Search for "Thunder Client" in VS Code extensions.

### Create Request

1. Click **"New Request"** 
2. **Method:** POST
3. **URL:** `http://localhost:3000/api/auth/signin`
4. **Headers:**
   - `Content-Type: application/json`
5. **Body:**
```json
{
  "email": "test@example.com",
  "password": "TestPass123"
}
```
6. **Send**

---

## 5. Using JavaScript Fetch API

Create `test.js` in your project:

```javascript
// Test Sign Up
async function testSignUp() {
  const response = await fetch('http://localhost:3000/api/auth/signup', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      fullName: 'Test User',
      email: 'testuser@example.com',
      password: 'TestPass123',
      confirmPassword: 'TestPass123',
    }),
  })

  const data = await response.json()
  console.log('Sign Up Response:', data)
  console.log('Status:', response.status)
}

// Test Sign In
async function testSignIn() {
  const response = await fetch('http://localhost:3000/api/auth/signin', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      email: 'test@example.com',
      password: 'TestPass123',
    }),
  })

  const data = await response.json()
  console.log('Sign In Response:', data)
  console.log('Token:', data.token)
}

// Run tests
console.log('Testing Sign Up...')
await testSignUp()

console.log('\nTesting Sign In...')
await testSignIn()
```

Run with:
```bash
node test.js
```

---

## Expected Responses

### Successful Sign In

**Status:** 200

```json
{
  "success": true,
  "message": "Sign in successful",
  "user": {
    "email": "test@example.com",
    "fullName": "Test User"
  },
  "token": "eyJlbWFpbCI6InRlc3RAZXhhbXBsZS5jb20iLCJpYXQiOjE2OTA5Njc5MDB9"
}
```

### Successful Sign Up

**Status:** 201

```json
{
  "success": true,
  "message": "Account created successfully",
  "user": {
    "email": "testuser@example.com",
    "fullName": "Test User"
  },
  "token": "eyJlbWFpbCI6InRlc3R1c2VyQGV4YW1wbGUuY29tIiwiaWF0IjoxNjg5OTY3OTAwfQ"
}
```

### Invalid Credentials

**Status:** 401

```json
{
  "error": "Invalid email or password"
}
```

### Email Already Registered

**Status:** 409

```json
{
  "error": "Email already registered"
}
```

### Validation Error

**Status:** 400

```json
{
  "error": "Password must contain uppercase letters"
}
```

### Server Error

**Status:** 500

```json
{
  "error": "An error occurred during sign in"
}
```

---

## Test Scenarios

### Scenario 1: Successful Registration

1. **Sign Up** with new email
2. ✅ Get 201 response with token
3. **Sign In** with same credentials
4. ✅ Get 200 response with token

### Scenario 2: Duplicate Email

1. **Sign Up** with `test@example.com`
2. ❌ Get 409 error: "Email already registered"

### Scenario 3: Weak Password

1. **Sign Up** with password `pass`
2. ❌ Get 400 error: "Password must be at least 8 characters long"

### Scenario 4: Password Mismatch

1. **Sign Up** with:
   - password: `TestPass123`
   - confirmPassword: `DifferentPass123`
2. ❌ Get 400 error: "Passwords do not match"

### Scenario 5: Invalid Email

1. **Sign Up** with email `not-an-email`
2. ❌ Get 400 error on client validation (if implemented)

### Scenario 6: Missing Fields

1. **Sign Up** without fullName
2. ❌ Get 400 error: "All fields are required"

---

## Test from Browser Console

Open your app at `http://localhost:3000`, then in browser DevTools console:

```javascript
// Test Sign In
fetch('/api/auth/signin', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'test@example.com',
    password: 'TestPass123'
  })
})
.then(r => r.json())
.then(d => console.log(d))
```

---

## Debugging Tips

### Check Network Tab

1. **Open DevTools** (F12)
2. Go to **Network** tab
3. Make a request through the UI
4. Click the POST request in list
5. View **Request/Response** tabs

### Enable Logging

Add to your API route:

```typescript
console.log('Request:', { email, password })
console.log('User found:', !!user)
console.log('Password valid:', isPasswordValid)
```

Check server logs in terminal.

### Check Request Body

In Network tab → Select request → **Request** tab:

```
POST /api/auth/signin HTTP/1.1
Content-Type: application/json

{"email":"test@example.com","password":"TestPass123"}
```

### Check Response

In Network tab → Select request → **Response** tab:

```json
{
  "success": true,
  "message": "Sign in successful",
  ...
}
```

---

## Checklist

- [ ] Start dev server: `npm run dev`
- [ ] Choose testing method (REST Client recommended)
- [ ] Create test file or setup request
- [ ] Test Sign Up with new email
- [ ] Test Sign In with created account
- [ ] Test error scenarios (wrong password, duplicate email)
- [ ] Check token is returned
- [ ] Verify user data is correct
- [ ] Test from browser console
- [ ] Check Network tab for requests/responses

---

## Troubleshooting

### "Failed to fetch"

- ✓ Check dev server is running: `npm run dev`
- ✓ Check URL is correct: `http://localhost:3000`
- ✓ Check CORS (should be OK for local requests)

### "400 Bad Request"

- ✓ Check all required fields are present
- ✓ Check JSON is valid
- ✓ Check Content-Type header

### "401 Unauthorized"

- ✓ Check email exists in system
- ✓ Check password is correct
- ✓ For test account: `test@example.com` / `TestPass123`

### "409 Conflict"

- ✓ Email already registered
- ✓ Use different email for Sign Up

### "500 Server Error"

- ✓ Check terminal for error logs
- ✓ Check syntax in API route
- ✓ Restart dev server

---

## Next Steps

After successful testing:

1. **Connect to real database** (see DATABASE_SCHEMAS.md)
2. **Implement frontend redirect** after login
3. **Add password reset flow**
4. **Deploy to production**

---

Happy testing! 🧪
