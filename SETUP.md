# Order Management System - Setup Guide

## Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- AWS Account with DynamoDB, S3, and SNS access

### 1. Clone and Install
```bash
# Navigate to the project directory
cd order-management-system

# Install all dependencies
npm run install-all
```

### 2. Configure AWS

#### Create AWS Resources:
1. **DynamoDB Table**: Create a table named `orders` with `orderId` as the partition key
2. **S3 Bucket**: Create a bucket named `order-invoices` (or your preferred name)
3. **SNS Topic**: Create a topic for order notifications

#### Set Environment Variables:

Create `.env` file in the `server` directory:
```env
PORT=5000
NODE_ENV=development

# AWS Configuration
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_access_key_here
AWS_SECRET_ACCESS_KEY=your_secret_key_here

# DynamoDB Configuration
DYNAMODB_TABLE_NAME=orders

# S3 Configuration
S3_BUCKET_NAME=order-invoices

# SNS Configuration
SNS_TOPIC_ARN=arn:aws:sns:us-east-1:123456789012:order-notifications

# JWT Configuration (Optional)
JWT_SECRET=your_jwt_secret_key_here
```

Create `.env` file in the `client` directory:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

### 3. Start the Application

#### Option 1: Using the provided scripts
```bash
# Windows
start.bat

# Unix/Linux/Mac
chmod +x start.sh
./start.sh
```

#### Option 2: Manual start
```bash
# Start both frontend and backend
npm run dev

# Or start them separately
npm run server  # Backend on port 5000
npm run client  # Frontend on port 3000
```

### 4. Access the Application
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **API Documentation**: http://localhost:5000/api-docs
- **Health Check**: http://localhost:5000/health

## Features Implemented

### ✅ Backend (Node.js + Express)
- [x] RESTful API endpoints
- [x] AWS DynamoDB integration
- [x] AWS S3 file upload
- [x] AWS SNS notifications
- [x] JWT Authentication (optional)
- [x] Swagger API documentation
- [x] File upload with validation
- [x] Error handling and logging
- [x] CORS configuration
- [x] Rate limiting
- [x] Security headers

### ✅ Frontend (React.js + Material-UI)
- [x] Modern, responsive UI
- [x] Dashboard with order statistics
- [x] Create order form with file upload
- [x] Order detail view
- [x] Search and filter functionality
- [x] Toast notifications
- [x] Form validation
- [x] Loading states
- [x] Error handling
- [x] Mobile-responsive design

### ✅ AWS Integration
- [x] DynamoDB for data storage
- [x] S3 for file storage
- [x] SNS for notifications
- [x] Automatic resource creation
- [x] Error handling for AWS services

## API Endpoints

### Orders
- `POST /api/orders` - Create new order
- `GET /api/orders` - Get all orders
- `GET /api/orders/:id` - Get order by ID
- `DELETE /api/orders/:id` - Delete order

### Authentication (Optional)
- `POST /api/auth/login` - Login user
- `POST /api/auth/register` - Register user

## File Structure
```
order-management-system/
├── client/                 # React.js frontend
│   ├── public/
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── services/      # API services
│   │   └── App.js         # Main app component
│   └── package.json
├── server/                 # Node.js backend
│   ├── config/            # AWS configuration
│   ├── routes/            # API routes
│   ├── index.js           # Server entry point
│   └── package.json
├── package.json            # Root package.json
├── README.md              # Project documentation
├── SETUP.md               # This setup guide
├── start.bat              # Windows startup script
└── start.sh               # Unix startup script
```

## Troubleshooting

### Common Issues:

1. **AWS Credentials Error**
   - Ensure your AWS credentials are properly configured
   - Check that your AWS user has the necessary permissions

2. **Port Already in Use**
   - Change the PORT in the server .env file
   - Kill processes using ports 3000 or 5000

3. **CORS Errors**
   - Ensure the frontend URL is added to CORS configuration
   - Check that both frontend and backend are running

4. **File Upload Issues**
   - Ensure the S3 bucket exists and is accessible
   - Check file size limits (10MB max)
   - Verify file type (PDF only)

### Development Tips:

1. **API Testing**: Use the Swagger UI at http://localhost:5000/api-docs
2. **Database**: Check DynamoDB console for data
3. **Files**: Check S3 console for uploaded invoices
4. **Logs**: Monitor server console for AWS integration logs

## Deployment

### Frontend Deployment (AWS S3 + CloudFront)
1. Build the frontend: `npm run build`
2. Upload to S3 bucket
3. Configure CloudFront distribution

### Backend Deployment (AWS EC2/Lambda)
1. Set production environment variables
2. Deploy to EC2 or convert to Lambda functions
3. Configure API Gateway (if using Lambda)

### Environment Variables for Production
```env
NODE_ENV=production
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_production_key
AWS_SECRET_ACCESS_KEY=your_production_secret
DYNAMODB_TABLE_NAME=orders-prod
S3_BUCKET_NAME=order-invoices-prod
SNS_TOPIC_ARN=arn:aws:sns:us-east-1:123456789012:order-notifications-prod
JWT_SECRET=your_production_jwt_secret
```

## Support

For issues or questions:
1. Check the console logs for error messages
2. Verify AWS credentials and permissions
3. Ensure all environment variables are set correctly
4. Test API endpoints using Swagger UI

The application is now ready for your intern interview! 🚀 