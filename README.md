# 🗳️ Online Polling System

A full-stack real-time polling application that allows users to create polls, vote on them, and view live results with percentage breakdowns and animated visualizations.

## 📋 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [API Documentation](#api-documentation)
- [Application Flow](#application-flow)
- [Security Features](#security-features)
- [Screenshots & Usage](#screenshots--usage)

---

## ✨ Features

### Core Functionality
- ✅ **Create Polls**: Create custom polls with multiple options
- ✅ **Vote on Polls**: Interactive voting interface with real-time updates
- ✅ **View Results**: Animated progress bars showing vote percentages
- ✅ **One-Time Voting**: Each user can only vote once per poll
- ✅ **Live Statistics**: Real-time vote counts and percentages

### User Experience
- 🎨 Modern, responsive UI with Tailwind CSS
- 📱 Mobile-friendly design
- ⚡ Fast page loads with Next.js 16 + Turbopack
- 🔄 Smooth animations and transitions
- 💫 Loading states and error handling
- 🎯 Visual feedback for all actions

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: Next.js 16 (React 19)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **HTTP Client**: Fetch API

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB
- **ODM**: Mongoose
- **Middleware**: CORS, Express JSON Parser

---

## 📁 Project Structure

```
online-polling-system/
│
├── backend/                      # Node.js/Express Backend
│   ├── config/
│   │   └── db.js                # MongoDB connection configuration
│   ├── controllers/
│   │   └── pollController.js    # Business logic for poll operations
│   ├── models/
│   │   └── Poll.js             # Mongoose schema for polls
│   ├── routes/
│   │   └── pollRoutes.js       # API route definitions
│   ├── server.js               # Application entry point
│   └── package.json            # Backend dependencies
│
└── frontend/                     # Next.js Frontend
    ├── app/
    │   ├── layout.tsx          # Root layout component
    │   ├── page.tsx            # Home page (poll list)
    │   ├── globals.css         # Global styles
    │   ├── lib/
    │   │   └── api.ts          # API configuration
    │   ├── create/
    │   │   └── page.tsx        # Poll creation page
    │   └── poll/
    │       └── [id]/
    │           └── page.tsx    # Poll voting page
    ├── public/                 # Static assets
    └── package.json            # Frontend dependencies
```

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- npm or yarn package manager

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   
   Create a `.env` file in the `backend` directory:
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/polling-system
   ```
   
   Or use MongoDB Atlas:
   ```env
   PORT=5000
   MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/polling-system
   ```

4. **Start the backend server**
   ```bash
   npm run dev
   ```
   
   Server will run on: `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure API URL**
   
   Edit `app/lib/api.ts` if needed:
   ```typescript
   export const API_URL = "http://localhost:5000/api";
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```
   
   Application will run on: `http://localhost:3000`

---

## 📡 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Endpoints

#### 1. Create Poll
**POST** `/polls`

Creates a new poll with a question and multiple options.

**Request Body:**
```json
{
  "question": "What is your favorite programming language?",
  "options": ["JavaScript", "Python", "Java", "C++"]
}
```

**Response (201):**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "question": "What is your favorite programming language?",
  "options": [
    { "_id": "507f191e810c19729de860ea", "text": "JavaScript", "votes": 0 },
    { "_id": "507f191e810c19729de860eb", "text": "Python", "votes": 0 },
    { "_id": "507f191e810c19729de860ec", "text": "Java", "votes": 0 },
    { "_id": "507f191e810c19729de860ed", "text": "C++", "votes": 0 }
  ],
  "createdAt": "2026-02-05T00:00:00.000Z",
  "updatedAt": "2026-02-05T00:00:00.000Z"
}
```

---

#### 2. Get All Polls
**GET** `/polls`

Retrieves all polls from the database.

**Response (200):**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "question": "What is your favorite programming language?",
    "options": [...],
    "createdAt": "2026-02-05T00:00:00.000Z"
  }
]
```

---

#### 3. Get Poll by ID
**GET** `/polls/:id`

Retrieves a specific poll by its ID.

**Response (200):**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "question": "What is your favorite programming language?",
  "options": [
    { "_id": "507f191e810c19729de860ea", "text": "JavaScript", "votes": 15 },
    { "_id": "507f191e810c19729de860eb", "text": "Python", "votes": 23 }
  ]
}
```

**Response (404):**
```json
{
  "message": "Poll not found"
}
```

---

#### 4. Vote on Poll
**POST** `/polls/:id/vote`

Casts a vote for a specific option in a poll.

**Request Body:**
```json
{
  "optionId": "507f191e810c19729de860ea"
}
```

**Response (200):**
```json
{
  "message": "Vote recorded",
  "poll": {
    "_id": "507f1f77bcf86cd799439011",
    "question": "What is your favorite programming language?",
    "options": [
      { "_id": "507f191e810c19729de860ea", "text": "JavaScript", "votes": 16 }
    ]
  }
}
```

---

#### 5. Get Poll Results
**GET** `/polls/:id/results`

Retrieves formatted results for a poll.

**Response (200):**
```json
{
  "question": "What is your favorite programming language?",
  "results": [
    { "option": "JavaScript", "votes": 16 },
    { "option": "Python", "votes": 23 }
  ]
}
```

---

## 🗃️ Database Schema

### Poll Model
```javascript
{
  question: {
    type: String,
    required: true
  },
  options: [
    {
      text: {
        type: String,
        required: true
      },
      votes: {
        type: Number,
        default: 0
      }
    }
  ],
  timestamps: true  // Adds createdAt and updatedAt
}
```

### Example Document
```json
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "question": "What is your favorite programming language?",
  "options": [
    {
      "_id": ObjectId("507f191e810c19729de860ea"),
      "text": "JavaScript",
      "votes": 16
    },
    {
      "_id": ObjectId("507f191e810c19729de860eb"),
      "text": "Python",
      "votes": 23
    }
  ],
  "createdAt": ISODate("2026-02-05T00:00:00.000Z"),
  "updatedAt": ISODate("2026-02-05T12:30:00.000Z")
}
```

---

## 🔄 Application Flow

### 1. Creating a Poll

```
User navigates to Home Page (/)
         ↓
