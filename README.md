# Voz - Voice the Change

A full-stack MERN social media application focused on real-world social issues, featuring voting, commenting, and region-wise categorization.

## 🚀 Features

### Frontend (React)
- **Feed Page**: Browse and interact with social issues
- **Login/Signup**: User authentication with JWT
- **Explore Page**: Advanced filtering and search
- **Profile Page**: User posts, votes, and information
- **Settings Page**: Account management and preferences
- **Responsive Design**: Mobile-friendly interface
- **Real-time Voting**: Upvote/downvote system
- **Collapsible Sidebars**: Trending issues, regional content, and quick actions

### Backend (Node.js + Express + MongoDB)
- **RESTful API**: Complete CRUD operations
- **JWT Authentication**: Secure user sessions
- **MongoDB Integration**: Scalable data storage
- **Vote System**: Real-time vote counting
- **Comment System**: Nested commenting on posts
- **Regional Filtering**: Location-based content
- **Admin Features**: Content moderation capabilities

## 🛠️ Tech Stack

### Frontend
- React 19.2.0
- React Router DOM 7.9.4
- Axios 1.6.0
- Custom CSS with modern design

### Backend
- Node.js
- Express 5.1.0
- MongoDB with Mongoose 8.19.1
- JWT for authentication
- Bcrypt for password hashing
- CORS for cross-origin requests

## 📁 Project Structure

```
voz/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── PostCard.jsx
│   │   │   ├── VoteBox.jsx
│   │   │   └── IssueModal.jsx
│   │   ├── pages/          # Page components
│   │   │   ├── FeedPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── ExplorePage.jsx
│   │   │   ├── ProfilePage.jsx
│   │   │   └── SettingsPage.jsx
│   │   ├── context/        # React Context
│   │   │   ├── AuthContext.js
│   │   │   └── PostContext.js
│   │   ├── services/       # API services
│   │   │   ├── api.js
│   │   │   └── postService.js
│   │   └── styles/         # CSS files
│   │       ├── layout.css
│   │       ├── auth.css
│   │       └── style.css
├── server/                 # Node.js backend
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── postController.js
│   │   └── voteController.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── errorMiddleware.js
│   ├── model/
│   │   ├── User.js
│   │   ├── Post.js
│   │   └── Vote.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── postRoutes.js
│   │   └── voteRoutes.js
│   ├── utils/
│   │   └── generateToken.js
│   └── server.js
└── package.json           # Root package.json for concurrently
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd voz
   ```

2. **Install all dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the `server` directory:
   ```env
   PORT=5000
   NODE_ENV=development
   MONGODB_URI=mongodb://localhost:27017/voz
   JWT_SECRET=your_super_secret_jwt_key_here
   JWT_EXPIRE=7d
   JWT_REFRESH_SECRET=your_refresh_secret_key_here
   JWT_REFRESH_EXPIRE=30d
   CLIENT_URL=http://localhost:3000
   ```

4. **Start MongoDB**
   - Local: Make sure MongoDB is running on your system
   - Atlas: Use your MongoDB Atlas connection string

### Running the Application

#### Development Mode (Recommended)
Run both client and server simultaneously:
```bash
npm run dev
```

This will start:
- Backend server on `http://localhost:5000`
- Frontend React app on `http://localhost:3000`

#### Individual Services

**Backend only:**
```bash
npm run server
```

**Frontend only:**
```bash
npm run client
```

**Production build:**
```bash
npm run build
npm start
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/profile` - Update profile
- `PUT /api/auth/password` - Change password

### Posts
- `GET /api/posts` - Get all posts (with filters)
- `GET /api/posts/:id` - Get single post
- `POST /api/posts` - Create new post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post
- `POST /api/posts/:id/comments` - Add comment
- `GET /api/posts/trending` - Get trending posts
- `GET /api/posts/region/:region` - Get posts by region

### Voting
- `POST /api/votes/:postId` - Vote on post
- `GET /api/votes/:postId` - Get user's vote
- `DELETE /api/votes/:postId` - Remove vote
- `GET /api/votes/:postId/counts` - Get vote counts
- `GET /api/votes/user/history` - Get user's voting history

## 🎯 Key Features Explained

### Voting System
- Users can upvote or downvote posts
- Vote counts update in real-time
- Users can change or remove their votes
- Vote history is tracked

### Regional Content
- Posts can be categorized by region
- Sidebar shows trending regional issues
- Filter posts by specific locations

### User Management
- Secure registration and login
- Profile management with bio and avatar
- Admin privileges for content moderation
- Password change functionality

### Content Management
- Create, edit, and delete posts
- Comment on posts
- Tag posts for better categorization
- Search and filter functionality

## 🎨 UI/UX Features

### Design
- Dark theme with modern aesthetics
- Responsive design for all devices
- Smooth animations and transitions
- Intuitive navigation

### Sidebars
- **Left Sidebar**: Trending issues, regional content, top contributors
- **Right Sidebar**: Trending tags, quick actions, settings shortcuts
- Collapsible sections for better organization

### Post Cards
- Vote buttons with real-time updates
- Author information and timestamps
- Category and region tags
- Comment and share functionality

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Input validation and sanitization
- CORS protection
- Error handling without sensitive data exposure

## 📱 Mobile Responsiveness

The application is fully responsive and works seamlessly on:
- Desktop computers
- Tablets
- Mobile phones
- Various screen sizes

## 🚀 Deployment

### Frontend (Netlify/Vercel)
1. Build the React app: `npm run build`
2. Deploy the `client/build` folder
3. Set environment variables for API URL

### Backend (Heroku/Railway/DigitalOcean)
1. Set up MongoDB Atlas
2. Configure environment variables
3. Deploy the server folder
4. Update CORS settings for production domain

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

## 🆘 Support

For support or questions, please open an issue in the repository.

---

**Voz - Voice the Change** - Empowering communities to raise their voices on important social issues.
