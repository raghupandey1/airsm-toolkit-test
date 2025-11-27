# AI Readiness Skills Mission Toolkit

A do-it-yourself toolkit application for school principals to track and complete actions as recommended in the AI Readiness Skills Mission 2025 toolkit.

## Overview

This application helps school principals:
- Track progress through all phases of the AI Readiness Skills Mission
- Mark actions as completed with date tracking
- View detailed instructions for each action item
- Access social media templates for promoting activities
- Monitor overall mission progress with visual indicators

## Project Structure

```
├── client/                     # Frontend React application
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   │   ├── app-sidebar.tsx # Main navigation sidebar
│   │   │   ├── action-card.tsx # Action item display
│   │   │   ├── phase-card.tsx  # Phase summary cards
│   │   │   ├── progress-ring.tsx # Circular progress indicator
│   │   │   ├── status-badge.tsx # Status indicators
│   │   │   └── theme-toggle.tsx # Dark/light mode toggle
│   │   ├── hooks/
│   │   │   └── use-theme.ts    # Theme management hook
│   │   ├── lib/
│   │   │   ├── toolkit-data.ts # Toolkit content utilities
│   │   │   └── queryClient.ts  # API client configuration
│   │   ├── pages/
│   │   │   ├── dashboard.tsx   # Main dashboard page
│   │   │   ├── phase.tsx       # Phase detail page
│   │   │   └── not-found.tsx   # 404 page
│   │   └── App.tsx             # Main application entry
├── server/                     # Backend Express server
│   ├── routes.ts               # API endpoints
│   └── storage.ts              # In-memory data storage
├── shared/
│   └── schema.ts               # Shared types and toolkit content
└── attached_assets/            # PDF toolkit reference
```

## Mission Phases

The toolkit is organized into 5 phases:

1. **Preparing for the Mission** - Appointing mission head, setting up tracking, warm-up exercises
2. **Step 1: Spread Awareness** - Teacher sessions, posters, student sessions, parent outreach
3. **Step 2: Conduct Audits** (Optional) - School, teachers, students, and parents readiness audits
4. **Step 3: Teach AI Readiness Skills** - DCIM subject, teachers' training, DCIM club, AI Readiness Lab
5. **Successful Completion** - Certificate application and trophy competition

## Tech Stack

- **Frontend**: React, TypeScript, Tailwind CSS, Shadcn/UI
- **Backend**: Express.js, Node.js
- **State Management**: TanStack Query (React Query)
- **Routing**: Wouter
- **Storage**: In-memory storage (MemStorage)

## API Endpoints

- `GET /api/progress` - Get overall mission progress and phase breakdown
- `GET /api/action-progress` - Get all action progress records
- `POST /api/action-progress` - Update action status (not_started, in_progress, completed)

## Running the Application

The application runs with `npm run dev` which starts both the Express backend and Vite frontend on port 5000.

## Features

- **Dashboard**: Overview of mission progress with statistics and phase cards
- **Phase Views**: Detailed action lists for each mission phase
- **Action Tracking**: Mark actions as not started, in progress, or completed
- **Progress Visualization**: Ring charts and progress bars
- **Dark Mode**: Toggle between light and dark themes
- **Social Media Templates**: Copy-ready posts for promoting activities
- **Responsive Design**: Works on desktop and mobile devices
