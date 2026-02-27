# Prompt 1

Build me a personal notes web app as a single HTML file named index.html. I want to save my notes as flashcards that look like handwritten notebook pages - styled to resemble a student's ruled paper with a pencil feel. The app should have a dark green header bar at the top. On the left side of the header, show the app title 'My Notebook'. On the right side of the header, place a prominent 'New Card' button - this is the main way to add a new flashcard. Also add a dark mode toggle in the top right corner of the app - in light mode show the sun emoji  and in dark mode show the moon emoji. The app should auto update when the toggle is switched. Each flashcard should have: a title, a date, a note body, a copy button, an edit button, and a delete button. Each flashcard should also support multiple free-form tags - the user can type and add as many tags as they like (for example: 'python', 'meeting notes', 'ideas'). Tags should be displayed as small badge labels on the card. For now, save notes in the browser's local storage. After building the app, also create a [CLAUDE.md](http://claude.md/) file that explains what was built.

# Prompt 2

The app looks good. Now please upgrade it to use Firebase for cloud storage and Google Sign-In for login. Each user's notes should be private and automatically synced across all their devices. Keep the same design and features — just add the Firebase and Google Sign-In functionality on top


# Set Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/notes/{noteId} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

# Git Commands

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/amudhamnaturals/flashcards.git
git push -u origin main
```