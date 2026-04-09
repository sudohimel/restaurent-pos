# 🍽️ Restaurant POS System

> A modern, responsive Point of Sale (POS) system built with **Vue 3** and **Quasar Framework** for restaurant management. Full-featured order management, invoicing, and restaurant setup—all with zero backend required.

[![Vue 3](https://img.shields.io/badge/Vue-3.2.13-4FC08D?logo=vue.js)](https://vuejs.org/)
[![Quasar](https://img.shields.io/badge/Quasar-2.18.6-1976D2?logo=quasar)](https://quasar.dev/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Status](https://img.shields.io/badge/status-active-success)]()

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup Instructions](#setup-instructions)
- [How It Works](#how-it-works)
- [Usage Guide](#usage-guide)
- [Documentation](#documentation)
- [Screenshots](#screenshots)
- [Contributing](#contributing)

---

## 🎯 Overview

**Restaurant POS System** is a comprehensive point-of-sale application designed for small to medium-sized restaurants. It provides an intuitive interface for managing restaurant operations including menu items, orders, and invoicing. The system uses browser-based **Local Storage** for data persistence, making it lightweight and deployment-friendly with no backend infrastructure required.

**Perfect for:**
- Small restaurant chains
- Individual restaurant branches
- Quick-service restaurants (QSR)
- Cafe and bar management
- Food court operations

---

## ✨ Features

### 🔐 **Authentication System**
- User registration with email validation
- Secure login with password verification
- Session persistence using Local Storage
- Logout functionality with session cleanup

### 🏪 **Restaurant Setup**
- Configure restaurant name, address, and contact details
- Upload and manage restaurant logo
- Store branch information
- Edit and save restaurant details anytime

### 📦 **Item Management**
- Add new menu items (name, category, price)
- Edit existing items in real-time
- Delete items with confirmation
- Search items by name or category
- Responsive grid layout (mobile-friendly)

### 🛒 **Order & Cart Management**
- Quick-add items to cart with single click
- Adjust item quantities on-the-fly
- Real-time total calculation
- Capture customer details (name, phone, table, seat)
- Clear cart for new orders

### 📄 **Invoice Management**
- View all orders with filtering (Upcoming/Previous)
- Print invoices with restaurant and customer details
- Mark orders as complete
- Download invoice functionality
- Order history tracking

### 🎨 **User Experience**
- Dark mode support with toggle
- Fully responsive design (mobile, tablet, desktop)
- Professional Quasar UI components
- Smooth animations and transitions
- Real-time form validation

---

## 🛠️ Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Framework** | Vue 3 | 3.2.13 |
| **UI Framework** | Quasar | 2.18.6 |
| **State Management** | Pinia | 3.0.4 |
| **Routing** | Vue Router | 4.6.4 |
| **Styling** | Sass/SCSS | 1.97.1 |
| **Build Tool** | Vue CLI | 5.0.0 |
| **Package Manager** | npm | Latest |
| **Persistence** | Browser LocalStorage | Native |

---

## 📁 Project Structure

```
restaurant-pos/
├── public/
│   └── index.html              # HTML entry point
├── src/
│   ├── assets/
│   │   └── logo.png            # App logo
│   ├── components/
│   │   └── HelloWorld.vue       # Sample component
│   ├── layouts/
│   │   └── MainLayout.vue       # Main app layout with sidebar
│   ├── pages/                   # Page components (lazy-loaded)
│   │   ├── LoginPage.vue        # Authentication page
│   │   ├── RestaurantSetupPage.vue
│   │   ├── ItemsPage.vue        # Menu management
│   │   ├── OrderPage.vue        # POS interface
│   │   └── InvoicePage.vue      # Invoice viewer
│   ├── router/
│   │   └── index.js             # Route definitions & guards
│   ├── stores/                  # Pinia state management
│   │   ├── userStore.js         # User & auth state
│   │   ├── restaurantStore.js   # Restaurant info
│   │   ├── itemStore.js         # Menu items state
│   │   └── orderStore.js        # Orders & cart state
│   ├── App.vue                  # Root component
│   └── main.js                  # App initialization
├── docs/                        # Documentation
│   ├── ARCHITECTURE.md
│   ├── SETUP.md
│   └── FLOW.md
├── .gitignore
├── babel.config.js
├── vue.config.js
├── jsconfig.json
├── package.json
└── README.md
```

---

## 🚀 Setup Instructions

### Prerequisites
- **Node.js** 14.0 or higher
- **npm** 6.0 or higher (or `yarn`)

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/restaurant-pos.git
cd restaurant-pos
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Run Development Server
```bash
npm run serve
```
The application will be available at `http://localhost:8080`

### Step 4: Build for Production
```bash
npm run build
```
The optimized build will be in the `dist/` folder, ready for deployment.

### Step 5: Lint Code (Optional)
```bash
npm run lint
```

---

## 🔄 How It Works

### **User Flow**
```
Login/Register → Restaurant Setup → Add Items → Place Orders → View Invoices
```

### **Data Flow Architecture**
1. **User Authentication** → Pinia (userStore) → LocalStorage
2. **Menu Management** → Pinia (itemStore) → LocalStorage
3. **Orders** → Pinia (orderStore) → LocalStorage
4. **Restaurant Info** → Pinia (restaurantStore) → LocalStorage

### **Key Workflows**

#### 1️⃣ **Authentication Flow**
- User registers with email, password, and personal details
- Credentials stored in LocalStorage
- Login validates credentials and sets current user session
- Route guard prevents unauthorized access to protected pages

#### 2️⃣ **Order Creation Flow**
- User selects items from menu
- Items added to cart (quantity adjustable)
- Customer details captured (name, phone, table, seat)
- Order submitted → stored with timestamp and status
- Cart clears for next order

#### 3️⃣ **Invoice Tracking Flow**
- Orders initially marked as "Upcoming"
- View upcoming orders with quick-action buttons
- Mark complete → moves to "Previous" section
- Print or download invoice anytime

---

## 📖 Usage Guide

### **Initial Setup**
1. Register a new account (name, email, phone, password)
2. Login with your credentials
3. Navigate to **Restaurant Setup** to configure your business details
4. Upload your restaurant logo

### **Managing Menu Items**
1. Go to **All Items** section
2. Click **"Add New Item"** button
3. Fill in item details (name, category, price)
4. Click **Save** → item appears in menu
5. Edit or delete items using action buttons

### **Taking Orders**
1. Go to **Orders** section
2. Search for items or browse the menu
3. Click items to add them to cart
4. Adjust quantities using +/- buttons
5. Enter customer details (name, phone, table, seat)
6. Click **Submit Order** → order saved

### **Managing Invoices**
1. Go to **Invoices** section
2. View **Upcoming Orders** or **Previous Orders** tabs
3. Click **View** to see full invoice
4. Click **Print** to print invoice
5. Click **Complete** to mark order as done

### **Dark Mode**
- Toggle dark mode using the moon/sun icon in header
- Preference persists across sessions

---

## 📚 Documentation

Detailed documentation is available in the `/docs` folder:

- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - System design and component relationships
- **[SETUP.md](docs/SETUP.md)** - Detailed setup and troubleshooting
- **[FLOW.md](docs/FLOW.md)** - Data flow and state management details

---

## 📸 Screenshots

### Login & Registration
![Login Page](screenshots/login.png)

### Restaurant Setup
![Restaurant Setup](screenshots/setup.png)

### Menu Management
![Items Page](screenshots/items.png)

### POS Order Interface
![Orders Page](screenshots/orders.png)

### Invoice Management
![Invoices Page](screenshots/invoices.png)

### Dark Mode
![Dark Mode](screenshots/darkmode.png)

---

## 🎓 Learning Value

This project demonstrates:
- ✅ Vue 3 Composition API best practices
- ✅ Pinia state management patterns
- ✅ Vue Router with authentication guards
- ✅ Quasar component integration
- ✅ Responsive design patterns
- ✅ LocalStorage data persistence
- ✅ Form validation and handling
- ✅ Modal dialogs and notifications

---

## 🔧 Available Commands

| Command | Description |
|---------|-------------|
| `npm run serve` | Run development server on port 8080 |
| `npm run build` | Build for production in dist/ folder |
| `npm run lint` | Check and fix code style issues |

---

## 💾 Data Storage

All data is stored locally in the browser using **WebStorage API**:
- **Users**: `localStorage['users']`
- **Current User Session**: `localStorage['currentUser']`
- **Restaurant Info**: `localStorage['restaurantInfo']`
- **Menu Items**: `localStorage['items']`
- **Orders**: `localStorage['orders']`

**Note**: Data persists until explicitly cleared. Clearing browser cache will reset all data.

---

## 🚀 Deployment

### Deploy to Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Deploy to Netlify
```bash
npm run build
# Drag and drop dist/ folder to Netlify
```

### Deploy to GitHub Pages
```bash
npm run build
# Push dist/ folder to gh-pages branch
```

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Himel** - Full-stack Developer  
[GitHub](https://github.com/yourusername) | [Portfolio](https://yourportfolio.com)

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## ❓ Troubleshooting

### Port 8080 Already in Use?
```bash
npm run serve -- --port 8081
```

### Clear LocalStorage Data
Open browser console and run:
```javascript
localStorage.clear();
```

### Build Issues?
```bash
rm -rf node_modules
npm install
npm run build
```

---

## 📞 Support

For issues, questions, or suggestions, please:
- Open an [Issue](https://github.com/yourusername/restaurant-pos/issues)
- Check [Documentation](docs/)
- Review [SETUP.md](docs/SETUP.md)

---

**⭐ If you found this helpful, please star the repository!**