Clicks "Create New Poll" button
         ↓
Redirected to /create
         ↓
Fills in poll question
         ↓
Adds 2 or more options
         ↓
Clicks "Create Poll"
         ↓
Frontend validates input
         ↓
POST request to /api/polls
         ↓
Backend creates MongoDB document
         ↓
Returns created poll
         ↓
User redirected to Home Page
         ↓
New poll appears in the list
```

### 2. Voting Process

```
User views poll list on Home Page
         ↓
Clicks "Vote Now" on a poll
         ↓
Redirected to /poll/[id]
         ↓
System checks localStorage for previous vote
         ↓
If NOT voted: Buttons enabled
If VOTED: Buttons disabled, info banner shown
         ↓
User clicks an option
         ↓
POST request to /api/polls/:id/vote
         ↓
Backend increments vote count (atomic operation)
         ↓
Returns updated poll data
         ↓
Frontend saves poll ID to localStorage
         ↓
UI updates with new percentages
         ↓
Buttons disabled for this user
         ↓
Success message displayed
```

---

## 🔐 Security Features

### One-Time Voting System

The application implements browser-based vote tracking to prevent multiple votes:

**How It Works:**
1. **localStorage Key**: `votedPolls`
2. **Value**: JSON array of poll IDs
   ```json
   ["507f1f77bcf86cd799439011", "507f191e810c19729de860ea"]
   ```

**Implementation:**
```typescript
// Check if user has voted
const checkIfVoted = () => {
  const votedPolls = localStorage.getItem('votedPolls');
  if (votedPolls) {
    const polls = JSON.parse(votedPolls);
    return polls.includes(pollId);
  }
  return false;
};

// Mark poll as voted
const markAsVoted = () => {
  const votedPolls = localStorage.getItem('votedPolls') || "[]";
  const polls = JSON.parse(votedPolls);
  polls.push(pollId);
  localStorage.setItem('votedPolls', JSON.stringify(polls));
};
```

**User Experience:**
- ✅ Already voted: Blue info banner + disabled buttons
- ✅ Can still view results
- ✅ Prevents accidental multiple votes

**Limitations:**
- Browser-specific (clearing cache resets)
- Not tied to user accounts
- Different browsers = can vote again

**Production Enhancement Suggestions:**
- Implement user authentication (JWT, OAuth)
- Track votes by user ID in database
- Add IP-based rate limiting
- Implement session-based tracking

---

## 🎨 UI Components & Features

### Home Page Features
- **Poll Cards**: Display all available polls
  - Poll question as heading
  - Option count icon
  - Total votes icon
  - "Vote Now" link with arrow animation
- **Create Button**: Prominent call-to-action
- **Loading State**: Animated spinner
- **Empty State**: Friendly message when no polls exist
- **Responsive Grid**: 2 columns on desktop, 1 on mobile

### Create Poll Page Features
- **Question Input**: Text field for poll question
- **Dynamic Options**: 
  - Start with 2 empty fields
  - Add more with "+ Add Option"
  - Remove individual options (min 2 required)
  - Delete icon for each option
- **Validation**:
  - Question required
  - Minimum 2 non-empty options
  - Error messages displayed
- **Form Controls**:
  - "Create Poll" button (primary action)
  - "Cancel" button (returns home)
  - Loading state during submission

### Poll Voting Page Features
- **Header Section**:
  - Poll question (large, bold)
  - Total votes count
  - Number of options
- **Status Banners**:
  - Blue info: "Already voted" message
  - Green success: "Vote recorded successfully"
- **Option Buttons**:
  - Full-width clickable areas
  - Animated progress bars
  - Large percentage display
  - Vote count
  - Hover effects (when enabled)
  - Disabled state (when already voted)
- **Back Button**: Navigation to home

### Design System

**Color Palette:**
- Primary: Indigo 600 (#4F46E5)
- Hover: Indigo 700 (#4338CA)
- Background: Blue 50 to Indigo 100 gradient
- Success: Green 50-700
- Info: Blue 50-700
- Error: Red 50-700

**Typography:**
- Font Family: Geist Sans
- Headings: Bold, large sizes
- Body: Medium weight, comfortable reading size

**Animations:**
- Button hover: Scale 1.05
- Button active: Scale 0.95
- Progress bars: Width transition 500ms
- Loading spinners: Continuous rotation
- Success banners: Pulse animation

---

## 📱 Responsive Design

### Breakpoints
- **Mobile**: < 768px (single column)
- **Tablet**: 768px - 1024px (adaptive layout)
- **Desktop**: > 1024px (2-column grid)

### Mobile Optimizations
- Touch-friendly button sizes (min 44x44px)
- Simplified navigation
- Single column layout
- Larger text for readability
- Optimized spacing for small screens

---

## 🧪 Testing the Application

### Manual Testing Checklist

**Poll Creation:**
- [ ] Create poll with 2 options
- [ ] Create poll with 5+ options
- [ ] Try creating without question (should fail)
- [ ] Try creating with 1 option (should fail)
- [ ] Add and remove options dynamically
- [ ] Cancel and return to home

**Voting:**
- [ ] Vote on a poll
- [ ] Verify vote count increases
- [ ] Verify percentage updates
- [ ] Refresh page - buttons should be disabled
- [ ] Try voting again (should be prevented)
- [ ] View results without voting

**Navigation:**
- [ ] Navigate between pages
- [ ] Use back buttons
- [ ] Direct URL access to poll pages

---

## 🐛 Troubleshooting

### Backend Issues

**Problem**: MongoDB connection fails
```
Solution: 
1. Check if MongoDB is running
2. Verify MONGO_URI in .env
3. Check network/firewall settings
4. For Atlas: Whitelist your IP address
```

**Problem**: Port 5000 already in use
```
Solution:
1. Change PORT in .env file
2. Update API_URL in frontend/app/lib/api.ts
3. Or kill process using port 5000:
   Windows: netstat -ano | findstr :5000
            taskkill /PID <PID> /F
