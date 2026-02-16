

# 🏗️ HabitForge — Complete Actionable Blueprint

---

## 📁 Project Structure

```
habitforge/
├── public/
│   ├── index.html
│   ├── favicon.ico
│   ├── manifest.json
│   └── sw.js                          # Service Worker for push notifications
│
├── netlify/
│   └── functions/
│       ├── ai-coach.js                # Gemini API proxy for chat
│       ├── ai-report.js               # Gemini API proxy for savage reports
│       └── ai-fallback.js             # HuggingFace fallback proxy
│
├── src/
│   ├── index.js                       # Entry point
│   ├── App.jsx                        # Router setup + theme provider
│   │
│   ├── config/
│   │   ├── firebase.js                # Firebase app init + auth + firestore
│   │   └── constants.js               # App-wide constants (categories defaults, etc.)
│   │
│   ├── contexts/
│   │   ├── AuthContext.jsx            # Firebase auth state provider
│   │   ├── ThemeContext.jsx           # Dark/light mode provider
│   │   └── NotificationContext.jsx    # In-app notification state
│   │
│   ├── hooks/
│   │   ├── useAuth.js                 # Auth helper hook
│   │   ├── useHabits.js               # CRUD operations for habits
│   │   ├── useHabitLogs.js            # Log read/write operations
│   │   ├── useTimetable.js            # Timetable CRUD
│   │   ├── useCategories.js           # Custom categories CRUD
│   │   ├── useReports.js              # AI reports read/write
│   │   ├── useAnalytics.js            # Computed analytics data
│   │   ├── useNotifications.js        # Push + in-app notification logic
│   │   └── useAI.js                   # AI coach + report API calls
│   │
│   ├── services/
│   │   ├── firestore.js               # Generic Firestore helpers (add, get, update, delete)
│   │   ├── ai.js                      # Fetch calls to Netlify Functions
│   │   ├── notifications.js           # Service worker registration + push setup
│   │   ├── analytics.js               # Data computation (streaks, rates, scores)
│   │   └── scheduling.js              # Conflict detection + rearrangement logic
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.jsx             # Top nav + notification bell + theme toggle
│   │   │   ├── Sidebar.jsx            # Side navigation (optional, or mobile bottom nav)
│   │   │   ├── Footer.jsx
│   │   │   ├── ProtectedRoute.jsx     # Auth guard wrapper for routes
│   │   │   └── AppLayout.jsx          # Shared layout (navbar + sidebar + outlet)
│   │   │
│   │   ├── auth/
│   │   │   ├── LoginForm.jsx
│   │   │   ├── SignupForm.jsx
│   │   │   └── GoogleSignInButton.jsx
│   │   │
│   │   ├── habits/
│   │   │   ├── HabitCard.jsx          # Single habit display card
│   │   │   ├── HabitList.jsx          # List of all habits with filters
│   │   │   ├── HabitForm.jsx          # Create/edit habit form
│   │   │   ├── HabitScheduleInput.jsx # Per-day time slot configurator
│   │   │   ├── HabitDetailView.jsx    # Full habit detail + history
│   │   │   ├── CategoryBadge.jsx      # Category emoji + name pill
│   │   │   └── CategoryManager.jsx    # Create/edit/delete custom categories
│   │   │
│   │   ├── today/
│   │   │   ├── TodayView.jsx          # Today's habits list
│   │   │   ├── TodayHabitCard.jsx     # One-tap check-off card
│   │   │   ├── ProgressRing.jsx       # Circular progress indicator
│   │   │   └── NotesInput.jsx         # Expandable notes field
│   │   │
│   │   ├── timetable/
│   │   │   ├── TimetableEditor.jsx    # Full timetable management
│   │   │   ├── DaySchedule.jsx        # Single day's class list
│   │   │   └── ClassSlotInput.jsx     # Add/edit class time slot
│   │   │
│   │   ├── dashboard/
│   │   │   ├── DashboardSummary.jsx   # Today's progress summary
│   │   │   ├── ActiveStreaks.jsx       # Top streaks display
│   │   │   ├── WeeklyComparison.jsx   # This week vs last week
│   │   │   ├── AIOneLiner.jsx         # AI personality-driven insight
│   │   │   └── QuickNavCards.jsx      # Navigation cards to other sections
│   │   │
│   │   ├── analytics/
│   │   │   ├── TimePeriodSelector.jsx # Week/Month/Year selector + navigation
│   │   │   ├── ProductivityLineChart.jsx
│   │   │   ├── CompletionHeatmap.jsx  # GitHub-style green squares
│   │   │   ├── StreakCounters.jsx     # Current + longest per habit
│   │   │   ├── CalendarView.jsx       # ✅/❌ per day
│   │   │   ├── SelfLeaderboard.jsx    # AI-scored week/month rankings
│   │   │   ├── AIReportGenerator.jsx  # Generate buttons + disable logic
│   │   │   └── SavedReportsList.jsx   # Past reports viewer
│   │   │
│   │   ├── coach/
│   │   │   ├── CoachChat.jsx          # Chat interface container
│   │   │   ├── ChatMessage.jsx        # Single message bubble
│   │   │   ├── ChatInput.jsx          # Text input + send button
│   │   │   └── CoachAvatar.jsx        # AI personality avatar/icon
│   │   │
│   │   ├── notifications/
│   │   │   ├── NotificationBell.jsx   # Bell icon + badge count
│   │   │   ├── NotificationDropdown.jsx # List of recent notifications
│   │   │   └── NotificationItem.jsx   # Single notification row
│   │   │
│   │   ├── settings/
│   │   │   ├── PersonalitySelector.jsx
│   │   │   ├── ThemeToggle.jsx
│   │   │   ├── NotificationSettings.jsx # Per-type toggles
│   │   │   └── AccountSettings.jsx
│   │   │
│   │   ├── profile/
│   │   │   └── ProfileStats.jsx       # Lifetime stats display
│   │   │
│   │   └── ui/
│   │       ├── Button.jsx
│   │       ├── Card.jsx
│   │       ├── Modal.jsx
│   │       ├── Toggle.jsx
│   │       ├── Spinner.jsx
│   │       ├── EmptyState.jsx
│   │       ├── ErrorBoundary.jsx
│   │       └── Toast.jsx             # Temporary success/error messages
│   │
│   ├── pages/
│   │   ├── LandingPage.jsx           # /
│   │   ├── LoginPage.jsx             # /login
│   │   ├── SignupPage.jsx            # /signup
│   │   ├── DashboardPage.jsx         # /dashboard
│   │   ├── TodayPage.jsx             # /today
│   │   ├── HabitsPage.jsx            # /habits
│   │   ├── NewHabitPage.jsx           # /habits/new
│   │   ├── HabitDetailPage.jsx        # /habits/:id
│   │   ├── HabitLogPage.jsx           # /habits/:id/log
│   │   ├── TimetablePage.jsx          # /timetable
│   │   ├── AnalyticsPage.jsx          # /analytics
│   │   ├── CoachPage.jsx              # /coach
│   │   ├── SettingsPage.jsx           # /settings
│   │   ├── ProfilePage.jsx            # /profile
│   │   └── NotFoundPage.jsx           # 404
│   │
│   ├── utils/
│   │   ├── dateHelpers.js             # Date formatting, day-of-week, ranges
│   │   ├── streakCalculator.js        # Streak computation logic
│   │   ├── completionRate.js          # Percentage calculations
│   │   ├── conflictDetector.js        # Habit vs timetable overlap check
│   │   ├── promptBuilder.js           # Build AI prompts with user context
│   │   └── validators.js             # Form validation helpers
│   │
│   └── styles/
│       └── index.css                  # Tailwind directives + custom globals
│
├── .env                               # NEVER committed
│   ├── REACT_APP_FIREBASE_API_KEY
│   ├── REACT_APP_FIREBASE_AUTH_DOMAIN
│   ├── REACT_APP_FIREBASE_PROJECT_ID
│   └── REACT_APP_FIREBASE_STORAGE_BUCKET
│
├── .env.example                       # Template for other developers
├── netlify.toml                       # Netlify build + functions config
├── tailwind.config.js                 # Tailwind theme (dark mode, colors)
├── package.json
├── .gitignore
└── README.md
```

