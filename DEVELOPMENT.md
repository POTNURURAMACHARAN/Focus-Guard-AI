# Development Guide - Tips & Tricks

## 🎯 This guide helps you make the most of the FocusGuard AI auth page!

---

## 📖 File-by-File Guide

### `src/components/AuthPage.tsx` - The Brain
**What it does:**
- Manages all form state (email, password, etc.)
- Handles validation logic
- Manages toast notifications
- Orchestrates mode switching (sign in/up)
- Coordinates all child components

**Key functions:**
```typescript
handleChange()           // Updates form fields
handleBlur()            // Validates field on blur
validateField()         // Validates single field
validateForm()          // Validates entire form
handleSubmit()          // Processes form submission
toggleMode()            // Switches between modes
addToast()              // Adds notification
removeToast()           // Removes notification
```

**To extend:** Add new fields here first, then update validation

---

### `src/components/TextInput.tsx` - The Input Master
**What it does:**
- Renders input fields with icons
- Shows/hides validation errors
- Displays success indicators
- Handles password visibility toggle
- Manages focus states

**Key props:**
- `label` - Field label text
- `error` - Error message to display
- `success` - Show success checkmark?
- `showPasswordToggle` - Show eye icon?
- `icon` - Icon to display left of field

**To customize:** Modify Tailwind classes for styling

---

### `src/components/Button.tsx` - The Clicker
**What it does:**
- Renders reusable buttons
- Handles loading states with spinner
- Supports multiple variants
- Animates on hover/tap
- Manages disabled state

**Variants:**
- `primary` - Main CTA (gradient background)
- `secondary` - Alternative (glass effect)
- `outline` - Bordered style
- `social` - For OAuth buttons

**To customize:** Add new variants to `variantClasses` object

---

### `src/components/PasswordStrengthMeter.tsx` - The Strength Judge
**What it does:**
- Calculates password strength (0-4 scale)
- Shows visual bars indicating strength
- Displays strength label (Weak→Strong)
- Only appears when password entered

**Strength calculation:**
```
0: No password
1: 8+ characters
2: 12+ characters
3: Mixed case + numbers
4: Special characters
```

**To modify:** Update `calculateStrength()` function

---

### `src/components/SocialAuthButtons.tsx` - The Social Butterfly
**What it does:**
- Renders Google button (primary)
- Renders GitHub + Apple buttons (secondary)
- Handles social auth button clicks
- Shows "or continue with email" divider
- Uses stagger animation

**To add new provider:**
```typescript
<motion.button
  onClick={() => handleSocialAuth('provider')}
  // button styling
>
  {icon} Provider Name
</motion.button>
```

**To implement:** Replace `console.log` with actual OAuth flow

---

### `src/components/Toast.tsx` - The Messenger
**What it does:**
- Displays notifications to users
- Auto-dismisses after timeout
- Supports 4 types (success, error, warning, info)
- Stacks multiple notifications
- Each has close button

**Usage:**
```typescript
addToast('Message here', 'success')  // Success (green)
addToast('Message here', 'error')    // Error (red)
addToast('Message here', 'warning')  // Warning (yellow)
addToast('Message here', 'info')     // Info (blue)
```

**To customize:** Modify `colorMap` object for colors

---

### `src/lib/validation.ts` - The Rule Maker
**What it does:**
- Validates email format
- Validates password strength
- Validates password confirmation
- Validates full name
- Validates username

**Return type:**
```typescript
{
  isValid: boolean
  error?: string  // Only if invalid
}
```

**To modify:** Update validation functions with new rules

---

### `src/app/globals.css` - The Styler
**What it does:**
- Global styles applied to all pages
- Glassmorphism effect classes
- Animation keyframes
- Scrollbar styling
- Focus states

**Custom classes:**
- `.glass` - Light glassmorphism
- `.glass-heavy` - Strong glassmorphism
- `.blob` - Animation for shapes
- `.animate-fade-in` - Fade animation
- `.animate-slide-up` - Slide up animation

---

### `tailwind.config.ts` - The Theme Master
**What it does:**
- Defines color palette
- Sets up custom animations
- Extends Tailwind utilities
- Configures responsive breakpoints

