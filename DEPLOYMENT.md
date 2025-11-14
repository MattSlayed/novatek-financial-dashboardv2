# Deployment Guide

Complete guide for deploying the NOVATEK Financial Dashboard to production.

## 🚀 Quick Deploy Options

### Option 1: Vercel (Recommended)

**Easiest deployment for Next.js applications**

1. **Install Vercel CLI**
```bash
npm install -g vercel
```

2. **Login to Vercel**
```bash
vercel login
```

3. **Deploy**
```bash
vercel
```

4. **Deploy to Production**
```bash
vercel --prod
```

**Automatic Deployments:**
- Connect your GitHub repository to Vercel
- Every push to `main` automatically deploys to production
- Pull requests create preview deployments

**Environment Variables:**
Set in Vercel dashboard under Project Settings → Environment Variables

---

### Option 2: Netlify

1. **Install Netlify CLI**
```bash
npm install -g netlify-cli
```

2. **Build the project**
```bash
npm run build
```

3. **Deploy**
```bash
netlify deploy --prod
```

**Netlify Configuration** (`netlify.toml`):
```toml
[build]
  command = "npm run build"
  publish = ".next"

[[plugins]]
  package = "@netlify/plugin-nextjs"
```

---

### Option 3: Docker

**Dockerfile:**
```dockerfile
FROM node:20-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package*.json ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

RUN npm run build

# Production image
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

**Build and Run:**
```bash
docker build -t novatek-dashboard .
docker run -p 3000:3000 novatek-dashboard
```

---

### Option 4: AWS (EC2 / Elastic Beanstalk)

**Using PM2 for Process Management:**

1. **Install PM2**
```bash
npm install -g pm2
```

2. **Create ecosystem.config.js**
```javascript
module.exports = {
  apps: [{
    name: 'novatek-dashboard',
    script: 'npm',
    args: 'start',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    }
  }]
}
```

3. **Build and Start**
```bash
npm run build
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

---

### Option 5: Traditional VPS (DigitalOcean, Linode, etc.)

1. **Set up Nginx as reverse proxy**

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

2. **Install SSL with Let's Encrypt**
```bash
sudo certbot --nginx -d your-domain.com
```

3. **Set up as systemd service**

Create `/etc/systemd/system/novatek-dashboard.service`:
```ini
[Unit]
Description=NOVATEK Financial Dashboard
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/var/www/novatek-dashboard
ExecStart=/usr/bin/npm start
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl enable novatek-dashboard
sudo systemctl start novatek-dashboard
```

---

## 📋 Pre-Deployment Checklist

### Code Quality
- [ ] Run `npm run lint` - No errors
- [ ] Run `npm run build` - Successful build
- [ ] Test in production mode locally (`npm start`)
- [ ] Verify all routes work correctly
- [ ] Test responsive design on mobile/tablet
- [ ] Test dark mode functionality
- [ ] Verify all forms validate correctly
- [ ] Check all charts render properly

### Performance
- [ ] Lighthouse score > 90
- [ ] Bundle size optimized
- [ ] Images optimized
- [ ] Lazy loading implemented where appropriate
- [ ] No console errors in production

### Security
- [ ] Environment variables configured
- [ ] No API keys in code
- [ ] HTTPS enabled
- [ ] Security headers configured
- [ ] Rate limiting (if applicable)

### Database (when integrated)
- [ ] Database migrations run
- [ ] Sample data removed (if not needed)
- [ ] Backup strategy in place
- [ ] Connection pooling configured

### Monitoring
- [ ] Error tracking set up (Sentry, LogRocket, etc.)
- [ ] Analytics configured (Google Analytics, Plausible, etc.)
- [ ] Uptime monitoring (UptimeRobot, Pingdom, etc.)
- [ ] Performance monitoring (Vercel Analytics, etc.)

---

## 🔧 Environment Variables

Create `.env.production` file:

```bash
# Application
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://your-domain.com

# Database (when integrated)
DATABASE_URL=postgresql://user:password@host:5432/database

# Authentication (future)
NEXTAUTH_URL=https://your-domain.com
NEXTAUTH_SECRET=your-secret-key

# AI/API Keys (future)
ANTHROPIC_API_KEY=your-claude-api-key

# Analytics
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

**Important:** Never commit `.env.production` to git!

---

## 🏗️ Build Commands

### Development
```bash
npm run dev
```

### Production Build
```bash
npm run build
npm start
```

### Build Output
```
.next/
  ├── cache/          # Build cache
  ├── server/         # Server-side code
  ├── static/         # Static assets
  └── standalone/     # Standalone server (for Docker)
