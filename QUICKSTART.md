# Quick Start Guide

## ⚡ Get Up and Running in 5 Minutes

### 1. **Install Dependencies**
```bash
npm install
```

### 2. **Run Development Server**
```bash
npm run dev
```

### 3. **Open in Browser**
Navigate to: **http://localhost:3000**

---

## 🎯 What You Can Do

### Try the Authentication Page
- ✅ Click "Sign up" link to toggle between modes
- ✅ Enter form data and see real-time validation
- ✅ Watch the password strength meter update
- ✅ Click the eye icon to toggle password visibility
- ✅ See green checkmarks for valid fields
- ✅ See error messages for invalid fields
- ✅ Click social buttons (currently show console logs)

### Test Interactions
- ✅ Hover over buttons to see scale animations
- ✅ Click to see tap animations
- ✅ Try keyboard Tab navigation
- ✅ Watch smooth mode transitions
- ✅ See animated background orbs
- ✅ Submit form to see toast notifications

---

## 📝 Valid Test Credentials

### For Testing Sign Up:
- **Name:** John Doe
- **Email:** john@example.com
- **Password:** MyPass123!
- **Confirm:** MyPass123!

### For Testing Sign In:
- **Email:** john@example.com
- **Password:** MyPass123

---

## 🔧 Common Customizations

### Change Primary Color
Edit `tailwind.config.ts`:
```typescript
indigo: '#YOUR_COLOR_CODE'
```

### Add More Social Buttons
Edit `src/components/SocialAuthButtons.tsx`:
```typescript
<motion.button onClick={() => handleSocialAuth('provider')}>
  {/* Button code */}
</motion.button>
```

### Disable Password Strength Meter
In `src/components/AuthPage.tsx`, remove or comment out:
```typescript
{mode === 'signup' && (
  <PasswordStrengthMeter password={formData.password} />
)}
```

### Change Animation Speed
In `src/components/AnimatedBackground.tsx`:
```typescript
transition={{ duration: 20 }} // Change to 10 for faster
```

---

## 📚 Project Files Overview

| File | Purpose |
|------|---------|
| `package.json` | Dependencies & scripts |
| `tailwind.config.ts` | Tailwind theme & utilities |
| `tsconfig.json` | TypeScript configuration |
| `next.config.mjs` | Next.js configuration |
| `src/app/layout.tsx` | Root layout |
| `src/app/page.tsx` | Home page |
| `src/app/globals.css` | Global styles & animations |
| `src/components/AuthPage.tsx` | Main auth component |
| `src/components/TextInput.tsx` | Reusable input |
| `src/components/Button.tsx` | Reusable button |
| `src/lib/validation.ts` | Form validation |

---

## 🚀 Next Steps

1. **Integrate with Backend**
   - See `FEATURES.md` → Integration Guide
   - Update API endpoints in `AuthPage.tsx`

2. **Connect Social Auth**
   - Get OAuth credentials from providers
   - Implement OAuth flow in `SocialAuthButtons.tsx`

3. **Customize Branding**
   - Update colors in `tailwind.config.ts`
   - Add your logo
   - Customize text and messaging

4. **Deploy**
   - Build: `npm run build`
   - Deploy to Vercel, Netlify, or your server

---

## ❓ Troubleshooting

### Port 3000 Already in Use
```bash
npm run dev -- -p 3001
```

### Module Not Found Errors
```bash
rm -rf node_modules package-lock.json
npm install
```

### Tailwind Not Working
```bash
# Rebuild
npm run dev
```

### TypeScript Errors
Make sure your editor is using the workspace's TypeScript version.

---

## 📞 Support

For issues or questions:
1. Check `README.md` for detailed documentation
2. Review `FEATURES.md` for feature details
3. Check comments in source code
4. Check component prop interfaces

---

Happy coding! 🎉
