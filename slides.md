---
theme: default
background: https://source.unsplash.com/1920x1080/?code,technology
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## PocketBase Workshop
  Build a Notes app with PocketBase and your favorite framework
drawings:
  persist: false
transition: slide-left
title: PocketBase Workshop
mdc: true
---

# PocketBase Workshop
## Build a Notes App Together

Follow along and build a working app in real-time!

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space to start <carbon:arrow-right class="inline"/>
  </span>
</div>

---
layout: default
---

# What is PocketBase?

<div class="space-y-6 text-left">

## Backend as a Service (BaaS)

- **Single executable** - Complete backend in one file
- Built in **Go** with **SQLite** database
- Includes:
  - Database management
  - REST APIs
  - Authentication (OAuth)
  - Real-time subscriptions
  - File storage
  - Admin dashboard

</div>

<div class="mt-8 text-center">

<a href="https://pocketbase.io/demo/" target="_blank" class="text-blue-400 hover:underline">
  Check out the PocketBase Demo →
</a>

</div>

---
layout: two-cols
---

# Why PocketBase?

<div class="space-y-4 text-left">

## Key Advantages

✅ **Great JavaScript SDK** - Seamless integration

✅ **Active development** - Responsive community on GitHub

✅ **Easy OAuth** - Google, GitHub, Microsoft setup

✅ **Simple table management** - Intuitive UI

✅ **Custom endpoints** - JavaScript functions

✅ **Event hooks** - beforeCreate, afterUpdate, etc.

✅ **Real-time subscriptions** - Built-in live updates

✅ **Easy to host** - Self-host through Docker or PocketHost

✅ **Completely FREE** 🎉

</div>

::right::

<div class="space-y-4 text-left mt-12">

## Developer Experience

- **Great documentation** 📚
- **Intuitive admin UI**
- **Relational fields** (1-1, 1-n, n-1)
- **File storage**
- **Rich text editor**
- **Email fields**
- **SQLite** - Easy to backup/move

</div>

---
layout: default
---

# Performance & Limitations

<div class="grid grid-cols-2 gap-6">

<div>

## Performance

- **Vertical scaling only** (single server)
- Can serve **10,000+ concurrent users** on a $4 VPS
- Great for:
  - Small to midsize applications
  - SaaS applications
  - Mobile API backends
  - Intranet applications

</div>

<div>

## Limitations

⚠️ **No database migrations**
- Manual schema updates required
- Data transformations can be difficult

⚠️ **Custom query language**
- Limited compared to SQL
- Complex queries may not be possible

⚠️ **File storage**
- Limited to host storage specs
- Only S3-compatible storage integration

</div>

</div>

---
layout: two-cols
---

# How PocketBase Works

<div class="space-y-4 text-left">

## Collections (Tables)

1. **Create a collection** - Name it (e.g., `notes`)
2. **Add fields** - Text, Number, Relation, File, etc.
3. **Set rules** - Who can read/write (API Rules tab)

## Fields

- **Text** - Simple text input
- **Number** - Numeric values
- **Relation** - Link to other collections (1-1, 1-n, n-1)
- **File** - File uploads
- **Editor** - Rich text
- **Email** - Email validation
- **Auto fields** - `id`, `created`, `updated`

</div>

::right::

<div class="space-y-4 text-left mt-12">

## Rules

Control access with expressions like:
```
@request.auth.id != "" && user = @request.auth.id
```

This ensures:
- ✅ User must be authenticated
- ✅ User can only access their own data
- ✅ Secure by default

</div>

---
layout: default
---

# Users in PocketBase

<div class="grid grid-cols-2 gap-6">

<div>

## SuperUsers (Admins)

- **Full access** to admin dashboard
- Can manage collections, fields, rules
- Can view/edit all data
- Created during initial setup
- Used for administration only

</div>

<div>

## Normal Users

- **Regular app users**
- Created through API or dashboard
- Access controlled by **API Rules**
- Can only access data based on rules
- Used in your application

</div>

</div>

