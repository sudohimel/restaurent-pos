# Setup & Installation Guide

## System Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| Node.js | 14.0 or higher | Download from [nodejs.org](https://nodejs.org) |
| npm | 6.0 or higher | Comes with Node.js |
| Browser | Modern (Chrome, Firefox, Safari, Edge) | Must support ES6 and LocalStorage |
| RAM | 2GB minimum | For development server |
| Disk Space | 500MB | For node_modules |

---

## Pre-Installation Checklist

Before starting, verify:
- [ ] Node.js is installed: `node --version`
- [ ] npm is installed: `npm --version`
- [ ] Git is installed: `git --version`
- [ ] Internet connection is active
- [ ] You have write permissions in target directory

---

## Installation Steps

### 1. Clone Repository

```bash
# Using HTTPS (recommended for beginners)
git clone https://github.com/yourusername/restaurant-pos.git

# Or using SSH (requires GitHub SSH setup)
git clone git@github.com:yourusername/restaurant-pos.git

# Navigate to project directory
cd restaurant-pos
```

### 2. Install Dependencies

```bash
# Using npm (recommended)
npm install

# OR using yarn (if you prefer)
yarn install
```

This will:
- Download all packages from npm registry
- Create `node_modules/` folder
- Generate `package-lock.json` (lock file)
- Install takes 2-3 minutes depending on internet speed

**What gets installed?**
- Vue 3 and its core packages
- Quasar Framework and components
- Pinia for state management
- Vue Router for navigation
- Babel for JavaScript compilation
- ESLint for code quality

### 3. Verify Installation

```bash
# Check Vue installation
npm list vue

# Check Quasar installation
npm list quasar

# Check all dependencies
npm list
```

Expected output: Should show version numbers without errors

---

## Development Workflow

### Start Development Server

```bash
npm run serve
```

**Output:**
```
  App running at:
  - Local:   http://localhost:8080/
  - Network: http://192.168.x.x:8080/
```

**What happens:**
- Hot Module Replacement (HMR) enabled
- Code changes refresh instantly in browser
- Source maps for debugging
- Development-optimized build

### Access Application

1. Open browser and navigate to: `http://localhost:8080`
2. You should see the Login page
3. Register a new account or use test credentials

### Stop Development Server

Press `Ctrl+C` in terminal

---

## Build for Production

### Create Optimized Build

```bash
npm run build
```

**Output:**
- Creates `dist/` folder
- Minified and optimized assets
- Source maps included
- Build time: 30-60 seconds

**dist/ folder contains:**
```
dist/
├── index.html          # Main HTML file
├── js/
│   ├── app.[hash].js   # App code (minified)
│   ├── chunk-[name].js # Lazy-loaded pages
│   └── vendor.js       # External libraries
├── css/
│   └── app.[hash].css  # Compiled stylesheets
└── favicon.ico         # Browser tab icon
```

### Deploy Production Build

**Option 1: Vercel (Recommended)**
```bash
npm install -g vercel
vercel
# Follow interactive prompts
```

**Option 2: Netlify**
```bash
npm run build
# Drag and drop 'dist' folder to Netlify
```

**Option 3: GitHub Pages**
```bash
# Update vue.config.js with: publicPath: '/restaurant-pos/'
npm run build
git add dist/
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages
```

**Option 4: Traditional Server**
```bash
# Copy dist/ contents to web server
# Configure server to redirect all routes to index.html
```

---

## Code Quality Tools

### Lint Code (ESLint)

```bash
# Check for style issues
npm run lint

# Auto-fix fixable issues
npm run lint --fix
```

**What it checks:**
- Code style consistency
- Unused variables
- Missing semicolons
- Naming conventions
- Vue best practices

---

## Environment Setup

### .env Configuration

Create `.env.local` file for local overrides (not committed to Git):

```bash
# .env.local
VUE_APP_API_BASE_URL=http://localhost:3000
VUE_APP_ENV=development
VUE_APP_DEBUG=true
```

**Usage in code:**
```javascript
const apiUrl = process.env.VUE_APP_API_BASE_URL
```

**Example .env.example** (committed to repo):
```bash
# .env.example
VUE_APP_API_BASE_URL=http://localhost:3000
VUE_APP_ENV=development
VUE_APP_DEBUG=false
```

---

## Development Server Configuration

### Change Port

If port 8080 is in use:

```bash
npm run serve -- --port 8081
npm run serve -- --port 3000
```

### Enable HTTPS

```bash
npm run serve -- --https
```

### Disable HMR

```bash
npm run serve -- --no-hmr
```

---

## Troubleshooting

### **Problem**: Port 8080 already in use

**Solution**:
```bash
# Option 1: Use different port
npm run serve -- --port 8081

# Option 2: Kill process using port 8080
# Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F

# macOS/Linux
lsof -i :8080
kill -9 <PID>
```

