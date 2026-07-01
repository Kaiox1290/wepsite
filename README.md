# Blocks Beyond the Stars — Website

موقع رسمي للعبة Blocks Beyond the Stars مع نظام تسجيل حسابات مشفر بالكامل.

## ميزات الموقع
- Landing page احترافي مع starfield، animations، screenshots gallery
- تسجيل حسابات (Register) + تسجيل دخول (Login) مشفر بـ bcrypt (12 rounds)
- JWT sessions في httpOnly cookies (لا يصل إليها JavaScript)
- Dashboard للمستخدم بعد الدخول
- حماية من: rate limiting، XSS (helmet)، SQL injection (prepared statements)، CSRF (sameSite cookies)
- Responsive — يعمل على موبايل وكمبيوتر

## المتطلبات
- Node.js 18 أو أحدث

## التشغيل

### 1) ثبّت الاعتمادات
```bash
cd bbts-website
npm install
```

### 2) اعمل ملف .env
```bash
cp .env.example .env
```
افتح `.env` وغيّر `JWT_SECRET` لقيمة عشوائية طويلة. مثلاً:
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```
حط الناتج كـ JWT_SECRET.

### 3) شغّل
```bash
npm start
```
الموقع هيكون على `http://localhost:3000`

### للتطوير (auto-restart):
```bash
npm run dev
```

## هيكل الملفات
```
bbts-website/
├── server.js          ← Main Express server
├── middleware/
│   └── db.js          ← SQLite database + JWT middleware
├── routes/
│   ├── auth.js        ← /auth/register, /auth/login, /auth/logout
│   └── api.js         ← /api/me (protected)
├── public/
│   ├── index.html     ← Landing page
│   ├── login.html     ← Login page
│   ├── register.html  ← Register page
│   └── dashboard.html ← User dashboard (requires login)
├── data/              ← SQLite database يُنشأ تلقائياً هنا
├── .env.example       ← Template لملف البيئة
└── package.json
```

## الأمان المُطبَّق
| الثغرة | الحماية |
|--------|---------|
| كلمات المرور | bcrypt salt rounds=12 |
| SQL Injection | Prepared statements فقط |
| XSS | helmet CSP headers |
| Session hijacking | httpOnly + secure + sameSite cookies |
| Brute force | Rate limiting: 10 محاولات/15 دقيقة على auth routes |
| Timing attacks | bcrypt.compare يشتغل حتى لو المستخدم مش موجود |
| Oversized payloads | 10kb limit على JSON body |

## على السيرفر (production)
1. غيّر `NODE_ENV=production` في `.env` — هيفعّل `secure` على الـ cookies.
2. استخدم Nginx أو Caddy كـ reverse proxy.
3. شغّل مع PM2: `pm2 start server.js --name bbts-website`.
