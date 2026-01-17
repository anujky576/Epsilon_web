# 🎯 Epsilon - AI-Powered Brand Intelligence Platform

<div align="center">

**Advanced AI-driven brand analysis, compliance monitoring, and intelligent content generation**

[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19.2-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue.svg)](https://www.typescriptlang.org/)
[![Express](https://img.shields.io/badge/Express-4.21-lightgrey.svg)](https://expressjs.com/)

</div>

---

## 📋 Overview

Epsilon is a comprehensive brand intelligence platform that leverages cutting-edge AI to help organizations maintain brand consistency, analyze brand drift, and generate compliant creative content. The platform combines Google's Gemini AI with an intuitive React-based interface to deliver actionable brand insights.

### ✨ Key Features

- **🔍 Brand DNA Audit** - Deep analysis of brand guidelines with automated drift detection
- **📊 Brand Compliance Analysis** - Real-time monitoring of brand adherence and deviation tracking
- **⚖️ Brand Comparison** - Side-by-side brand analysis with symmetry metrics
- **🎬 AI Reel Generator** - Intelligent video prompt generation aligned with brand guidelines
- **🔐 Secure Authentication** - Protected access with JWT-based authentication
- **📈 Analytics Dashboard** - Comprehensive visualization of brand health metrics

---

## 🏗️ Architecture

```
Epsilon_web/
├── backend/          # Express.js REST API with AI integration
│   ├── src/
│   │   ├── controllers/     # Request handlers
│   │   ├── services/        # Business logic & AI services
│   │   ├── routes/          # API route definitions
│   │   ├── middleware/      # Auth, validation, error handling
│   │   └── utils/           # Logging and response utilities
│   └── package.json
│
└── frontend/         # React + TypeScript + Vite SPA
    ├── views/               # Main application views
    ├── components/          # Reusable UI components
    ├── context/             # React context providers
    ├── services/            # API client services
    └── package.json
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18.0.0 or higher
- **npm** or **yarn**
- **Gemini API Key** ([Get one here](https://makersuite.google.com/app/apikey))

### 1️⃣ Clone & Install

```bash
# Clone the repository
git clone <your-repo-url>
cd Epsilon_web

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 2️⃣ Configure Environment

#### Backend Configuration

Create a `.env` file in the `backend/` directory:

```env
# Server Configuration
PORT=3001
NODE_ENV=development

# AI API Keys
GEMINI_API_KEY=your_gemini_api_key_here

# CORS Settings
FRONTEND_URL=http://localhost:5173

# Authentication
JWT_SECRET=your_jwt_secret_here
```

#### Frontend Configuration

Create a `.env.local` file in the `frontend/` directory:

```env
VITE_API_URL=http://localhost:3001
GEMINI_API_KEY=your_gemini_api_key_here
```

### 3️⃣ Run the Application

Open two terminal windows:

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```
Backend will start on `http://localhost:3001`

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```
Frontend will start on `http://localhost:5173`

### 4️⃣ Access the Application

Open your browser and navigate to:
```
http://localhost:5173
```

---

## 📡 API Documentation

### Health Endpoints

```http
GET /api/health              # Server health check
GET /api/health/ready        # Readiness probe
```

### Brand Analysis Endpoints

```http
POST /api/brand-analysis/audit           # Run brand DNA audit
POST /api/brand-analysis/drift           # Analyze brand drift
GET  /api/brand-analysis/results/:id     # Get analysis results
```

### Brand Comparison Endpoints

```http
POST /api/comparison                     # Compare two brands
GET  /api/comparison/:id                 # Get comparison results
```

### Reel Generation Endpoints

```http
POST /api/reel/generate                  # Generate video prompts
```

### Authentication Endpoints

```http
POST /api/auth/login                     # User login
POST /api/auth/register                  # User registration
GET  /api/auth/verify                    # Verify JWT token
```

---

## 🛠️ Development

### Backend Development

```bash
cd backend

# Run with hot reload
npm run dev

# Run in production mode
npm start

# Run tests
npm test
```

### Frontend Development

```bash
cd frontend

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Code Structure

#### Backend Services

- **`gemini.service.js`** - Google Gemini AI integration
- **`brandAnalysis.service.js`** - Brand analysis logic
- **`video.service.js`** - Video content processing

#### Frontend Views

- **`WorkflowSelector.tsx`** - Main workflow selection interface
- **`BrandComplianceView.tsx`** - Brand compliance dashboard
- **`ComparisonView.tsx`** - Brand comparison interface
- **`ReelGenerator.tsx`** - Video reel generation
- **`HeroScene.tsx`** - Landing page hero section

---

## 🔒 Security Features

- **Helmet.js** - Security headers and protection
- **Rate Limiting** - API request throttling
- **CORS** - Configurable cross-origin resource sharing
- **Input Validation** - Zod schema validation
- **JWT Authentication** - Secure token-based auth
- **Environment Variables** - Sensitive data protection

---

## 📦 Tech Stack

### Backend
- **Runtime:** Node.js 18+
- **Framework:** Express.js
- **AI Integration:** Google Generative AI (Gemini)
- **Validation:** Zod
- **File Upload:** Multer
- **Security:** Helmet, CORS, Rate Limiting

### Frontend
- **Framework:** React 19.2
- **Language:** TypeScript 5.8
- **Build Tool:** Vite 6.2
- **AI Integration:** @google/genai
- **Styling:** Tailwind CSS (implied from className usage)

---

## 🌐 Deployment

### Backend Deployment

1. Build the application:
   ```bash
   cd backend
   npm install --production
   ```

2. Set environment variables on your hosting platform

3. Start the server:
   ```bash
   npm start
   ```

### Frontend Deployment

1. Build the application:
   ```bash
   cd frontend
   npm run build
   ```

2. Deploy the `dist/` folder to your hosting service (Vercel, Netlify, etc.)

3. Configure environment variables in your hosting dashboard

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is proprietary software. All rights reserved.

---

## 🆘 Support

For issues, questions, or feature requests, please:
- Open an issue on GitHub
- Contact the development team
- Check the documentation

---

## 🙏 Acknowledgments

- **Google Gemini AI** for powerful language model capabilities
- **React Community** for excellent frontend tools
- **Express.js** for robust backend framework

---

<div align="center">

**Built with ❤️ using AI-powered innovation**

[Website](https://your-website.com) • [Documentation](https://docs.your-website.com) • [Support](mailto:support@your-email.com)

</div>
