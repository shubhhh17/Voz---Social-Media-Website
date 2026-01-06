# Voz - Voice the Change 🎯

A full-stack MERN social media application inspired by Reddit, focused on real-world social issues with voting, commenting, and regional categorization.

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud)
- npm or yarn

### Installation

1. **Clone and navigate to the project:**
   ```bash
   cd w:\Voz
   ```

2. **Install dependencies:**
   ```bash
   # Install all dependencies (client + server)
   npm run install-all
   
   # Or install separately:
   cd server && npm install
   cd ../client && npm install
   ```

3. **Set up environment variables:**
   - Server environment is already configured in `server/.env`
   - Client environment: Create `client/.env` with:
     ```
     REACT_APP_API_URL=http://localhost:5000/api
     ```

4. **Start the application:**
   ```bash
   # Start both client and server
   npm run dev
   
   # Or start separately:
   npm run server  # Backend on port 5000
   npm run client  # Frontend on port 3000
   ```

## 🏗️ Architecture

### Backend (Node.js + Express + MongoDB)
- **Authentication**: JWT-based with bcrypt password hashing
- **Models**: User, Post with voting and comments
- **Routes**: `/api/auth/*`, `/api/posts/*`
- **Middleware**: Auth protection, error handling

### Frontend (React + React Router)
- **Pages**: Login, Feed, Profile, Explore, Settings
- **Components**: PostCard, VoteBox, IssueModal
- **Context**: AuthContext, PostContext for state management
- **Services**: API calls with Axios

## 🔐 Authentication

### User Registration/Login
- **Register**: Username, email, password
- **Login**: Email and password
- **JWT Token**: Stored in localStorage
- **Admin Support**: Predefined admin users in database

### Protected Routes
- All pages except `/login` require authentication
- Automatic redirect to login if not authenticated
- Token validation on every API request

## 📱 Features

### Feed Page (`/` or `/feed`)
- ✅ Display all posts from MongoDB
- ✅ Upvote/downvote functionality
- ✅ "Raise an Issue" modal for creating posts
- ✅ Collapsible sidebar sections
- ✅ Real-time vote count updates
- ✅ Responsive design

### Authentication
- ✅ JWT-based login/register
- ✅ Password hashing with bcrypt
- ✅ Token storage in localStorage
- ✅ Automatic token refresh
- ✅ Admin user support

### Post Management
- ✅ Create posts with title and description
- ✅ Vote on posts (upvote/downvote)
- ✅ View post details
- ✅ Author information display
- ✅ Timestamp formatting

### Navigation
- ✅ React Router v6 implementation
- ✅ PrivateRoute component for protection
- ✅ PublicRoute for login page
- ✅ Navigation between all pages

### UI/UX
- ✅ Modern dark theme design
- ✅ Loading states and error handling
- ✅ Responsive mobile-friendly layout
- ✅ Smooth animations and transitions
- ✅ Professional component styling

## 🛠️ API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user (protected)

### Posts
- `GET /api/posts` - Get all posts
- `GET /api/posts/:id` - Get single post
- `POST /api/posts` - Create post (protected)
- `PUT /api/posts/:id` - Update post (protected)
- `DELETE /api/posts/:id` - Delete post (protected)
- `PATCH /api/posts/:id/vote` - Vote on post (protected)
- `POST /api/posts/:id/comments` - Add comment (protected)

## 📁 Project Structure

```
Voz/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── context/        # React contexts
│   │   ├── services/       # API services
│   │   └── styles/         # CSS styles
│   └── package.json
├── server/                 # Express backend
│   ├── config/            # Database config
│   ├── controllers/       # Route controllers
│   ├── middleware/        # Custom middleware
│   ├── model/            # Mongoose models
│   ├── routes/           # API routes
│   ├── utils/            # Utility functions
│   └── server.js         # Main server file
└── package.json          # Root package.json
```

## 🎨 Styling

The application uses a custom CSS design system with:
- CSS Variables for consistent theming
- Dark theme with modern aesthetics
- Responsive grid layouts
- Smooth animations and transitions
- Professional component styling

## 🔧 Development

### Available Scripts
- `npm run dev` - Start both client and server
- `npm run server` - Start only backend
- `npm run client` - Start only frontend
- `npm run install-all` - Install all dependencies

### Database
- MongoDB connection configured in `server/config/db.js`
- Models defined in `server/model/`
- Automatic password hashing
- Indexes for performance

## 🚀 Deployment

### Backend
1. Set production environment variables
2. Deploy to services like Heroku, Railway, or DigitalOcean
3. Configure MongoDB Atlas for production database

### Frontend
1. Build the React app: `npm run build`
2. Deploy to services like Vercel, Netlify, or AWS S3
3. Update API URL in environment variables

## 🎯 Next Steps

- [ ] Add image upload functionality
- [ ] Implement real-time notifications
- [ ] Add advanced search and filtering
- [ ] Create admin dashboard
- [ ] Add email verification
- [ ] Implement social login (Google/Apple)
- [ ] Add comment threading
- [ ] Create mobile app with React Native

## 📝 Notes

- All authentication is handled client-side with JWT tokens
- Posts are stored in MongoDB with full CRUD operations
- Voting system updates in real-time
- Responsive design works on all screen sizes
- Error handling throughout the application
- Loading states for better UX

---

**Built with ❤️ using MERN Stack**