```

---

## 📊 Performance Optimization

### Image Optimization
Use Next.js Image component:
```tsx
import Image from 'next/image';

<Image
  src="/logo.png"
  alt="NOVATEK"
  width={200}
  height={50}
  priority // For above-the-fold images
/>
```

### Code Splitting
Already handled by Next.js automatically through:
- Page-based code splitting
- Dynamic imports for heavy components

### Caching Strategy
Configure in `next.config.js`:
```javascript
module.exports = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=31536000, immutable',
          },
        ],
      },
    ];
  },
};
```

---

## 🔒 Security Headers

Add to `next.config.js`:

```javascript
module.exports = {
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on'
          },
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=63072000; includeSubDomains; preload'
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN'
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff'
          },
          {
            key: 'X-XSS-Protection',
            value: '1; mode=block'
          },
          {
            key: 'Referrer-Policy',
            value: 'origin-when-cross-origin'
          },
        ],
      },
    ];
  },
};
```

---

## 📈 Monitoring & Analytics

### Error Tracking with Sentry

1. **Install Sentry**
```bash
npm install @sentry/nextjs
```

2. **Configure**
```javascript
// sentry.client.config.js
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
});
```

### Analytics

**Vercel Analytics:**
```bash
npm install @vercel/analytics
```

```tsx
// app/layout.tsx
import { Analytics } from '@vercel/analytics/react';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

---

## 🔄 CI/CD Pipeline

### GitHub Actions

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build

      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          vercel-args: '--prod'
```

---

## 🗄️ Database Migration (Future)

When integrating with a database:

### Prisma Setup
```bash
npm install prisma @prisma/client
npx prisma init
```

### Migration Commands
```bash
# Create migration
npx prisma migrate dev --name init

# Deploy to production
npx prisma migrate deploy

# Generate client
npx prisma generate
```

---

## 🧪 Testing Before Deploy

### Local Production Test
```bash
npm run build
npm start
```

### Lighthouse Test
```bash
npm install -g @lhci/cli
lhci autorun
```

### Load Testing
```bash
npm install -g artillery
artillery quick --count 10 -n 20 http://localhost:3000
```

---

## 📱 Progressive Web App (Optional)

Add PWA capabilities with `next-pwa`:

```bash
npm install next-pwa
```

```javascript
// next.config.js
const withPWA = require('next-pwa')({
  dest: 'public',
  register: true,
  skipWaiting: true,
});

module.exports = withPWA({
  // your next config
});
```

---

## 🚨 Rollback Strategy

### Vercel
- Instant rollback in dashboard
- Use deployment URL to test before promoting

### Docker
```bash
# Tag your images
docker tag novatek-dashboard:latest novatek-dashboard:v1.0.0

# Rollback to previous version
docker run -p 3000:3000 novatek-dashboard:v0.9.0
```

### PM2
```bash
# Reload to rollback
pm2 reload ecosystem.config.js
```

---

## 📞 Post-Deployment

### Verification Steps
1. ✅ Visit the production URL
2. ✅ Test all major features
3. ✅ Check browser console for errors
4. ✅ Verify dark mode works
5. ✅ Test on mobile device
6. ✅ Check analytics are tracking
7. ✅ Verify error tracking is working

### Monitoring
- Set up uptime monitoring alerts
- Configure error notification webhooks
- Monitor server resources (CPU, RAM, disk)
- Track application performance metrics

---

## 🆘 Troubleshooting

### Build Failures
```bash
# Clear cache and rebuild
rm -rf .next
npm run build
```

### Port Already in Use
```bash
# Find process using port 3000
lsof -i :3000

# Kill the process
kill -9 <PID>
```

### Memory Issues
```bash
# Increase Node.js memory limit
NODE_OPTIONS="--max-old-space-size=4096" npm run build
```

---

## 📚 Additional Resources

- [Next.js Deployment Docs](https://nextjs.org/docs/deployment)
- [Vercel Documentation](https://vercel.com/docs)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Nginx Configuration](https://nginx.org/en/docs/)

---

## 🎯 Success Criteria

Your deployment is successful when:

- ✅ Application loads without errors
- ✅ All routes are accessible
- ✅ Dark mode persists across sessions
- ✅ Charts and visualizations render correctly
- ✅ Forms submit and validate properly
- ✅ Mobile experience is smooth
- ✅ Performance metrics meet targets
- ✅ SSL certificate is valid
- ✅ Monitoring is active

---

**Deployment Status:** Ready for Production ✅
**Last Updated:** January 14, 2025
**Version:** 1.0.0
