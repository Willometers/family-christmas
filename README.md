# Family Christmas Planner

One static page (`index.html`) plus Firebase for shared answers. No build step, no framework.
Family members open the link and answer. No accounts: each browser signs in anonymously behind the scenes.

## 1. Create the Firebase project (about 10 minutes, free)

1. Go to https://console.firebase.google.com and click **Create a project**. Analytics can be off.
2. **Build > Firestore Database > Create database.** Pick a US location, start in **production mode**.
3. In Firestore, open the **Rules** tab, paste the contents of `firestore.rules`, and click **Publish**.
4. **Build > Authentication > Get started > Sign-in method**, enable **Anonymous**.
5. **Project settings (gear) > General > Your apps**, click the **web** icon (`</>`), register an app (skip Hosting setup there).
6. Copy the `firebaseConfig` values into `FIREBASE_CONFIG` near the top of the `<script type="module">` in `index.html`.

The config values are not secrets. The rules in `firestore.rules` are what protect the data.

## 2. Preview locally in VS Code

Install the **Live Server** extension, right-click `index.html`, choose **Open with Live Server**.
(Opening the file directly with file:// may block the Firebase imports.)

## 3. Host it for free

**Option A: Firebase Hosting** (same project, gives you `your-project.web.app`)

```
npm install -g firebase-tools
firebase login
firebase use --add        # pick your project
firebase deploy
```

`firebase deploy` also publishes `firestore.rules`.

**Option B: Netlify Drop**

Go to https://app.netlify.com/drop and drag this folder in. You get a link right away.
(If anonymous sign-in errors on that domain, add it under Authentication > Settings > Authorized domains.)

## Managing answers

- Answers live in Firestore under the `responses` collection, one document per person.
- To remove a test or duplicate answer, delete that document in the Firebase console.
- To reset before sending it out, delete the whole `responses` collection.

## Changing questions

Edit the `Q` array in `index.html`. Each question has an `id`, a `type`
(`text`, `area`, `one`, `many`, `range`), and `opts` for choices. `other: 1` adds a write-in box,
`day: 'eve'` or `'day'` labels which day it belongs to. The plan tab sections are in `renderPlan()`.
If you rename an `id` after people have answered, their old answers for it won't show.
