# SoloLearn Clone - Project Overview

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture Overview](#architecture-overview)
3. [Key Features](#key-features)
4. [Project Structure](#project-structure)
5. [Step-by-Step Setup Guide](#step-by-step-setup-guide)
6. [Core Workflows](#core-workflows)
7. [Technical Highlights](#technical-highlights)
8. [API Endpoints](#api-endpoints)
9. [Database Schema](#database-schema)
10. [Security Features](#security-features)

---

## Project Overview

**SoloLearn Clone** is a comprehensive full-stack online learning platform that replicates and extends the functionality of SoloLearn. It features AI-powered content generation, advanced proctoring capabilities, and a complete learning management system.

### What It Is
A modern educational platform that provides:
- Interactive programming courses
- AI-generated assessments
- Real-time proctoring
- Community features
- Progress tracking and gamification

---

## Architecture Overview

### Frontend Technology Stack
- **Framework**: Vite + React 18 + TypeScript
- **Styling**: Tailwind CSS + Framer Motion
- **State Management**: React Hooks + Context API
- **Routing**: React Router DOM v7
- **UI Components**: Custom components with Radix UI
- **Authentication**: Google OAuth + JWT
- **Code Editor**: Monaco Editor
- **Animations**: Framer Motion

### Backend Technology Stack
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **AI Integration**: Google Gemini AI
- **Authentication**: JWT + bcrypt
- **File Handling**: Multer
- **CORS**: Cross-origin resource sharing
- **Environment**: Node.js with ES modules

---

## Key Features

### 1. Learning Management System
- **Multiple Programming Courses**: 
  - Python
  - JavaScript
  - Java
  - C#
  - C++
  - HTML/CSS
  - SQL
  - React
  - Generative AI
- **Interactive Lessons**: Text-based content with code examples
- **Progress Tracking**: User progress, streaks, achievements
- **Pre-Assessment**: AI-generated skill level tests

### 2. AI-Powered Features
- **Dynamic Quiz Generation**: Uses Gemini AI to create personalized questions
- **Smart Pre-Tests**: Assesses user skill level before course enrollment
- **Adaptive Learning**: Adjusts content based on user performance
- **Content Personalization**: Tailored learning paths

### 3. Proctoring & Security
- **Audio Proctoring**: Microphone monitoring during assessments
- **Screenshot Detection**: Logs suspicious screen capture attempts
- **Face Verification**: Aadhaar KYC integration for identity verification
- **Location Tracking**: Geolocation-based security
- **Screen Recording**: Video capture during assessments

### 4. Interactive Tools
- **Code Editor**: Built-in HTML/CSS/JS editor with Monaco
- **Real-time Quiz**: Live quiz system with timer
- **Discussion Forum**: Community-driven Q&A platform
- **Leaderboard**: Gamification with rankings
- **Code Compiler**: Online code execution

### 5. User Experience
- **Responsive Design**: Mobile-first approach
- **Modern UI**: Clean, intuitive interface
- **Google OAuth**: Social login integration
- **Profile Management**: User profiles with progress tracking
- **Dark/Light Themes**: Customizable appearance

---

## Project Structure

```
sololearn/
├── src/                          # Frontend React App
│   ├── components/               # React Components
│   │   ├── App.tsx              # Main App Component
│   │   ├── PreTest.tsx          # AI Pre-Assessment
│   │   ├── Quiz.tsx             # Audio Proctoring Quiz
│   │   ├── *CourseApp.jsx       # Course Applications
│   │   ├── ui/                  # Reusable UI Components
│   │   ├── data/                # Static Data
│   │   └── ...
│   ├── utils/                   # Utility Functions
│   ├── types/                   # TypeScript Definitions
│   └── main.tsx                 # App Entry Point
├── express-backend/             # Backend API
│   ├── src/
│   │   ├── controllers/         # Business Logic
│   │   │   ├── userController.js
│   │   │   ├── quizController.js
│   │   │   └── videoController.js
│   │   ├── models/              # Database Models
│   │   │   ├── userModel.js
│   │   │   ├── quizModel.js
│   │   │   └── Video.js
│   │   ├── routes/              # API Routes
│   │   │   ├── index.js
│   │   │   ├── aiRoutes.js
│   │   │   └── quizRoutes.js
│   │   └── app.js              # Server Entry Point
├── real_time_quiz/             # Real-time Quiz System
│   ├── frontend/               # Student/Teacher Interfaces
│   └── backend/                # WebSocket Server
└── package.json                # Dependencies
```

---

## Step-by-Step Setup Guide

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud)
- Google Gemini API Key
- Git

### 1. Clone and Install Dependencies

```bash
# Clone the repository
git clone <repository-url>
cd sololearn

# Install frontend dependencies
npm install

# Install backend dependencies
cd express-backend
npm install
```

### 2. Environment Setup

Create `.env` file in `express-backend/` directory:

```env
MONGODB_URI=mongodb://localhost:27017/sololearn
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3000
JWT_SECRET=your_jwt_secret_here
```

### 3. Database Setup

```bash
# Start MongoDB (if using local instance)
mongod

# The application will automatically create collections
# No manual database setup required
```

### 4. Start Development Servers

```bash
# Terminal 1: Start Backend Server
cd express-backend
npm run dev

# Terminal 2: Start Frontend Development Server
npm run dev
```

### 5. Access the Application

- **Frontend Application**: http://localhost:5173
- **Backend API**: http://localhost:3000
- **API Health Check**: http://localhost:3000/

---

## Core Workflows

### User Registration and Authentication
1. User visits landing page
2. Clicks "Sign Up" or "Login"
3. Chooses between email/password or Google OAuth
4. Completes registration process
5. Redirected to dashboard

### Course Learning Journey
1. **Course Discovery**: Browse available courses
2. **Pre-Assessment**: Take AI-generated skill test
3. **Course Enrollment**: Based on assessment results
4. **Lesson Progression**: Complete interactive lessons
5. **Quiz Completion**: Take quizzes with proctoring
6. **Progress Tracking**: Monitor learning progress
7. **Certificate**: Earn completion certificates

### Admin Management
1. **User Management**: View and manage user accounts
2. **Content Management**: Add/edit course content
3. **Proctoring Reports**: Review security incidents
4. **Analytics**: Monitor platform usage

---

## Technical Highlights

### Performance Optimizations
- **Lazy Loading**: Components loaded on demand
- **Code Splitting**: Optimized bundle sizes
- **Caching**: Efficient data caching strategies
- **Image Optimization**: Compressed and responsive images

### Security Measures
- **JWT Authentication**: Secure token-based auth
- **Password Hashing**: bcrypt for password security
- **CORS Protection**: Cross-origin request security
- **Input Validation**: Server-side validation
- **Rate Limiting**: API request throttling

### Scalability Features
- **Modular Architecture**: Easy to extend and maintain
- **Database Indexing**: Optimized queries
- **API Versioning**: Future-proof API design
- **Microservices Ready**: Can be split into services

---

## API Endpoints

### Authentication
- `POST /api/signup` - User registration
- `POST /api/login` - User login
- `POST /api/register` - Aadhaar registration
- `POST /api/kyc` - Aadhaar verification

### User Management
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/:id` - Update user
- `POST /api/progress` - Save learning progress
- `GET /api/progress/:userId/:courseId` - Get user progress

### Quiz and Assessment
- `POST /api/generate-question` - Generate AI questions
- `POST /api/quiz` - Submit quiz answers
- `GET /api/leaderboard` - Get leaderboard data

### Security and Proctoring
- `POST /api/screenshot-attempt` - Log screenshot attempts
- `POST /api/videos` - Upload proctoring videos
- `POST /api/location` - Track user location

---

## Database Schema

### User Model
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed),
  progress: [{
    courseId: String,
    completedLessons: [String],
    score: Number,
    lastAccessed: Date
  }],
  streak: {
    currentStreak: Number,
    longestStreak: Number,
    lastActiveDate: Date
  },
  screenshotAttempts: [{
    timestamp: Date,
    reason: String
  }],
  aadhaarData: {
    aadhaarNumber: String,
    verified: Boolean
  }
}
```

### Quiz Model
```javascript
{
  question: String,
  options: [String],
  correctAnswer: String,
  courseId: String,
  difficulty: String,
  createdAt: Date
}
```

---

## Security Features

### Proctoring System
- **Audio Monitoring**: Continuous microphone recording during assessments
- **Screenshot Detection**: Logs unauthorized screen captures
- **Face Verification**: Biometric identity verification
- **Location Tracking**: Geolocation-based security
- **Screen Recording**: Video capture of assessment sessions

### Data Protection
- **Encryption**: Sensitive data encrypted at rest
- **Secure Transmission**: HTTPS for all communications
- **Privacy Compliance**: GDPR-ready data handling
- **Access Control**: Role-based permissions

---

## Future Enhancements

### Planned Features
- **Mobile App**: React Native mobile application
- **Advanced Analytics**: Detailed learning analytics
- **Live Coding**: Real-time collaborative coding
- **AI Tutoring**: Personalized AI learning assistant
- **Enterprise Features**: Corporate training modules

### Technical Improvements
- **Microservices**: Split into independent services
- **Caching Layer**: Redis for improved performance
- **CDN Integration**: Global content delivery
- **Real-time Features**: WebSocket implementation
- **Testing Suite**: Comprehensive test coverage

---

## Conclusion

The SoloLearn Clone project represents a modern, feature-rich online learning platform that combines cutting-edge technologies with user-centric design. With its AI-powered features, comprehensive proctoring system, and scalable architecture, it provides an excellent foundation for educational technology solutions.

The project demonstrates proficiency in:
- Full-stack web development
- AI integration
- Security implementation
- User experience design
- Database management
- API development

This platform can serve as a solid foundation for educational institutions, corporate training programs, or as a standalone learning platform.

---

**Document Version**: 1.0  
**Last Updated**: January 2025  
**Author**: Development Team
