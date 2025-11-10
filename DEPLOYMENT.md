# Deployment Guide

## Vercel Deployment

### Prerequisites
- GitHub account with the repository pushed
- Vercel account (sign up at https://vercel.com)

### Deployment Steps

1. **Connect Repository to Vercel:**
   - Go to https://vercel.com/new
   - Import your GitHub repository: `HamadAlharbi1/template-finder`
   - Vercel will auto-detect it's a Next.js project

2. **Configure Project:**
   - **Framework Preset:** Next.js (auto-detected)
   - **Root Directory:** `template-finder` (if deploying from monorepo) or leave blank if deploying the root
   - **Build Command:** `npm run build` (default)
   - **Output Directory:** `.next` (default)
   - **Install Command:** `npm install` (default)

3. **Environment Variables:**
   - No environment variables are currently required
   - Add any if needed in the Vercel dashboard

4. **Deploy:**
   - Click "Deploy"
   - Vercel will build and deploy your application
   - You'll get a URL like `https://template-finder.vercel.app`

### Important Notes

⚠️ **API Route Limitation:**
- The POST endpoint (`/api/templates`) that creates new templates **will not work** on Vercel's serverless functions
- Vercel uses a read-only filesystem, so file writing operations will fail
- The GET endpoint (`/api/templates`) works fine for reading existing templates
- To enable template creation, you'll need to use a database (e.g., Vercel Postgres, MongoDB, or similar) instead of file system

### Automatic Deployments
- Every push to the `main` branch will automatically trigger a new deployment
- Pull requests will get preview deployments

### Manual Deployment
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd template-finder
vercel

# For production
vercel --prod
```

## Local Development

```bash
cd template-finder
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Build Verification

```bash
npm run build
npm start
```

The build should complete successfully before deploying.

