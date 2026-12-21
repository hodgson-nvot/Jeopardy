# Classroom Jeopardy: setup

Students join from their laptops with a game code. No accounts are needed. The live buzzers run on a free Google Firebase database, which takes about 10 minutes to set up once.

## What goes where

| File | Upload to GitHub? |
|---|---|
| `index.html` | Yes |
| `firebase-config.js` | Yes, after you paste your settings into it (step 4) |
| `database.rules.json` | Optional. You paste its contents into Firebase in step 3 |
| `my-boards.json` | **No.** It holds your answers. Keep it on your computer and import it from the game's home screen |

## 1. Create a Firebase project
1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Create a project** (or **Add project**), name it something like `classroom-jeopardy`, and turn off Google Analytics. It isn't needed.

## 2. Turn on anonymous sign-in
This gives each laptop an invisible ID so students can't change one another's buzzes or the scores. Students never see a sign-in screen.
1. In the left menu: **Build → Authentication → Get started**.
2. On the **Sign-in method** tab, click **Anonymous**, switch it **on**, and save.

## 3. Create the database
1. In the left menu: **Build → Realtime Database → Create Database**.
2. Choose a United States location and start in **locked mode**.
3. Open the **Rules** tab, delete what's there, paste in everything from `database.rules.json`, and click **Publish**.

## 4. Copy your settings into `firebase-config.js`
1. Click the gear icon next to **Project Overview**, then **Project settings**.
2. Under **Your apps**, click the web icon `</>`, give the app a nickname, and click **Register app**. You don't need Firebase Hosting.
3. Firebase shows a `firebaseConfig = { ... }` block. Copy each value into the matching line of `firebase-config.js`.
4. Check that `databaseURL` is filled in (it ends in `firebasedatabase.app` or `firebaseio.com`). If it's missing, copy it from the top of the Realtime Database page.

These values are meant to be public. The database rules from step 3 keep the game secure.

## 5. Put it on Vercel
1. Upload `index.html` and `firebase-config.js` to your GitHub repository.
2. In Vercel, import the repository. Leave the framework preset as **Other**, then deploy.

## 6. Play
- **You (teacher):** open `https://YOUR-SITE.vercel.app/?host`, click **Import boards file**, and choose `my-boards.json`. Your boards are saved in that browser from then on. Use **Export / back up** to move them to another computer.
- **Click Play** on a board. A big join screen shows your site address and a 4-letter code.
- **Students:** go to your site address, type the code and their name, and get a buzzer.
- **Each clue:** click it, read it, press **Space** to open the buzzers, then use ✓ or ✗ beside whoever rang in first. Scores update automatically.

## Before game day
Try it with one or two student laptops on the school Wi-Fi. If the page loads but students can't connect, your school's filter may be blocking `firebaseio.com` / `firebasedatabase.app` or `gstatic.com`. Ask IT to allow those sites.
