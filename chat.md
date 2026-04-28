# Hosting Module HTML Files on GitHub

There are several ways to host your HTML theory files on GitHub. I'll walk through the most common approaches, from simplest to most advanced.

## Option 1: GitHub Pages (Recommended)

GitHub Pages is free static site hosting directly from your repository. It's the simplest way to host HTML files with a public URL.

### Setup Workflow

```
Local Files → Git Repo → Push to GitHub → Enable Pages → Live URL
```

### Step-by-Step Instructions

**1. Create a Repository**

```bash
# On your local machine
mkdir databricks-identity-course
cd databricks-identity-course
git init
```

**2. Organize Your Files**

A clean folder structure makes navigation easier:

```
databricks-identity-course/
├── index.html                    # Landing page with links to all modules
├── modules/
│   ├── module1.html
│   ├── module2.html
│   ├── module3.html
│   ├── module4.html
│   ├── module5.html
│   ├── module6.html
│   ├── module7.html
│   └── module8.html
├── assets/
│   ├── css/
│   ├── images/
│   └── js/
└── README.md
```

**3. Create an Index Page**

Build a simple landing page that links to all 8 modules. This becomes your course homepage.

**4. Push to GitHub**

```bash
git add .
git commit -m "Initial commit: Add module theory files"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/databricks-identity-course.git
git push -u origin main
```

**5. Enable GitHub Pages**

Navigate to your repo on GitHub, then:

- Go to **Settings** → **Pages**
- Under "Source", select **Deploy from a branch**
- Choose **main** branch and **/ (root)** folder
- Click **Save**

**6. Access Your Site**

After 1-2 minutes, your site will be live at:

```
https://YOUR-USERNAME.github.io/databricks-identity-course/
```

Individual modules accessible at:

```
https://YOUR-USERNAME.github.io/databricks-identity-course/modules/module1.html
```

## Option 2: Using a `docs/` Folder

If you want to keep source files separate from published content:

- Place HTML files inside a `docs/` folder
- In Pages settings, select **main** branch and **/docs** folder
- Useful when your repo also contains source materials, scripts, or labs

## Option 3: Custom Domain (Optional)

If you own a domain like `learn.yourdomain.com`:

- Add a `CNAME` file in your repo root containing your domain
- Configure DNS records (CNAME pointing to `YOUR-USERNAME.github.io`)
- Enable HTTPS in Pages settings

## Architecture OverviewHere's a visual of the deployment workflow:## Repository Structure Recommendation## Sample Index Page Template

Here's a minimal `index.html` you can use as a landing page:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Databricks Identity & Access Course</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 800px; margin: 2rem auto; padding: 0 1rem; }
    h1 { color: #1B3139; }
    ul { list-style: none; padding: 0; }
    li { margin: 0.5rem 0; padding: 0.75rem; background: #f5f5f5; border-radius: 6px; }
    a { color: #FF3621; text-decoration: none; font-weight: 500; }
    a:hover { text-decoration: underline; }
  </style>
</head>
<body>
  <h1>Databricks Identity & Access Management Course</h1>
  <p>Eight modules covering identity fundamentals through advanced governance.</p>
  <ul>
    <li><a href="modules/module1.html">Module 1: Identity Model Theory</a></li>
    <li><a href="modules/module2.html">Module 2: Identity Provisioning</a></li>
    <li><a href="modules/module3.html">Module 3: Authentication</a></li>
    <li><a href="modules/module4.html">Module 4: Authorization</a></li>
    <li><a href="modules/module5.html">Module 5: Workspace Security</a></li>
    <li><a href="modules/module6.html">Module 6: Unity Catalog</a></li>
    <li><a href="modules/module7.html">Module 7: Audit & Monitoring</a></li>
    <li><a href="modules/module8.html">Module 8: Putting It All Together</a></li>
  </ul>
</body>
</html>
```

## Comparison of Hosting Options

| Option | Cost | Setup Time | Best For |
|--------|------|------------|----------|
| GitHub Pages | Free | 5 minutes | Public courses, static HTML |
| Private repo + Pages | Paid plan | 10 minutes | Internal training |
| Netlify / Vercel | Free tier | 10 minutes | Custom domains, build pipelines |
| Direct repo viewing | Free | None | Quick share, no rendering |

## Important Considerations

- **Public visibility** — files in a public repo are visible to everyone. If your course contains internal Databricks details, use a private repo with GitHub Pages (requires GitHub Pro/Team/Enterprise plan).
- **Relative paths** — when modules link to each other or to assets, use relative paths like `../assets/style.css` so links work both locally and on Pages.
- **No server-side code** — GitHub Pages only serves static files. Any JavaScript runs in the browser only; no PHP, Python, or Node.js execution.
- **File size limits** — individual files should stay under 100MB; total repo under 1GB recommended.
- **Build delay** — changes take 1-2 minutes to appear after pushing.

## Quick Start Commands

If you want the fastest path to a live site, here's the complete sequence:

```bash
# Create folder and add your HTML files
mkdir databricks-identity-course && cd databricks-identity-course
mkdir modules
# Copy your 8 module HTML files into modules/
# Create index.html in root

# Initialize and push
git init
git add .
git commit -m "Add course modules"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/databricks-identity-course.git
git push -u origin main

# Then enable Pages in repo Settings → Pages → main branch → Save
```

Would you like me to help with any specific part — such as creating the `index.html` landing page with proper styling, setting up a GitHub Actions workflow for automatic deployment, or organizing your existing module files into the recommended structure?