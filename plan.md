# 🏗 PHASE 1 — Project Setup & Architecture

---

## Task 1: Initialize Next.js Project

### Subtasks

* Create Next.js app (App Router)
* Install dependencies:

  * @supabase/supabase-js
  * @supabase/auth-helpers-nextjs
  * Stripe SDK
  * Zod (validation)
  * React Hook Form
* Setup project structure:

  ```
  /app
  /components
  /lib
  /types
  /utils
  ```
* Configure environment variables:

  * NEXT_PUBLIC_SUPABASE_URL
  * NEXT_PUBLIC_SUPABASE_ANON_KEY
  * STRIPE_SECRET_KEY
  * STRIPE_WEBHOOK_SECRET

---

## Task 2: Create Supabase Project

### Subtasks

* Create new Supabase project
* Save:

  * anon public key
  * service role key
* Enable:

  * Email authentication
  * Email confirmation
* Configure auth redirect URLs
* Set JWT expiry duration

---

# 🗄 PHASE 2 — Database Architecture

This is the most critical part.

---

## Task 3: Create Database Tables

### Subtasks

### 1. profiles

* id (uuid, references auth.users)
* full_name
* avatar_url
* created_at

---

### 2. workspaces

* id
* name
* owner_id
* created_at

---

### 3. workspace_members

* id
* workspace_id
* user_id
* role (owner | manager | member)
* joined_at

---

### 4. tasks

* id
* workspace_id
* title
* description
* status (todo | in_progress | done)
* assigned_to
* created_by
* due_date
* created_at

---

### 5. subscriptions

* id
* workspace_id
* stripe_customer_id
* stripe_subscription_id
* status
* current_period_end

---

## Task 4: Add Constraints & Indexes

### Subtasks

* Add foreign keys
* Add ON DELETE CASCADE rules
* Add indexes:

  * workspace_members.user_id
  * workspace_members.workspace_id
  * tasks.workspace_id
  * subscriptions.workspace_id
* Add unique constraint:

  * one subscription per workspace

---

# 🔐 PHASE 3 — Row Level Security (Multi-Tenant Core)

---

## Task 5: Enable RLS on All Tables

### Subtasks

Enable RLS for:

* profiles
* workspaces
* workspace_members
* tasks
* subscriptions

---

## Task 6: Write RLS Policies

### Subtasks

### Workspaces

* User can SELECT workspace if:

  * They exist in workspace_members
* Only owner can UPDATE workspace
* Only owner can DELETE workspace

---

### Workspace Members

* User can SELECT members of their workspace
* Only owner can INSERT members
* Only owner can UPDATE roles
* Only owner can DELETE members

---

### Tasks

* User can SELECT tasks if member of workspace
* Manager+ can INSERT
* Manager+ can UPDATE
* Only owner can DELETE

---

### Subscriptions

* Only owner can SELECT
* Only owner can UPDATE

---

# 🔑 PHASE 4 — Authentication Flow

Using Supabase Auth.

---

## Task 7: Implement Auth UI

### Subtasks

* Signup page
* Login page
* Forgot password
* Logout button
* Form validation
* Error handling

---

## Task 8: Auto Create Profile + Workspace on Signup

### Subtasks

* Create DB trigger:

  * On new auth.user
  * Insert into profiles
* After first login:

  * Create default workspace
  * Insert into workspace_members as owner

---

## Task 9: Protected Routes

### Subtasks

* Create middleware.ts
* Redirect unauthenticated users
* Validate session on server
* Refresh token handling

---

# 🏢 PHASE 5 — Workspace System

---

## Task 10: Workspace Dashboard

### Subtasks

* Fetch user workspaces
* Workspace switcher component
* Create new workspace modal
* Store active workspace in state

---

## Task 11: Invite Members

### Subtasks

* Invite modal UI
* Insert into workspace_members
* Assign default role = member
* Prevent duplicate invites
* Role dropdown (owner only)

---

## Task 12: Role Management

### Subtasks

* Update role dropdown
* Validate role change
* Prevent owner self-removal
* Prevent removing last owner

---

# 📋 PHASE 6 — Task Management System

---

## Task 13: Task CRUD

### Subtasks

* Create task modal
* Insert task
* Update task
* Change status
* Delete task
* Assign user dropdown
* Due date picker

---

## Task 14: Task Filtering

### Subtasks

* Filter by:

  * Status
  * Assigned user
* Search by title
* Sort by due date

---

## Task 15: UI States

### Subtasks

* Loading states
* Empty states
* Error states
* Optimistic updates

---

# 💳 PHASE 7 — Stripe Subscription System

Using:

* Stripe Checkout
* Supabase Edge Functions

---

## Task 16: Create Stripe Products

### Subtasks

* Create product in Stripe dashboard
* Create recurring monthly price
* Save price ID

---

## Task 17: Create Checkout Edge Function

### Subtasks

* Create Supabase Edge Function
* Verify user session
* Create Stripe checkout session
* Attach workspace_id as metadata
* Return checkout URL

---

## Task 18: Handle Webhooks

### Subtasks

* Create webhook Edge Function
* Listen for:

  * checkout.session.completed
  * invoice.payment_failed
  * customer.subscription.deleted
* Update subscriptions table
* Store:

  * stripe_customer_id
  * stripe_subscription_id
  * status
  * period_end

---

## Task 19: Lock App if Subscription Inactive

### Subtasks

* On workspace load:

  * Check subscription status
* If not active:

  * Show upgrade banner
  * Block task creation
* Only owner can access billing page

---

# 🎨 PHASE 8 — UI / UX Completion

---

## Task 20: Layout System

### Subtasks

* Sidebar navigation
* Top bar
* Workspace switcher
* Role badge display
* Mobile responsiveness

---

## Task 21: Billing Page

### Subtasks

* Show:

  * Plan name
  * Status
  * Next billing date
* Upgrade button
* Cancel subscription button

---

# 🔍 PHASE 9 — Testing & Validation

---

## Task 22: Manual Testing

### Subtasks

* Test each role
* Test RLS (try API calls manually)
* Test multi-workspace access
* Test subscription flow

---

## Task 23: Security Testing

### Subtasks

* Attempt unauthorized access
* Validate RLS with direct SQL
* Confirm user cannot see other workspace data
* Test expired subscription scenario

---

# 🚀 PHASE 10 — Deployment

---

## Task 24: Production Setup

### Subtasks

* Configure production Supabase
* Configure Stripe live keys
* Set environment variables
* Configure domain
* Enable HTTPS

---

## Task 25: Performance Optimizations

### Subtasks

* Add DB indexes
* Paginate tasks
* Optimize queries
* Add caching if needed

---

# 📈 PHASE 11 — Post-MVP Improvements

---

## Future Tasks

* Email notifications
* Activity logs
* Audit trails
* Team analytics
* Realtime task updates
* File attachments (Supabase Storage)
* Multi-plan pricing tiers