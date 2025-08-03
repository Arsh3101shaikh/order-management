# Order Management System

A full-stack Order Management System built with React.js frontend and Node.js backend, integrated with AWS services (DynamoDB, S3, SNS).

## Features

- **Frontend**: React.js with modern UI (Material-UI)
- **Backend**: Node.js with Express.js
- **Database**: AWS DynamoDB
- **File Storage**: AWS S3
- **Notifications**: AWS SNS
- **Authentication**: JWT (Optional)

## Project Structure

```
order-management-system/
├── client/                 # React.js frontend
├── server/                 # Node.js backend
├── package.json            # Root package.json
└── README.md              # This file
```

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- AWS Account with DynamoDB, S3, and SNS access

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm run install-all
   ```

## Environment Setup

### Backend Environment Variables

Create a `.env` file in the `server` directory:

```env
PORT=5000
NODE_ENV=development

# AWS Configuration
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key

# DynamoDB
DYNAMODB_TABLE_NAME=orders

# S3
S3_BUCKET_NAME=order-invoices

# SNS
SNS_TOPIC_ARN=arn:aws:sns:us-east-1:123456789012:order-notifications

# JWT (Optional)
JWT_SECRET=your_jwt_secret
```

### Frontend Environment Variables

Create a `.env` file in the `client` directory:

```env
REACT_APP_API_URL=http://localhost:5000/api
```

## Running the Application

### Development Mode

```bash
npm run dev
```

This will start both frontend (port 3000) and backend (port 5000) concurrently.

### Production Mode

1. Build the frontend:
   ```bash
   npm run build
   ```

2. Start the backend:
   ```bash
   npm run server
   ```

## API Endpoints

- `POST /api/orders` - Create new order
- `GET /api/orders` - Get all orders
- `GET /api/orders/:id` - Get order by ID

## Frontend Pages

- `/` - Dashboard (All orders)
- `/create` - Create new order
- `/orders/:id` - Order details

## AWS Services Integration

- **DynamoDB**: Stores order data
- **S3**: Stores invoice PDF files
- **SNS**: Sends notifications on order creation

## Technologies Used

### Frontend
- React.js
- Material-UI
- Axios
- React Router
- React Hook Form

### Backend
- Node.js
- Express.js
- AWS SDK
- Multer (File upload)
- JWT (Authentication)
- CORS

## Deployment

The application is ready for deployment to AWS with the following services:
- Frontend: AWS S3 + CloudFront
- Backend: AWS EC2 or Lambda
- Database: AWS DynamoDB
- File Storage: AWS S3
- Notifications: AWS SNS 