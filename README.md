# FocusGuard AI - Modern Authentication Page

A stunning, modern login and registration page built with Next.js, React, Tailwind CSS, and Framer Motion.

## Features

✨ **Modern Design**
- Glassmorphism & Neumorphism styling
- Animated gradient backgrounds with floating shapes
- Smooth, fluid animations and transitions
- Dark mode with indigo/violet accent colors

🔐 **Authentication**
- Seamless toggle between Sign In and Sign Up modes
- Full form validation with real-time feedback
- Password strength meter
- Show/hide password toggle
- Remember Me checkbox & Forgot Password link

🎨 **User Experience**
- Responsive design (mobile, tablet, desktop)
- Accessible contrast ratios (WCAG AAA)
- Full keyboard navigation support
- Toast notifications for user feedback
- Micro-interactions and visual feedback

👥 **Social Authentication**
- Google OAuth button with official branding
- GitHub & Apple secondary buttons
- "Continue with email" divider

📱 **Accessibility**
- Semantic HTML
- ARIA labels and roles
- Keyboard navigation
- Focus states
- Screen reader friendly

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **UI Library**: React 18
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Language**: TypeScript

## Getting Started

### Prerequisites
- Node.js 18+ and npm

### Installation

1. Clone the repository (or extract the project)
2. Install dependencies:

```bash
npm install
```

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

### Building

Build for production:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

## Project Structure

```
src/
├── app/
│   ├── layout.tsx           # Root layout
│   ├── page.tsx             # Home page
│   └── globals.css          # Global styles
├── components/
│   ├── AuthPage.tsx         # Main auth component
│   ├── TextInput.tsx        # Reusable input field
│   ├── Button.tsx           # Reusable button
│   ├── PasswordStrengthMeter.tsx
│   ├── SocialAuthButtons.tsx
│   ├── Toast.tsx            # Notification system
│   ├── AnimatedBackground.tsx
│   └── index.ts             # Component exports
└── lib/
    └── validation.ts        # Form validation utilities
```

## Key Components

### AuthPage
Main authentication component with:
- Mode toggle (Sign In / Sign Up)
- Form state management
- Validation logic
- Toast notifications

### TextInput
Reusable input field with:
- Custom styling
- Icon support
- Error/success states
- Password visibility toggle
- Helper text
- Real-time validation

### Button
Reusable button with:
- Multiple variants (primary, secondary, outline, social)
- Loading states
- Icon support
- Hover/tap animations

### PasswordStrengthMeter
Real-time password strength indicator with:
- Visual progress bars
- Strength labels
- Animated transitions

### SocialAuthButtons
Social authentication with:
- Google button (official branding)
- GitHub & Apple secondary buttons
- Responsive layout
- Divider text

### Toast Notifications
User feedback system with:
- Success, error, warning, info types
- Auto-dismiss
- Close button
- Accessible design

## Customization

### Theme Colors
Edit `tailwind.config.ts` to customize colors:

```typescript
colors: {
  dark: '#0f0f1e',
  slate: '#1a1a2e',
  indigo: '#6366f1',
  violet: '#8b5cf6',
}
```

### Animations
Modify animation durations and easing in:
- `src/app/globals.css` - Global animations
- Component files - Component-specific animations
- `tailwind.config.ts` - Tailwind animation definitions

### Form Fields
Add or remove fields by editing `src/components/AuthPage.tsx` and `src/lib/validation.ts`

## Validation

Built-in validation for:
- Email format
- Password strength (8+ chars, uppercase, lowercase, numbers)
- Password confirmation
- Full name
- Username format

## Accessibility Features

- ✅ WCAG AAA compliant contrast ratios
- ✅ Full keyboard navigation
- ✅ Screen reader friendly
- ✅ ARIA labels and descriptions
- ✅ Focus indicators
- ✅ Semantic HTML
- ✅ Mobile responsive
- ✅ Touch-friendly targets

## API Integration

To integrate with a real backend:

1. Update the form submission in `src/components/AuthPage.tsx`:

```typescript
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault()
  
  if (!validateForm()) {
    addToast('Please fix the errors in the form', 'error')
    return
  }

  setIsLoading(true)

  try {
    const response = await fetch('/api/auth/signin', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(formData),
    })

    const data = await response.json()

    if (response.ok) {
      addToast('Sign in successful!', 'success')
      // Handle successful authentication
    } else {
      addToast(data.message || 'An error occurred', 'error')
    }
  } catch (error) {
    addToast('An error occurred. Please try again.', 'error')
  } finally {
    setIsLoading(false)
  }
}
```

2. Implement OAuth flows for social authentication

## Backend (FastAPI) - Running locally

This project includes a minimal FastAPI backend (backend/) that implements registration, login (JWT), and a protected dashboard endpoint returning focus sessions and device usage. The backend defaults to SQLite for local development and can be pointed to PostgreSQL in production.

Quick local run (SQLite - development):

1. Install Python dependencies (from project root):

```bash
python -m pip install -r backend/requirements.txt
```

2. Start the backend:

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

3. Health check:

```bash
curl http://127.0.0.1:8000/healthz
# -> {"status":"ok"}
```

4. Test endpoints (example using curl):

```bash
# Register
curl -X POST http://127.0.0.1:8000/register -H "Content-Type: application/json" \
  -d '{"fullName":"Test User","email":"test@example.com","password":"TestPass123","confirmPassword":"TestPass123"}'

# Login
curl -X POST http://127.0.0.1:8000/login -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"TestPass123"}'

# Dashboard (replace <TOKEN> with the returned JWT)
curl -H "Authorization: Bearer <TOKEN>" http://127.0.0.1:8000/dashboard
```

Switching to PostgreSQL (optional):

- To use PostgreSQL set `DATABASE_URL` in `backend/.env` to a postgres URL, e.g.:

```text
DATABASE_URL=postgresql://username:password@localhost:5432/fgaidb
```

- Restart the backend and it will create the tables in the target database. For production use migrations (Alembic) are recommended.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Support

For issues or questions, please create an issue or contact the development team.

---

Built with ❤️ for FocusGuard AI
