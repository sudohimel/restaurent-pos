# Architecture & System Design

## System Overview

The Restaurant POS System follows a **Component-Based Architecture** using Vue 3's Composition API with centralized state management via Pinia.

```
┌─────────────────────────────────────────┐
│         Browser Application             │
├─────────────────────────────────────────┤
│                                         │
│  ┌─────────────────────────────────┐   │
│  │      Router (Vue Router)        │   │
│  │  (Authentication Guards)        │   │
│  └──────────────┬──────────────────┘   │
│                 │                       │
│  ┌──────────────▼──────────────────┐   │
│  │       Page Components           │   │
│  │  - LoginPage                    │   │
│  │  - RestaurantSetupPage          │   │
│  │  - ItemsPage                    │   │
│  │  - OrderPage                    │   │
│  │  - InvoicePage                  │   │
│  └──────────────┬──────────────────┘   │
│                 │                       │
│  ┌──────────────▼──────────────────┐   │
│  │    Pinia State Management       │   │
│  │  - userStore                    │   │
│  │  - restaurantStore              │   │
│  │  - itemStore                    │   │
│  │  - orderStore                   │   │
│  └──────────────┬──────────────────┘   │
│                 │                       │
│  ┌──────────────▼──────────────────┐   │
│  │   Browser LocalStorage          │   │
│  │  - DataPersistence              │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **UI Framework** | Vue 3 (Composition API) | Reactive component rendering |
| **Component Library** | Quasar 2.18 | Pre-built UI components |
| **State Management** | Pinia 3.0 | Centralized app state |
| **Routing** | Vue Router 4.6 | Client-side navigation |
| **Styling** | SASS/SCSS | Advanced CSS preprocessing |
| **Build Tool** | Vue CLI 5 | Development & production build |
| **Data Persistence** | Web Storage API | Browser LocalStorage |

---

## State Management Architecture

### Pinia Stores Structure

```
┌─────────────────────────────────────────┐
│      Pinia Central State Store           │
├─────────────────────────────────────────┤
│                                         │
│  1. userStore                           │
│     - users: User[]                     │
│     - currentUser: User | null          │
│     - register(user)                    │
│     - login(email, password)            │
│     - logout()                          │
│                                         │
│  2. restaurantStore                     │
│     - info: RestaurantInfo {}           │
│     - updateInfo(data)                  │
│                                         │
│  3. itemStore                           │
│     - items: MenuItem[]                 │
│     - addItem(item)                     │
│     - updateItem(id, data)              │
│     - deleteItem(id)                    │
│                                         │
│  4. orderStore                          │
│     - orders: Order[]                   │
│     - cart: CartItem[]                  │
│     - cartTotal (getter)                │
│     - addToCart(item)                   │
│     - submitOrder(customer)             │
│     - updateStatus(id, status)          │
│                                         │
└─────────────────────────────────────────┘
```

### Data Models

#### User
```javascript
{
  name: string,
  email: string,
  phone: string,
  password: string
}
```

#### MenuItem
```javascript
{
  id: number,
  name: string,
  category: string,
  price: number
}
```

#### Order
```javascript
{
  id: number,
  date: ISO8601string,
  customer: {
    name: string,
    phone: string,
    table: string,
    seat: string
  },
  items: CartItem[],
  total: number,
  status: "Upcoming" | "Previous"
}
```

#### CartItem
```javascript
{
  id: number,
  name: string,
  price: number,
  quantity: number
}
```

---

## Component Hierarchy

```
App.vue
├── Router View
│   ├── LoginPage
│   │   └── QCard (Auth Modal)
│   │       ├── Login Form
│   │       └── Register Dialog
│   │
│   └── MainLayout
│       ├── Header
│       │   ├── Menu Toggle
│       │   ├── Dark Mode Toggle
│       │   └── Logout Button
│       │
│       ├── Sidebar Drawer
│       │   └── Navigation Menu
│       │       ├── Restaurant Setup
│       │       ├── All Items
│       │       ├── Orders
│       │       └── Invoices
│       │
│       └── Page Container
│           └── Dynamic Page Components
│               ├── RestaurantSetupPage
│               ├── ItemsPage
│               ├── OrderPage
│               └── InvoicePage
```

---

## Data Flow Diagram

### Authentication Flow
```
User Input (Email/Password)
    ↓
LoginPage Component
    ↓
userStore.login(email, password)
    ↓
Validate credentials in store.users
    ↓
Set currentUser in store
    ↓
Save to LocalStorage
    ↓
Route Guard allows navigation
    ↓
Redirect to RestaurantSetup
```

### Order Creation Flow
```
ItemsPage (Item Selection)
    ↓
orderStore.addToCart(item)
    ↓
Update cart[] in store
    ↓
OrderPage (Cart View + Customer Details)
    ↓
orderStore.submitOrder(customerData)
    ↓
Create Order object with timestamp
    ↓
Add to orders[] and save to LocalStorage
    ↓
Clear cart
    ↓
Show success notification
```

### Invoice Management Flow
```
InvoicePage
    ↓
Filter orders[] by status (Upcoming/Previous)
    ↓
Display in Tabs
    ↓
