# Calibrate Without Bias

An AI-supported learning activity on performance bias and fair calibration.

## How it works

- `index.html` is the activity learners see. It runs entirely in the browser.
- `api/feedback.js` is a small server function that runs on Vercel. It holds the
  Anthropic API key and talks to the model on the page's behalf.
- The key is stored as an environment variable in Vercel. It is never in the code
  and never visible to anyone who opens the page.

## Folder structure (keep this exactly)

```
calibrate-without-bias/
  index.html
  api/
    feedback.js
  vercel.json
  README.md
```

The `api` folder name matters. Vercel automatically turns any file inside `api/`
into a server function. Do not rename it.

## Publishing

### 1. Put the project on GitHub

If you use the GitHub website:
1. Create a new repository (for example, `calibrate-without-bias`).
2. Click "uploading an existing file".
3. Drag in `index.html`, `vercel.json`, `README.md`, and the `api` folder
   (with `feedback.js` inside it). Keep the structure above.
4. Commit.

If you use the command line:
```
git init
git add .
git commit -m "Calibrate Without Bias"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/calibrate-without-bias.git
git push -u origin main
```

### 2. Deploy on Vercel

1. Go to vercel.com and sign in with your GitHub account.
2. Click "Add New" then "Project".
3. Import the `calibrate-without-bias` repository.
4. Before clicking Deploy, open "Environment Variables" and add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your Anthropic API key (from console.anthropic.com)
5. Click "Deploy".

Vercel gives you a live link, for example
`https://calibrate-without-bias.vercel.app`. That is the link you share with the
ambassadors.

### 3. If you ever change the key

Vercel project, then Settings, then Environment Variables. Update the value, then
redeploy from the Deployments tab.

## Getting an Anthropic API key

1. Go to console.anthropic.com and sign in.
2. Open "API Keys" and create a new key.
3. Make sure the account has billing set up, or calls will be rejected.
4. Paste the key into Vercel as described above.

## Troubleshooting

- "Sorry, feedback could not be loaded": the function could not reach the model.
  Check that `ANTHROPIC_API_KEY` is set in Vercel and that the Anthropic account
  has billing enabled, then redeploy.
- The page loads but `/api/feedback` returns an error: confirm the `api` folder and
  `feedback.js` filename are exactly as shown above.
