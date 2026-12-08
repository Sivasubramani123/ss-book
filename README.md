# SS Book — Full-Stack Social Media Platform

**SS Book** is a full-stack, responsive social media platform built with **React**, **Tailwind CSS**, **Node.js**, **Express.js**, **MongoDB (Mongoose)**, and **Socket.IO**.

## Features

- **Authentication & Security**: Registration & Login with validation, bcrypt password hashing, JWT authentication, "Remember Me" persistence, Helmet, CORS, rate limiting, and NoSQL injection sanitization.
- **News Feed & Post Creation**: Infinite-scroll feed, multi-image and video uploads (with `sharp` image optimization), audience selector (`public`, `friends`, `private`), location & feeling tags, post editing & deletion, and bookmarking (`Saved Posts`).
- **Reactions & Comments**: 6 reactions (`Like`, `Love`, `Haha`, `Wow`, `Sad`, `Angry`) with real-time Socket.IO updates, reaction breakdown modal, nested comment replies, comment likes, edit & delete.
- **Post Sharing**: Share posts to your timeline with an optional message and audience control, preserving original author attribution.
- **Friends & Profiles**: Cover photo and avatar uploads, About details, Privacy settings, Friend Requests (send/accept/reject/cancel), My Friends list, mutual friends counts, and People You May Know suggestions.
- **Real-Time Messenger**: Dedicated chat interface with Socket.IO live messaging, image attachments, typing indicators, online/offline presence, and delivery/read status ticks.
- **Notifications & Global Search**: Real-time notifications for likes, reactions, comments, shares, and friend requests; live search suggestions and paginated search results for users and posts.
- **Stories, Groups, Events & Memories**: 24-hour auto-expiring image/video stories with view tracking, community Groups, Events with RSVP, and Memories.
- **Admin Dashboard**: Protected by role-based authorization (`admin`), displaying platform stats, user suspension controls, reported content moderation, and post removal.

## Project Structure

```
ss book/
├── backend/
│   ├── config/          # MongoDB connection (+ embedded MongoDB fallback)
│   ├── controllers/     # MVC business logic
│   ├── middleware/      # Auth, sanitization, validation, Multer/Sharp uploads
│   ├── models/          # Mongoose schemas (User, Post, Comment, Reaction, etc.)
│   ├── routes/          # Express REST API routes
│   ├── services/        # Socket.IO & notification services
│   ├── utils/           # JWT helper & sample database seeder
│   ├── server.js        # Express + Socket.IO entrypoint
│   └── .env.example
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/  # Navbar, Sidebars, PostCard, CreatePost, StoriesBar, etc.
│       ├── context/     # AuthContext & SocketContext
│       ├── hooks/       # Custom hooks
│       ├── layouts/     # MainLayout
│       ├── pages/       # Feed, Login, Register, Profile, Friends, Messenger, Admin, etc.
│       ├── services/    # Axios API client
│       └── utils/       # Formatters & constants
├── package.json
└── README.md
```

## Setup & Running Locally

1. **Install dependencies**
   ```bash
   npm run install:all
   ```

2. **Environment variables**
   Copy `backend/.env.example` to `backend/.env` and update `MONGO_URI` and `JWT_SECRET` as needed.
   > If a local MongoDB instance is not running on `127.0.0.1:27017` and `USE_MEMORY_DB_FALLBACK=true`, the backend automatically boots an embedded persistent MongoDB instance in `backend/.data/mongo` and seeds sample data on first start.

3. **Seed sample data (optional, also auto-runs if DB is empty)**
   ```bash
   npm run seed
   ```

4. **Start both Backend API & Frontend Dev Server**
   ```bash
   npm run dev
   ```
   - Frontend: `http://localhost:5173`
   - Backend API: `http://localhost:5000`

## Demo Credentials

- **Standard User**: `siva@ssbook.com` / `Password@123` (or `aarav@ssbook.com`, `priya@ssbook.com`)
- **Admin Account**: `admin@ssbook.com` / `Admin@123`