User Actions:
├─ View → Show Invoice Dialog
├─ Print → Browser print dialog
└─ Complete → Update status, refresh
```

---

## Feature Modules

### 1. Authentication Module
- **Files**: `LoginPage.vue`, `userStore.js`, `router/index.js`
- **Responsibility**: User registration, login, session management
- **Data Flow**: User input → Validation → Store → LocalStorage
- **Security**: Password validation, duplicate email check

### 2. Restaurant Management Module
- **Files**: `RestaurantSetupPage.vue`, `restaurantStore.js`
- **Responsibility**: Configure restaurant info, manage logo
- **Data Flow**: Form input → Store → LocalStorage
- **Features**: Logo Base64 encoding, dynamic updates

### 3. Inventory Management Module
- **Files**: `ItemsPage.vue`, `itemStore.js`
- **Responsibility**: CRUD operations on menu items
- **Data Flow**: Form input → Store → LocalStorage
- **Features**: Search, filter, validation

### 4. Order Management Module
- **Files**: `OrderPage.vue`, `orderStore.js`
- **Responsibility**: Cart management, order creation
- **Data Flow**: Item selection → Cart → Order submission
- **Features**: Real-time total, quantity adjustment, validation

### 5. Invoice/Reporting Module
- **Files**: `InvoicePage.vue`, `orderStore.js`
- **Responsibility**: Order history, invoice viewing/printing
- **Data Flow**: Retrieve orders → Filter → Display/Print
- **Features**: Status tracking, print formatting

---

## File Organization Philosophy

```
src/
├── assets/          # Static images, should not change
├── components/      # Reusable components (shared)
├── layouts/         # Page layout wrappers
├── pages/           # Page-specific components (route components)
├── router/          # Route definitions & guards
├── stores/          # Pinia store modules
├── App.vue          # Root app component
└── main.js          # App bootstrap
```

**Rationale**:
- **pages/**: Route components (lazy-loaded for code splitting)
- **stores/**: Separated by domain (user, restaurant, item, order)
- **layouts/**: Reused across multiple pages
- **components/**: Shared, standalone components

---

## LocalStorage Schema

```
localStorage = {
  users: [
    { name, email, password, phone },
    ...
  ],
  
  currentUser: {
    name, email, password, phone
  } | null,
  
  restaurantInfo: {
    name, address, phone, branch, logo
  },
  
  items: [
    { id, name, category, price },
    ...
  ],
  
  orders: [
    { id, date, customer, items[], total, status },
    ...
  ]
}
```

**Key Points**:
- All data is JSON stringified before storage
- `currentUser` is the active session
- `logo` is Base64 encoded image data
- No sensitive data should be stored (production would use backend)

---

## Route Structure

```
/                  (Root)
├─ /              (Login) - Public route
└─ Layout wrapper with auth guard
   ├─ /restaurant (RestaurantSetupPage) - Protected
   ├─ /items      (ItemsPage) - Protected
   ├─ /orders     (OrderPage) - Protected
   └─ /invoice    (InvoicePage) - Protected
```

**Auth Guard**: Redirects unauthenticated users to login
**Auto-redirect**: Authenticated users can't access login page

---

## Component Communication Patterns

### 1. **Parent → Child**: Props
```vue
<ChildComponent :item="item" :quantity="qty" />
```

### 2. **Child → Parent**: Events (Vue 3 Emits)
```vue
<ChildComponent @update="handleUpdate" />
```

### 3. **Cross-component**: Pinia Store
```javascript
const store = useItemStore()
store.addItem(newItem)
```

### 4. **Global Notifications**: Quasar Notify
```javascript
$q.notify({ type: 'positive', message: 'Success!' })
```

---

## Best Practices Implemented

✅ **Reactive State Management**: Centralized via Pinia  
✅ **Lazy-loaded Pages**: Code splitting for faster load  
✅ **Composition API**: Modern Vue 3 patterns  
✅ **Route Guards**: Authentication protection  
✅ **Form Validation**: On input with rules array  
✅ **Error Handling**: Try-catch in stores, user feedback  
✅ **Responsive Design**: Mobile-first Quasar components  
✅ **Dark Mode Support**: Built-in toggle  
✅ **LocalStorage Persistence**: Auto-save on every action  
✅ **Clean Code**: Organized, readable, commented  

---

## Performance Considerations

- **Lazy Loading**: Pages imported dynamically
- **LocalStorage**: Fast, synchronous access
- **Computed Properties**: Reactive filtering and calculations
- **Component Scoped Styles**: No CSS conflicts
- **Quasar Components**: Optimized for performance
- **No External API Calls**: Offline-first design

---

## Extensibility

Future enhancements can be added without major refactoring:

1. **Backend Integration**: Replace LocalStorage with API calls
2. **User Roles**: Admin, Staff, Manager roles with permissions
3. **Multi-branch**: Multi-location support
4. **Analytics Dashboard**: Sales, revenue reports
5. **Inventory Tracking**: Stock management
6. **Payment Integration**: Card, cash payment tracking
7. **Receipt Printing**: Thermal printer support
8. **Mobile App**: React Native or Flutter version

---

## Deployment Considerations

- **No server required**: Fully client-side application
- **Static hosting**: Deploy to any static hosting (Vercel, Netlify, GitHub Pages)
- **Browser support**: Modern browsers with LocalStorage support
- **Offline capable**: PWA-ready with small modifications
- **Security**: Add backend for production use (encryption, auth server)

---

## Development Workflow

1. **Feature Development**: Create feature in local branch
2. **Component Updates**: Stores update automatically
3. **Data Persistence**: LocalStorage saves on every action
4. **Testing**: Manual testing via browser dev tools
5. **Build**: `npm run build` creates optimized dist/
6. **Deployment**: Push dist/ to hosting platform

---

## Troubleshooting Guide

| Issue | Cause | Solution |
|-------|-------|----------|
| Data not persisting | LocalStorage disabled | Enable in browser settings |
| Route not accessible | Not authenticated | Login with credentials |
| Components not rendering | Store state missing | Check browser LocalStorage |
| Dark mode not working | Quasar config | Ensure `$q.dark.toggle()` working |
| Images not loading | Path incorrect | Use `@/assets` path alias |

