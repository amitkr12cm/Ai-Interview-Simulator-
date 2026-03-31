# AI Interview Simulator

A comprehensive AI-powered interview simulation platform that helps users practice and improve their interview skills through realistic mock interviews with real-time feedback.

## Features

### 🤖 AI-Powered Questions
- Dynamic question generation based on job role and experience level
- Personalized interview scenarios
- Follow-up questions based on previous answers

### 🎤 Speech Recognition
- Real-time speech-to-text conversion
- Audio recording and processing
- Speech pattern analysis

### 📊 Detailed Feedback
- Comprehensive performance evaluation
- Category-wise scoring (communication, content, confidence, clarity)
- Personalized improvement suggestions
- Interview history tracking

### 🔐 User Authentication
- Firebase-based authentication
- Secure user profiles
- Interview history storage

### 🎨 Modern UI/UX
- Responsive design
- Real-time progress tracking
- Intuitive interview interface

## Technology Stack

### Frontend (React)
- **React 18** - Modern UI framework
- **React Router** - Client-side routing
- **Firebase** - Authentication and database
- **Vite** - Fast build tool
- **Tailwind CSS** - Styling framework

### Backend (Node.js)
- **Express.js** - Web framework
- **MongoDB** - Database (optional)
- **OpenAI API** - AI question generation and evaluation
- **Firebase Admin** - Backend authentication
- **Multer** - File upload handling

## Project Structure

```
ai-interview-simulator/
├── client/                         # React Frontend
│   ├── public/
│   ├── src/
│   │   ├── components/             # React components
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Interview.jsx
│   │   │   ├── QuestionCard.jsx
│   │   │   ├── Result.jsx
│   │   │   ├── Navbar.jsx
│   │   │   └── Loader.jsx
│   │   ├── pages/                  # Page components
│   │   │   ├── Home.jsx
│   │   │   ├── Auth.jsx
│   │   │   └── InterviewPage.jsx
│   │   ├── services/               # API services
│   │   │   ├── api.js
│   │   │   ├── firebase.js
│   │   │   └── aiService.js
│   │   ├── context/                # React Context
│   │   │   └── AuthContext.jsx
│   │   ├── hooks/                  # Custom hooks
│   │   │   └── useSpeechToText.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── routes.jsx
│   ├── .env
│   └── package.json
│
├── server/                         # Backend (Node + Express)
│   ├── controllers/                # Route controllers
│   │   ├── interviewController.js
│   │   └── userController.js
│   ├── routes/                     # API routes
│   │   ├── interviewRoutes.js
│   │   └── userRoutes.js
│   ├── services/                   # Business logic
│   │   ├── openaiService.js        # AI question generator
│   │   └── speechService.js        # Speech processing
│   ├── models/                     # Database models
│   │   └── User.js
│   ├── config/                     # Configuration
│   │   └── firebaseAdmin.js       # Firebase backend config
│   ├── middleware/                 # Custom middleware
│   │   └── authMiddleware.js
│   ├── utils/                      # Utility functions
│   │   └── helpers.js
│   ├── app.js
│   ├── server.js
│   ├── .env
│   └── package.json
│
├── README.md
└── .gitignore
```

## Getting Started

### Prerequisites

- Node.js 16+ 
- npm or yarn
- MongoDB (optional, for persistent storage)
- OpenAI API key
- Firebase project setup

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-interview-simulator
   ```

2. **Install client dependencies**
   ```bash
   cd client
   npm install
   ```

3. **Install server dependencies**
   ```bash
   cd ../server
   npm install
   ```

### Configuration

1. **Configure Firebase**
   - Create a Firebase project at https://console.firebase.google.com
   - Enable Authentication (Email/Password)
   - Enable Firestore (optional)
   - Download service account key for backend
   - Update Firebase configuration in both client and server `.env` files

2. **Configure OpenAI**
   - Get API key from https://platform.openai.com
   - Add to server `.env` file

3. **Environment Variables**
   
   **Client (.env)**
   ```
   REACT_APP_API_URL=http://localhost:5000/api
   REACT_APP_FIREBASE_API_KEY=your_firebase_api_key
   REACT_APP_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
   REACT_APP_FIREBASE_PROJECT_ID=your_project_id
   ```
   
   **Server (.env)**
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/ai-interview-simulator
   OPENAI_API_KEY=your_openai_api_key
   JWT_SECRET=your_jwt_secret
   ```

### Running the Application

1. **Start the backend server**
   ```bash
   cd server
   npm run dev
   ```

2. **Start the frontend development server**
   ```bash
   cd client
   npm run dev
   ```

3. **Access the application**
   - Frontend: http://localhost:3000 (or your Vite port)
   - Backend API: http://localhost:5000
   - Health check: http://localhost:5000/health

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile

### Interview
- `POST /api/interview/generate-questions` - Generate interview questions
- `POST /api/interview/submit` - Submit completed interview
- `GET /api/interview/history` - Get interview history
- `POST /api/interview/evaluate-answer` - Evaluate single answer
- `POST /api/interview/process-speech` - Process speech audio

## Usage

1. **Sign up/Login** - Create an account or login with existing credentials
2. **Set up Interview** - Choose job role, difficulty level, and duration
3. **Start Interview** - Answer AI-generated questions using voice or text
4. **Get Feedback** - Receive detailed performance analysis and suggestions
5. **Track Progress** - Monitor improvement over time

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions, please open an issue in the repository or contact the development team.

## Roadmap

- [ ] Video interview support
- [ ] Industry-specific question banks
- [ ] Advanced analytics dashboard
- [ ] Interview coaching features
- [ ] Mobile application
- [ ] Integration with ATS systems
- [ ] Multi-language support