<div class="mt-8 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>
<strong>Important:</strong> SuperUsers are for admin tasks.<br>
Your app uses normal users with API Rules to control access
</div>

</div>

---
layout: default
---

# OAuth Integrations

<div class="space-y-4 text-left">

## Easy OAuth Setup

PocketBase makes OAuth configuration simple with built-in support for:

- ✅ **Google** - Google Sign-In
- ✅ **GitHub** - GitHub OAuth
- ✅ **Microsoft** - Microsoft/Azure AD
- ✅ **Facebook** - Facebook Login
- ✅ **Discord** - Discord OAuth
- ✅ **Twitter** - Twitter OAuth
- ✅ **And more...**

</div>

<div class="mt-6 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>
<strong>No more wrestling with cryptic OAuth setups</strong><br>
Just configure in the dashboard and you're ready to go
</div>

</div>

---
layout: default
---

# What We're Building

<div class="space-y-6">

## A Simple Notes App 📝

A web application where users can:

- ✅ **Create** notes with title and content
- ✅ **View** all their notes
- ✅ **Update** existing notes
- ✅ **Delete** notes they don't need anymore

</div>

<div class="mt-8 grid grid-cols-2 gap-4">

<div class="p-4 bg-gray-800 rounded">

### Frontend
- Your choice: **Angular**, **React**, **Vue**, or **Svelte**
- Simple UI to manage notes
- Real-time updates

</div>

<div class="p-4 bg-gray-800 rounded">

### Backend
- **PocketBase** for data storage
- **PocketHost** for free hosting
- REST API + Real-time subscriptions

</div>

</div>

---
layout: default
---

# Workshop Structure

<div class="space-y-4 text-left">

1. **Set up PocketBase** on PocketHost (5 minutes)

2. **Create the Notes collection** in PocketBase dashboard

3. **Configure collection rules** (who can read/write)

4. **Set up your frontend project** (Angular/React/Vue/etc)

5. **Install PocketBase SDK** and connect to your instance

6. **Create helper methods** for CRUD operations

7. **Build the UI** to create, read, update, and delete notes

</div>

<div class="mt-8 p-4 bg-indigo-900 rounded flex gap-3 justify-center">

<div>💡</div>
<div>We'll go step by step - follow along at your own pace</div>

</div>

---
layout: two-cols
---

# Step 1: Set Up PocketBase on PocketHost

<div class="space-y-4 text-left">

## Quick Setup (2 minutes)

