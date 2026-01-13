/# Job Portal - Full Stack Web Application

A comprehensive job portal platform built with the MERN stack, enabling job seekers to find and apply for jobs while allowing companies to post jobs and manage applications.

## 🚀 Features

### For Job Seekers
- **User Authentication**: Secure authentication powered by Clerk
- **Job Search & Filtering**: Search jobs by title, location, category, and level
- **Job Application**: Apply for jobs with resume upload
- **Application Tracking**: View and track all submitted applications
- **Profile Management**: Update profile and resume

### For Recruiters/Companies
- **Company Registration**: Create company accounts with logo upload
- **Job Posting**: Post jobs with detailed descriptions using rich text editor (Quill)
- **Application Management**: View and manage applications for posted jobs
- **Application Status**: Update application status (Pending, Accepted, Rejected)
- **Job Visibility**: Control job post visibility (show/hide)
- **Dashboard**: Comprehensive dashboard to manage all recruitment activities

### General Features
- **Responsive Design**: Fully responsive UI built with Tailwind CSS
- **Real-time Updates**: Toast notifications for user actions
- **File Upload**: Cloudinary integration for image and resume uploads
- **Error Tracking**: Sentry integration for monitoring and debugging
- **Secure API**: JWT-based authentication for company routes and Clerk for user routes

## 🛠️ Tech Stack

### Frontend
- **React 18.3.1**: UI library
- **Vite**: Build tool and development server
- **React Router DOM 7.0.1**: Client-side routing
- **Clerk React 5.17.1**: User authentication
- **Axios 1.7.9**: HTTP client
- **Quill 2.0.3**: Rich text editor for job descriptions
- **Tailwind CSS 3.4.15**: Utility-first CSS framework
- **React Toastify 10.0.6**: Toast notifications
- **Moment.js 2.30.1**: Date formatting
- **k-convert 1.0.6**: Data conversion utilities

### Backend
- **Node.js & Express 4.21.1**: Server framework
- **MongoDB & Mongoose 8.8.3**: Database
- **Clerk Express 1.3.21**: User authentication middleware
- **JWT (jsonwebtoken 9.0.2)**: Token-based authentication for companies
- **Bcrypt 5.1.1**: Password hashing
- **Cloudinary 2.5.1**: Cloud storage for files
- **Multer 1.4.5**: File upload middleware
- **Svix 1.42.0**: Webhook verification
- **Sentry 8.42.0**: Error tracking and monitoring
- **CORS 2.8.5**: Cross-origin resource sharing
- **Dotenv 16.4.7**: Environment variable management

## 📁 Project Structure

```
job-portal/
│
├── client/                          # Frontend React application
│   ├── public/                      # Static assets
│   ├── src/
│   │   ├── assets/                  # Images, icons, and other assets
│   │   │   └── assets.js            # Asset exports
│   │   ├── components/              # Reusable React components
│   │   │   ├── AppDownload.jsx      # App download section
│   │   │   ├── Footer.jsx           # Footer component
│   │   │   ├── Hero.jsx             # Hero section
│   │   │   ├── JobCard.jsx          # Job card display
│   │   │   ├── JobListing.jsx       # Job listing with filters
│   │   │   ├── Loading.jsx          # Loading spinner
│   │   │   ├── Navbar.jsx           # Navigation bar
│   │   │   └── RecruiterLogin.jsx   # Recruiter login modal
│   │   ├── context/
│   │   │   └── AppContext.jsx       # Global state management
│   │   ├── pages/                   # Page components
│   │   │   ├── Home.jsx             # Home page
│   │   │   ├── ApplyJob.jsx         # Job application page
│   │   │   ├── Applications.jsx     # User's applications page
│   │   │   ├── Dashboard.jsx        # Company dashboard
│   │   │   ├── AddJob.jsx           # Post new job page
│   │   │   ├── ManageJobs.jsx       # Manage posted jobs
│   │   │   └── ViewApplications.jsx # View job applications
│   │   ├── App.jsx                  # Main app component with routes
│   │   ├── main.jsx                 # App entry point
│   │   └── index.css                # Global styles
│   ├── eslint.config.js             # ESLint configuration
│   ├── index.html                   # HTML template
│   ├── package.json                 # Frontend dependencies
│   ├── postcss.config.js            # PostCSS configuration
│   ├── tailwind.config.js           # Tailwind CSS configuration
│   ├── vite.config.js               # Vite configuration
│   └── vercel.json                  # Vercel deployment config
│
└── server/                          # Backend Node.js application
    ├── config/
    │   ├── cloudinary.js            # Cloudinary configuration
    │   ├── db.js                    # MongoDB connection
    │   ├── instrument.js            # Sentry initialization
    │   └── multer.js                # File upload configuration
    ├── controllers/
    │   ├── companyController.js     # Company-related logic
    │   ├── jobController.js         # Job-related logic
    │   ├── userController.js        # User-related logic
    │   └── webhooks.js              # Clerk webhook handlers
    ├── middleware/
    │   └── authMiddleware.js        # JWT authentication middleware
    ├── models/
    │   ├── Company.js               # Company schema
    │   ├── Job.js                   # Job schema
    │   ├── JobApplication.js        # Job application schema
    │   └── User.js                  # User schema
    ├── routes/
    │   ├── companyRoutes.js         # Company API routes
    │   ├── jobRoutes.js             # Job API routes
    │   └── userRoutes.js            # User API routes
    ├── utils/
    │   └── generateToken.js         # JWT token generation
    ├── package.json                 # Backend dependencies
    ├── server.js                    # Server entry point
    └── vercel.json                  # Vercel deployment config
```