---

### **Problem**: npm modules not found

**Solution**:
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

---

### **Problem**: Build fails with errors

**Solution**:
```bash
# Clean build
rm -rf dist/
npm run build

# If still failing, check Node version
node --version  # Should be 14.0+
npm --version   # Should be 6.0+
```

---

### **Problem**: LocalStorage not working

**Solution**:
```javascript
// Check in browser console
localStorage.getItem('users')  // Should return data or null

// Clear and reset
localStorage.clear()
```

---

### **Problem**: Dark mode toggle not working

**Solution**:
```javascript
// Ensure Quasar is properly initialized
import { useQuasar } from 'quasar'
const $q = useQuasar()
$q.dark.set('auto')  // or true/false
```

---

## IDE Setup

### Visual Studio Code (Recommended)

**Recommended Extensions**:
1. **Vetur** or **Volar** (Vue support)
2. **ESLint** (Code linting)
3. **Prettier** (Code formatting)
4. **Quasar App Extension** (Quasar snippets)

**Settings (`.vscode/settings.json`)**:
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[vue]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "vetur.validation.template": true,
  "eslint.validate": ["javascript", "vue"]
}
```

**Useful VS Code Shortcuts**:
- `Ctrl+Shift+P` → Format Document
- `Ctrl+Alt+I` → Lint and fix
- `F12` → Open DevTools

---

### WebStorm/IntelliJ IDEA

- Vue support is built-in
- Enable ESLint: Settings → Languages & Frameworks → JavaScript → Code Quality Tools → ESLint
- Run configurations available for serve and build

---

## Git Configuration

### Initial Setup

```bash
# Configure your identity (first time only)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify
git config --global --list
```

### Common Workflows

```bash
# Create feature branch
git checkout -b feature/add-payment

# Make changes and commit
git add .
git commit -m "Add payment gateway integration"

# Push to GitHub
git push origin feature/add-payment

# Create Pull Request on GitHub
```

---

## Performance Optimization

### Bundle Analysis

```bash
# Install analyzer
npm install --save-dev webpack-bundle-analyzer

# Add to vue.config.js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin

module.exports = {
  chainWebpack: config => {
    config.plugin('webpack-bundle-analyzer').use(BundleAnalyzerPlugin)
  }
}

# Generate analysis
npm run build
```

### Lazy Loading Routes

Already implemented in `router/index.js`:
```javascript
component: () => import('../pages/ItemsPage.vue')
```

---

## Testing (Optional)

### Unit Tests with Jest

```bash
npm install --save-dev jest @vue/test-utils

# Run tests
npm run test:unit
```

### E2E Tests with Cypress

```bash
npm install --save-dev @cypress/webpack-dev-server cypress

# Open Cypress
npm run test:e2e
```

---

## Continuous Integration (Optional)

### GitHub Actions Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '16'
      - run: npm install
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

---

## Debugging

### Browser DevTools

1. **Open DevTools**: `F12` or `Right-click → Inspect`
2. **Console Tab**: View errors and logs
3. **Vue Devtools**: Install for Vue 3 (browser extension)
4. **Network Tab**: Check API calls and assets
5. **Application Tab**: View LocalStorage content

### Vue Devtools (Browser Extension)

```javascript
// Enable debug mode
localStorage.setItem('debug', '*')
```

### Network Requests

```javascript
// Add to main.js to log all store changes
import { createPinia } from 'pinia'

const pinia = createPinia()
pinia.use(({ store }) => {
  store.$subscribe((mutation, state) => {
    console.log('Store mutation:', mutation)
  })
})
```

---

## Regular Maintenance

### Update Dependencies

```bash
# Check for outdated packages
npm outdated

# Update all packages
npm update

# Update specific package
npm install quasar@latest

# Update major versions
npm install -g npm-check-updates
ncu -u
npm install
```

### Clean Disk Space

```bash
# Remove node_modules (safe to delete)
rm -rf node_modules

# Clear npm cache
npm cache clean --force

# Reinstall
npm install
```

---

## Backup & Recovery

### Backup Project

```bash
# Create backup
tar -czf restaurant-pos-backup.tar.gz restaurant-pos/

# On Windows
powershell "Compress-Archive -Path restaurant-pos -DestinationPath restaurant-pos-backup.zip"
```

### Restore from Backup

```bash
tar -xzf restaurant-pos-backup.tar.gz
cd restaurant-pos
npm install
npm run serve
```

---

## Getting Help

- **Official Docs**: [Vue.js](https://vuejs.org) | [Quasar](https://quasar.dev) | [Pinia](https://pinia.vuejs.org)
- **Community**: [Vue Discord](https://discord.com/invite/vue) | [Stack Overflow](https://stackoverflow.com/questions/tagged/vue.js)
- **Issues**: Open on GitHub with clear description
- **Email Support**: [your-email@example.com]

