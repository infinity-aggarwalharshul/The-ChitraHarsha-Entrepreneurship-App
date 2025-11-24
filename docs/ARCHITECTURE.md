# System Architecture

This document outlines the technical architecture of The ChitraHarsha Vigyan platform.

## 🏗️ Overview

The ChitraHarsha Vigyan is designed as a modern, scalable, and secure platform for AI-powered problem solving and entrepreneurship. The architecture follows microservices principles with a focus on performance, security, and user experience.

## 🎯 Architecture Principles

### 1. **Scalability First**
- Horizontal scaling capabilities
- Load balancing and auto-scaling
- CDN integration for global reach
- Microservices architecture

### 2. **Security by Design**
- Zero-trust security model
- End-to-end encryption
- GDPR and DPDP Act 2023 compliance
- Regular security audits

### 3. **Performance Optimized**
- Sub-second response times
- Progressive loading
- Efficient caching strategies
- Mobile-first approach

### 4. **Developer Experience**
- Clean, maintainable code
- Comprehensive documentation
- Automated testing
- CI/CD pipelines

## 🌐 High-Level Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Client    │    │  Mobile App     │    │  Desktop App    │
│   (React/Vue)   │    │  (React Native) │    │   (Electron)    │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │      Load Balancer        │
                    │     (Nginx/CloudFlare)    │
                    └─────────────┬─────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │      API Gateway          │
                    │   (Kong/AWS API Gateway)  │
                    └─────────────┬─────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                       │                        │
┌───────┴────────┐    ┌─────────┴────────┐    ┌─────────┴────────┐
│ Auth Service   │    │ Ideology Engine  │    │  3D Lab Service  │
│ (Node.js/JWT)  │    │ (Python/AI/ML)   │    │ (Node.js/Three)  │
└───────┬────────┘    └─────────┬────────┘    └─────────┬────────┘
        │                       │                        │
        └───────────────────────┼────────────────────────┘
                               │
                    ┌──────────┴──────────┐
                    │    Database Layer   │
                    │ (PostgreSQL/Redis)  │
                    └─────────────────────┘
```

## 🔧 Technology Stack

### Frontend Layer
```javascript
// Current Implementation (v9.0)
{
  "framework": "Vanilla JavaScript",
  "styling": "Tailwind CSS + Custom CSS",
  "3d_graphics": "Three.js",
  "icons": "Font Awesome 6.4.0",
  "fonts": "Google Fonts (Rajdhani, Orbitron)",
  "build_tool": "None (Static)",
  "bundler": "None (CDN-based)"
}

// Future Implementation (v10.0+)
{
  "framework": "React 18+ / Vue 3+",
  "state_management": "Redux Toolkit / Pinia",
  "styling": "Tailwind CSS + Styled Components",
  "testing": "Jest + React Testing Library",
  "build_tool": "Vite / Webpack 5",
  "bundler": "ESBuild / SWC"
}
```

### Backend Services
```python
# Microservices Stack
{
  "api_gateway": "Kong / AWS API Gateway",
  "auth_service": "Node.js + Express + JWT",
  "ideology_engine": "Python + FastAPI + TensorFlow",
  "3d_lab_service": "Node.js + Express + Three.js",
  "payment_service": "Node.js + Stripe/Razorpay",
  "notification_service": "Node.js + Socket.io",
  "file_service": "Go + MinIO/AWS S3"
}
```

### Database Layer
```sql
-- Primary Database: PostgreSQL 14+
{
  "users": "User profiles and authentication",
  "problems": "Problem statements and solutions",
  "models_3d": "3D model metadata",
  "payments": "Transaction records",
  "analytics": "Usage statistics"
}

-- Cache Layer: Redis 7+
{
  "sessions": "User sessions and JWT tokens",
  "api_cache": "API response caching",
  "rate_limiting": "Request rate limiting",
  "real_time": "WebSocket connections"
}
```

## 🏛️ Detailed Architecture

### 1. Frontend Architecture

#### Component Structure
```
src/
├── components/           # Reusable UI components
│   ├── common/          # Generic components
│   ├── forms/           # Form components
│   ├── navigation/      # Navigation components
│   └── 3d/             # 3D-specific components
├── pages/              # Page components
│   ├── Home/
│   ├── Register/
│   ├── Ideology/
│   └── Lab3D/
├── services/           # API and business logic
│   ├── api.js          # API client
│   ├── auth.js         # Authentication
│   └── storage.js      # Local storage
├── utils/              # Utility functions
├── styles/             # Global styles
└── assets/             # Static assets
```

#### State Management
```javascript
// Current: Local State + LocalStorage
const APP_STATE = {
  user: null,
  view: 'home',
  regStep: 1,
  regData: {},
  solutions: [],
  models3D: []
};

