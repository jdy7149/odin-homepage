# ⚡ Webpack Starter Template

### 1. Create repository using this template
Click **"Use this template"** on GitHub and create your own repository.

---

### 2. Clone created repository
```bash
git clone <your-repo-url>
cd <your-repo-name>
```

---

### 3. Include project-specific metadata
```bash
npm init -y
```

---

### 4. Install dependencies
```bash
npm install
```

---

# 🚀 Deployment (GitHub Pages)

This project is deployed using the `gh-pages` branch and the bundled output in the `dist` folder.

---

### 📌 First-time setup
Create the deployment branch:
```bash
git branch gh-pages
```

---

### 🔄 Deploy / Redeploy

#### 1. Commit your work
```bash
git status
git add .
git commit -m "your message"
```

---

#### 2. Switch branch and sync
```bash
git checkout gh-pages
git merge main --no-edit
```

---

#### 3. Build the project
```bash
npm run build
```

---

#### 4. Commit build output
```bash
git add dist -f
git commit -m "Deployment commit"
```

---

#### 5. Push to GitHub Pages
```bash
npm run deploy
```

---

#### 6. Return to main branch
```bash
git checkout main
```

---

### ⚙️ GitHub Pages Settings
- Go to your repository on GitHub  
- Navigate to **Settings → Pages**  
- Set **Source** to `gh-pages` branch  

---

### 🧠 Notes
- Only the `dist` folder is deployed  
- `dist` is usually ignored via `.gitignore`, so `-f` is required  
- `git subtree` ensures only production files are published  
