# Complaint & Grievance Management System

**FA2 Web Project** — Application Development using Java (Web Edition)  
**Student:** Shaktisingh Girase

---

## 🚀 Live Demo
> Deploy via GitHub Pages (see below)

## 📌 Features
- ➕ **Add Complaint** — Submit new grievances with name, category, and description
- 📋 **View All Complaints** — Browse all complaints with live search and filter
- 🔍 **Search by ID** — Find a specific complaint by its auto-generated ID
- ✔ **Resolve Complaint** — Mark complaints as resolved
- 🗑 **Delete Complaint** — Remove resolved/invalid complaints
- 📊 **Live Stats** — Total, Pending, Resolved counts in the header

## 🛠 Tech Stack
- **HTML5** — Structure
- **CSS3** — Custom styling with CSS variables, animations
- **React 18** (via CDN) — UI components and state management
- **Babel Standalone** — JSX transpilation in-browser

## 📂 Project Structure
```
complaint-management/
├── index.html        ← Single-file app (HTML + CSS + React)
└── README.md
```

## 🌐 Deploy to GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [github.com](https://github.com) → **New Repository**
2. Name it: `complaint-management`
3. Set to **Public**
4. Click **Create repository**

### Step 2: Upload Files
```bash
git init
git add .
git commit -m "Initial commit: Complaint Management System"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/complaint-management.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` → folder: `/ (root)`
4. Click **Save**

### Step 4: Access Your Site
Your site will be live at:
```
https://YOUR_USERNAME.github.io/complaint-management/
```

## 🎓 OOP Concepts Demonstrated (FA1 → FA2 Mapping)
| Java (FA1) | Web (FA2) |
|---|---|
| `Complaint` class | React state object `{ id, name, issue, category, status, date }` |
| `ArrayList<Complaint>` | `useState([...])` array |
| `addComplaint()` | `addComplaint()` function |
| `viewComplaints()` | Complaint list render |
| `searchComplaint(id)` | `handleSearch()` by ID |
| `resolveComplaint()` | `resolveComplaint(id)` |
| Custom Exception | Toast notification for invalid input |
| `status` field | `status-badge` UI element |
