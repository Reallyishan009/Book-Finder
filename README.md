# 📖 Book Finder

A modern, full-stack book search application designed for college students to discover, search, and manage academic books. Built with React and Node.js, featuring intelligent search capabilities, personalized recommendations, and seamless user experience.

Live app: https://book-finder-omega-ten.vercel.app/

## 🎯 Overview

Book Finder is a comprehensive web application that helps students find academic books through the Open Library API. The application provides advanced search functionality with real-time autocomplete, trending book discovery, favorites management, and personalized recommendations based on user preferences.

## ✨ Key Features

- **🔍 Intelligent Search**: Multi-type search (title, author, subject, ISBN) with real-time autocomplete suggestions
- **📈 Trending Discovery**: Books from a randomly picked academic subject (computer science, maths, psychology, history, literature, physics, biology, economics)
- **❤️ Favorites Management**: Save, organize, and export favorite books with persistent storage
- **🎯 Recommendations**: Suggestions pulled from a random subject among your favorites, sorted by rating
- **⚡ Quick Access**: One-click searches for popular academic categories
- **📱 Responsive Design**: Seamless experience across desktop, tablet, and mobile devices
- **📥 Export Functionality**: Download favorites list as JSON for external use

## 🛠️ Technology Stack

### Frontend
- **React 18** - Modern component-based UI library with hooks
- **Vite** - Next-generation frontend build tool for fast development
- **CSS3** - Custom styling with gradients, animations, and responsive design
- **LocalStorage API** - Client-side data persistence for favorites

### Backend & API
- **Node.js** - JavaScript runtime for server-side development
- **Express.js** - Minimal web application framework
- **Vercel Serverless Functions** - Scalable API endpoints for production
- **Open Library API** - Comprehensive book database integration

### Development & Deployment
- **Vercel** - Modern deployment platform with serverless architecture
- **Git** - Version control and collaboration
- **npm** - Package management and build scripts

## 🚀 Run locally

Needs Node.js 18+.

```bash
npm install
cd client && npm install && cd ../server && npm install && cd ..
npm run dev        # API on :5001 and web app on http://localhost:3000
```

No API keys needed; book data comes from Open Library.

## 🏗️ Architecture

### Project Structure
```
book-finder/
├── client/                # React frontend application
│   ├── src/               # Source code
│   │   ├── App.jsx       # Main component
│   │   ├── main.jsx      # Entry point
│   │   └── index.css     # Styles
│   ├── dist/              # Production build output
│   └── package.json       # Frontend dependencies
├── server/                # Express.js backend for local development
│   ├── index.js          # API server with all routes
│   └── package.json      # Backend dependencies
├── api/                   # Vercel serverless versions of the routes (health, books/*)
├── package.json          # Root scripts (dev, build, start)
└── vercel.json           # Deployment configuration
```

### API Endpoints
- `GET /api/health` - Application health status
- `GET /api/books/search?q=&type=&limit=` - Search; `type` is `general`, `title`, `author`, `subject` or `isbn`
- `GET /api/books/trending` - Books from a random academic subject
- `GET /api/books/recommendations?subjects=a,b` - Books for one random subject from the list

## 🌐 External Integrations

### Open Library API
- **Endpoint**: `https://openlibrary.org/search.json`
- **Features**: Comprehensive book metadata, cover images, ratings
- **Benefits**: Free access, no authentication required, extensive database
- **Data**: Author information, publication dates, subjects, ISBN lookup

## 🎨 Design Philosophy

- **User-Centric**: Designed specifically for college students' academic needs
- **Performance-First**: Optimized loading times and responsive interactions
- **Accessibility**: Clean, intuitive interface with proper contrast and navigation
- **Modern Aesthetics**: Red and black gradient theme with smooth animations

## 🚀 Deployment

The application is configured for seamless deployment on Vercel with:
- **Static client build** served from `client/dist`
- **Serverless Functions** for scalable API endpoints
- **CDN Distribution** for global content delivery
- **Automatic HTTPS** and custom domain support

## 🎓 Technical Highlights

This project demonstrates modern web development practices including:
- **Full-Stack Architecture** with separated concerns
- **RESTful API Design** with proper HTTP methods and status codes
- **State Management** using React hooks
- **Asynchronous Programming** with async/await patterns
- **Responsive Web Design** with mobile-first approach
- **Performance Optimization** with debounced search
- **Error Handling** with graceful fallbacks and user feedback

## 📊 Performance Features

- **Debounced Search**: 300ms delay to optimize API calls
- **Persistence**: LocalStorage for favorites
- **Optimized Builds**: Vite production build

---

**Built with ❤️ for students, by Ishan Tripathi** 📚✨
