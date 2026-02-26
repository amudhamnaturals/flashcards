# CLAUDE.md – My Notebook (Flashcard Notes App)

## What Was Built

A **personal notes web app** (`index.html`) — a single HTML file with Google Sign-In and real-time cloud sync via Firebase. Notes are styled as handwritten flashcards on ruled notebook paper.

## Features

| Feature | Details |
|---|---|
| **Google Sign-In** | OAuth popup via Firebase Auth — no username/password needed |
| **Private notes** | Each user's notes stored at `/users/{uid}/notes/` — fully isolated |
| **Real-time sync** | `onSnapshot` listener — changes appear instantly across all devices |
| **Header** | Dark green sticky bar with avatar, display name, sync dot, dark mode toggle, sign-out |
| **Flashcards** | Title, date, body, tags, copy / edit / delete buttons |
| **Tags** | Press Enter to add free-form tag badges |
| **Search** | Filters by title, content, or tags in real time |
| **Dark Mode** | ☀️/🌙 toggle, preference saved in `localStorage` |
| **Sync indicator** | 🟢 green dot = synced · 🟡 pulsing = syncing · 🔴 = error |

## Firestore Data Model

```
/users/{uid}/notes/{noteId}
  - title:       string
  - body:        string
  - tags:        string[]
  - createdAt:   Timestamp (server)
  - updatedAt:   Timestamp (server)
```

## Required Firestore Security Rules

Apply these rules in the [Firebase Console](https://console.firebase.google.com) → Firestore → Rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/notes/{noteId} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

## How to Run

Google Sign-In **requires an HTTP origin** (not `file://`). Start a local dev server:

```bash
cd /Users/senthilpalanivelu/Desktop/flashcards
npx -y serve .
```

Then open **http://localhost:3000** in your browser.

## Tech Stack

- Pure **HTML / CSS / JS** — zero build step
- **Firebase v9 compat SDK** via CDN (Auth + Firestore)
- **Google Fonts** — Caveat (handwritten) + Inter (UI)
