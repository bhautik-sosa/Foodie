# 🍕 Foodie - Backend API

A robust and scalable backend API for a food delivery application built with Node.js, Express.js, TypeScript, and MongoDB. This backend provides comprehensive APIs for user management, restaurant operations, menu handling, and order processing with secure payment integration.

## 🏗️ Architecture

```
┌─────────────────┐
│   User/Client   │
│   (Frontend)    │
└────────┬────────┘
         │  HTTP/HTTPS
         │  API Calls
         v
┌─────────────────────────────────────┐
│      Express.js Backend             │
│  ┌────────────────────────────┐     │
│  │   Authentication Service  │     │
│  │  ┌──────────────────────┐  │     │
│  │  │   JWT Middleware     │  │     │
│  │  │  (Token Validation)  │  │     │
│  │  └──────────────────────┘  │     │
│  │  ┌──────────────────────┐  │     │
│  │  │   Route Controllers  │  │     │
│  │  │  (User/Restaurant/   │  │     │
│  │  │   Menu/Order APIs)   │  │     │
│  │  └──────────────────────┘  │     │
│  └────────────────────────────┘     │
└─────────────────────────────────────┘
         │
         │  Database Queries
         │  External API Calls
         v
┌─────────────────────────────────────┐
│         External Services            │
│  ┌─────────────────┬────────────────┐ │
│  │   MongoDB       │    Stripe       │ │
│  │   Database      │   Payments      │ │
│  │  (Mongoose ODM) │  (Webhooks)     │ │
│  └─────────────────┴────────────────┘ │
│  ┌─────────────────┬────────────────┐ │
│  │  Cloudinary     │   Mailtrap      │ │
│  │   Images        │   Email         │ │
│  │  (CDN/Storage)  │  (SMTP/API)     │ │
│  └─────────────────┴────────────────┘ │
└─────────────────────────────────────┘
         │
         │  Processed Data
         │  API Responses
         v
┌─────────────────┐
│  API Response   │
│  (JSON Data)    │
└─────────────────┘
```

**Architecture Flow:**
1. **Client Request** → User interacts with frontend application
2. **API Gateway** → Express.js server receives HTTP requests
3. **Authentication** → JWT middleware validates user tokens
4. **Business Logic** → Controllers handle specific domain operations
5. **Data Layer** → Mongoose interacts with MongoDB for data persistence
6. **External Services** → Integration with Stripe, Cloudinary, and Mailtrap
7. **Response** → Processed data returned to client as JSON

## 🚀 Features

### 🔐 Authentication & Authorization
- **JWT-based Authentication**: Secure token-based authentication with HTTP-only cookies
- **Email Verification**: Account verification via email with expiration tokens
- **Password Reset**: Secure password reset functionality with email tokens
- **Role-based Access**: Admin and regular user roles with appropriate permissions

### 🏪 Restaurant Management
- **CRUD Operations**: Create, read, update, and manage restaurants
- **Image Upload**: Cloudinary integration for restaurant profile images
- **Search Functionality**: Search restaurants by name or cuisine
- **Geographic Support**: City and country-based restaurant filtering

### 🍽️ Menu Management
- **Dynamic Menus**: Add, edit, and manage menu items per restaurant
- **Image Support**: High-quality menu item images via Cloudinary
- **Pricing**: Flexible pricing structure for menu items

### 🛒 Order Processing
- **Stripe Integration**: Secure payment processing with Stripe checkout
- **Webhook Handling**: Real-time payment status updates via Stripe webhooks
- **Order Tracking**: Comprehensive order status management (pending → delivered)
- **Cart Management**: Flexible cart system with quantity management

### 📧 Communication
- **Email Services**: Mailtrap integration for all email communications
- **Automated Emails**: Welcome emails, verification codes, password reset notifications

### 🖼️ Media Management
- **Cloudinary Integration**: Optimized image storage and delivery
- **File Upload**: Multer middleware for secure file handling
- **Image Optimization**: Automatic image resizing and format optimization

## 🛠️ Technology Stack

