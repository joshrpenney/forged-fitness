# Forged

Responsive fitness tracking web app for Netlify.

## Deploy
Upload the contents of this folder to Netlify Drop / manual deploy. `index.html` must be at the deployment root.

## Firebase
This version includes the Forged Fitness Firebase web configuration, Email/Password Authentication and Firestore sync. Firestore rules are supplied in `firestore.rules` and should restrict each user to their own `/users/{uid}` document and subcollection paths.

## Notes
- Data can be used locally before sign-in.
- Signing in enables cloud sync to the user's private Firestore document.
- Keep a backup using Export data.
