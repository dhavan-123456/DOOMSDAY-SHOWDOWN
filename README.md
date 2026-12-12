DOOMSDAY SHOWDOWN — FIREBASE DEPLOYMENT FILES

Files in this folder:
- index.html            Game website (Firebase Authentication + Realtime Database)
- firebase.json         Firebase Hosting and Realtime Database rules configuration
- .firebaserc           Selects Firebase project: doomsday-showdown
- database.rules.json   Basic authenticated-user room rules

DEPLOY
1. Install Node.js (LTS) from https://nodejs.org/.
2. Open Command Prompt in this folder.
3. Run: npm install -g firebase-tools
4. Run: firebase login
5. Run: firebase deploy --only hosting,database
6. When deployment finishes, Firebase prints the Hosting URL. Open it to test.

FIREBASE CONSOLE CHECKS
- Authentication > Sign-in method: enable Anonymous.
- Realtime Database: use the existing database in asia-southeast1.
- Hosting: initialize/deploy with the Firebase CLI command above.

IMPORTANT SECURITY NOTE
The included database rules are suitable only for initial testing. They require authentication and a signed-in user to be present in a room's players list, but they do not prevent a room member from changing shared game data or other players. Do not use these rules for a competitive/public production game without stronger server-side validation (for example, trusted Cloud Functions) and abuse controls.

The HTML uses the Firebase web app configuration supplied for this project. A Firebase web API key is expected to be visible in browser code; never put service-account private keys or passwords in this folder.

This project has not been live-tested against your Firebase project from this environment. Test creating a room on one browser/device and joining it from another before sharing the link.
