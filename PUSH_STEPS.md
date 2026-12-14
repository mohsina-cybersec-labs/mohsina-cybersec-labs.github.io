# Publishing the portfolio (about 10 minutes)

## 1. Create the repo on GitHub
1. Go to https://github.com/new while signed in as **mohsina-cybersec-labs**.
2. Repository name: `mohsina-cybersec-labs.github.io` (exactly this, so the site lives at the root URL).
3. Public. Do NOT add a README, .gitignore, or license. Click **Create repository**.

## 2. Push from Terminal
Unzip the folder I sent, then:

```bash
cd ~/Downloads/mohsina-cybersec-labs.github.io
git init
git add .
git commit -m "BAS 300 professional portfolio"
git branch -M main
git remote add origin https://github.com/mohsina-cybersec-labs/mohsina-cybersec-labs.github.io.git
git push -u origin main
```

## 3. Turn on Pages (if it isn't on already)
Repo > **Settings** > **Pages** > Source: **Deploy from a branch** > Branch: **main**, folder **/ (root)** > Save.
Wait 1 to 2 minutes, then open https://mohsina-cybersec-labs.github.io/

## 4. Add the elevator pitch video
After uploading to YouTube as **Unlisted**, copy the ID from the link.
Example: in `https://youtu.be/AbC123xYz` the ID is `AbC123xYz`.

```bash
cd ~/Downloads/mohsina-cybersec-labs.github.io
sed -i '' 's/data-youtube-id=""/data-youtube-id="PASTE_ID_HERE"/' index.html
git commit -am "Add elevator pitch video"
git push
```

## 5. Check before submitting
- Open the site in a private/incognito window and on your phone.
- Click every PDF button and the LinkedIn, GitHub, and Canva links.
- Play the video.
- Submit https://mohsina-cybersec-labs.github.io/ in Canvas as a **Web URL**.
