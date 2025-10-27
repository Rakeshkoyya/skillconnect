# 🚀 SkillConnect Platform - Complete Setup Guide

Follow this step-by-step guide to get your SkillConnect platform running locally and see it live in action.

## 📋 Prerequisites

Before starting, ensure you have:
- Windows 10/11 (since you're using PowerShell)
- Internet connection
- A modern web browser (Chrome, Firefox, Edge)

## 🔧 Step 1: Install Required Tools

### Install Python 3.11+

1. **Download Python**:
   - Go to https://python.org/downloads/
   - Download Python 3.11 or later
   - **IMPORTANT**: Check "Add Python to PATH" during installation

2. **Verify Installation**:
   ```powershell
   python --version
   # Should show: Python 3.11.x or later
   ```

### Install UV Package Manager

1. **Install UV** (faster than pip):
   ```powershell
   powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

2. **Restart PowerShell** and verify:
   ```powershell
   uv --version
   # Should show: uv x.x.x
   ```

### Install Git (if not already installed)

1. **Download Git**:
   - Go to https://git-scm.com/download/win
   - Install with default settings

2. **Verify Installation**:
   ```powershell
   git --version
   # Should show: git version x.x.x
   ```

## 📁 Step 2: Get the Project Code

1. **Navigate to your desired directory**:
   ```powershell
   cd C:\Users\$env:USERNAME\Documents
   ```

2. **The project is already in your github-project folder**:
   ```powershell
   cd github-project\skill-connect
   ```

3. **Verify you're in the right directory**:
   ```powershell
   ls
   # You should see: main.py, pyproject.toml, app/, etc.
   ```

## 🗄️ Step 3: Setup Supabase Database

### Create Supabase Account & Project

1. **Go to Supabase**:
   - Visit https://supabase.com
   - Click "Start your project"
   - Sign up with GitHub/Google (recommended)

2. **Create New Project**:
   - Click "New Project"
   - Choose organization (or create one)
   - Project name: `skillconnect`
   - Database password: Generate a strong password (save it!)
   - Region: Choose closest to you
   - Click "Create new project"
   - Wait 2-3 minutes for setup

3. **Get Your Credentials**:
   - Go to Project Settings → API
   - Copy the following:
     - **Project URL** (looks like: https://xxxxx.supabase.co)
     - **Anon key** (starts with: eyJhbGci...)

### Setup Database Schema

1. **Open SQL Editor**:
   - In Supabase dashboard, click "SQL Editor"
   - Click "New query"

2. **Create Tables**:
   ```sql
   -- Users table
   CREATE TABLE users (
       id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
       email VARCHAR UNIQUE NOT NULL,
       name VARCHAR NOT NULL,
       bio TEXT,
       skills TEXT,
       hashed_password VARCHAR NOT NULL,
       created_at TIMESTAMP DEFAULT NOW(),
       updated_at TIMESTAMP DEFAULT NOW()
   );

   -- Posts table  
   CREATE TABLE posts (
       id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
       title VARCHAR NOT NULL,
       description TEXT NOT NULL,
       required_skills TEXT,
       post_type VARCHAR DEFAULT 'idea',
       author_id UUID REFERENCES users(id) ON DELETE CASCADE,
       created_at TIMESTAMP DEFAULT NOW(),
       updated_at TIMESTAMP DEFAULT NOW()
   );

   -- Enable Row Level Security
   ALTER TABLE users ENABLE ROW LEVEL SECURITY;
   ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

   -- Create policies for public access (POC setup)
   CREATE POLICY "Users can view all profiles" ON users FOR SELECT USING (true);
   CREATE POLICY "Users can insert their profile" ON users FOR INSERT WITH CHECK (true);
   CREATE POLICY "Users can update own profile" ON users FOR UPDATE USING (true);
   CREATE POLICY "Anyone can view posts" ON posts FOR SELECT USING (true);
   CREATE POLICY "Anyone can create posts" ON posts FOR INSERT WITH CHECK (true);
   CREATE POLICY "Anyone can update posts" ON posts FOR UPDATE USING (true);
   ```

3. **Run the Query**:
   - Click "Run" button
   - You should see "Success. No rows returned"

## ⚙️ Step 4: Configure Environment Variables

1. **Create Environment File**:
   ```powershell
   cd C:\Users\$env:USERNAME\Documents\github-project\skill-connect
   copy env.template .env
   ```

2. **Edit .env File**:
   ```powershell
   notepad .env
   ```

3. **Add Your Supabase Credentials**:
   ```env
   # Supabase Configuration (REPLACE WITH YOUR VALUES)
   SUPABASE_URL=https://your-project-id.supabase.co
   SUPABASE_KEY=your_anon_key_here

   # JWT Configuration  
   JWT_SECRET=your_super_secret_key_change_this_in_production_256_bits
   JWT_ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=30

   # Application
   ENVIRONMENT=development
   ```

   **Replace**:
   - `your-project-id.supabase.co` with your actual Supabase URL
   - `your_anon_key_here` with your actual anon key
   - Save and close notepad

## 📦 Step 5: Install Dependencies

1. **Install Python Dependencies**:
   ```powershell
   uv sync
   ```
   
   This will:
   - Create a virtual environment
   - Install all required packages (FastAPI, FastHTML, etc.)
   - Take 1-2 minutes

2. **Verify Installation**:
   ```powershell
   uv pip list
   # Should show: fastapi, fasthtml, supabase, etc.
   ```

## 🚀 Step 6: Start the Application

1. **Run the Server**:
   ```powershell
   uv run uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

2. **Wait for Startup**:
   You should see:
   ```
   INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
   INFO:     Started reloader process
   INFO:     Started server process
   INFO:     Waiting for application startup.
   INFO:     Application startup complete.
   ```

## 🌐 Step 7: View Your Live Application

### Open in Browser

1. **Main Application**:
   - Open browser and go to: http://localhost:8000
   - You should see the SkillConnect homepage!

2. **API Documentation**:
   - Visit: http://localhost:8000/docs
   - Interactive API documentation

### Test the Application

1. **Register a New User**:
   - Click "Sign up here" on the homepage
   - Fill out the registration form:
     - Name: Your Name
     - Email: test@example.com
     - Password: password123
     - Bio: I'm a developer looking to collaborate
     - Skills: Python, FastAPI, Web Development
   - Click "Create Account"

2. **Login**:
   - Use the credentials you just created
   - You should be redirected to the home page (logged in)

3. **Create a Post**:
   - Click "Post New Opportunity"
   - Fill out the form:
     - Title: "Building a SaaS Platform"
     - Description: "Looking for a frontend developer to help build a new SaaS product..."
     - Required Skills: React, TypeScript, UI/UX Design
     - Post Type: Started Business
   - Click "Post Opportunity"

4. **Browse Features**:
   - Visit "Opportunities" to see all posts
   - Visit "Users" to see all registered users
   - Visit "Profile" to see your profile

## 🎉 Success! Your Application is Live

You should now see:
- ✅ Working homepage with navigation
- ✅ User registration and login
- ✅ User profiles with skills
- ✅ Post creation and viewing
- ✅ Responsive design on mobile/desktop

## 🔧 Troubleshooting

### Common Issues:

1. **"Module not found" errors**:
   ```powershell
   # Reinstall dependencies
   uv sync --reinstall
   ```

2. **"Connection refused" to Supabase**:
   - Check your `.env` file has correct credentials
   - Verify Supabase project is running
   - Check internet connection

3. **"Port already in use"**:
   ```powershell
   # Use different port
   uv run uvicorn main:app --reload --port 8001
   # Then visit: http://localhost:8001
   ```

4. **"Permission denied"**:
   ```powershell
   # Run PowerShell as Administrator
   # Or change execution policy:
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

### Getting Help:

1. **Check the logs** in PowerShell for error messages
2. **Verify environment variables** in `.env` file
3. **Test Supabase connection** in the Supabase dashboard
4. **Restart the server** with Ctrl+C and run again

## 🚀 Next Steps

### Share Your Application:

1. **Local Network Access**:
   ```powershell
   # Find your IP address
   ipconfig
   # Share with others on same network: http://YOUR_IP:8000
   ```

2. **Deploy to Internet** (Free Options):
   - **Railway**: Connect GitHub, deploy in 2 minutes
   - **Render**: Free tier, automatic deployments
   - **Vercel**: Serverless deployment

### Add More Features:
- Email notifications
- Advanced search
- File uploads
- Direct messaging
- Team formation

**Congratulations! 🎉 Your SkillConnect platform is now live and ready for your 500 users!**