1. Go to **[pockethost.io](https://pockethost.io/)**

2. Click **"Get Started"** or **"Sign Up"**

3. Create a free account (no credit card required)

4. Click **"Create Instance"**

5. Choose a name for your instance (e.g., `my-notes-app`)

6. Wait ~30 seconds for your instance to be created

</div>

::right::

<div class="space-y-4 text-left mt-12">

7. **Copy your instance URL** - you'll need this!

   ```
   https://your-instance.pockethost.io
   ```

<div class="mt-6 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>Keep your instance URL handy - we'll use it throughout the workshop</div>

</div>

</div>

---
layout: default
---

# Step 1: Access Your PocketBase Dashboard

<div class="space-y-6 text-left">

## Open the Admin Dashboard

1. Click on your instance in PocketHost

2. Click **"Open Admin UI"** button

3. **Login with your PocketHost account:**
   - Use the same email and password you used to sign up for PocketHost
   - Your admin login is the same as your PocketHost account

4. You'll be taken directly to the PocketBase dashboard!

</div>

<div class="mt-6 grid grid-cols-2 gap-4">

<div class="p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>Bookmark your admin dashboard URL - you'll use it to manage your data</div>

</div>

<div class="p-4 bg-green-900 rounded flex gap-3">

<div>✅</div>
<div>
<strong>Note:</strong> When using PocketHost, your admin credentials are the same as your PocketHost account.<br>
No separate setup needed!
</div>

</div>

</div>

---
layout: default
---

# Step 2: Create the Notes Collection

<div class="space-y-6 text-left">

## In the PocketBase Dashboard:

1. Click **"Collections"** in the left sidebar

2. Click the **"+"** button (New Collection)

3. Name your collection: **`notes`**

4. Click **"Create"**

5. You'll see the collection editor - we'll add fields next!

</div>

<div class="mt-6 text-center">

🎯 Collection name: **`notes`** (lowercase, plural)

</div>

---
layout: two-cols
---

# Step 2: Add Fields to Notes Collection

<div class="space-y-3 text-left text-sm">

## Add These Fields (click "New Field" for each):

<strong>1. Title Field</strong>
- Name: `title` | Type: `Text` | Required: ✅ | Max: `200`

<strong>2. Content Field</strong>
- Name: `content` | Type: `Text` (or `Editor`) | Required: ✅

</div>

::right::

<div class="space-y-3 text-left text-sm mt-12">

<strong>3. User Field (Relation)</strong>
- Name: `user` | Type: `Relation`
- Collection: `users` | Relation: `Many to one` | Required: ✅

<div class="mt-4 text-xs p-4 bg-indigo-900 rounded flex gap-2">

<div>💡</div>
<div>Click <strong>"Create"</strong> after configuring each field</div>

</div>

</div>

---
layout: two-cols
---

# Step 3: Configure Collection Rules

<div class="space-y-4 text-left">

## Set Up Access Rules

In your `notes` collection, click on the **"API Rules"** tab.

## All Rules Use the Same Pattern:

```
@request.auth.id != "" && user = @request.auth.id
```

<strong>Apply this rule to all 5 fields:</strong>
- List/Search Rule
- View Rule
- Create Rule
- Update Rule
- Delete Rule

</div>

::right::

<div class="mt-12 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div><strong>Copy this rule</strong> and paste it into all 5 rule fields</div>

</div>

---
layout: default
---

# Step 3: Rule Explanation

<div class="space-y-4 text-left">

## What This Rule Means:

- `@request.auth.id != ""` - User must be logged in
- `user = @request.auth.id` - The note's user field must match the logged-in user

This ensures:
- ✅ User must be authenticated
- ✅ User can only access their own notes
- ✅ Secure by default

</div>

<div class="mt-8 p-4 bg-green-900 rounded flex gap-3 justify-center">

<div>✅</div>
<div>Your PocketBase backend is now ready!</div>

</div>

---
layout: default
---

# Step 4: Set Up Your Frontend Project

<div class="text-center mb-8">

## Pick your Poison🧪

</div>

<div class="grid grid-cols-2 gap-4 mt-12">

<div class="p-4 bg-gray-800 rounded text-left">

### Angular
```bash
npx @angular/cli new notes-app
cd notes-app
npm install pocketbase
```

</div>

<div class="p-4 bg-gray-800 rounded text-left">

### React
```bash
npx create-react-app notes-app
cd notes-app
npm install pocketbase
```

</div>

<div class="p-4 bg-gray-800 rounded text-left">

### Vue
```bash
npx create-vue@latest notes-app
cd notes-app
npm install
npm install pocketbase
```

</div>

<div class="p-4 bg-gray-800 rounded text-left">

### Svelte
```bash
npx create-svelte@latest notes-app
cd notes-app
npm install
npm install pocketbase
```

</div>

</div>

---
layout: default
---

# Step 4: Create Environment Config

<div class="space-y-4 text-left">

## Create a config file with your PocketBase URL

### Angular: `src/environments/environment.ts`
```typescript
export const environment = {
  production: false,
  pocketbaseUrl: 'https://your-instance.pockethost.io'
};
```

### React/Vue/Svelte: `.env` file
```bash
VITE_POCKETBASE_URL=https://your-instance.pockethost.io
```

<div class="mt-4 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div><strong>Replace</strong> `your-instance.pockethost.io` with your actual PocketHost URL</div>

</div>

</div>

---
layout: default
---

# Step 5: Initialize PocketBase Client

<div class="space-y-4 text-left">

## Create a PocketBase Service/Module

### Create `src/services/pocketbase.ts`

```typescript
import PocketBase from 'pocketbase';

// For Angular:
import { environment } from './environment';
export const pb = new PocketBase(environment.pocketbaseUrl);

// For React/Vue/Svelte:
export const pb = new PocketBase(import.meta.env.VITE_POCKETBASE_URL);
```

</div>

<div class="mt-6 p-4 bg-green-900 rounded flex gap-3">

<div>✅</div>
<div>Your PocketBase client is ready to use!</div>

</div>

---
layout: default
---

# Step 5: Base Record Model

<div class="space-y-4 text-left">

## PocketBase Base Fields

Every PocketBase record has these **default fields**:

- **`id`** - Unique identifier (auto-generated)
- **`created`** - Timestamp when record was created (auto-generated)
- **`updated`** - Timestamp when record was last updated (auto-generated)

<div class="mt-4 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>These base fields are configurable in the collection settings</div>

</div>

</div>

---
layout: default
---

# Step 5: Base Record Model (Interface)

<div class="space-y-4 text-left">

## Create Base Interface

### Create `src/models/base.model.ts`

```typescript
export interface BaseRecord {
  id: string;        // Auto-generated unique identifier from PocketBase
  created: string;   // Auto-generated timestamp when record was created
  updated: string;   // Auto-generated timestamp when record was last updated
}
```

<div class="mt-4 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>All your collection models can extend this base interface to get these fields automatically</div>

</div>

</div>

---
layout: default
---

# Step 5: Create the Notes Model

<div class="space-y-4 text-left">

## Define Your Note Type

### Create `src/models/note.ts`

```typescript
import { BaseRecord } from './base.model';

export interface Note extends BaseRecord {
  title: string;     // User-provided title field (required, max 200 chars)
  content: string;   // User-provided content field (required)
  user: string;      // Relation to users collection (user ID who owns this note)
}
```

</div>

<div class="mt-6 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>This matches the fields we created in PocketBase</div>

</div>

---
layout: default
---

# Step 6: Create Typed PocketBase Service

<div class="space-y-6 text-left">

## Why a Typed Service?

PocketBase doesn't have built-in TypeScript types for your collections. A typed service wrapper gives you:

- ✅ **Type safety** - Compile-time error checking
- ✅ **IntelliSense** - Auto-completion for fields
- ✅ **Better DX** - Replace `RecordModel` with your own types
- ✅ **Refactoring** - Easy to update when schema changes

</div>

---
layout: default
---

# Step 6: Create Typed PocketBase Service (Types)

<div class="space-y-4 text-left">

## Create Type Definitions

In `src/services/pocketbase.service.ts`, create these types **next to** the PocketbaseService class:

```typescript
type ListOptions = { 
  expand?: string; 
  filter?: string; 
  sort?: string 
};

type GetOptions = { 
  expand?: string 
};
```

<div class="mt-4 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>The `expand` option automatically resolves relation fields and includes the full related record(s) instead of just the ID. For example, expanding `user` on a note will return the complete user object instead of just the user ID string.</div>

</div>

</div>

---
layout: default
---

# Step 6: Create Typed PocketBase Service (Implementation)

<div class="text-center mb-8">

## Create the PocketbaseService Class

</div>

<div class="grid grid-cols-2 gap-4 mt-8">

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### create&lt;T&gt;
```typescript
async create<T>(
  collectionName: string, 
  item: Partial<T>
): Promise<T> {
  const result = await pb
    .collection(collectionName)
    .create(item);
  return result as T;
}
```

</div>

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### update&lt;T&gt;
```typescript
async update<T extends BaseModel>(
  collectionName: string, 
  item: T
): Promise<T> {
  const result = await pb
    .collection(collectionName)
    .update(item.id, item);
  return result as T;
}
```

</div>

</div>

---
layout: default
---

# Step 6: Create Typed PocketBase Service (Implementation - Part 2)

<div class="text-center mb-8">

</div>

<div class="grid grid-cols-2 gap-4 mt-8">

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### getAll&lt;T&gt;
```typescript
async getAll<T>(
  collectionName: string, 
  options?: ListOptions
): Promise<T[]> {
  const data = await pb
    .collection(collectionName)
    .getFullList(options);
  return data as T[];
}
```

</div>

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### getOne&lt;T&gt;
```typescript
async getOne<T>(
  collectionName: string, 
  id: string, 
  options?: GetOptions
): Promise<T> {
  const data = await pb
    .collection(collectionName)
    .getOne(id, options);
  return data as T;
}
```

</div>

</div>

---
layout: default
---

# Step 6: Create Typed PocketBase Service (Implementation - Part 3)

<div class="text-center mb-8">

## Add the Delete Method

</div>

<div class="grid grid-cols-1 gap-4 mt-8 max-w-2xl mx-auto">

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### delete
```typescript
async delete(
  collectionName: string, 
  id: string
): Promise<boolean> {
  await pb
    .collection(collectionName)
    .delete(id);
  return true;
}
```

</div>

</div>

---
layout: default
---

# Step 6: Create Typed PocketBase Service (Implementation - Part 4)

<div class="text-center mb-8">

## Complete the Service

</div>

<div class="text-left max-w-3xl mx-auto">

```typescript
import PocketBase, { BaseModel } from 'pocketbase';
import { pb } from './pocketbase';

// Add ListOptions and GetOptions types here

export class PocketbaseService {
  // Add all CRUD methods here
}

// Export a singleton instance
export const pocketbaseService = new PocketbaseService();
```

</div>

---
layout: default
---

# Step 7: Using pocketbaseService

<div class="grid grid-cols-2 gap-4 mt-8">

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### getAll&lt;T&gt;
```typescript
import { pocketbaseService } from './services/pocketbase.service';
import { Note } from './models/note';

const notes = await pocketbaseService.getAll<Note>('notes', {
  sort: '-created',
});
```

</div>

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### getOne&lt;T&gt;
```typescript
const note = await pocketbaseService.getOne<Note>('notes', 'note-id');
```

</div>

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### create&lt;T&gt;
```typescript
import { pb } from './services/pocketbase';

const userId = pb.authStore.model?.id;
const newNote = await pocketbaseService.create<Note>('notes', {
  title: 'My Note',
  content: 'Note content',
  user: userId,
});
```

</div>

<div class="p-4 bg-gray-800 rounded text-left text-sm">

### update&lt;T&gt;
```typescript
const updated = await pocketbaseService.update<Note>('notes', {
  ...note,
  title: 'Updated title',
});
```

</div>

</div>

---
layout: default
---

# But Wait, We Need to Be Logged In!

<div class="space-y-4 text-left">

PocketBase has an **"AuthStore"** for this.

<div class="mt-6 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>The AuthStore manages authentication state and provides methods for login, logout, and checking authentication status</div>

</div>

</div>

---
layout: default
---

# Step 8: Authentication

<div class="space-y-4 text-left">

## Login

```typescript
import { pb } from './services/pocketbase';

await pb.collection('users').authWithPassword('email@example.com', 'password');
```

## Logout

```typescript
pb.authStore.clear();
```

## Check if Logged In

```typescript
const isLoggedIn = pb.authStore.isValid;
```

<div class="mt-6 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div><strong>Remember:</strong> Create a user in the PocketBase dashboard first before logging in</div>

</div>

</div>

---
layout: two-cols
---

# Step 9: Build the UI

<div class="space-y-4 text-left">

1. **Login Form**
   - Email and password fields
   - Call `login()`

2. **Notes List**
   - Display all notes using `getAllNotes()`
   - Show title and preview of content

3. **Create Note Form**
   - Title and content inputs
   - Call `createNote()`

</div>

::right::

<div class="space-y-4 text-left mt-12">

4. **Edit Note Form**
   - Pre-filled with existing data
   - Call `updateNote()`

5. **Delete Button**
   - Call `deleteNote()`

</div>

---
layout: two-cols
---

# Testing Your App

<div class="space-y-4 text-left">

1. **Start your dev server**
   ```bash
   npm run dev  # or ng serve, npm start, etc.
   ```

2. **Create a user in PocketBase dashboard**
   - Go to Collections → users → Create new record

3. **Login**
   - Use the user's email and password you created in the previous step

</div>

::right::

<div class="space-y-4 text-left mt-12">

4. **Create a note**
   - Fill in title and content
   - Click create
   - Saved to Pocketbase

5. **Update a note**
   - Click edit on a note
   - Change the content
   - Saved to Pocketbase

6. **Delete a note**
   - Click delete
   - Note should disappear from Pocketbase 

</div>

---
layout: two-cols
---

# View Your Data in PocketBase

<div class="space-y-4 text-left">

1. Go back to your PocketBase admin dashboard

2. Click on **"Collections"** → **"notes"**

3. Click on **"Records"** tab

4. You should see all the notes you created!

5. You can also:
   - Edit notes directly in the dashboard
   - Delete notes
   - View the data structure
   - See when notes were created/updated
   - Update the table structure

</div>

::right::

<div class="mt-12 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>This is great for debugging and managing your data during development</div>

</div>

---
layout: default
---

# Bonus: Real-time Updates

<div class="space-y-4 text-left">

```typescript
import { pb } from './services/pocketbase';

// Subscribe to all note changes
const unsubscribe = pb.collection('notes').subscribe('*', (e) => {
  console.log('Note changed:', e.action, e.record);
  
  if (e.action === 'create') {
    // Add new note to your list
  } else if (e.action === 'update') {
    // Update note in your list
  } else if (e.action === 'delete') {
    // Remove note from your list
  }
  
  // Refresh your notes list
  loadNotes();
});

// Don't forget to unsubscribe when component unmounts!
// unsubscribe();
```

</div>

<div class="mt-4 p-4 bg-indigo-900 rounded flex gap-3">

<div>💡</div>
<div>With real-time subscriptions, your UI updates automatically when data changes</div>

</div>

---
layout: two-cols
---

# What You've Built! 🎉

<div class="space-y-4 text-left">

✅ **PocketBase backend** hosted on PocketHost

✅ **Notes collection** with proper fields and rules

✅ **Authentication** (login/logout)

✅ **Full CRUD operations**
   - Create notes
   - Read/View notes
   - Update notes
   - Delete notes

</div>

::right::

<div class="space-y-4 text-left mt-12">

✅ **Secure access rules** (users only see their own notes)

✅ **Real-time subscriptions** (optional bonus)

</div>

<div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 text-center">

<button @click="startConfetti" class="px-6 py-3 bg-indigo-600 hover:bg-indigo-700 text-white rounded-lg text-lg font-semibold cursor-pointer transition-colors">
  🎉
</button>

</div>

<script setup>
import { onUnmounted, ref } from 'vue'

let canvas = null
let animationId = null
const hasTriggered = ref(false)

function startConfetti() {
  // Only trigger once
  if (hasTriggered.value) {
    return
  }
  hasTriggered.value = true
  
  // Remove any existing canvas
  const existing = document.getElementById('confetti-canvas')
  if (existing) {
    existing.remove()
  }
  
  // Simple confetti effect using canvas
  canvas = document.createElement('canvas')
  canvas.id = 'confetti-canvas'
  canvas.style.position = 'fixed'
  canvas.style.top = '0'
  canvas.style.left = '0'
  canvas.style.width = '100%'
  canvas.style.height = '100%'
  canvas.style.pointerEvents = 'none'
  canvas.style.zIndex = '9999'
  document.body.appendChild(canvas)
  
  const ctx = canvas.getContext('2d')
  canvas.width = window.innerWidth
  canvas.height = window.innerHeight
  
  const confetti = []
  const colors = ['#ff6b6b', '#4ecdc4', '#45b7d1', '#f9ca24', '#f0932b', '#eb4d4b', '#6c5ce7', '#a29bfe']
  
  for (let i = 0; i < 150; i++) {
    confetti.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height - canvas.height,
      r: Math.random() * 6 + 4,
      d: Math.random() * confetti.length,
      color: colors[Math.floor(Math.random() * colors.length)],
      tilt: Math.floor(Math.random() * 10) - 10,
      tiltAngleIncrement: Math.random() * 0.07 + 0.05,
      tiltAngle: 0
    })
  }
  
  let startTime = Date.now()
  const spawnDuration = 2000 // Stop spawning after 2 seconds
  let shouldSpawn = true
  
  function draw() {
    if (!canvas || !document.body.contains(canvas)) return
    
    // Stop spawning new confetti after duration
    if (Date.now() - startTime > spawnDuration) {
      shouldSpawn = false
    }
    
    ctx.clearRect(0, 0, canvas.width, canvas.height)
    
    let hasVisibleConfetti = false
    
    confetti.forEach((c, i) => {
      if (!c) return
      
      ctx.beginPath()
      ctx.lineWidth = c.r / 2
      ctx.strokeStyle = c.color
      ctx.moveTo(c.x + c.tilt + c.r, c.y)
      ctx.lineTo(c.x + c.tilt, c.y + c.tilt + c.r)
      ctx.stroke()
      
      c.tiltAngle += c.tiltAngleIncrement
      // Make confetti fall faster (increased from ~3 to ~8)
      c.y += (Math.cos(c.d) + 8 + c.r / 2) / 2
      c.tilt = Math.sin(c.tiltAngle - i / 3) * 15
      
      // Check if confetti is still on screen
      if (c.y < canvas.height) {
        hasVisibleConfetti = true
      }
      
      if (c.y > canvas.height) {
        if (shouldSpawn) {
          // Spawn new confetti only if we're still in spawn period
          confetti[i] = {
            x: Math.random() * canvas.width,
            y: -20,
            r: c.r,
            d: c.d,
            color: c.color,
            tilt: Math.floor(Math.random() * 10) - 10,
            tiltAngleIncrement: c.tiltAngleIncrement,
            tiltAngle: 0
          }
        } else {
          // Mark as off-screen, don't respawn
          confetti[i] = null
        }
      }
    })
    
    // Remove null entries
    for (let i = confetti.length - 1; i >= 0; i--) {
      if (confetti[i] === null) {
        confetti.splice(i, 1)
      }
    }
    
    // Stop animation when all confetti is off screen and we've stopped spawning
    if (!hasVisibleConfetti && !shouldSpawn) {
      stopConfetti()
      return
    }
    
    animationId = requestAnimationFrame(draw)
  }
  
  draw()
}

