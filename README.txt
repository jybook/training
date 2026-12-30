Training tracker: putting it on your phones

ONE-TIME SETUP (about 10 minutes, on a computer)
1. Go to github.com and sign up for a free account (or sign in).
2. Click the "+" at the top right, then "New repository".
   - Repository name: training
   - Leave it Public (free GitHub Pages needs that)
   - Click "Create repository".
3. On the next page, click the link "uploading an existing file".
4. Unzip training-tracker.zip, then drag these 5 files into the page:
   index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png
   (drag the files themselves, not the folder or the zip). Click "Commit changes".
5. Click "Settings" (top of the repository), then "Pages" in the left menu.
   Under "Build and deployment" > Source, choose "Deploy from a branch".
   Branch: main, folder: / (root). Click Save.
6. Wait 1-2 minutes, then refresh that Pages screen. It shows your address,
   something like: https://YOUR-USERNAME.github.io/training/

ON EACH PHONE
1. Open that address in Chrome.
2. Tap the three-dot menu, then "Install app" (or "Add to Home screen").
3. Open it from the new home-screen icon and pick your plan.
4. To bring over what you entered in the Claude page: in the Claude page, go to
   About > "Send backup" and email the file to yourself. On the phone, open the app,
   go to About > "Restore from a backup file", and pick that file.

UPDATING LATER
When there's a new version, open the repository on GitHub, click "Add file" >
"Upload files", drag in the new index.html, and click "Commit changes".
Phones get it the next time the app opens (sometimes the time after).
Your logs are not affected by updates.

Your logs never go to GitHub. They stay on each phone and in the backups you email yourself.
