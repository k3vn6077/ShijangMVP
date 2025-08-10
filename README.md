# ShiJang - AI-Powered Marketplace

## Phase 1: Firebase Authentication Setup

### 🔥 Firebase Configuration Required

To use the authentication system, you need to set up Firebase:

1. **Create a Firebase Project:**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Click "Add Project" and follow the setup wizard
   - Choose a unique project name (e.g., "shijiang-marketplace")

2. **Enable Authentication:**
   - In Firebase Console, go to "Authentication" > "Sign-in method"
   - Enable "Email/Password" provider
   - Click "Save"

3. **Get Firebase Config:**
   - Go to Project Settings (gear icon)
   - Scroll down to "Your apps" section
   - Click "Web" icon to add a web app
   - Register your app with a name (e.g., "ShiJang Web")
   - Copy the Firebase config object

4. **Update Firebase Config:**
   - Open `src/firebase/config.js`
   - Replace the placeholder values with your actual Firebase config:

```javascript
const firebaseConfig = {
  apiKey: "your-actual-api-key",
  authDomain: "your-project-id.firebaseapp.com",
  projectId: "your-actual-project-id", 
  storageBucket: "your-project-id.appspot.com",
  messagingSenderId: "123456789012",
  appId: "your-actual-app-id"
};
```

### 🚀 Running the Application

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

### 📱 Current Features

- **User Registration**: Email/password signup with validation
- **User Login**: Secure authentication with Firebase
- **Protected Routes**: Authentication-based navigation
- **User Dashboard**: Personalized experience for logged-in users
- **Responsive Design**: Mobile-friendly UI
- **Error Handling**: Comprehensive Firebase error messages

### 🛣️ Available Routes

- `/` - Home page (shows different content for authenticated users)
- `/signup` - User registration
- `/login` - User login

### 🎨 UI Features

- Beautiful gradient backgrounds
- Centered card layouts for forms
- Loading states and animations
- Error message display
- Responsive design for all screen sizes

### 🔧 Tech Stack

- **Frontend**: React 18 + Vite
- **Authentication**: Firebase Auth
- **Routing**: React Router DOM
- **Styling**: Custom CSS with modern design
- **Icons**: Font Awesome

### 📋 Next Steps (Phase 2)

Once authentication is working:
1. Add user profile management
2. Create item listing functionality
3. Implement photo upload
4. Set up Firestore database
5. Add marketplace view

### 🐛 Troubleshooting

**If you see authentication errors:**
1. Check that Firebase config is properly set
2. Ensure Email/Password provider is enabled in Firebase Console
3. Verify your domain is added to Firebase authorized domains

**If the app doesn't load:**
1. Run `npm install` to ensure all dependencies are installed
2. Check browser console for any error messages
3. Make sure you're using Node.js version 16 or higher
