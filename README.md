# Research Profile

A comprehensive full-stack web application for managing and displaying academic research profiles, publications, blog posts, and media content. This project consists of a Node.js/Express backend API and a React frontend application.

## 🚀 Project Overview

This is a research profile management system designed for academics and researchers to showcase their work, publications, and research interests. The application features both public-facing pages for visitors and a comprehensive admin panel for content management.

![Researcher Profile Homepage](./images/researcherProfile-home.png)

### Key Features

- **Public Research Profile**: Dynamic homepage showcasing researcher's profile, qualifications, experience, and research interests
- **Publication Management**: Complete CRUD operations for academic publications
- **Blog System**: Full-featured blog with categories, search functionality, and SEO-friendly URLs
- **Media Management**: File upload and management system for images and documents
- **Admin Dashboard**: Comprehensive admin panel for content management
- **User Authentication**: JWT-based authentication with role-based access control
- **Responsive Design**: Mobile-friendly interface built with modern CSS
- **SEO Optimization**: Meta tags, structured URLs, and search functionality
- **Custom Personalized ChatBot**: AI-powered chatbot for enhanced user interaction

![Custom Personalized ChatBot](./images/custom-personalized-chatBot.png)

## 🏗️ Architecture

### Backend (research-api)
- **Framework**: Node.js with Express.js
- **Database**: MySQL with mysql2 driver
- **Authentication**: JWT tokens with bcryptjs for password hashing
- **File Upload**: Multer for handling file uploads
- **Security**: CORS enabled, input validation, SQL injection protection

### Frontend (research-frontend)
- **Framework**: React 18 with Vite build tool
- **Routing**: React Router DOM for client-side routing
- **HTTP Client**: Axios with interceptors for authentication
- **Styling**: Custom CSS with responsive design
- **SEO**: React Helmet for meta tag management
- **Charts**: Recharts for data visualization

## 📁 Project Structure

```
Research Profile - Server Version/
├── research-api/                 # Backend API
│   ├── config/
│   │   └── db.js                 # Database configuration
│   ├── controllers/              # Route controllers
│   │   ├── categoryController.js
│   │   ├── dashboardController.js
│   │   ├── homepageController.js
│   │   ├── mediaController.js
│   │   ├── pageController.js
│   │   ├── postController.js
│   │   ├── publicationController.js
│   │   └── userController.js
│   ├── middleware/
│   │   └── authMiddleware.js     # JWT authentication middleware
│   ├── models/
│   │   └── User.js              # User data model
│   ├── routes/                  # API routes
│   │   ├── categoryRoutes.js
│   │   ├── homepageRoutes.js
│   │   ├── mediaRoutes.js
│   │   ├── pageRoutes.js
│   │   ├── postRoutes.js
│   │   ├── publicationRoutes.js
│   │   └── userRoutes.js
│   ├── uploads/                 # File upload directory
│   ├── server.js               # Main server file
│   └── package.json
├── research-frontend/           # Frontend React app
│   ├── src/
│   │   ├── api/
│   │   │   └── api.js           # Axios configuration
│   │   ├── components/         # React components
│   │   │   ├── AdminIndex.jsx
│   │   │   ├── CategoryPage.jsx
│   │   │   ├── CreatePost.jsx
│   │   │   ├── HomepageDash.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── MediaDashboard.jsx
│   │   │   ├── PublicationsPage.jsx
│   │   │   ├── UserDashboard.jsx
│   │   │   └── ...
│   │   ├── views/              # Page components
│   │   │   ├── Homepage.jsx
│   │   │   ├── ArticlePage.jsx
│   │   │   ├── CategoryPosts.jsx
│   │   │   ├── PublicationsPageView.jsx
│   │   │   └── ...
│   │   ├── App.jsx             # Main app component
│   │   └── main.jsx            # App entry point
│   ├── dist/                   # Built files
│   └── package.json
└── README.md
```


## 🔐 Authentication & Security

### JWT Authentication
- Tokens expire after 1 hour
- Automatic token refresh handling
- Role-based access control (admin/subscriber)

### Security Features
- Password hashing with bcryptjs
- SQL injection protection
- CORS configuration
- Input validation
- File upload restrictions


## 🚀 Deployment

### Backend Deployment
1. Set up production environment variables
2. Configure MySQL database
3. Install dependencies: `npm install --production`
4. Start with PM2 or similar process manager: `npm start`

### Frontend Deployment
1. Build the application: `npm run build`
2. Serve the `dist` folder with a web server (nginx, Apache, etc.)
3. Configure reverse proxy for API calls

### Environment Variables
Ensure the following environment variables are set in production:
- Database connection details
- JWT secret key
- File upload paths
- CORS origins

## 🛠️ Development

### Code Structure
- **MVC Pattern**: Controllers handle business logic, models manage data
- **Middleware**: Authentication and authorization middleware
- **Component-based**: React components for UI elements
- **API Integration**: Centralized API client with interceptors

### Key Technologies
- **Backend**: Express.js, MySQL, JWT, Multer, bcryptjs
- **Frontend**: React, React Router, Axios, React Helmet
- **Build Tools**: Vite, ESLint
- **Styling**: Custom CSS with responsive design

## 📝 Features in Detail

### Blog System
- Rich text content support
- Category management
- Search functionality
- SEO-friendly URLs with slugs
- Featured images
- Post status management (draft/published)

![Blog Section](./images/blog-section.png)

![Blog Article Page](./images/blog-article-page.png)

### Publication Management
- Academic publication tracking
- Citation management
- Publication categorization
- Public display with filtering

![Featured Publication](./images/featured-publication.png)

### Media Management
- File upload with validation
- Image optimization
- File organization
- Public/private file access

![Gallery](./images/Gallery.png)

### Admin Dashboard
- Comprehensive content management
- User administration
- Analytics and statistics
- Bulk operations support

![Research Work](./images/research-work.png)



## 👨‍💻 Author

Rayhan Hosen - https://linkedin.com/in/rayhan-hosen/
