# Git Task – Clone & Push 🛠️

This repository is created as a **task** to practice cloning an existing GitHub repo and pushing it to my own GitHub repository using Git commands.  
It is only for **practice and learning** purposes.

---

## 📝 Steps Performed

### 1️⃣ Clone the original repository
```bash
git clone https://github.com/swethanallapupro/React-E-Mart.git
```

### 2️⃣ Move into the project folder
```bash
cd React-E-Mart
```

### 3️⃣ Install dependencies
```bash
npm install
```

### 4️⃣ Run the project (Vite dev server)
```bash
npm run dev
```

### 5️⃣ Remove the old remote
```bash
git remote remove origin
```

### 6️⃣ Add my GitHub repo as the new remote
```bash
git remote add origin https://github.com/afreedshaik30/task-git-clone.git
```

### 7️⃣ Push the code to my repo
```bash
git branch -M main
git push -u origin main
```

## 📍 Final Remote Verification
```bash
git remote -v
```

**Output:**
```bash
origin  https://github.com/afreedshaik30/task-git-clone.git (fetch)
origin  https://github.com/afreedshaik30/task-git-clone.git (push)
```

## ✅ Result
Task completed successfully: The original repo was cloned, set up, and pushed to my GitHub repository.

---

## 🎯 Learning Objectives Achieved
- ✅ Practiced `git clone` command
- ✅ Understood remote management (`git remote remove` & `git remote add`)
- ✅ Learned to push code to a new repository
- ✅ Verified remote configuration with `git remote -v`
- ✅ Worked with branch management (`git branch -M main`)

## 📚 Additional Notes
This exercise demonstrates the common workflow of forking/cloning a project and setting it up in your own GitHub repository while maintaining the original codebase structure.
