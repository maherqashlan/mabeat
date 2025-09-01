# 🚀 Local Development Setup Guide

## Prerequisites

Before you start, make sure you have these installed on your computer:

### 1. **Node.js** (Required)
- Download from: https://nodejs.org/
- Choose the **LTS version** (recommended)
- This includes `npm` (Node Package Manager)

### 2. **Git** (Optional but recommended)
- Download from: https://git-scm.com/
- Useful for version control

---

## 🔧 Setup Steps

### Step 1: Download the Project
You have two options:

#### Option A: Download ZIP
1. Download all project files as a ZIP
2. Extract to a folder (e.g., `sales-analyzer`)

#### Option B: Clone with Git
```bash
# If you have the project in a Git repository
git clone [repository-url]
cd sales-analyzer
```

### Step 2: Install Dependencies
Open terminal/command prompt in the project folder and run:

```bash
# Install all required packages
npm install
```

This will download all necessary dependencies listed in `package.json`.

### Step 3: Start Development Server
```bash
# Start the development server
npm run dev
```

### Step 4: Open in Browser
- The terminal will show a URL (usually `http://localhost:5173`)
- Open this URL in your web browser
- The application will automatically reload when you make changes

---

## 📁 Project Structure

```
sales-analyzer/
├── src/                    # Source code
│   ├── components/         # React components
│   ├── utils/             # Utility functions
│   ├── types/             # TypeScript types
│   └── main.tsx           # Main entry point
├── public/                # Static files
├── package.json           # Dependencies and scripts
├── vite.config.ts         # Vite configuration
└── README.md              # This file
```

---

## 🛠️ Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linting
npm run lint
```

---

## 🌐 Building for Production

When you're ready to deploy:

```bash
# Build the project
npm run build
```

This creates a `dist/` folder with optimized files ready for deployment.

---

## 📱 Features Available Locally

✅ **Full functionality offline**
✅ **Data stored in browser localStorage**
✅ **All import/export features**
✅ **PDF and Excel generation**
✅ **Multi-company support**
✅ **Monthly reports and analytics**

---

## 🔧 Troubleshooting

### Common Issues:

#### 1. "npm not found"
- Install Node.js from nodejs.org
- Restart your terminal

#### 2. "Permission denied"
- On Mac/Linux: Use `sudo npm install`
- On Windows: Run terminal as Administrator

#### 3. "Port already in use"
- The app will automatically use a different port
- Or stop other applications using port 5173

#### 4. "Module not found"
- Delete `node_modules` folder
- Run `npm install` again

### Getting Help:
- Check the browser console (F12) for errors
- Ensure all files are in the correct structure
- Make sure Node.js version is 16 or higher

---

## 🎯 Next Steps

1. **Customize the app** by editing files in `src/`
2. **Add your company data** through the interface
3. **Create backups** using the export feature
4. **Deploy to free hosting** when ready (see README-DEPLOYMENT.md)

---

## 💡 Tips

- **Auto-save**: Changes are automatically saved to localStorage
- **Multiple companies**: You can manage multiple companies
- **Data backup**: Regular exports recommended
- **Browser compatibility**: Works in all modern browsers

Happy coding! 🚀