## 📊 Database Schema

### User Model
```javascript
{
  _id: String (Clerk User ID),
  name: String,
  email: String (unique),
  resume: String (URL),
  image: String (URL)
}
```

### Company Model
```javascript
{
  name: String,
  email: String (unique),
  image: String (URL),
  password: String (hashed)
}
```

### Job Model
```javascript
{
  title: String,
  description: String,
  location: String,
  category: String,
  level: String,
  salary: Number,
  date: Number (timestamp),
  visible: Boolean,
  companyId: ObjectId (ref: Company)
}
```

### JobApplication Model
```javascript
{
  userId: String (ref: User),
  companyId: ObjectId (ref: Company),
  jobId: ObjectId (ref: Job),
  status: String (default: 'Pending'),
  date: Number (timestamp)
}
```

## 🔌 API Endpoints

### Job Routes
- `GET /api/jobs` - Get all jobs
- `GET /api/jobs/:id` - Get job by ID

### Company Routes
- `POST /api/company/register` - Register new company
- `POST /api/company/login` - Company login
- `GET /api/company/company` - Get company data (protected)
- `POST /api/company/post-job` - Post a new job (protected)
- `GET /api/company/applicants` - Get job applicants (protected)
- `GET /api/company/list-jobs` - Get company posted jobs (protected)
- `POST /api/company/change-status` - Update application status (protected)
- `POST /api/company/change-visiblity` - Toggle job visibility (protected)

### User Routes
- `GET /api/users/user` - Get user data (Clerk authenticated)
- `POST /api/users/apply` - Apply for a job (Clerk authenticated)
- `GET /api/users/applications` - Get user's applications (Clerk authenticated)
- `POST /api/users/update-resume` - Update user resume (Clerk authenticated)

### Webhook Routes
- `POST /webhooks` - Clerk webhook for user sync

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- Clerk account
- Cloudinary account
- Sentry account (optional, for error tracking)

### Environment Variables

#### Client (.env)
```env
VITE_BACKEND_URL=http://localhost:5000
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

#### Server (.env)
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

# Clerk
CLERK_WEBHOOK_SECRET=your_clerk_webhook_secret

# Cloudinary
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key

# Sentry (optional)
SENTRY_DSN=your_sentry_dsn
```

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd job-portal
```

2. **Install server dependencies**
```bash
cd server
npm install
```

3. **Install client dependencies**
```bash
cd ../client
npm install
```

4. **Set up environment variables**
   - Create `.env` files in both `client` and `server` directories
   - Add the required environment variables (see above)

5. **Start the development servers**

In the server directory:
```bash
npm run server
```

In the client directory:
```bash
npm run dev
```

The client will run on `http://localhost:5173` and the server on `http://localhost:5000`.

## 🔐 Authentication Flow

### User Authentication (Clerk)
- Users sign up/sign in through Clerk
- Clerk manages user sessions and authentication
- Webhooks sync Clerk users with MongoDB
- JWT tokens from Clerk are used for API authentication

### Company Authentication (JWT)
- Companies register with email and password
- Passwords are hashed using bcrypt
- JWT tokens are generated upon login
- Protected routes use JWT middleware for verification

## 📦 Deployment

### Frontend (Vercel)
The client is configured for Vercel deployment with `vercel.json`.

### Backend (Vercel/Railway/Render)
The server can be deployed to Vercel, Railway, or Render with the provided configuration.

**Important**: Update environment variables in your deployment platform.

## 🔧 Development Scripts

### Client
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run lint` - Run ESLint
- `npm run preview` - Preview production build

### Server
- `npm run server` - Start development server with nodemon
- `npm start` - Start production server

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is part of a Final Year Project.

## 👥 Author

- Sudalaimani777

## 🙏 Acknowledgments

- Clerk for authentication services
- Cloudinary for file storage
- MongoDB for database
- React and Node.js communities
- JobPortal123
---

**Note**: This is a final year project demonstrating a full-stack job portal application with modern web technologies.