function stopConfetti() {
  if (animationId) {
    cancelAnimationFrame(animationId)
    animationId = null
  }
  const existing = document.getElementById('confetti-canvas')
  if (existing) {
    existing.remove()
  }
  canvas = null
}

onUnmounted(() => {
  stopConfetti()
})
</script>

---
layout: two-cols
---

# Next Steps

<div class="space-y-4 text-left">

## Ideas to Extend Your App:

- 📝 Add **rich text editing** (change content field to Editor type)
- 📎 Add **file attachments**
- 🔐 Add **OAuth2 login** with <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 640 640" class="inline mx-1"><path fill="currentColor" d="M564 325.8C564 467.3 467.1 568 324 568C186.8 568 76 457.2 76 320S186.8 72 324 72c66.8 0 123 24.5 166.3 64.9l-67.5 64.9c-88.3-85.2-252.5-21.2-252.5 118.2c0 86.5 69.1 156.6 153.7 156.6c98.2 0 135-70.4 140.8-106.9H324v-85.3h236.1c2.3 12.7 3.9 24.9 3.9 41.4"/></svg>, <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 640 640" class="inline mx-1"><path fill="currentColor" d="M96 96h214.6v214.6H96zm233.4 0H544v214.6H329.4zM96 329.4h214.6V544H96zm233.4 0H544V544H329.4z"/></svg>, or <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 640 640" class="inline mx-1"><path fill="currentColor" d="M524.5 133.8c-.2-.3-.4-.6-.8-.7c-38.1-17.5-78.4-30-119.7-37.1c-.4-.1-.8 0-1.1.1s-.6.4-.8.8c-5.5 9.9-10.5 20.2-14.9 30.6c-44.6-6.8-89.9-6.8-134.4 0c-4.5-10.5-9.5-20.7-15.1-30.6c-.2-.3-.5-.6-.8-.8s-.7-.2-1.1-.2c-41.3 7.1-81.6 19.6-119.7 37.1c-.3.1-.6.4-.8.7c-76.2 113.8-97.1 224.9-86.9 334.5c0 .3.1.5.2.8s.3.4.5.6c44.4 32.9 94 58 146.8 74.2c.4.1.8.1 1.1 0s.7-.4.9-.7c11.3-15.4 21.4-31.8 30-48.8c.1-.2.2-.5.2-.8s0-.5-.1-.8s-.2-.5-.4-.6s-.4-.3-.7-.4c-15.8-6.1-31.2-13.4-45.9-21.9c-.3-.2-.5-.4-.7-.6s-.3-.6-.3-.9s0-.6.2-.9s.3-.5.6-.7c3.1-2.3 6.2-4.7 9.1-7.1c.3-.2.6-.4.9-.4s.7 0 1 .1c96.2 43.9 200.4 43.9 295.5 0c.3-.1.7-.2 1-.2s.7.2.9.4c2.9 2.4 6 4.9 9.1 7.2c.2.2.4.4.6.7s.2.6.2.9q0 .45-.3.9t-.6.6c-14.7 8.6-30 15.9-45.9 21.8c-.2.1-.5.2-.7.4s-.3.4-.4.7s-.1.5-.1.8s.1.5.2.8c8.8 17 18.8 33.3 30 48.8c.2.3.6.6.9.7s.8.1 1.1 0c52.9-16.2 102.6-41.3 147.1-74.2c.2-.2.4-.4.5-.6s.2-.5.2-.8c12.3-126.8-20.5-236.9-86.9-334.5zm-302 267.7c-29 0-52.8-26.6-52.8-59.2s23.4-59.2 52.8-59.2c29.7 0 53.3 26.8 52.8 59.2c0 32.7-23.4 59.2-52.8 59.2m195.4 0c-29 0-52.8-26.6-52.8-59.2s23.4-59.2 52.8-59.2c29.7 0 53.3 26.8 52.8 59.2c0 32.7-23.2 59.2-52.8 59.2"/></svg>
- 🏷️ Add **tags/categories** to notes
- 🔍 Add **search functionality**