// Future: Redux/Pinia Store
const store = {
  modules: {
    auth: { user, token, permissions },
    ideology: { problems, solutions, history },
    lab3d: { models, scenes, materials },
    ui: { theme, language, notifications }
  }
};
```

### 2. Backend Architecture

#### Microservices Design
```yaml
# docker-compose.yml
version: '3.8'
services:
  api-gateway:
    image: kong:latest
    ports: ["8000:8000"]
    
  auth-service:
    build: ./services/auth
    environment:
      - JWT_SECRET=${JWT_SECRET}
      - DB_URL=${AUTH_DB_URL}
    
  ideology-service:
    build: ./services/ideology
    environment:
      - AI_MODEL_PATH=${AI_MODEL_PATH}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    
  lab3d-service:
    build: ./services/3d-lab
    volumes:
      - ./models:/app/models
    
  database:
    image: postgres:14
    environment:
      - POSTGRES_DB=chitraharsha
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
```

#### API Design Patterns
```javascript
// RESTful API Design
const apiRoutes = {
  // Authentication
  'POST /auth/register': 'Register new user',
  'POST /auth/login': 'User login',
  'POST /auth/refresh': 'Refresh JWT token',
  
  // Ideology Engine
  'POST /ideology/solve': 'Solve problem',
  'GET /ideology/solutions': 'Get solution history',
  'GET /ideology/categories': 'Get problem categories',
  
  // 3D Laboratory
  'POST /3d-lab/models': 'Create 3D model',
  'GET /3d-lab/models': 'List 3D models',
  'PUT /3d-lab/models/:id': 'Update 3D model',
  'DELETE /3d-lab/models/:id': 'Delete 3D model',
  
  // VPK Pay
  'POST /payments/create': 'Create payment',
  'GET /payments/:id': 'Get payment status',
  'POST /payments/webhook': 'Payment webhook'
};
```

### 3. Database Architecture

#### Schema Design
```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    job_role VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Problems table
CREATE TABLE problems (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    problem_text TEXT NOT NULL,
    category VARCHAR(50),
    priority VARCHAR(20),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Solutions table
CREATE TABLE solutions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    problem_id UUID REFERENCES problems(id),
    strategy TEXT NOT NULL,
    tools_used JSONB,
    estimated_impact VARCHAR(100),
    implementation_time VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

-- 3D Models table
CREATE TABLE models_3d (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    file_url VARCHAR(500),
    thumbnail_url VARCHAR(500),
    parameters JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### Indexing Strategy
```sql
-- Performance indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_problems_user_id ON problems(user_id);
CREATE INDEX idx_problems_category ON problems(category);
CREATE INDEX idx_solutions_problem_id ON solutions(problem_id);
CREATE INDEX idx_models_user_id ON models_3d(user_id);
CREATE INDEX idx_models_created_at ON models_3d(created_at DESC);
```

## 🔒 Security Architecture

### Authentication & Authorization
```javascript
// JWT Token Structure
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user_id",
    "username": "john_doe",
    "role": "user",
    "permissions": ["read", "write"],
    "iat": 1642348800,
    "exp": 1642435200
  }
}

// Role-Based Access Control (RBAC)
const permissions = {
  "admin": ["*"],
  "user": ["read:own", "write:own"],
  "guest": ["read:public"]
};
```

### Data Encryption
```javascript
// Encryption at Rest
{
  "database": "AES-256 encryption",
  "files": "S3 server-side encryption",
  "backups": "GPG encryption"
}

// Encryption in Transit
{
  "api": "TLS 1.3",
  "websockets": "WSS",
  "internal": "mTLS"
}
```

## 📊 Monitoring & Observability

### Metrics Collection
```yaml
# Prometheus configuration
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'api-gateway'
    static_configs:
      - targets: ['api-gateway:8000']
  
  - job_name: 'auth-service'
    static_configs:
      - targets: ['auth-service:3000']
  
  - job_name: 'ideology-service'
    static_configs:
      - targets: ['ideology-service:8080']
```

### Logging Strategy
```javascript
// Structured logging with Winston
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'chitraharsha-api' },
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});
```

## 🚀 Deployment Architecture

### Container Orchestration
```yaml
# Kubernetes deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chitraharsha-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chitraharsha-api
  template:
    metadata:
      labels:
        app: chitraharsha-api
    spec:
      containers:
      - name: api
        image: vpkventures/chitraharsha-api:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: DB_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
```

### CI/CD Pipeline
```yaml
# GitHub Actions workflow
name: Deploy to Production
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: npm test
  
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker image
        run: docker build -t vpkventures/chitraharsha:${{ github.sha }} .
      - name: Push to registry
        run: docker push vpkventures/chitraharsha:${{ github.sha }}
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Kubernetes
        run: kubectl set image deployment/chitraharsha-api api=vpkventures/chitraharsha:${{ github.sha }}
```

## 📈 Performance Optimization

### Caching Strategy
```javascript
// Multi-layer caching
const cacheStrategy = {
  "CDN": "Static assets (images, CSS, JS)",
  "Redis": "API responses, user sessions",
  "Application": "In-memory caching for hot data",
  "Database": "Query result caching"
};

// Cache invalidation
const invalidationRules = {
  "user_data": "On user update",
  "solutions": "On new solution creation",
  "models_3d": "On model upload/delete"
};
```

### Database Optimization
```sql
-- Query optimization
EXPLAIN ANALYZE SELECT * FROM solutions 
WHERE user_id = $1 
ORDER BY created_at DESC 
LIMIT 10;

-- Connection pooling
{
  "max_connections": 100,
  "idle_timeout": 30000,
  "connection_timeout": 2000
}
```

## 🔄 Scalability Considerations

### Horizontal Scaling
- Stateless service design
- Load balancer configuration
- Database read replicas
- CDN for global distribution

### Vertical Scaling
- Resource monitoring and alerting
- Auto-scaling policies
- Performance profiling
- Capacity planning

## 🛠️ Development Workflow

### Local Development
```bash
# Development setup
git clone https://github.com/vpk-ventures/chitraharsha-vigyan.git
cd chitraharsha-vigyan
npm install
docker-compose up -d
npm run dev
```

### Testing Strategy
```javascript
// Testing pyramid
{
  "unit_tests": "70% - Individual functions/components",
  "integration_tests": "20% - API endpoints, database",
  "e2e_tests": "10% - Full user workflows"
}
```

---

**Made in India 🇮🇳 for Global Commercial Use**