Smart Bookmark App

A secure, real-time bookmark management application built using Next.js and Supabase, featuring Google OAuth authentication, Row Level Security (RLS), and live updates.

Live Demo: https://smart-bookmark-app-snowy-seven.vercel.app/

GitHub Repository: https://github.com/sowmya03raju/smart-bookmark-app

Features

Google OAuth Authentication (Google Only Login)
Row Level Security (User-specific private bookmarks)
Add bookmarks (Title + URL)
Delete bookmarks
Real-time updates across multiple tabs
Fully deployed on Vercel
Supabase backend (Database + Auth + Realtime)

Tech Stack
Frontend

Next.js (App Router)
TypeScript
Tailwind CSS

Backend
Supabase
PostgreSQL Database
Google OAuth
Row Level Security (RLS)
Realtime Subscriptions

Deployment
Vercel
GitHub

Authentication :
This project uses Google OAuth only, as required in the challenge.

Supabase Authentication → Google Provider enabled
Email/Password provider disabled
Secure OAuth callback configuration
Session management handled via Supabase client

Security Implementation
Row Level Security (RLS)
Each user can only:
View their own bookmarks
Insert their own bookmarks
Delete their own bookmarks

RLS Policy Example:

create policy "Users can view their own bookmarks"
on bookmarks for select
using (auth.uid() = user_id);
This ensures complete data isolation between users.

Real-Time Functionality:

The application subscribes to database changes using Supabase Realtime:
Any insert/delete operation updates all active sessions instantly
Works across multiple tabs or browsers

Database Schema
create table bookmarks (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id) on delete cascade,
  title text not null,
  url text not null,
  created_at timestamp with time zone default now()
);

Local Development Setup
Clone Repository
git clone https://github.com/sowmya03raju/smart-bookmark-app.git
cd smart-bookmark-app

Install Dependencies:
npm install

Create Environment Variables:
Create .env.local in root directory:
NEXT_PUBLIC_SUPABASE_URL=your_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_publishable_key

Run Development Server
npm run dev

Visit:
http://localhost:3000

Deployment:
The application is deployed using Vercel.
Environment variables were configured in Vercel dashboard:

NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY

Challenges Faced & How They Were Resolved
1. Node.js Version Incompatibility
Problem:
The project initially failed during setup because the installed Node.js version (v14.x) was incompatible with the latest version of Next.js, which requires Node.js 18 or higher. This caused dependency installation and project initialization issues.
Resolution:
Upgraded Node.js to the latest LTS version. After updating, the Next.js project was successfully created and dependencies installed without further compatibility issues.

2. Supabase Environment Variables Not Loading
Issue:
The application threw an error:
Error: supabaseUrl is required
This occurred because the .env.local file was either placed in the wrong directory or not detected by Next.js.
Solution:
Ensured that .env.local was created in the project root directory (same level as package.json) and restarted the development server. Once correctly placed, Next.js successfully loaded the environment variables.

3. OAuth Redirect Configuration
Problem:
Google OAuth login required proper configuration of authorized redirect URIs. Incorrect configuration would result in authentication failure.
Resolution:
Registered the Supabase callback URL:
https://<project-id>.supabase.co/auth/v1/callback
in the Google Cloud Console under authorized redirect URIs, ensuring secure and successful authentication.
