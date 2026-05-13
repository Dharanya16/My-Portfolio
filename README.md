# Dharanya's Portfolio

A personal portfolio website built with HTML, CSS, and JavaScript. Fully static — no server required.

## 🚀 Deploy to GitHub Pages (Free)

1. **Create a GitHub repository**  
   Go to [github.com/new](https://github.com/new) and create a new **public** repository.  
   Name it: `your-username.github.io` (e.g. `Dharanya16.github.io`) for a root domain URL,  
   **OR** any name like `portfolio` for a URL like `Dharanya16.github.io/portfolio`.

2. **Push this folder to GitHub**  
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/Dharanya16/<repo-name>.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**  
   - Go to your repo → **Settings** → **Pages**
   - Under *Source*, select **Deploy from a branch**
   - Branch: `main` | Folder: `/ (root)`
   - Click **Save**

4. **Done!** Your site will be live at:  
   `https://Dharanya16.github.io/<repo-name>/`

## 📁 Project Structure

```
My porto/
├── index.html          ← Main portfolio page (all CSS & JS inline)
├── main.png            ← Background/reference image
├── README.md           ← This file
└── static/
    ├── images/
    │   └── myimage.jpeg  ← Your profile photo
    ├── css/
    │   └── style.css     ← Extra styles (not used by index.html directly)
    └── js/
        └── script.js     ← Extra scripts (not used by index.html directly)
```

> **Tip:** Place your `CV.pdf` inside `static/` so the Download CV button works.