**To customize:**
1. Change colors in `colors` object
2. Modify animations in `keyframes`
3. Add utilities in `extend` section

---

## 🔧 Common Tasks

### Add a New Field to Form

**Step 1:** Add to form state in `AuthPage.tsx`
```typescript
const [formData, setFormData] = useState({
  email: '',
  phone: '',  // NEW
})
```

**Step 2:** Add validation function in `lib/validation.ts`
```typescript
export const validatePhone = (phone: string): ValidationResult => {
  if (!phone) return { isValid: false, error: 'Phone required' }
  if (!/^\d{10}$/.test(phone)) {
    return { isValid: false, error: 'Invalid phone number' }
  }
  return { isValid: true }
}
```

**Step 3:** Add to form JSX
```typescript
<TextInput
  label="Phone Number"
  name="phone"
  placeholder="5551234567"
  value={formData.phone}
  onChange={handleChange}
  onBlur={handleBlur}
  error={touched.phone ? formErrors.phone : ''}
/>
```

**Step 4:** Add validation call in `validateForm()`
```typescript
const phoneValidation = validatePhone(formData.phone)
if (!phoneValidation.isValid) {
  errors.phone = phoneValidation.error
  isValid = false
}
```

---

### Change Color Scheme

**Quick way:**
```typescript
// tailwind.config.ts
colors: {
  indigo: '#YOUR_NEW_COLOR',
  violet: '#YOUR_SECONDARY_COLOR',
}
```

**Comprehensive way:**
1. Update colors in `tailwind.config.ts`
2. Update background gradient in `src/app/globals.css`
3. Update orb colors in `AnimatedBackground.tsx`
4. Test all states (hover, focus, disabled)

---

### Speed Up/Slow Down Animations

**Page entrance:**
```typescript
// AuthPage.tsx, line ~450
transition={{ duration: 0.5 }}  // Change 0.5 to your value
```

**Background orbs:**
```typescript
// AnimatedBackground.tsx
transition={{ duration: 20 }}  // Change 20 to your value
```

**Stagger animations:**
```typescript
transition={{ staggerChildren: 0.1 }}  // Change 0.1 to your value
```

**Button animations:**
```typescript
// Button.tsx
whileHover={{ scale: 1.02 }}  // Change 1.02 to your value
```

---

### Add Custom Validation

**Example: Username must start with letter**
```typescript
export const validateUsername = (username: string): ValidationResult => {
  if (!username) {
    return { isValid: false, error: 'Username required' }
  }
  if (!/^[a-zA-Z]/.test(username)) {
    return { isValid: false, error: 'Username must start with a letter' }
  }
  return { isValid: true }
}
```

---

### Modify Password Requirements

```typescript
// lib/validation.ts
export const validatePassword = (password: string): ValidationResult => {
  if (!password) {
    return { isValid: false, error: 'Password required' }
  }
  if (password.length < 12) {  // Change from 8
    return { isValid: false, error: 'Password must be 12+ characters' }
  }
  // Add more requirements...
}
```

---

## 🐛 Debugging Tips

### Check State Values
```typescript
// Add console.log in AuthPage.tsx
console.log('Form data:', formData)
console.log('Form errors:', formErrors)
console.log('Touched fields:', touched)
```

### Debug Validation
```typescript
// In AuthPage.tsx handleSubmit()
console.log('Validation result:', validateForm())
```

### Check Component Props
```typescript
// Any component
console.log('Props:', { label, placeholder, error })
```

### React DevTools
- Install React DevTools extension
- Inspect component props and state
- Check if re-renders are happening
- Profile performance

### NextJS DevTools
- Built into dev server
- Hover over elements to see components
- Check compiled code in browser

---

## ⚡ Performance Tips

### Reduce Animation Complexity
```typescript
// Simpler is faster
whileHover={{ scale: 1.01 }}  // vs 1.05
transition={{ duration: 0.2 }}  // vs 0.5
```

### Memoize Expensive Functions
```typescript
const handleChange = useCallback((e) => {
  // Your code
}, [dependencies])
```

