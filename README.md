# 🌟 CloudDrive - Beautiful Google Drive Clone

A stunning, modern cloud storage platform with exceptional UI/UX design that you'll absolutely love! Built with React, Material-UI, Node.js, and featuring smooth animations and responsive design.

## ✨ Features

- 🎨 **Beautiful Material-UI Design** - Clean, modern interface with smooth animations
- 🔐 **User Authentication** - Secure login/registration system
- 📁 **File Management** - Upload, organize, and manage your files
- 📱 **Responsive Design** - Perfect on desktop, tablet, and mobile
- 🎭 **Smooth Animations** - Powered by Framer Motion
- 🔍 **Grid & List Views** - Switch between different viewing modes
- 🚀 **Fast Performance** - Optimized for speed and efficiency

## 🚀 Quick Start - See Preview

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### 1. Install Dependencies
```bash
# Install root dependencies
npm install

# Install frontend dependencies
cd client && npm install

# Install backend dependencies
cd ../server && npm install
```

### 2. Start the Application
```bash
# From the root directory, run both frontend and backend
npm run dev
```

This will start:
- **Frontend**: http://localhost:3000 (React app)
- **Backend**: http://localhost:5000 (API server)

### 3. View Your Beautiful CloudDrive

Open your browser and go to: **http://localhost:3000**

## 🎯 Demo Login

Use these credentials to test the app:
- **Email**: demo@clouddrive.com
- **Password**: demo123

Or create your own account using the "Sign Up" tab!

## 📸 What You'll See

### Login Screen
- Beautiful animated cloud icon
- Smooth transitions and hover effects
- Clean Material-UI form design
- Toggle between Sign In and Sign Up

### Dashboard
- Welcome message with your name
- Grid and List view options
- File upload and folder creation buttons
- Sample files and folders
- Floating action button
- User menu with avatar

## 🛠 Technology Stack

### Frontend
- **React 18** with TypeScript
- **Material-UI (MUI)** for beautiful components
- **Framer Motion** for smooth animations
- **React Router** for navigation
- **Axios** for API calls

### Backend
- **Node.js** with Express
- **JWT** authentication
- **Multer** for file uploads
- **bcryptjs** for password hashing
- **CORS, Helmet, Rate Limiting** for security

## 📁 Project Structure

```
cloud-drive/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── contexts/       # React contexts
│   │   └── App.tsx        # Main app component
├── server/                 # Node.js backend
│   ├── index.js           # Server entry point
│   └── package.json       # Backend dependencies
├── uploads/               # File storage directory
└── package.json          # Root package file
```

## 🎨 UI/UX Highlights

- **Modern Design**: Clean, minimalist interface inspired by Google Drive
- **Smooth Animations**: Every interaction feels fluid and responsive
- **Beautiful Colors**: Carefully chosen color palette with gradients
- **Responsive Layout**: Works perfectly on all screen sizes
- **Intuitive Navigation**: Easy to use with clear visual hierarchy
- **Hover Effects**: Delightful micro-interactions throughout the app

## 🔧 Development Commands

```bash
# Start both frontend and backend
npm run dev

# Start only frontend
npm run client

# Start only backend
npm run server

# Build for production
npm run build

# Install all dependencies
npm run install-all
```

## 🌈 Customization

The app uses Material-UI theming, so you can easily customize:
- Colors and typography in `client/src/App.tsx`
- Component styles throughout the app
- Animation timings and effects

## 🚀 Next Steps

This is a fully functional foundation! You can extend it with:
- Real database integration (MongoDB, PostgreSQL)
- File sharing and collaboration features
- Advanced search functionality
- File previews and thumbnails
- Drag and drop file upload
- Folder navigation
- File versioning

## 📝 License

MIT License - feel free to use this beautiful CloudDrive for your projects!

---

**Enjoy your beautiful CloudDrive! 🎉**