# API Documentation

The ChitraHarsha Vigyan API provides endpoints for user management, problem solving, and 3D lab interactions.

## 🔗 Base URL

```
Production: https://api.vpkventures.com/v1
Staging: https://staging-api.vpkventures.com/v1
Development: http://localhost:3000/v1
```

## 🔐 Authentication

### API Key Authentication
```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

### JWT Token Authentication
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
```

## 👤 User Management

### Register User
```http
POST /auth/register
```

**Request Body:**
```json
{
  "username": "john_doe",
  "password": "securePassword123",
  "email": "john@example.com",
  "mobile": "+91-9876543210",
  "address": "123 Main St, City",
  "city": "Mumbai",
  "state": "Maharashtra",
  "pincode": "400001",
  "job_role": "Data Scientists",
  "id_proof": "AADHAAR123456789",
  "passkey": "biometricKey123",
  "bank_account": "1234567890",
  "bank_name": "State Bank of India",
  "ifsc": "SBIN0001234"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "CHVPK-123456",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2025-01-15T10:30:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Login User
```http
POST /auth/login
```

**Request Body:**
```json
{
  "username": "john_doe",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "CHVPK-123456",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Get User Profile
```http
GET /users/profile
Authorization: Bearer TOKEN
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "CHVPK-123456",
    "username": "john_doe",
    "email": "john@example.com",
    "job_role": "Data Scientists",
    "created_at": "2025-01-15T10:30:00Z",
    "last_login": "2025-01-16T09:15:00Z"
  }
}
```

## 🧠 Ideology Engine

### Solve Problem
```http
POST /ideology/solve
Authorization: Bearer TOKEN
```

**Request Body:**
```json
{
  "problem": "Optimizing energy consumption in smart cities",
  "category": "sustainability",
  "priority": "high"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "solution_id": "SOL-789012",
    "problem": "Optimizing energy consumption in smart cities",
    "strategy": "To address energy optimization in smart cities, we recommend utilizing the Vigyan 3D Lab to prototype IoT sensor networks, followed by Data Analytics to optimize energy distribution patterns.",
    "tools_deployed": [
      {
        "name": "AI & NLP Core",
        "icon": "fa-brain",
        "usage": "Problem analysis and solution generation"
      },
      {
        "name": "Vigyan 3D Lab",
        "icon": "fa-cube",
        "usage": "IoT sensor network prototyping"
      },
      {
        "name": "Quantum Data",
        "icon": "fa-database",
        "usage": "Energy consumption pattern analysis"
      }
    ],
    "estimated_impact": "30-40% energy savings",
    "implementation_time": "6-8 months",
    "created_at": "2025-01-16T10:45:00Z"
  }
}
```

### Get Solution History
```http
GET /ideology/solutions
Authorization: Bearer TOKEN
```

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)
- `category` (optional): Filter by category

**Response:**
```json
{
  "success": true,
  "data": {
    "solutions": [
      {
        "solution_id": "SOL-789012",
        "problem": "Optimizing energy consumption in smart cities",
        "category": "sustainability",
        "created_at": "2025-01-16T10:45:00Z"
      }
    ],
    "pagination": {
      "current_page": 1,
      "total_pages": 5,
      "total_items": 47,
      "items_per_page": 10
    }
  }
}
```

## 🎯 3D Laboratory

### Create 3D Model
```http
POST /3d-lab/models
Authorization: Bearer TOKEN
```

**Request Body:**
```json
{
  "name": "Smart City Prototype",
  "description": "3D model for energy optimization solution",
  "category": "architecture",
  "geometry_type": "icosahedron",
  "parameters": {
    "radius": 1.5,
    "detail": 0,
    "color": "#00f3ff",
    "wireframe": true
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "model_id": "3D-456789",
    "name": "Smart City Prototype",
    "url": "https://cdn.vpkventures.com/models/3D-456789.json",
    "thumbnail": "https://cdn.vpkventures.com/thumbnails/3D-456789.png",
    "created_at": "2025-01-16T11:00:00Z"
  }
}
```