```

### Frontend Issues

**Problem**: Port 3000 already in use
```
Solution:
Next.js will automatically use port 3001
Or manually specify: npm run dev -- -p 3002
```

**Problem**: API calls failing
```
Solution:
1. Verify backend is running
2. Check API_URL in app/lib/api.ts
3. Check browser console for CORS errors
4. Verify backend CORS configuration
```

**Problem**: Votes not preventing
```
Solution:
1. Check browser localStorage
2. Clear localStorage: localStorage.removeItem('votedPolls')
3. Check browser console for errors
```

---

## 🚀 Deployment

### Backend Deployment (Example: Heroku/Railway)

1. **Set environment variables**
   ```
   MONGO_URI=<production_mongodb_url>
   PORT=5000
   ```

2. **Update CORS settings** in `server.js`:
   ```javascript
   app.use(cors({
     origin: 'https://your-frontend-domain.com'
   }));
   ```

### Frontend Deployment (Example: Vercel)

1. **Update API URL** in `app/lib/api.ts`:
   ```typescript
   export const API_URL = "https://your-backend-domain.com/api";
   ```

2. **Build the application**:
   ```bash
   npm run build
   ```

3. **Deploy**:
   - Push to GitHub
   - Connect to Vercel
   - Deploy automatically

---

## 📈 Future Enhancements

### Suggested Features
- [ ] **User Authentication**: JWT-based login system
- [ ] **Poll Management**: Edit/delete polls by creator
- [ ] **Expiration Dates**: Set poll closing dates
- [ ] **Private Polls**: Share-only polls with unique links
- [ ] **Poll Categories**: Organize polls by topics
- [ ] **Real-time Updates**: WebSocket for live results
- [ ] **Charts**: Pie charts, bar graphs for results
- [ ] **Share Buttons**: Social media integration
- [ ] **Comments**: Discussion on polls
- [ ] **Search & Filter**: Find specific polls
- [ ] **Admin Dashboard**: Manage all polls
- [ ] **Vote Analytics**: Track voting patterns

### Technical Improvements
- [ ] Server-side rendering (SSR)
- [ ] API rate limiting
- [ ] Input sanitization
- [ ] Unit tests (Jest, React Testing Library)
- [ ] E2E tests (Playwright, Cypress)
- [ ] Docker containerization
- [ ] CI/CD pipeline
- [ ] Performance monitoring
- [ ] Error tracking (Sentry)
- [ ] Database indexing

---

## 📄 License

This project is created for educational purposes as part of an internship at Infomatics Labs.

---

## 👨‍💻 Developer

**Name**: Goddati Jyothi  
**Internship**: Infomatics Labs  
**Project**: Online Polling System  
**Date**: February 2026

---

## 📞 Support

For issues or questions:
1. Check the Troubleshooting section
2. Review the API Documentation
3. Verify environment configuration
4. Check MongoDB connection
5. Clear browser cache and localStorage

---

## 🎯 Quick Start Commands

```bash
# Backend
cd backend
npm install
# Create .env with MONGO_URI
npm run dev

# Frontend (new terminal)
cd frontend
npm install
npm run dev

# Open browser
http://localhost:3000
```

---

**Happy Polling! 🗳️✨**
