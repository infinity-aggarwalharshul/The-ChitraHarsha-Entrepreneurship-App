# Deployment Guide

This guide covers deployment options for The ChitraHarsha Vigyan platform.

## 🚀 Quick Deployment

### Static Hosting (Recommended)
Since this is a client-side application, it can be deployed on any static hosting service.

#### Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

#### Netlify
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod --dir .
```

#### GitHub Pages
1. Push code to GitHub repository
2. Go to Settings > Pages
3. Select source branch (main)
4. Site will be available at `https://username.github.io/repository-name`

## 🌐 Production Deployment

### Prerequisites
- Domain name (optional)
- SSL certificate (automatic with most providers)
- CDN configuration (recommended)

### Environment Setup

#### 1. Environment Variables
Create `.env.production`:
```env
NODE_ENV=production
API_BASE_URL=https://api.vpkventures.com
MEGHRAJ_CLOUD_KEY=your_production_key
ANALYTICS_ID=your_analytics_id
```

#### 2. Build Configuration
```json
{
  "scripts": {
    "build": "echo 'Static build ready'",
    "deploy": "npm run build && vercel --prod"
  }
}
```

### Performance Optimization

#### 1. Asset Optimization
- Minify CSS and JavaScript
- Optimize images (WebP format)
- Enable gzip compression
- Configure caching headers

#### 2. CDN Configuration
```javascript
// Recommended CDN settings
{
  "cache-control": "public, max-age=31536000",
  "content-encoding": "gzip",
  "content-type": "text/html; charset=utf-8"
}
```

## 🔒 Security Configuration

### HTTPS Setup
```nginx
# Nginx configuration
server {
    listen 443 ssl http2;
    server_name vpkventures.com;
    
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    
    location / {
        root /var/www/chitraharsha-vigyan;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
```

### Security Headers
```nginx
# Security headers
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;
```

## 🐳 Docker Deployment

### Dockerfile
```dockerfile
FROM nginx:alpine

# Copy application files
COPY . /usr/share/nginx/html

# Copy nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Expose port
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

### Docker Compose
```yaml
version: '3.8'
services:
  chitraharsha-vigyan:
    build: .
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./ssl:/etc/nginx/ssl
    environment:
      - NODE_ENV=production
```

### Build and Run
```bash
# Build image
docker build -t chitraharsha-vigyan .

# Run container
docker run -d -p 80:80 --name cv-app chitraharsha-vigyan
```

## ☁️ Cloud Deployment

### AWS S3 + CloudFront
```bash
# Install AWS CLI
aws configure

# Create S3 bucket
aws s3 mb s3://chitraharsha-vigyan-prod

# Upload files
aws s3 sync . s3://chitraharsha-vigyan-prod --delete

# Configure CloudFront distribution
aws cloudfront create-distribution --distribution-config file://cloudfront-config.json
```

### Google Cloud Platform
```bash
# Install gcloud CLI
gcloud init

# Create bucket
gsutil mb gs://chitraharsha-vigyan-prod

# Upload files
gsutil -m rsync -r -d . gs://chitraharsha-vigyan-prod

# Configure load balancer
gcloud compute url-maps create cv-map --default-backend-bucket=chitraharsha-vigyan-prod
```

### Azure Static Web Apps
```bash
# Install Azure CLI
az login

# Create resource group
az group create --name cv-resources --location eastus

# Deploy static web app
az staticwebapp create \
  --name chitraharsha-vigyan \
  --resource-group cv-resources \
  --source https://github.com/vpk-ventures/chitraharsha-vigyan \
  --location eastus \
  --branch main
```

## 📊 Monitoring & Analytics

### Performance Monitoring
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Error Tracking
```javascript
// Sentry integration
import * as Sentry from "@sentry/browser";

Sentry.init({
  dsn: "YOUR_SENTRY_DSN",
  environment: "production"
});
```

### Uptime Monitoring
- UptimeRobot
- Pingdom
- StatusCake
- AWS CloudWatch

## 🔄 CI/CD Pipeline

### GitHub Actions
```yaml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    
    - name: Deploy to Vercel
      uses: amondnet/vercel-action@v20
      with:
        vercel-token: ${{ secrets.VERCEL_TOKEN }}
        vercel-org-id: ${{ secrets.ORG_ID }}
        vercel-project-id: ${{ secrets.PROJECT_ID }}
        vercel-args: '--prod'
```

### GitLab CI
```yaml
stages:
  - deploy

deploy_production:
  stage: deploy
  script:
    - npm install -g vercel
    - vercel --token $VERCEL_TOKEN --prod
  only:
    - main
```

## 🌍 Multi-Region Deployment

### Global CDN Setup
```javascript
// CloudFlare configuration
{
  "always_use_https": true,
  "automatic_https_rewrites": true,
  "browser_cache_ttl": 31536000,
  "cache_level": "aggressive",
  "development_mode": false,
  "minify": {
    "css": true,
    "html": true,
    "js": true
  }
}
```

### Load Balancing
```nginx
upstream backend {
    server us-east.vpkventures.com;
    server eu-west.vpkventures.com;
    server asia-south.vpkventures.com;
}

server {
    location / {
        proxy_pass http://backend;
    }
}
```

## 📋 Deployment Checklist

### Pre-Deployment
- [ ] Code review completed
- [ ] Tests passing
- [ ] Security scan completed
- [ ] Performance audit passed
- [ ] Accessibility check done
- [ ] Browser compatibility verified

### Deployment
- [ ] Environment variables configured
- [ ] SSL certificate installed
- [ ] CDN configured
- [ ] Monitoring setup
- [ ] Backup strategy implemented
- [ ] Rollback plan prepared

### Post-Deployment
- [ ] Smoke tests passed
- [ ] Performance metrics normal
- [ ] Error rates acceptable
- [ ] User feedback collected
- [ ] Documentation updated
- [ ] Team notified

## 🆘 Troubleshooting

### Common Issues
1. **404 Errors**: Configure server for SPA routing
2. **CORS Issues**: Update API endpoints
3. **SSL Problems**: Verify certificate chain
4. **Performance**: Enable compression and caching
5. **Mobile Issues**: Test responsive design

### Support Contacts
- **DevOps Team**: devops@vpkventures.com
- **Security Team**: security@vpkventures.com
- **Emergency**: +91-XXXX-XXXXXX

---

**Made in India 🇮🇳 for Global Commercial Use**