### Core Framework
- **Node.js** (v14+) - Server runtime environment
- **Express.js** - Web application framework
- **TypeScript** - Type-safe JavaScript for better development experience

### Database & ORM
- **MongoDB** - NoSQL document database
- **Mongoose** - Elegant MongoDB object modeling for Node.js

### Authentication & Security
- **JWT (jsonwebtoken)** - JSON Web Tokens for secure authentication
- **bcryptjs** - Password hashing with salt rounds
- **cookie-parser** - HTTP cookie parsing middleware

### Payment Processing
- **Stripe** - Payment processing and webhook handling
- **Stripe CLI** - Local webhook testing and development

### File Upload & Storage
- **Multer** - Middleware for handling multipart/form-data
- **Cloudinary** - Cloud-based image management and CDN

### Email Services
- **Mailtrap** - Email testing and delivery service
- **Nodemailer** - Email sending library (via Mailtrap SDK)

### Development Tools
- **Nodemon** - Automatic server restart during development
- **TS-Node** - TypeScript execution environment
- **Dotenv** - Environment variable management

## 📋 Prerequisites

Before running this application, ensure you have the following installed:

- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Package manager (comes with Node.js)
- **MongoDB** - Database (local installation or cloud service like MongoDB Atlas)
- **Stripe CLI** - For webhook testing (optional, for development)

### External Services Setup