---

## 🗄️ Firestore Database Schema

```
firestore-root/
│
├── users/
│   └── {userId}/                          # Document ID = Firebase Auth UID
│       ├── displayName:    "Alex"
│       ├── email:          "alex@email.com"
│       ├── photoURL:       "https://..." (from Google, or null)
│       ├── createdAt:      Timestamp
│       ├── settings: {
│       │   ├── aiPersonality:    "supportive-sarcastic"
│       │   │                     // Options: "savage" | "drill-sergeant" | 
│       │   │                     //          "supportive-sarcastic" | "analytical"
│       │   ├── theme:            "dark"    // "dark" | "light"
│       │   └── notifications: {
│       │       ├── enabled:           true
│       │       ├── habitReminders:    true
│       │       ├── missedAlerts:      true
│       │       ├── streakAtRisk:      true
│       │       ├── aiNudges:          true
│       │       ├── reportReady:       true
│       │       ├── rearrangeSuggestions: true
│       │       └── reminderLeadTime:  15     // minutes: 15 | 30 | 60
│       │   }
│       │}
│       │
│       ├── 📂 habits/                     # Subcollection
│       │   └── {habitId}/
│       │       ├── name:              "Football Training"
│       │       ├── categoryId:        "{categoryId}"  // reference
│       │       ├── difficulty:        "medium"   // "easy" | "medium" | "hard"
│       │       ├── schedule: {
│       │       │   ├── monday:    { enabled: true,  startTime: "06:00", endTime: "07:30" }
│       │       │   ├── tuesday:   { enabled: true,  startTime: "06:00", endTime: "07:30" }
│       │       │   ├── wednesday: { enabled: true,  startTime: "06:00", endTime: "07:30" }
│       │       │   ├── thursday:  { enabled: true,  startTime: "06:00", endTime: "07:30" }
│       │       │   ├── friday:    { enabled: false, startTime: null,    endTime: null }
│       │       │   ├── saturday:  { enabled: true,  startTime: "07:00", endTime: "09:00" }
│       │       │   └── sunday:    { enabled: true,  startTime: "07:00", endTime: "09:00" }
│       │       │}
│       │       ├── currentStreak:     14
│       │       ├── longestStreak:     21
│       │       ├── missedConsecutive: 0
│       │       ├── totalCompletions:  87
│       │       ├── totalScheduled:    102
│       │       ├── isActive:          true     // soft delete / pause
│       │       ├── createdAt:         Timestamp
│       │       └── updatedAt:         Timestamp
│       │
│       ├── 📂 habitLogs/                  # Subcollection
│       │   └── {logId}/                   # ID format: "{habitId}_{YYYY-MM-DD}"
│       │       ├── habitId:           "{habitId}"
│       │       ├── date:              "2024-12-08"    // string for easy querying
│       │       ├── dayOfWeek:         "sunday"
│       │       ├── completed:         true
│       │       ├── notes:             "Great session today"
│       │       ├── scheduledStart:    "07:00"
│       │       ├── scheduledEnd:      "09:00"
│       │       ├── completedAt:       Timestamp | null
│       │       └── createdAt:         Timestamp
│       │
│       ├── 📂 categories/                 # Subcollection
│       │   └── {categoryId}/
│       │       ├── name:      "Exercise"
│       │       ├── emoji:     "🏃"
│       │       ├── order:     0          // for display ordering
│       │       └── createdAt: Timestamp
│       │
│       ├── 📂 timetable/                  # Subcollection (single doc or 7 docs)
│       │   └── schedule/                  # Single document
│       │       ├── monday:    [
│       │       │   { className: "Data Structures", start: "09:00", end: "10:30" },
│       │       │   { className: "Linear Algebra",  start: "14:00", end: "15:30" }
│       │       │]
│       │       ├── tuesday:   [...]
│       │       ├── wednesday: [...]
│       │       ├── thursday:  [...]
│       │       ├── friday:    [...]
│       │       ├── saturday:  [...]
│       │       ├── sunday:    [...]
│       │       └── updatedAt: Timestamp
│       │
│       ├── 📂 reports/                    # Subcollection
│       │   └── {reportId}/                # ID format: "weekly_2024-W49" or 
│       │       │                          #   "monthly_2024-12" or "yearly_2024"
│       │       ├── type:          "weekly"    // "weekly" | "monthly" | "yearly"
│       │       ├── periodKey:     "2024-W49"  // unique identifier for the period
│       │       ├── periodLabel:   "Week of Dec 2-8, 2024"
│       │       ├── content:       "December was a war zone..." // AI-generated text
│       │       ├── score:         87          // AI-assigned score (for leaderboard)
│       │       ├── scoreReasoning: "High completion but..." // AI explanation
│       │       ├── generatedAt:   Timestamp
│       │       └── stats: {                  // Snapshot of stats at generation time
│       │           ├── completionRate:  0.87
│       │           ├── habitsCompleted: 42
│       │           ├── habitsScheduled: 48
│       │           ├── streaksMaintained: 4
│       │           └── streaksBroken:     1
│       │       }
│       │
│       └── 📂 notifications/              # Subcollection
│           └── {notifId}/
│               ├── type:       "streak-at-risk"
│               │               // "habit-reminder" | "missed-alert" | "streak-at-risk"
│               │               // "ai-nudge" | "report-ready" | "rearrange-suggestion"
│               ├── title:      "Streak at Risk! 🔥"
│               ├── message:    "Your 12-day exercise streak breaks if you skip today!"
│               ├── habitId:    "{habitId}" | null
│               ├── read:       false
│               ├── actionUrl:  "/today"      // where to navigate on click
│               └── createdAt:  Timestamp
```

### Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Users can only access their own document
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      
      // All subcollections inherit user-scoped access
      match /{subcollection}/{docId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
    
    // Deny everything else
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

---

## 🗺️ React Router Configuration

```jsx
// App.jsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <AuthProvider>
        <ThemeProvider>
          <NotificationProvider>
            <Routes>
              {/* Public Routes */}
              <Route path="/" element={<LandingPage />} />
              <Route path="/login" element={<LoginPage />} />
              <Route path="/signup" element={<SignupPage />} />

              {/* Protected Routes — wrapped in AppLayout */}
              <Route element={<ProtectedRoute />}>
                <Route element={<AppLayout />}>
                  <Route path="/dashboard" element={<DashboardPage />} />
                  <Route path="/today" element={<TodayPage />} />
                  <Route path="/habits" element={<HabitsPage />} />
                  <Route path="/habits/new" element={<NewHabitPage />} />
                  <Route path="/habits/:id" element={<HabitDetailPage />} />
                  <Route path="/habits/:id/log" element={<HabitLogPage />} />
                  <Route path="/timetable" element={<TimetablePage />} />
                  <Route path="/analytics" element={<AnalyticsPage />} />
                  <Route path="/coach" element={<CoachPage />} />
                  <Route path="/settings" element={<SettingsPage />} />
                  <Route path="/profile" element={<ProfilePage />} />
                </Route>
              </Route>

              {/* Catch-all */}
              <Route path="*" element={<NotFoundPage />} />
            </Routes>
          </NotificationProvider>
        </ThemeProvider>
      </AuthProvider>
    </BrowserRouter>
  );
}
```

---

## 📅 Phased Implementation Plan — 45 Days

---

### 🔷 PHASE 1: Foundation (Days 1–8)

> **Goal:** Project bootstrapped, auth working, basic navigation, database connected, theme toggle functional.

---

#### Day 1: Project Setup

```
Tasks:
☐ Create React app (Vite recommended for speed):
    npm create vite@latest habitforge -- --template react
☐ Install core dependencies:
    npm install react-router-dom firebase recharts tailwindcss
    npm install @tailwindcss/forms   (for form styling)
☐ Configure Tailwind:
    - tailwind.config.js with darkMode: 'class'
    - Define color palette (primary, accent, success, danger, etc.)
    - Add custom colors for categories
☐ Set up project folder structure (as defined above)
☐ Create .env with Firebase config keys
☐ Create .env.example (no real keys)
☐ Initialize Git repo + .gitignore
☐ Create netlify.toml:
    [build]
      command = "npm run build"
      publish = "dist"
      functions = "netlify/functions"
☐ Build basic UI components: Button, Card, Spinner, Toggle
☐ Test: App runs locally with Tailwind working

Deliverable: Empty app with Tailwind styling, proper folder structure
```

#### Day 2: Firebase Configuration + Auth Setup

```
Tasks:
☐ Create Firebase project in Firebase Console
☐ Enable Authentication providers:
    - Google Sign-In
    - Email + Password
☐ Create Firestore database (start in test mode, secure later)
☐ Create src/config/firebase.js:
    - Initialize Firebase app
    - Export auth, db instances
☐ Create src/contexts/AuthContext.jsx:
    - onAuthStateChanged listener
    - Provide: user, loading, login, signup, loginWithGoogle, logout
☐ Create useAuth.js hook
☐ Test: Console log user object after Google sign-in

Deliverable: Firebase connected, auth state tracked in React context
```

#### Day 3: Auth UI + Protected Routes

```
Tasks:
☐ Build LoginPage.jsx:
    - Email + password form
    - Google sign-in button
    - Link to /signup
    - Error handling (wrong password, user not found, etc.)
☐ Build SignupPage.jsx:
    - Email + password + confirm password form
    - Google sign-in button
    - Link to /login
    - Error handling (email in use, weak password, etc.)
☐ Build GoogleSignInButton.jsx (shared component)
☐ Build ProtectedRoute.jsx:
    - Check auth state from context
    - If loading → show Spinner
    - If not authenticated → Navigate to /login
    - If authenticated → render <Outlet />
☐ Set up React Router in App.jsx (full route structure)
☐ Build placeholder pages for all 14 routes (just <h1> + route name)
☐ Test: Login → redirected to /dashboard, Logout → redirected to /login
       Visit /habits while logged out → redirected to /login

Deliverable: Full auth flow working, all routes accessible, protection working
```

#### Day 4: App Layout + Navigation

```
Tasks:
☐ Build AppLayout.jsx:
    - Navbar (top)
    - Sidebar (desktop) / Bottom nav (mobile)
    - <Outlet /> for page content
    - Responsive breakpoints
☐ Build Navbar.jsx:
    - Logo/app name "HabitForge"
    - Navigation links (highlighted for active route — use NavLink)
    - Notification bell placeholder (empty for now)
    - Theme toggle button placeholder
    - User avatar + dropdown (profile, settings, logout)
☐ Build Sidebar.jsx (desktop):
    - Links: Dashboard, Today, Habits, Timetable, Analytics, Coach
    - Active route highlighting using useLocation()
☐ Mobile bottom navigation bar:
    - 5 key icons: Today, Habits, Dashboard, Analytics, Coach
☐ Style with Tailwind — clean, minimal

Deliverable: Professional app shell with working navigation
```

#### Day 5: Theme System (Dark/Light)

```
Tasks:
☐ Create src/contexts/ThemeContext.jsx:
    - Read initial theme from localStorage (fallback: 'light')
    - Toggle function: adds/removes 'dark' class on <html>
    - Persist choice to localStorage
    - After auth: sync with Firestore user settings
☐ Build ThemeToggle.jsx component:
    - Sun/Moon icon toggle
    - Animated transition
☐ Integrate into Navbar
☐ Update Tailwind config:
    - Define dark mode color variants
    - Ensure all UI components use dark: prefixes
☐ Update all existing components with dark mode classes:
    - Backgrounds: bg-white dark:bg-gray-900
    - Text: text-gray-900 dark:text-white
    - Borders: border-gray-200 dark:border-gray-700
    - Cards, buttons, inputs — all need dark variants
☐ Test: Toggle works, persists on refresh, looks good both modes

Deliverable: Fully functional dark/light theme toggle
```

#### Day 6: Firestore Service Layer + User Profile Setup

```
Tasks:
☐ Build src/services/firestore.js:
    - Generic helpers:
      addDocument(collectionPath, data)
      getDocument(docPath)
      updateDocument(docPath, data)
      deleteDocument(docPath)
      getCollection(collectionPath, queryConstraints)
      onSnapshotListener(collectionPath, callback)
☐ On first login → create user document in Firestore:
    - Check if /users/{uid} exists
    - If not: create with default settings (personality, theme, notifications)
    - If yes: load settings and apply (theme, personality)
☐ Create default categories on first login:
    - 🏃 Exercise
    - 📚 Study
    - 🎮 Fun
    - 💻 Code
☐ Build useCategories.js hook:
    - CRUD for custom categories
    - Real-time listener for categories subcollection
☐ Test: New user signs up → user doc + default categories created

Deliverable: Firestore fully integrated, user initialization working
```

#### Day 7: Landing Page

```
Tasks:
☐ Build LandingPage.jsx:
    - Hero section: App name, tagline, CTA buttons (Sign Up / Login)
    - Features section: 4-6 feature cards highlighting key differentiators
      (AI Coach, One-Tap Logging, Smart Analytics, Savage Reports)
    - How it works: 3-step visual (Sign Up → Track Habits → Get Roasted)
    - Footer
☐ Only visible to unauthenticated users
☐ If user is already logged in and visits / → redirect to /dashboard
☐ Responsive design (mobile-first)
☐ Polished — this is the first impression

Deliverable: Beautiful, informative landing page
```

#### Day 8: Phase 1 Review + Bug Fixes

```
Tasks:
☐ Test complete auth flow:
    - Sign up with email → works
    - Sign up with Google → works
    - Login with email → works
    - Login with Google → works
    - Logout → works
    - Protected route redirect → works
    - Wrong credentials → error message shown
☐ Test navigation:
    - All routes accessible
    - Active route highlighted
    - Mobile nav works
    - Sidebar works on desktop
☐ Test theme:
    - Toggle works
    - Persists on refresh
    - All components look good in both modes
☐ Test Firestore:
    - User doc created on first login
    - Default categories created
    - Security rules prevent cross-user access
☐ Fix any bugs found
☐ Deploy to Netlify for the first time (even though incomplete)
☐ Verify deployment works

Deliverable: Solid foundation deployed to Netlify
```

---

### 🔷 PHASE 2: Core Features (Days 9–19)

> **Goal:** Habits CRUD, timetable, daily logging — the app's core loop is functional.

---

#### Day 9: Custom Categories Management

```
Tasks:
☐ Build CategoryManager.jsx:
    - List all user's categories (emoji + name)
    - Add new category: emoji picker + text input
    - Edit existing category
    - Delete category (with warning if habits use it)
    - Reorder categories (drag or up/down arrows)
☐ Build CategoryBadge.jsx:
    - Small pill component: emoji + name
    - Used everywhere habits display categories
☐ Integrate CategoryManager into SettingsPage.jsx
☐ Test: Create, edit, delete categories. Changes reflect immediately.

Deliverable: Full custom category system
```

#### Day 10: Habit Creation — Form + Per-Day Scheduling

```
Tasks:
☐ Build HabitForm.jsx:
    - Name input (required)
    - Category dropdown (from user's custom categories)
    - Difficulty selector (Easy / Medium / Hard)
    - Per-day schedule section
☐ Build HabitScheduleInput.jsx:
    - 7 day rows (Monday–Sunday)
    - Each row: Toggle (enabled/disabled) + Start time picker + End time picker
    - When disabled: time pickers hidden/grayed out
    - Visual clarity: green for active days, gray for off days
☐ Build src/utils/validators.js:
    - validateHabitName: non-empty, max length
    - validateSchedule: at least one day enabled, end time > start time
☐ Build useHabits.js hook:
    - createHabit(habitData) → writes to Firestore
    - Initializes: currentStreak=0, longestStreak=0, missedConsecutive=0,
      totalCompletions=0, totalScheduled=0, isActive=true
☐ Build NewHabitPage.jsx:
    - Renders HabitForm
    - On submit → createHabit → navigate to /habits
☐ Test: Create habit with varied per-day schedules → appears in Firestore

Deliverable: Habit creation with full per-day scheduling
```

#### Day 11: Conflict Detection + Habit List

```
Tasks:
☐ Build src/utils/conflictDetector.js:
    - detectConflicts(habitSchedule, timetable):
      For each enabled day, check if habit time overlaps any class time
      Return array of conflicts: [{ day, habitTime, className, classTime }]
    - Time overlap logic: startA < endB && startB < endA
☐ Build src/services/scheduling.js:
    - Uses conflictDetector
    - Returns formatted warning messages
☐ Integrate conflict detection into HabitForm.jsx:
    - On save, check against timetable
    - Show warnings (but still allow save — just inform user)
☐ Build HabitCard.jsx:
    - Habit name, category badge, difficulty tag
    - Active days shown as dots (Mon•Tue•Wed•Thu•  •Sat•Sun)
    - Current streak count
    - Click → navigate to /habits/:id
☐ Build HabitList.jsx:
    - List of HabitCards
    - Filter by category
    - Sort by: name, streak, creation date
    - "Add New Habit" button → /habits/new
☐ Build HabitsPage.jsx using HabitList
☐ Build useHabits.js additions:
    - getHabits() → real-time listener on habits subcollection
    - Returns array of habits
☐ Test: Habits list shows all created habits, filters work

Deliverable: Habit list page + conflict detection on creation
```

#### Day 12: Habit Detail + Edit + Delete

```
Tasks:
☐ Build HabitDetailView.jsx:
    - Full display of all habit fields
    - Current streak + longest streak
    - Total completions / total scheduled
    - Completion rate percentage
    - Active/paused status
    - Edit button → switches to edit mode (reuses HabitForm)
    - Delete button → confirmation modal → delete
    - Recent log history (last 7 days)
☐ Build HabitDetailPage.jsx:
    - Uses useParams() to get :id from URL
    - Fetches habit by ID
    - Renders HabitDetailView
    - 404 handling if habit doesn't exist
☐ Add to useHabits.js:
    - getHabit(habitId)
    - updateHabit(habitId, data)
    - deleteHabit(habitId) → also deletes associated logs
    - toggleHabitActive(habitId) → pause/unpause
☐ Build Modal.jsx (reusable confirmation modal)
☐ Test: View habit detail, edit fields, delete habit

Deliverable: Full habit CRUD complete
```

#### Day 13: Class Timetable System

```
Tasks:
☐ Build useTimetable.js hook:
    - getTimetable() → real-time listener
    - saveTimetable(timetableData) → write to Firestore
    - If no timetable exists → return empty structure
☐ Build ClassSlotInput.jsx:
    - Class name input
    - Start time picker
    - End time picker
    - Delete button (remove class slot)
☐ Build DaySchedule.jsx:
    - Day header (e.g., "Monday")
    - List of ClassSlotInputs for that day
    - "Add Class" button → adds new empty slot
    - Drag to reorder (optional — can skip for MVP)
☐ Build TimetableEditor.jsx:
    - 7 DaySchedule components (Monday–Sunday)
    - Collapsible/accordion per day
    - Save button → writes all days to Firestore
    - Visual summary: "Monday: 3 classes, Tuesday: 2 classes..."
☐ Build TimetablePage.jsx
☐ Test: Add classes for different days, save, reload — data persists
       Edit class times, delete classes

Deliverable: Full timetable management
```

#### Day 14: Today View — One-Tap Logging (Core Feature)

```
Tasks:
☐ Build useHabitLogs.js hook:
    - getLogsForDate(date) → query habitLogs where date == target date
    - toggleLog(habitId, date, completed) → create or update log document
    - Log document ID format: "{habitId}_{YYYY-MM-DD}" (prevents duplicates)
    - addNote(logId, note) → update notes field
☐ Build src/utils/dateHelpers.js:
    - getCurrentDayOfWeek() → "monday" | "tuesday" | etc.
    - formatDate(date) → "YYYY-MM-DD"
    - getWeekRange(date) → { start, end }
    - getMonthRange(date) → { start, end }
    - isToday(date) → boolean
☐ Build TodayHabitCard.jsx:
    - Habit name + category emoji
    - Time slot: "6:00 AM - 7:30 AM"
    - Large one-tap toggle button (✅ / ◻️)
    - Current streak count (with 🔥 emoji)
    - Expandable notes section (click to expand → NotesInput)
    - Visual feedback: completed cards get green tint / strikethrough
☐ Build ProgressRing.jsx:
    - Circular progress: "4 of 6 done"
    - Animated fill
☐ Build TodayView.jsx:
    - Get current day of week
    - Filter habits to only those enabled for today
    - Sort by start time (earliest first)
    - ProgressRing at the top
    - List of TodayHabitCards
    - Empty state if no habits scheduled today
☐ Build TodayPage.jsx
☐ Test: See today's habits only, tap to complete, add notes,
       streak updates, progress ring updates

Deliverable: THE core daily interaction — one-tap logging
```

#### Day 15: Streak Calculation Engine

```
Tasks:
☐ Build src/utils/streakCalculator.js:
    - calculateCurrentStreak(habitId, logs):
      Count consecutive completed days backward from today
      Only count days where the habit was SCHEDULED
      (e.g., if Friday is off, Thursday→Saturday still counts as consecutive)
    - calculateLongestStreak(habitId, logs):
      Find the longest consecutive completion run ever
    - updateStreaks(habitId):
      Calculate both → update habit document in Firestore
☐ Build src/utils/completionRate.js:
    - calculateRate(logs, period):
      completed count / scheduled count for given period
    - calculateDailyRates(logs, dateRange):
      Returns array of { date, rate } for charts
☐ Integrate streak updates into logging flow:
    - When user taps ✅ → recalculate streaks
    - When user unchecks → recalculate streaks
    - Update missedConsecutive:
      On each new day, check yesterday's uncompleted habits →
      increment missedConsecutive or reset to 0
☐ Build a daily job concept:
    - On app load, check if streaks need recalculating
    - Compare last login date with today
    - Process any missed days in between
☐ Test: Complete habits over several days → streaks calculate correctly
       Miss a day → streak resets, missedConsecutive increments

Deliverable: Accurate streak system
```

#### Day 16: Habit Log Page + History

```
Tasks:
☐ Build HabitLogPage.jsx (/habits/:id/log):
    - Shows specific habit's logging interface
    - Calendar-style view of the current week
    - Each day shows: ✅ completed / ❌ missed / ◻️ not yet / — not scheduled
    - Tap to toggle any day in the current week (backfill support)
    - Notes per day
    - Mini streak counter
    - Link back to habit detail
☐ Update HabitDetailView to show:
    - Last 30 days of log history
    - Mini heatmap (last 4 weeks)
    - Completion rate (last 7 / 30 days)
☐ Test: View habit log, backfill past days, notes persist

Deliverable: Per-habit logging and history view
```

#### Day 17: Settings Page (Full)

```
Tasks:
☐ Build PersonalitySelector.jsx:
    - 4 radio cards, each with:
      - Personality name + emoji
      - Example quote
      - Visual highlight on selected
    - Saves to Firestore user settings
☐ Build NotificationSettings.jsx:
    - Master toggle: Enable/Disable all
    - 6 individual toggles (habit reminders, missed alerts, streak at risk,
      AI nudges, report ready, rearrange suggestions)
    - Reminder lead time: dropdown (15 / 30 / 60 minutes)
    - All save to Firestore user settings
☐ Build AccountSettings.jsx:
    - Display name (editable)
    - Email (read-only)
    - Sign out button
☐ Build SettingsPage.jsx:
    - Sections: AI Personality, Theme, Categories, Notifications, Account
    - CategoryManager (from Day 9) integrated here
    - ThemeToggle integrated here
☐ Test: All settings save and persist across sessions

Deliverable: Complete settings page
```

#### Day 18: Profile Page

```
Tasks:
☐ Build ProfileStats.jsx:
    - User avatar (from Google, or default icon)
    - Display name + email
    - Member since: formatted date
    - Lifetime stats:
      - Total habits created (active + inactive)
      - Total habit completions (all time)
      - Overall completion rate
      - Longest ever streak (across all habits, which habit)
      - Current active streaks count
      - Most consistent habit
      - Favorite category (most habits)
☐ Build useAnalytics.js (start):
    - computeLifetimeStats(habits, logs):
      Aggregate across all habits and logs
☐ Build ProfilePage.jsx
☐ Test: Stats reflect actual data accurately

Deliverable: Profile page with lifetime stats
```

#### Day 19: Phase 2 Review + Bug Fixes

```
Tasks:
☐ Test complete habit lifecycle:
    - Create habit with per-day schedule → ✅
    - See it in habits list → ✅
    - See it on /today for correct days → ✅
    - One-tap complete → ✅
    - Streak increments → ✅
    - Add notes → ✅
    - Edit habit → ✅
    - Delete habit → ✅
    - Conflict detection with timetable → ✅
☐ Test timetable:
    - Add classes per day → ✅
    - Edit/delete classes → ✅
    - Persists on reload → ✅
☐ Test settings:
    - All settings persist → ✅
    - Categories CRUD → ✅
    - Theme toggle → ✅
☐ Test edge cases:
    - No habits created yet → empty states shown
    - All habits completed today → celebratory state
    - Habit with no days enabled → validation error
    - Very long habit names → truncation/wrapping
☐ Fix all bugs found
☐ Deploy to Netlify

Deliverable: Core app fully functional
```

---

### 🔷 PHASE 3: Dashboard & Analytics (Days 20–29)

> **Goal:** All charts, heatmaps, analytics, and self-leaderboard working with real data.

---

#### Day 20: Dashboard — Quick Glance

```
Tasks:
☐ Build DashboardSummary.jsx:
    - Today's progress: "4 of 6 habits completed"
    - Progress bar or ring
    - Quick CTA: "Complete remaining" → /today
☐ Build ActiveStreaks.jsx:
    - Top 5 longest active streaks
    - Habit name + 🔥 streak count
    - Sorted by streak length (descending)
☐ Build WeeklyComparison.jsx:
    - This week's completion rate
    - Last week's completion rate
    - Delta: "↑ 12% from last week" or "↓ 8% from last week"
    - Color-coded: green for improvement, red for decline
☐ Build QuickNavCards.jsx:
    - 3 cards: "View All Habits" | "Deep Analytics" | "Talk to Coach"
    - Each navigates to respective route
☐ Build DashboardPage.jsx — assemble all components
☐ AIOneLiner.jsx — PLACEHOLDER for now (static text)
    - Will be connected to Gemini in Phase 4
☐ Test: Dashboard shows accurate real-time data

Deliverable: Functional dashboard (without AI one-liner)
```

#### Day 21: Analytics — Time Period Selector

```
Tasks:
☐ Build TimePeriodSelector.jsx:
    - Granularity tabs: [Week] [Month] [Year]
    - Navigation arrows: [◄ Previous] [Current Period Label] [Next ►]
    - "Next" disabled if already at current period
    - Max 1 year back: "Previous" disabled at the boundary
    - Period label examples:
      - Week: "Dec 2 - Dec 8, 2024"
      - Month: "December 2024"
      - Year: "2024"
☐ Build date utility functions:
    - getWeekBounds(weekOffset) → { start: Date, end: Date, label: String }
    - getMonthBounds(monthOffset) → { start: Date, end: Date, label: String }
    - getYearBounds(yearOffset) → { start: Date, end: Date, label: String }
    - maxOffset calculation (1 year limit)
☐ Build useAnalytics.js hook:
    - fetchLogsForPeriod(startDate, endDate):
      Query habitLogs where date >= start AND date <= end
    - Returns: filtered logs for the selected period
☐ Build AnalyticsPage.jsx skeleton:
    - TimePeriodSelector at top
    - Placeholder sections for each chart
    - AI report section at bottom (placeholder)
☐ Test: Period selector navigates correctly, logs filter properly

Deliverable: Time-navigable analytics page skeleton
```

#### Day 22: Line Chart — Productivity Trend

```
Tasks:
☐ Build ProductivityLineChart.jsx:
    - Uses Recharts <LineChart>
    - X-axis: dates/weeks/months (based on selected granularity)
    - Y-axis: completion rate (0-100%)
    - Data points: daily completion rate for week view,
                   weekly rates for month view,
                   monthly rates for year view
    - Tooltip on hover: "Dec 5: 83% (5/6 habits completed)"
    - Responsive sizing
    - Styled for dark/light mode
☐ Extend useAnalytics.js:
    - computeProductivityTrend(logs, habits, granularity, period):
      Returns array of { date/label, completionRate }
☐ Integrate into AnalyticsPage
☐ Test: Chart shows accurate data, responds to period changes

Deliverable: Beautiful productivity line chart
```

#### Day 23: Completion Heatmap (GitHub-Style)

```
Tasks:
☐ Build CompletionHeatmap.jsx:
    - Grid of squares (like GitHub contribution graph)
    - Color intensity based on completion rate:
      - 0%: gray
      - 1-25%: light green
      - 26-50%: medium green
      - 51-75%: green
      - 76-100%: dark green
    - Week view: 7 squares (one per day)
    - Month view: ~30 squares
    - Year view: ~365 squares in weekly columns
    - Tooltip on hover: "Dec 5: 83%"
    - Legend: Less ◻️◻️◻️◻️◻️ More
☐ Custom implementation or use a Recharts custom component
☐ Dark mode variant (adjust colors for dark backgrounds)
☐ Integrate into AnalyticsPage
☐ Test: Heatmap accurately reflects daily completion data

Deliverable: Beautiful GitHub-style heatmap
```

#### Day 24: Streak Counters + Calendar View

```
Tasks:
☐ Build StreakCounters.jsx:
    - List all active habits
    - Each row: Habit name | 🔥 Current: X days | 🏆 Longest: Y days
    - Sorted by current streak (descending)
    - Visual: progress bar showing current vs longest
    - Color by category
☐ Build CalendarView.jsx:
    - Monthly calendar grid
    - Each day cell shows:
      - ✅ Green: all habits completed
      - 🟡 Yellow: some habits completed
      - ❌ Red: no habits completed
      - ◻️ Gray: no habits scheduled / future date
    - Click on day → tooltip showing which habits completed/missed
    - Navigate between months (within selected period)
☐ Integrate both into AnalyticsPage
☐ Test: Streaks match actual data, calendar accurately colored

Deliverable: Streak counters + calendar view
```

#### Day 25: Self-Leaderboard (Placeholder Scoring)

```
Tasks:
☐ Build SelfLeaderboard.jsx:
    - Table/list ranking periods against each other
    - Columns: Rank | Period Label | Score | Completion Rate
    - Week view: ranks weeks against each other
    - Month view: ranks months against each other
    - Year view: ranks years against each other
    - Highlight current period's position
    - Max entries: last 52 weeks / 12 months / available years
☐ Build scoring system (TEMPORARY — will be replaced by AI in Phase 4):
    - Simple scoring for now: score = completionRate * 100
    - Placeholder for AI scoring + reasoning
☐ Integrate into AnalyticsPage
☐ Test: Leaderboard shows accurate rankings

Deliverable: Self-leaderboard with placeholder scoring
```

#### Day 26: AI Report Section — UI Only

```
Tasks:
☐ Build useReports.js hook:
    - getReports() → real-time listener on reports subcollection
    - getReportForPeriod(type, periodKey) → check if report exists
    - saveReport(reportData) → write to Firestore
    - isReportGenerated(type, periodKey) → boolean
☐ Build AIReportGenerator.jsx:
    - Three buttons: [Generate Weekly] [Generate Monthly] [Generate Yearly]
    - Each button checks if report already exists for current period
    - If exists: button DISABLED + shows "Already generated"
    - If not: button enabled + shows "Generate Savage Report 😈"
    - On click: loading state → (will call AI in Phase 4) → display result
    - FOR NOW: generates a placeholder/mock report
☐ Build SavedReportsList.jsx:
    - Chronological list of all past reports
    - Each entry: Period label + date generated + [View] button
    - Click View → expands to show full report text
    - Collapsible accordion
☐ Integrate into AnalyticsPage (below charts)
☐ Test: Mock reports generate, save, display, button disables correctly

Deliverable: Full report UI (without real AI — connected in Phase 4)
```

#### Day 27–28: Polish Analytics + Dashboard Connection

```
Day 27 Tasks:
☐ Ensure all 5 charts respond correctly to TimePeriodSelector
☐ Add loading states to each chart (skeleton loaders)
☐ Add empty states ("No data for this period yet")
☐ Optimize Firestore queries (minimize reads):
    - Batch fetch logs for a period in one query
    - Cache results in component state
    - Only re-query when period changes
☐ Test all chart transitions: switch between week/month/year smoothly

Day 28 Tasks:
☐ Connect DashboardPage to live data:
    - Today's progress: pull from habitLogs for today
    - Active streaks: pull from habits collection
    - Weekly comparison: compute from this week + last week logs
☐ Ensure dashboard updates in real-time (Firestore listeners)
☐ Add subtle animations:
    - Numbers counting up
    - Progress ring filling
    - Streak fire emoji bouncing
☐ Test: Dashboard reflects immediate changes when habits completed

Deliverable: Polished, responsive, data-connected analytics + dashboard
```

#### Day 29: Phase 3 Review + Bug Fixes

```
Tasks:
☐ Test all chart types with various data scenarios:
    - Fresh account (no data) → empty states
    - 1 week of data → limited but functional
    - Lots of data → performance OK
☐ Test period navigation:
    - Navigate back 1 year → stops correctly
    - Navigate forward → stops at current period
    - Switch granularity → data recalculates
☐ Test report system:
    - Generate report → saves to Firestore
    - Button disables for that period
    - Past reports viewable
    - Different periods have independent buttons
☐ Verify dashboard accuracy against raw Firestore data
☐ Fix all bugs
☐ Deploy to Netlify

Deliverable: Complete analytics system (AI integration pending)
```

---

### 🔷 PHASE 4: AI Integration (Days 30–38)

> **Goal:** Gemini-powered AI coach, savage reports, smart scheduling, and AI-scored leaderboard — all working.

---

#### Day 30: Netlify Functions Setup + Gemini Integration

```
Tasks:
☐ Set up Netlify Functions:
    - Create netlify/functions/ directory
    - Configure netlify.toml for functions
    - Set environment variables in Netlify dashboard:
      - GEMINI_API_KEY
      - HUGGINGFACE_API_KEY
☐ Build netlify/functions/ai-coach.js:
    - Accepts POST: { message, personality, context }
    - Calls Gemini API with structured prompt
    - Returns AI response
    - Error handling: rate limits, timeouts
☐ Build netlify/functions/ai-report.js:
    - Accepts POST: { reportType, periodData, stats }
    - Always uses Savage personality
    - Returns generated report text + score + reasoning
☐ Build netlify/functions/ai-fallback.js:
    - Same interface as ai-coach
    - Calls HuggingFace Inference API instead
    - Used when Gemini fails/rate-limited
☐ Build src/services/ai.js:
    - callAICoach(message, personality, context):
      Fetch → /api/ai-coach → fallback to /api/ai-fallback
    - generateReport(type, periodData, stats):
      Fetch → /api/ai-report
    - Error handling + retry logic
☐ Test: Call functions locally (netlify dev) → get AI responses
       Test fallback: simulate Gemini failure → HuggingFace responds

Deliverable: AI API layer fully functional
```

#### Day 31: Prompt Engineering

```
Tasks:
☐ Build src/utils/promptBuilder.js:
    - buildCoachSystemPrompt(personality, userData):
      Detailed system prompt that includes:
      - Personality description + tone + examples
      - User's habit list (names, categories, schedules)
      - Current streaks
      - Recent completion rates
      - Class timetable
      - Missed consecutive counts
      - "You are HabitForge AI Coach. Your personality is [X]..."
    - buildReportPrompt(type, periodStats):
      - Always Savage personality
      - Include: completion rates, streaks broken/maintained,
        best/worst habits, trends, comparisons
      - Request: score out of 100 + reasoning + roast
      - Format instructions: structured output
    - buildLeaderboardScoringPrompt(periodsData):
      - Send array of periods with their stats
      - Ask AI to score each + explain reasoning
    - buildNudgePrompt(personality, habitData):
      - For generating push notification nudge text
      - Context-aware: knows what day it is, which habits at risk
☐ Test prompts manually:
    - Copy prompt → paste into Gemini web UI → verify quality
    - Iterate on prompt wording until responses are good
    - Test all 4 personalities — ensure distinct voices

Deliverable: Polished prompt templates that produce quality AI responses
```

#### Day 32–33: AI Coach Chat Interface

```
Day 32 Tasks:
☐ Build useAI.js hook:
    - sendMessage(message):
      - Builds context from user's habits, logs, timetable
      - Calls ai service with personality from settings
      - Returns AI response text
    - chatHistory: array of { role: 'user'|'ai', text, timestamp }
    - loading: boolean
    - error: string | null
☐ Build CoachAvatar.jsx:
    - Different avatar/icon per personality
    - Animated when AI is "typing"
☐ Build ChatMessage.jsx:
    - User message: right-aligned, colored bubble
    - AI message: left-aligned, different color, avatar shown
    - Timestamp display
    - Markdown-like formatting (bold, emoji)

Day 33 Tasks:
☐ Build ChatInput.jsx:
    - Text input + send button
    - Enter to send
    - Disabled while AI is responding
    - Character limit indicator
☐ Build CoachChat.jsx:
    - Chat history display (scrollable)
    - Auto-scroll to bottom on new message
    - Loading indicator while AI responds
    - Welcome message based on personality:
      Supportive+Sarcastic: "Hey! Ready to pretend you're going to be 
      productive today? 😏 Just kidding... mostly. What's on your mind?"
    - Error state if AI fails
☐ Build CoachPage.jsx
☐ Test: Full conversation flow works, personality is consistent,
       context is accurate (AI references actual habit data)

Deliverable: Fully functional AI coach chat
```

#### Day 34: AI Savage Reports (Real)

```
Tasks:
☐ Connect AIReportGenerator.jsx to real Gemini API:
    - On button click:
      1. Compute stats for the selected period
      2. Call generateReport() with stats
      3. Parse AI response (report text + score + reasoning)
      4. Save to Firestore reports subcollection
      5. Disable button for that period
      6. Display generated report
☐ Format AI report display:
    - Rendered with nice typography
    - Score displayed prominently: "Score: 87/100"
    - Reasoning in a separate callout box
    - Generated date shown
☐ Test report generation for:
    - Weekly report with good data → AI roasts mildly
    - Weekly report with bad data → AI roasts hard
    - Monthly report → longer, more comprehensive
    - Yearly report → summary of the whole year
☐ Test disable logic:
    - Generate report → button disabled
    - Reload page → button still disabled (reads from Firestore)
    - Different period → button enabled

Deliverable: Real AI-generated Savage reports
```

#### Day 35: AI-Scored Self-Leaderboard

```
Tasks:
☐ Replace placeholder scoring with AI scoring:
    - When user views leaderboard, check if periods have scores
    - For unscored periods: batch-send stats to AI
    - AI returns: { score: 87, reasoning: "High completion but..." }
    - Cache scores in Firestore reports collection
☐ Update SelfLeaderboard.jsx:
    - Show AI score instead of simple percentage
    - Expandable reasoning per period
    - "AI scored this period" badge
☐ Optimization:
    - Don't re-score already scored periods
    - Score on-demand (when leaderboard is viewed)
    - Rate-limit scoring requests
☐ Test: Leaderboard shows AI scores with explanations

Deliverable: AI-powered self-leaderboard with reasoning
```

#### Day 36: Smart Scheduling — AI Suggestions

```
Tasks:
☐ Build smart scheduling features:
    1. Optimal Time Suggestions:
       - Analyze completion rates by time slot
       - Group: "Morning (6-9)", "Midday (9-12)", "Afternoon (12-5)",
         "Evening (5-9)", "Night (9-12)"
       - Identify user's best/worst time windows
       - AI generates recommendation text
       - Surface in /coach as proactive suggestion
    
    2. Auto-Rearrange After 5 Misses:
       - Check missedConsecutive on each habit
       - When >= 5:
         a. AI generates rearrangement suggestion
         b. Create notification (in-app + push)
         c. Show suggestion in /habits/:id with Accept/Reject buttons
         d. Accept → update habit schedule → reset missedConsecutive
         e. Reject → reset counter (will trigger again at next 5)
☐ Build rearrangement suggestion UI in HabitDetailView:
    - Alert banner: "AI suggests moving this habit to..."
    - New proposed schedule shown
    - [Accept] [Reject] buttons
☐ Test: Manually set missedConsecutive to 5 → suggestion appears
       Accept → schedule updates
       Reject → counter resets

Deliverable: Smart scheduling with AI suggestions
```

#### Day 37: Dashboard AI One-Liner + AI Nudges

```
Tasks:
☐ Connect AIOneLiner.jsx to real AI:
    - On dashboard load, generate a short one-liner insight
    - Uses user's selected personality
    - Context: today's progress, recent trends, streaks at risk
    - Cache for the day (don't regenerate on every page load)
    - Example: "Thursday again? Your completion rate drops 34% on 
      Thursdays. Let's break that pattern. 😏"
☐ Build AI nudge generation:
    - Generate contextual nudge messages for push notifications
    - Examples:
      - "You usually slack on Thursdays. Prove me wrong."
      - "3 habits left today. Your 10-day streak is watching."
    - Store generated nudges for use by notification system
☐ Test: Dashboard shows contextual AI one-liner
       Nudge messages are personality-appropriate

Deliverable: AI integrated into dashboard + nudge system
```

#### Day 38: Phase 4 Review + AI Quality Tuning

```
Tasks:
☐ Test AI coach with various conversations:
    - General motivation questions
    - Specific habit improvement questions
    - Schedule optimization requests
    - Verify AI uses actual user data in responses
    - Verify personality consistency
☐ Test all 4 personalities — switch in settings → chat changes tone
☐ Test report quality:
    - Read generated reports — are they insightful? Funny? Accurate?
    - Test with edge cases: no data, all perfect, all terrible
☐ Test Gemini → HuggingFace fallback:
    - Temporarily use wrong Gemini key → verify HuggingFace fallback triggers
☐ Test API rate limits:
    - Rapid-fire chat messages → rate limiting handled gracefully?
    - Show "Please wait..." instead of errors
☐ Tune prompts based on testing:
    - Adjust system prompts for better responses
    - Add/remove context data
    - Refine personality descriptions
☐ Deploy to Netlify

Deliverable: Polished AI experience across all features
```

---

### 🔷 PHASE 5: Notifications + Polish (Days 39–45)

> **Goal:** Push notifications working, final polish, comprehensive testing, production-ready deployment.

---

#### Day 39: Service Worker + Push Notification Infrastructure

```
Tasks:
☐ Build public/sw.js (Service Worker):
    - Listen for push events
    - Display browser notifications with title, body, icon
    - Handle notification click → open app to relevant page
☐ Build src/services/notifications.js:
    - registerServiceWorker():
      Register SW on app load
    - requestPermission():
      Ask user for notification permission
      Store permission status
    - schedulePushNotification(title, body, time, actionUrl):
      Use the Notifications API for scheduled local notifications
      (Note: true scheduled push needs a backend — see alternative below)
☐ IMPORTANT ARCHITECTURAL NOTE:
    True scheduled push notifications (like "remind me at 5:45 PM")
    require a server-side scheduler. Options:
    
    Option A (Recommended for MVP): 
    - Use in-app notifications stored in Firestore
    - Check on app open: "any reminders due?" → show notification
    - Browser notifications only when app is open
    
    Option B (Advanced):
    - Firebase Cloud Messaging (FCM) + Cloud Functions (requires
      Firebase Blaze plan for scheduled functions)
    
    → GO WITH OPTION A FOR MVP. Still delivers value.
    
☐ Build NotificationContext.jsx:
    - Track in-app notifications from Firestore
    - Unread count
    - Mark as read
☐ Test: Service worker registers, permission prompt appears

Deliverable: Notification infrastructure set up
```

#### Day 40: In-App Notification System

```
Tasks:
☐ Build useNotifications.js hook:
    - getNotifications(): real-time listener on notifications subcollection
    - markAsRead(notifId): update read field
    - markAllAsRead(): batch update
    - deleteNotification(notifId)
    - unreadCount: computed
    - createNotification(type, title, message, actionUrl):
      Write to Firestore
☐ Build NotificationBell.jsx:
    - Bell icon in Navbar
    - Red badge with unread count (hidden if 0)
    - Click → toggles NotificationDropdown
☐ Build NotificationDropdown.jsx:
    - List of recent notifications (last 20)
    - Each notification: icon (by type) + title + message + time ago
    - Unread: bold, highlighted background
    - Click notification → mark as read + navigate to actionUrl
    - "Mark all as read" button
    - "No notifications" empty state
☐ Build NotificationItem.jsx:
    - Type-specific icon: ⏰ 🔥 ❌ 🤖 📊 🔄
    - Time ago: "5 min ago", "2 hours ago", "Yesterday"
    - Swipe to dismiss (mobile)
☐ Integrate NotificationBell into Navbar
☐ Test: Notifications appear, badge counts, mark as read works

Deliverable: Working in-app notification system
```

#### Day 41: Notification Triggers

```
Tasks:
☐ Implement notification generation logic:
    
    1. Habit Reminder (on app open):
       - Check today's habits
       - For habits starting within reminderLeadTime (15/30/60 min):
         Create "habit-reminder" notification if not already created today
       - Also trigger browser notification if permission granted + app open
    
    2. Missed Habit Alert:
       - On app open, check habits whose scheduled end time has passed
       - If not completed and no "missed-alert" notification exists:
         Create notification
    
    3. Streak at Risk:
       - In evening (check on app open after 8 PM):
         For habits with active streaks not yet completed today:
         Create "streak-at-risk" notification
    
    4. AI Coach Nudge:
       - On app open, check day-of-week patterns
       - If today is historically a weak day:
         Generate AI nudge via API
         Create "ai-nudge" notification
       - Rate limit: max 1 AI nudge per day
    
    5. Report Ready:
       - After report generation completes:
         Create "report-ready" notification
    
    6. Rearrangement Suggestion:
       - After streak/log calculation detects missedConsecutive >= 5:
         Create "rearrange-suggestion" notification

☐ Respect user's notification preferences from settings:
    - Check each toggle before creating notification
    - Master toggle overrides all
☐ Prevent duplicate notifications:
    - Check if notification of same type + habitId + date already exists
☐ Browser notification (when app is open):
    - Use Notification API for supported trigger types
    - Show browser notification alongside in-app notification
☐ Test all 6 trigger types end-to-end

Deliverable: All notification triggers working with preference controls
```

#### Day 42: Error Handling + Edge Cases

```
Tasks:
☐ Global error boundary (ErrorBoundary.jsx):
    - Catches rendering errors → shows friendly error page
    - "Something went wrong" + "Go to Dashboard" button
☐ Build Toast.jsx notification system:
    - Success: "Habit created!" (green)
    - Error: "Failed to save. Please try again." (red)
    - Info: "Report is generating..." (blue)
    - Auto-dismiss after 3 seconds
☐ Handle all error scenarios:
    - Firebase offline → show "You're offline" banner
    - AI API failure → show error toast + retry button
    - Firestore write failure → retry + error toast
    - Auth token expired → re-authenticate
    - Network timeout → loading state + retry
☐ Handle all empty states:
    - No habits yet → "Create your first habit" CTA
    - No logs yet → "Start tracking today!"
    - No reports yet → "Generate your first Savage Report"
    - No notifications → "All caught up! 🎉"
    - No timetable → "Set up your class schedule"
☐ Loading states for everything:
    - Skeleton loaders for charts
    - Spinner for AI responses
    - Shimmer effect for lists
☐ Form validation:
    - Habit form: all fields validated with clear error messages
    - Timetable: time validation (end > start)
    - Settings: validated before save

Deliverable: Robust, user-friendly error handling
```

#### Day 43: Responsive Design + Mobile Polish

```
Tasks:
☐ Test and fix every page on mobile (375px width):
    - Landing page → responsive hero, stacked features
    - Login/Signup → full-width forms
    - Dashboard → stacked cards, no sidebar
    - Today → full-width habit cards, large tap targets
    - Habits list → single column cards
    - Habit form → full-width, schedule table scrollable
    - Timetable → accordion per day, full-width inputs
    - Analytics → charts resize, period selector compact
    - Coach → full-screen chat, fixed input at bottom
    - Settings → full-width sections
    - Profile → centered stats
☐ Mobile navigation:
    - Bottom navigation bar (5 key routes)
    - Hamburger menu for additional routes
    - No sidebar on mobile
☐ Touch interactions:
    - Large tap targets (min 44px)
    - Swipe gestures where appropriate
    - No hover-dependent UI
☐ Tablet breakpoint (768px):
    - Two-column layouts where appropriate
    - Sidebar visible
☐ Desktop breakpoint (1024px+):
    - Full sidebar
    - Multi-column dashboard
    - Charts at full size
☐ Test on actual phone browser (or device simulator)

Deliverable: Fully responsive across all devices
```

#### Day 44: Performance + Security + Final Testing

```
Tasks:
☐ Performance optimization:
    - Lazy load route components:
      const DashboardPage = React.lazy(() => import('./pages/DashboardPage'))
    - Memoize expensive computations (useMemo for chart data)
    - Limit Firestore listeners (unsubscribe on unmount)
    - Debounce settings saves
    - Image optimization (compress any static assets)
    - Bundle size check: npm run build → check output size
☐ Security audit:
    - Verify NO API keys in frontend code
    - Verify Firestore security rules are deployed and working:
      - User A cannot read User B's data
      - Unauthenticated users cannot read anything
    - Verify Netlify Functions have keys set as environment variables
    - XSS prevention: sanitize any user input displayed
    - No sensitive data in localStorage (theme is fine, tokens are not)
☐ Comprehensive testing:
    - Create a fresh account → complete full onboarding
    - Use the app for a simulated "week":
      - Create 5 habits
      - Set up timetable
      - Log habits for 7 days
      - Check all charts
      - Chat with AI
      - Generate a report
      - Check notifications
      - Change settings
      - View profile
    - Test with second account → verify data isolation
☐ Lighthouse audit:
    - Performance score
    - Accessibility score
    - Best practices score
    - Fix any flagged issues

Deliverable: Optimized, secure, thoroughly tested application
```

#### Day 45: Final Deployment + Documentation

```
Tasks:
☐ Final Netlify deployment:
    - Verify all environment variables set
    - Verify Netlify Functions working in production
    - Verify Firebase production config correct
    - Test full flow on production URL
☐ Deploy Firestore security rules to production:
    - firebase deploy --only firestore:rules
☐ Create README.md:
    - App description + screenshots
    - Tech stack
    - Features list
    - Setup instructions:
      - Clone repo
      - npm install
      - Create Firebase project
      - Set up .env
      - Run locally: netlify dev
    - Environment variables documentation
    - Deployment instructions
☐ Create .env.example with all required variables (no values)
☐ Final QA on production:
    - Test on Chrome, Firefox, Safari
    - Test on mobile browser
    - Test auth flow
    - Test AI features
    - Test notifications
☐ 🎉 CELEBRATE — HabitForge is LIVE!

Deliverable: Production-ready, documented, deployed application
```

---

## 📊 Phase Summary

| Phase | Days | Focus | Key Deliverable |
|-------|------|-------|----------------|
| **1** | 1–8 | Foundation | Auth, routing, layout, theme, Firebase |
| **2** | 9–19 | Core Features | Habits CRUD, timetable, daily logging, streaks |
| **3** | 20–29 | Analytics | Dashboard, 5 chart types, report UI, leaderboard |
| **4** | 30–38 | AI Integration | Coach chat, savage reports, smart scheduling |
| **5** | 39–45 | Polish | Notifications, responsiveness, testing, deployment |

---

## 🚀 Quick Start — Your First Command

Open your terminal and run:

```bash
npm create vite@latest habitforge -- --template react
cd habitforge
npm install react-router-dom firebase recharts tailwindcss @tailwindcss/forms
npx tailwindcss init
npm install -D @netlify/functions
mkdir -p netlify/functions
mkdir -p src/{config,contexts,hooks,services,components,pages,utils,styles}
```

**Day 1 starts NOW. Go forge some habits. 🔥⚒️**