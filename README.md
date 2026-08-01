# Wedding Website

A warm, romantic, single-page wedding site built with React, TypeScript, and Vite. It uses blush pink, champagne gold, and ivory tones, and includes editable placeholders for all wedding information.

## Edit your details

Update the bracketed placeholders in `src/App.tsx`, including partner names, date, venue, story, RSVP deadline, travel details, FAQs, registry links, and contact email.

## Run locally

```powershell
npm install
npm run dev
```

Vite will print a local URL, usually `http://localhost:5173`.

## Create a production build

```powershell
npm run build
```

The compiled site is written to `dist/`.

## Git workflow

Use `staging` to preview updates and `main` for the live website:

```powershell
# Create staging once
 git checkout -b staging
 git push -u origin staging

# Regular update
 git checkout staging
 git add .
 git commit -m "Update wedding details"
 git push

# Publish a reviewed staging version
 git checkout main
 git merge staging
 git push
```

## Deploy with Vercel

### Recommended: connect GitHub

1. Push this project to GitHub, including `package.json` and `package-lock.json`.
2. Sign in at [Vercel](https://vercel.com) with GitHub.
3. Select **Add New → Project**, choose the GitHub repository, and click **Import**.
4. Vercel should detect **Vite**. Confirm these settings:
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. Click **Deploy**.

Vercel creates a production deployment from `main`. Pushes to non-production branches, including `staging`, receive their own preview deployment URLs. You can use the URL generated for each `staging` push to review changes before merging into `main`.

You can choose the production branch in **Project Settings → Git** if your repository uses a branch other than `main`.

### Optional: deploy from the command line

From the project directory:

```powershell
npm i -g vercel
vercel
```

The first command deploys a preview and links the folder to a Vercel project. When ready to publish it to the production domain:

```powershell
vercel --prod
```

## Notes

The RSVP form currently gives a front-end confirmation only; it does not store submissions. Connect it to a form provider or backend before using it for real guest responses.