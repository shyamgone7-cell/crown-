# My Learning Projects Website

A simple Node.js + Express website for my learning projects.

## Setup & Run Locally

1. **Install dependencies:**
   ```
   npm install
   ```

2. **Start the server:**
   ```
   npm start
   ```

3. **Open in browser:**
   ```
   http://localhost:3000
   ```

## Deploy to GitHub Pages (Free)

1. **Create a GitHub account** (if you don't have one): https://github.com

2. **Create a new repository:**
   - Click "New" → Name it `your-username.github.io`
   - Select "Public"
   - Click "Create repository"

3. **Push your code:**
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/your-username.github.io.git
   git push -u origin main
   ```

4. **Your site is live at:** `https://your-username.github.io`

## Project Structure

```
my-learning-site/
├── public/
│   └── index.html (your website)
├── server.js (Express server)
├── package.json (dependencies)
└── .gitignore (git ignore file)
```

## Next Steps

- Add more HTML pages in `public/` folder
- Add CSS files in `public/` folder
- Add JavaScript files in `public/` folder
- Deploy to free hosting (Vercel, Netlify, or GitHub Pages)