### Lazy Load Components
```typescript
import dynamic from 'next/dynamic'

const AuthPage = dynamic(() => import('@/components/AuthPage'), {
  loading: () => <div>Loading...</div>,
})
```

---

## 🎯 Best Practices

### 1. Always Validate Input
```typescript
// ✅ Good
const validation = validateEmail(email)
if (!validation.isValid) handleError(validation.error)

// ❌ Bad
if (email.includes('@')) sendData()
```

### 2. Use Component Props for Flexibility
```typescript
// ✅ Good - Reusable
<TextInput label="Email" error={error} />

// ❌ Bad - Hard-coded
const EmailInput = () => <input />
```

### 3. Handle Loading States
```typescript
// ✅ Good
<Button isLoading={isLoading} disabled={isLoading}>
  Submit
</Button>

// ❌ Bad
<Button disabled={false}>Submit</Button>
```

### 4. Clear Errors on Change
```typescript
// ✅ Good
if (touched[name]) {
  validateField(name, value)
}

// ❌ Bad - Always validate even when untouched
validateField(name, value)
```

### 5. Use TypeScript for Safety
```typescript
// ✅ Good - Type safe
interface FormData {
  email: string
  password: string
}
const [formData, setFormData] = useState<FormData>({...})

// ❌ Bad - Any type
const [formData, setFormData] = useState<any>({...})
```

---

## 🚀 Optimization Checklist

- [ ] Minimize re-renders with useCallback
- [ ] Use proper TypeScript types
- [ ] Lazy load heavy components
- [ ] Optimize animations for mobile
- [ ] Test on slow network
- [ ] Check bundle size with `npm run build`
- [ ] Monitor Core Web Vitals
- [ ] Use React DevTools Profiler

---

## 📚 Useful Resources for This Project

| Resource | Use Case |
|----------|----------|
| Next.js Docs | Framework questions |
| React Docs | Component logic |
| Tailwind CSS Docs | Styling questions |
| Framer Motion Docs | Animation questions |
| MDN Web Docs | HTML/CSS/JS reference |
| TypeScript Handbook | Type system questions |

---

## 💡 Pro Tips

**Tip 1: Quick Style Testing**
- Use Tailwind's arbitrary values: `className="w-[723px]"`
- No need to restart dev server for CSS changes

**Tip 2: Component Reusability**
- Create props for everything that might change
- Export components from `index.ts` for clean imports

**Tip 3: Error Handling**
- Always show user-friendly error messages
- Log technical errors to console for debugging

**Tip 4: Mobile First**
- Test on real mobile devices, not just browser emulation
- Check touch interactions and focus states

**Tip 5: Accessibility**
- Use keyboard Tab to test navigation
- Use screen reader (NVDA, JAWS) to test announcements

---

## 🔄 Git Workflow

```bash
# Create feature branch
git checkout -b feature/my-feature

# Make changes
git add .
git commit -m "feat: add my feature"

# Push and create PR
git push origin feature/my-feature
```

---

## 📝 Code Comments Best Practices

```typescript
// ✅ Good
// Validates email and returns result
const validation = validateEmail(email)

// ❌ Bad
// Fix validation issue

// ✅ Good
// TODO: Implement actual OAuth flow
// Currently just logs to console
handleSocialAuth(provider)

// ❌ Bad
// fix this later
```

---

## 🎓 Learning Paths

**If you're new to React:**
1. Learn React hooks (useState, useCallback, useEffect)
2. Learn component composition
3. Learn lifting state up
4. Learn Context API

**If you're new to Tailwind:**
1. Learn utility-first CSS approach
2. Learn responsive classes (sm:, md:, lg:)
3. Learn hover/focus modifiers
4. Learn custom theme configuration

**If you're new to Framer Motion:**
1. Learn basic motion components
2. Learn variants and controls
3. Learn AnimatePresence for exit animations
4. Learn layout animations

---

## 🤝 Contributing

When making changes:
1. Keep components small and focused
2. Add TypeScript types for all props
3. Write clear, descriptive error messages
4. Test on multiple screen sizes
5. Check accessibility with keyboard
6. Update documentation if needed

---

Happy developing! 🎉

Need more help? Check the comments in the source code files - they have detailed explanations!