</div>

::right::

<div class="space-y-4 text-left mt-12">

- 📅 Add **due dates** and reminders
- 👥 Share notes with other users
- 🌙 Add **dark mode** to your UI
- 📱 Make it **mobile responsive**

</div>

<div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 text-center">

<div class="p-4 bg-indigo-900 rounded flex gap-3 justify-center">

<div>💡</div>
<div>The PocketBase dashboard makes it easy to add new fields to your collection</div>

</div>

</div>

---
layout: two-cols
---

# Resources

<div class="space-y-4 text-left">

## Documentation

- [PocketBase Docs](https://pocketbase.io/docs/)
- [JavaScript SDK](https://github.com/pocketbase/js-sdk)
- [PocketHost](https://pockethost.io/)

## Help

- [PocketBase GitHub](https://github.com/pocketbase/pocketbase)
- [Discord Community](https://discord.gg/d5WvbrkdpR)

</div>

::right::

<div class="space-y-4 text-left mt-12">

## Your Instance

- Admin Dashboard: Your PocketHost instance URL + `/_/`
- API URL: Your PocketHost instance URL

</div>

---
layout: end
---

# Questions?

<div class="mt-12 text-center text-2xl">

Thanks for following along! 🎉

</div>

<div class="mt-8 text-center">

Happy coding! 🚀

</div>