1. **MongoDB Atlas** (if not using local MongoDB):
   - Create account at [MongoDB Atlas](https://www.mongodb.com/atlas)
   - Create a cluster and get connection string

2. **Cloudinary**:
   - Create account at [Cloudinary](https://cloudinary.com/)
   - Get cloud name, API key, and API secret

3. **Mailtrap**:
   - Create account at [Mailtrap](https://mailtrap.io/)
   - Get API token and SMTP credentials

4. **Stripe**:
   - Create account at [Stripe](https://stripe.com/)
   - Get publishable and secret keys
   - Set up webhook endpoint for production

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd foodie
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Configuration

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=8000
NODE_ENV=development

# Database
MONGO_URI=mongodb://localhost:27017/foodie

# JWT Configuration
JWT_SECRET=your_super_secure_jwt_secret_key_here
JWT_EXPIRES_IN=7d

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Mailtrap Configuration
MAILTRAP_TOKEN=your_mailtrap_api_token
MAILTRAP_ENDPOINT=https://send.api.mailtrap.io/

# Stripe Configuration
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
```

### 4. Database Setup

#### Local MongoDB
Ensure MongoDB is running locally:
```bash
# On Windows
net start MongoDB

# On macOS/Linux
sudo systemctl start mongod
```

#### MongoDB Atlas
Update `MONGO_URI` in `.env` with your Atlas connection string.

### 5. Stripe Webhook Setup (Development)
```bash
# Install Stripe CLI
# Follow instructions at: https://stripe.com/docs/stripe-cli

# Login to Stripe
stripe login

# Forward webhooks to local server
npm run stripe
```

## 🚀 Running the Application

### Development Mode
```bash
npm run dev
```
- Starts the server with hot reloading using nodemon
- Server runs on `http://localhost:8000`
- Automatically restarts on file changes

### Production Mode
```bash
npm start
```
- Starts the server in production mode
- Serves static frontend files from `client/dist`

### Build Process
```bash
npm run build
```
- Installs dependencies for both backend and frontend
- Builds the frontend for production

## 📡 API Documentation

### Base URL
```
http://localhost:8000/api/v1
```

### Authentication
All protected routes require JWT token in:
- **Authorization Header**: `Bearer <token>`
- **HTTP-only Cookie**: `token`

### Response Format
```json
{
  "success": true|false,
  "message": "Response message",
  "data": { ... } // Optional data payload
}
```

---

## 🔑 Authentication Endpoints

### POST `/user/signup`
Register a new user account.

**Request Body:**
```json
{
  "fullname": "John Doe",
  "email": "john@example.com",
  "password": "securepassword123",
  "contact": 1234567890
}
```

**Response:**
```json
{
  "success": true,
  "message": "Account created successfully",
  "user": {
    "_id": "...",
    "fullname": "John Doe",
    "email": "john@example.com",
    "contact": 1234567890,
    "isVerified": false
  }
}
```

### POST `/user/login`
Authenticate user login.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securepassword123"
}
```

### POST `/user/verify-email`
Verify user email with verification code.

**Request Body:**
```json
{
  "verificationCode": "123456"
}
```

### POST `/user/forgot-password`
Request password reset email.

**Request Body:**
```json
{
  "email": "john@example.com"
}
```

### POST `/user/reset-password/:token`
Reset password using reset token.

**Request Body:**
```json
{
  "newPassword": "newsecurepassword123"
}
```

### GET `/user/check-auth`
Check if user is authenticated.

**Response:**
```json
{
  "success": true,
  "user": { ... }
}
```

### PUT `/user/profile/update`
Update user profile information.

**Request Body:**
```json
{
  "fullname": "Updated Name",
  "address": "123 Main St",
  "city": "New York",
  "country": "USA"
}
```

---

## 🏪 Restaurant Endpoints

### POST `/restaurant`
Create a new restaurant.

**Auth Required:** ✅  
**Content-Type:** `multipart/form-data`

**Form Data:**
- `restaurantName`: "Pizza Palace"
- `city`: "New York"
- `country`: "USA"
- `deliveryTime`: 30
- `cuisines`: ["Italian", "Pizza"]
- `image`: [File]

### GET `/restaurant`
Get all restaurants for authenticated user.

**Auth Required:** ✅

### PUT `/restaurant`
Update restaurant information.

**Auth Required:** ✅  
**Content-Type:** `multipart/form-data`

### GET `/restaurant/search/:searchText`
Search restaurants by name or cuisine.

**Auth Required:** ✅

### GET `/restaurant/:id`
Get specific restaurant details.

**Auth Required:** ✅

### GET `/restaurant/order`
Get all orders for restaurant owner.

**Auth Required:** ✅

### PUT `/restaurant/order/:orderId/status`
Update order status.

**Auth Required:** ✅

**Request Body:**
```json
{
  "status": "confirmed"
}
```

---

## 🍽️ Menu Endpoints

### POST `/menu`
Add new menu item to restaurant.

**Auth Required:** ✅  
**Content-Type:** `multipart/form-data`

**Form Data:**
- `name`: "Margherita Pizza"
- `description`: "Classic tomato and cheese pizza"
- `price`: 15.99
- `image`: [File]

### PUT `/menu/:id`
Update existing menu item.

**Auth Required:** ✅  
**Content-Type:** `multipart/form-data`

---

## 🛒 Order Endpoints

### GET `/order`
Get all orders for authenticated user.

**Auth Required:** ✅

### POST `/order/checkout/create-checkout-session`
Create Stripe checkout session.

**Auth Required:** ✅

**Request Body:**
```json
{
  "cartItems": [
    {
      "menuId": "menu_id",
      "name": "Pizza",
      "image": "image_url",
      "price": 15.99,
      "quantity": 2
    }
  ],
  "deliveryDetails": {
    "email": "customer@example.com",
    "name": "John Doe",
    "address": "123 Main St",
    "city": "New York"
  },
  "restaurantId": "restaurant_id"
}
```

### POST `/order/webhook`
Stripe webhook endpoint for payment confirmation.

**Note:** This endpoint is called by Stripe, not directly by clients.

---

## 🗂️ Project Architecture

```
foodie/
├── server/
│   ├── index.ts                    # Application entry point
│   ├── controller/                 # Route controllers
│   │   ├── user.controller.ts      # User authentication logic
│   │   ├── restaurant.controller.ts # Restaurant CRUD operations
│   │   ├── menu.controller.ts      # Menu management logic
│   │   └── order.controller.ts     # Order processing logic
│   ├── db/
│   │   └── connectDB.ts            # MongoDB connection setup
│   ├── mailtrap/                   # Email service integration
│   │   ├── email.ts                # Email templates and sending
│   │   ├── htmlEmail.ts            # HTML email templates
│   │   └── mailtrap.ts             # Mailtrap configuration
│   ├── middlewares/
│   │   ├── isAuthenticated.ts      # JWT authentication middleware
│   │   └── multer.ts               # File upload configuration
│   ├── models/                     # Mongoose data models
│   │   ├── user.model.ts           # User schema and interface
│   │   ├── restaurant.model.ts     # Restaurant schema and interface
│   │   ├── menu.model.ts           # Menu item schema and interface
│   │   └── order.model.ts          # Order schema and interface
│   ├── routes/                     # API route definitions
│   │   ├── user.route.ts           # User-related routes
│   │   ├── restaurant.route.ts     # Restaurant-related routes
│   │   ├── menu.route.ts           # Menu-related routes
│   │   └── order.route.ts          # Order-related routes
│   └── utils/                      # Utility functions
│       ├── cloudinary.ts           # Cloudinary configuration
│       ├── generateToken.ts        # JWT token generation
│       ├── generateVerificationCode.ts # Verification code generation
│       └── imageUpload.ts          # Image upload utilities
├── client/                         # Frontend application (served by backend)
├── package.json                    # Dependencies and scripts
├── README.md                       # Project documentation
└── .env                            # Environment variables
```

---

## 🗃️ Data Models

### User Model
```typescript
interface IUser {
  fullname: string;
  email: string;
  password: string;
  contact: number;
  address: string;
  city: string;
  country: string;
  profilePicture: string;
  admin: boolean;
  lastLogin?: Date;
  isVerified?: boolean;
  resetPasswordToken?: string;
  resetPasswordTokenExpiresAt?: Date;
  verificationToken?: string;
  verificationTokenExpiresAt?: Date;
}
```

### Restaurant Model
```typescript
interface IRestaurant {
  user: ObjectId;           // Reference to User
  restaurantName: string;
  city: string;
  country: string;
  deliveryTime: number;
  cuisines: string[];
  imageUrl: string;
  menus: ObjectId[];        // References to Menu items
}
```

### Menu Model
```typescript
interface IMenu {
  name: string;
  description: string;
  price: number;
  image: string;
}
```

### Order Model
```typescript
interface IOrder {
  user: ObjectId;           // Reference to User
  restaurant: ObjectId;     // Reference to Restaurant
  deliveryDetails: {
    email: string;
    name: string;
    address: string;
    city: string;
  };
  cartItems: Array<{
    menuId: string;
    name: string;
    image: string;
    price: number;
    quantity: number;
  }>;
  totalAmount: number;
  status: "pending" | "confirmed" | "preparing" | "outfordelivery" | "delivered";
}
```

---

## 🔒 Security Features

### Authentication Security
- **Password Hashing**: bcrypt with 10 salt rounds
- **JWT Tokens**: Secure token-based authentication
- **HTTP-only Cookies**: Prevents XSS attacks
- **Token Expiration**: Automatic token invalidation

### API Security
- **CORS Configuration**: Restricted to frontend domain
- **Input Validation**: Comprehensive request validation
- **Rate Limiting**: Protection against brute force attacks
- **SQL Injection Protection**: MongoDB/Mongoose built-in protection

### File Upload Security
- **File Type Validation**: Restricted to image formats
- **File Size Limits**: 10MB maximum upload size
- **Secure Storage**: Cloudinary CDN with access controls

---

## 🧪 Testing

### Manual Testing
1. **Authentication Flow**:
   - Register new user
   - Verify email
   - Login/logout
   - Password reset

2. **Restaurant Management**:
   - Create restaurant with image
   - Update restaurant details
   - Search restaurants

3. **Menu Management**:
   - Add menu items
   - Update menu items with images

4. **Order Processing**:
   - Create checkout session
   - Process payment (use Stripe test cards)
   - Track order status

### Stripe Testing
Use these test card numbers for payment testing:
- **Success**: `4242 4242 4242 4242`
- **Decline**: `4000 0000 0000 0002`
- **Require Authentication**: `4000 0025 0000 3155`

---

## 🙏 Acknowledgments

- **Stripe** for payment processing
- **Cloudinary** for image management
- **Mailtrap** for email services
- **MongoDB** for database services
- **Express.js** community for the amazing framework

---