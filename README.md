# 🌐 Social Media App

A basic real-world working version of a **social media platform**, built with a full-stack approach using modern web technologies. Users can share thoughts and images, like posts, and engage via comments.

## 🚀 Features

- 🔐 User Authentication (Signup/Login)
- 🖼️ Create posts (text or image-based)
- ❤️ Like posts
- 💬 Comment on posts
- 📰 Personalized feed based on followed users
- 🔄 Backend fetching of user data and posts on login

## 🏗️ Tech Stack

- **Frontend**: ReactJS, TailwindCSS
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Communication**: REST APIs
- **Authentication**: JWT-based (or session-based if you've used sessions)
- **File Uploads**: (Optional - if included)

## 🧩 Models Overview

### 1. User
- Username
- Email
- Password (hashed)
- Followers / Following (for feed logic)

### 2. Post
- Description
- Image URL (if any)
- Author reference
- Timestamps

### 3. Comment
- Post reference
- CommentedBy (user)
- Text
- Timestamp

### 4. Like
- Post reference
- LikedBy (user)

## 🔁 Backend Flow

- When a user logs in:
  - Their profile data is fetched
  - Followed users' posts are retrieved from the database
  - Each post is accompanied by its likes and comments via population or separate API calls

## 📦 Folder Structure (Example)

