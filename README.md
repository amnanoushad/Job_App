# Job Application Command Center — deploy guide

This gets you a real, always-on URL with working AI tailoring. Takes about 10 minutes, no coding required.

## 1. Get a free Gemini API key
1. Go to https://aistudio.google.com/apikey and sign in with a Google account.
2. Click **Create API Key**. No credit card needed.
3. Copy the key somewhere safe.

This uses Google's free tier (Gemini 2.5 Flash) — no billing required for the usage this app generates.

## 2. Put this project on GitHub
1. Go to https://github.com/new and create a new (private is fine) repository, e.g. `job-tracker`.
2. Upload all the files in this folder (`index.html`, `package.json`, and the `api` folder with `claude.js` inside) — you can drag-and-drop them on the GitHub "upload files" page.

## 3. Deploy to Vercel
1. Go to https://vercel.com and sign up (free tier is plenty) — easiest is to sign up with your GitHub account.
2. Click **Add New → Project**, then pick the repo you just created.
3. Before clicking Deploy, open **Environment Variables** and add:
   - Name: `GEMINI_API_KEY`
   - Value: *(paste the key from step 1)*
4. Click **Deploy**.

That's it — Vercel gives you a URL like `job-tracker-yourname.vercel.app` that works from any device, anytime. Bookmark it, or add it to your phone's home screen.

## Notes
- Your resume and job list are saved in your browser's local storage — they'll be there when you come back on the *same device and browser*, but won't sync across devices. If you want that later (e.g. a real account system + database), that's a bigger build — just ask.
- To update the app later, edit the files in your GitHub repo — Vercel redeploys automatically on every change.