### Get 3D Models
```http
GET /3d-lab/models
Authorization: Bearer TOKEN
```

**Response:**
```json
{
  "success": true,
  "data": {
    "models": [
      {
        "model_id": "3D-456789",
        "name": "Smart City Prototype",
        "category": "architecture",
        "thumbnail": "https://cdn.vpkventures.com/thumbnails/3D-456789.png",
        "created_at": "2025-01-16T11:00:00Z"
      }
    ]
  }
}
```

## 💳 VPK Pay

### Create Payment
```http
POST /vpk-pay/payments
Authorization: Bearer TOKEN
```

**Request Body:**
```json
{
  "amount": 1000.00,
  "currency": "INR",
  "description": "Salary payment for January 2025",
  "recipient_id": "CHVPK-123456",
  "payment_method": "UPI"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "payment_id": "PAY-987654",
    "amount": 1000.00,
    "currency": "INR",
    "status": "pending",
    "payment_url": "https://pay.vpkventures.com/PAY-987654",
    "expires_at": "2025-01-16T12:00:00Z"
  }
}
```

### Get Payment Status
```http
GET /vpk-pay/payments/{payment_id}
Authorization: Bearer TOKEN
```

**Response:**
```json
{
  "success": true,
  "data": {
    "payment_id": "PAY-987654",
    "amount": 1000.00,
    "currency": "INR",
    "status": "completed",
    "transaction_id": "TXN-123456789",
    "completed_at": "2025-01-16T11:45:00Z"
  }
}
```

## 📊 Analytics

### Get Dashboard Data
```http
GET /analytics/dashboard
Authorization: Bearer TOKEN
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user_stats": {
      "total_users": 1250,
      "active_users": 890,
      "new_registrations": 45
    },
    "problem_solver_stats": {
      "problems_solved": 3420,
      "success_rate": 94.5,
      "avg_solution_time": "2.3 minutes"
    },
    "3d_lab_stats": {
      "models_created": 567,
      "total_renders": 12340,
      "storage_used": "2.4 GB"
    }
  }
}
```

## 🔔 Notifications

### Get Notifications
```http
GET /notifications
Authorization: Bearer TOKEN
```

**Response:**
```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "id": "NOTIF-123",
        "type": "payment",
        "title": "Salary Credited",
        "message": "Your January salary has been credited via VPK Pay",
        "read": false,
        "created_at": "2025-01-16T09:30:00Z"
      }
    ]
  }
}
```

## 🚨 Error Handling

### Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "email": "Invalid email format",
      "password": "Password must be at least 8 characters"
    }
  }
}
```

### HTTP Status Codes
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `422` - Validation Error
- `429` - Rate Limited
- `500` - Internal Server Error

## 📈 Rate Limiting

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1642348800
```

**Limits:**
- Free tier: 100 requests/hour
- Premium tier: 1000 requests/hour
- Enterprise: Unlimited

## 🔒 Security

### CORS Headers
```http
Access-Control-Allow-Origin: https://vpkventures.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
```

### Content Security Policy
```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'
```

## 📚 SDKs

### JavaScript SDK
```javascript
import { ChitraHarshaAPI } from '@vpk-ventures/sdk';

const api = new ChitraHarshaAPI({
  apiKey: 'your-api-key',
  baseURL: 'https://api.vpkventures.com/v1'
});

// Solve a problem
const solution = await api.ideology.solve({
  problem: 'Reduce traffic congestion in urban areas'
});
```

### Python SDK
```python
from chitraharsha import ChitraHarshaAPI

api = ChitraHarshaAPI(
    api_key='your-api-key',
    base_url='https://api.vpkventures.com/v1'
)

# Solve a problem
solution = api.ideology.solve(
    problem='Reduce traffic congestion in urban areas'
)
```

## 🧪 Testing

### Test Environment
```
Base URL: https://test-api.vpkventures.com/v1
API Key: test_key_123456789
```

### Postman Collection
Download our Postman collection: [ChitraHarsha API.postman_collection.json](https://api.vpkventures.com/postman)

---

**Made in India 🇮🇳 for Global Commercial Use**