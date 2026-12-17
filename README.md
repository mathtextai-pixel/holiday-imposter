# Holiday Imposter: Live Classroom Edition

A real-time imposter word game. The teacher projects a 4-letter room code, and each student joins on their own Chromebook.
Everyone except the imposter(s) gets the secret holiday word.

## One-time setup (about 10 minutes, free)

The game syncs live through Google Firebase, so it needs its own free Firebase project.

1. Go to https://console.firebase.google.com and create a project (Analytics can be turned off).
2. **Security > Authentication > Get started > Sign-in method**: turn on **Anonymous** and save.
3. **Databases & Storage > Firestore Database > Create database** (any location, production mode).
   On the **Rules** tab, paste this and click **Publish**:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /holiday_imposter_rooms/{code} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```
4. On **Project Overview**, click the web icon (**</>**) to register a web app (leave Firebase Hosting unchecked).
   Copy the `firebaseConfig` values into the `FIREBASE_CONFIG` block near the top of the `<script>` in `index.html`.
   If you closed that screen, the values are under **Settings > General > Your apps**.
   (These values are meant to be public. It is safe to put them on GitHub.)

## Hosting on GitHub Pages

Repository **Settings > Pages > Deploy from a branch > main / (root)**. The game will be at
`https://<username>.github.io/<repo>/`.

## How to play

1. Teacher clicks **Teacher / Host**, picks a category and the number of imposters, and projects the code.
2. Students click **Student / Join**, enter the code and their name. At least 3 players are needed.
3. **Start Round** deals the words. Students shield their screens and tap to see their role.
4. Give clues and discuss. Then **Reveal Imposter & Word**, and play the next round.
