# Data Flow & Process Documentation

## High-Level Application Flow

```
User Opens App
    ↓
Check Authentication (Route Guard)
    ├─ If logged in → MainLayout
    └─ If not logged in → LoginPage
    
LoginPage
    ├─ Option 1: Register new user
    └─ Option 2: Login existing user
    
MainLayout (Protected routes)
    ├─ Restaurant Setup
    ├─ Item Management
    ├─ Order Management
    └─ Invoice Tracking
```

---

## 1. Authentication Flow

### User Registration

```
┌─────────────────────────────┐
│   User fills registration   │
│   • Name                    │
│   • Email                   │
│   • Phone                   │
│   • Password                │
│   • Password Confirm        │
└────────────┬────────────────┘
             ├─ Form Validation
             │  └─ All fields required
             │  └─ Passwords must match
             │  └─ Email format valid
             ↓
    Client-side validation
             ├─ Check if email already exists
             │  (userStore.users)
             ↓
    Registration succeeds
             ├─ Add user to userStore.users[]
             ├─ Save to localStorage['users']
             ↓
    Show success notification
             ├─ "Registered successfully. Please login."
             ├─ Close register dialog
             ↓
    Return to login form
```

**Code Reference**: `pages/LoginPage.vue` → `onRegister()` method

---

### User Login

```
┌─────────────────────────────┐
│   User enters credentials   │
│   • Email                   │
│   • Password                │
└────────────┬────────────────┘
             ├─ Form Validation
             │  └─ Email required
             │  └─ Password required
             ↓
    Submit to userStore.login()
             ├─ Find user in userStore.users[]
             ├─ Verify password matches
             ↓
    Credentials valid?
             ├─ YES:
             │  ├─ Set userStore.currentUser
             │  ├─ Save to localStorage['currentUser']
             │  ├─ Show success notification
             │  ├─ Route guard allows navigation
             │  └─ Redirect to /restaurant
             │
             └─ NO:
                └─ Show error notification
                   "Invalid credentials"
                   └─ Keep on login page
```

**Code Reference**:
- `pages/LoginPage.vue` → `onSubmit()` method
- `stores/userStore.js` → `login()` action
- `router/index.js` → `beforeEach()` guard

---

### Session Persistence

```
App initialization
    ↓
Check localStorage for 'currentUser'
    ↓
currentUser exists?
    ├─ YES:
    │  ├─ Load into userStore
    │  └─ Maintain active session
    │
    └─ NO:
       └─ currentUser = null
          └─ Require fresh login
```

**Code Reference**: `stores/userStore.js` → `state()` initialization

---

### Logout Flow

```
User clicks "Logout" button
    ↓
Call userStore.logout()
    ├─ Clear currentUser
    ├─ Remove from localStorage
    ├─ Show notification
    ↓
Route guard detects logout
    ├─ Redirect to /
    └─ Force login again
```

**Code Reference**: `layouts/MainLayout.vue` → `logout()` method

---

## 2. Restaurant Setup Flow

```
MainLayout → Restaurant Setup
    ↓
Load existing info from restaurantStore
    ├─ name, address, phone, branch
    └─ logo (Base64 image)
    ↓
User edits form fields
    ├─ Name (text input)
    ├─ Address (text input)
    ├─ Phone (text input)
    ├─ Branch (text input)
    └─ Logo (file upload)
    ↓
User uploads logo image
    ├─ Trigger file input
    ├─ Read file as Base64
    │  (FileReader API)
    └─ Set info.logo
    ↓
User clicks "Save Info"
    ├─ Call restaurantStore.updateInfo()
    ├─ Merge new data with existing
    ├─ Save to localStorage['restaurantInfo']
    ├─ Show success notification
    └─ Display saved logo
    ↓
User clicks "Delete Info"
    ├─ Confirm deletion
    ├─ Clear restaurantInfo object
    ├─ Save empty object
    ├─ Show info deleted notification
    └─ Clear form
```

**Code Reference**:
- `pages/RestaurantSetupPage.vue`
- `stores/restaurantStore.js`

---

## 3. Item Management Flow

### Add Item

```
MainLayout → All Items
    ↓
User clicks "Add New Item"
    ├─ Form dialog opens
    └─ showAdd = true
    ↓
User fills form
    ├─ Name (required)
    ├─ Category (required)
    └─ Price (required number)
    ↓
User clicks "Save"
    ├─ Validation check
    ├─ NO errors?
    │
    ├─ YES:
    │  ├─ Create item object
    │  ├─ Generate unique ID (Date.now())
    │  ├─ Add to itemStore.items[]
    │  ├─ Save to localStorage['items']
    │  ├─ Show success notification
    │  ├─ Clear form
    │  └─ Close dialog
    │
    └─ NO:
       └─ Show error messages
          └─ Keep dialog open
```

**Code Reference**: `pages/ItemsPage.vue` → `onSubmit()` method

---

### Edit Item

```
User clicks edit icon on item card
    ↓
Set isEditing = true
Set editingId = item.id
Populate formData from item
Open dialog
    ↓
User modifies fields
    ↓
User clicks "Save"
    ├─ Validation check
    ├─ NO errors?
    │
    ├─ YES:
    │  ├─ Call itemStore.updateItem(id, formData)
    │  ├─ Find item by id
    │  ├─ Merge new data
    │  ├─ Save to localStorage['items']
    │  ├─ Show "Item updated" notification
    │  ├─ Close dialog
    │  └─ Reset form state
    │
    └─ NO:
       └─ Show validation errors
```

**Code Reference**: `pages/ItemsPage.vue` → `editItem()` and `onSubmit()` methods

---

### Delete Item

```
User clicks delete icon on item
    ↓
Show confirmation dialog
    ├─ "Delete this item?"
    ├─ Cancel button
    └─ Confirm button
    ↓
User confirms?
    ├─ YES:
    │  ├─ Call itemStore.deleteItem(id)
    │  ├─ Filter items array
    │  ├─ Remove matching item
    │  ├─ Save to localStorage['items']
    │  ├─ Show "Item deleted" notification
    │  └─ Card disappears from view
    │
    └─ NO:
       └─ Close dialog
          └─ No changes
```

**Code Reference**: `pages/ItemsPage.vue` → `deleteItem()` method

---

### Search & Filter Items

```
User types in search input
    ↓
Search value changes
    ├─ Computed property recalculates
    ├─ Lowercase search string
    ├─ Filter items by:
    │  ├─ name.includes(search)
    │  └─ category.includes(search)
    ↓
Filtered results
    ├─ Display matching items only
    ├─ Clear search → show all items
    └─ No matches → show empty state
```

**Code Reference**: `pages/ItemsPage.vue` → `filteredItems` computed property

---

## 4. Order Management Flow

### Add to Cart

```
OrderPage (Item Display)
    ↓
User clicks item card
    ├─ Trigger addToCart(item)
    ↓
Check if item already in cart
    ├─ Item exists?
    │  ├─ YES:
    │  │  ├─ Increment quantity by 1
    │  │  └─ Update cart[existingIndex]
    │  │
    │  └─ NO:
    │     ├─ Create item with quantity: 1
    │     ├─ Add to orderStore.cart[]
    │     └─ Item appears in cart
    │
User can add same item multiple times
    ├─ Each click increments quantity
    └─ Quantity reflects in cart sidebar
```

**Code Reference**: `pages/OrderPage.vue` → `addToCart()` and `stores/orderStore.js`

---

### Update Quantity

```
User adjusts quantity in cart
    ├─ Click + (add one)
    ├─ Click - (remove one)
    └─ Direct input (future enhancement)
    ↓
Call updateQuantity(index, newQuantity)
    ├─ Validate quantity > 0
    │
    ├─ If quantity ≤ 0:
    │  ├─ Remove from cart
    │  └─ Item disappears
    │
    └─ If quantity > 0:
       ├─ Update cart[index].quantity
       ├─ Recalculate total (getter)
       └─ Display updated cart
```

**Code Reference**: `stores/orderStore.js` → `updateQuantity()` action

---

### Calculate Total

```
Cart changes (add/remove/update)
    ↓
Getter 'cartTotal' recalculates
    ├─ Iterate through cart items
    ├─ Sum: price × quantity
    ├─ Formula: (item.price * item.quantity)
    ↓
Display updated total in cart view
    ├─ Real-time calculation
    ├─ No manual refresh needed
    └─ Reactive updates
```

**Code Reference**: `stores/orderStore.js` → `cartTotal` getter

---

### Submit Order

```
┌──────────────────────────────┐
│  Cart has items?             │
│  Customer form filled?       │
│  All required fields?        │
└──────────┬───────────────────┘
           │
           ├─ YES:
           │  ├─ "Submit Order" button enabled
           │  └─ User can click
           │
           └─ NO:
              ├─ "Submit Order" button disabled
              └─ User must fill form
              
User clicks "Submit Order"
    ├─ Validate customer details:
    │  ├─ Name (required)
    │  └─ Phone (required)
    ├─ Optional: table, seat
    ↓
Customer data valid?
    ├─ YES:
    │  ├─ Create order object:
    │  │  ├─ id: Date.now() (unique timestamp)
    │  │  ├─ date: ISO8601 timestamp
    │  │  ├─ customer: { name, phone, table, seat }
    │  │  ├─ items: [...cart items]
    │  │  ├─ total: cartTotal value
    │  │  └─ status: 'Upcoming'
    │  │
    │  ├─ Add to orderStore.orders[]
    │  ├─ Insert at beginning (unshift)
    │  ├─ Save to localStorage['orders']
    │  ├─ Clear cart (orderStore.cart = [])
    │  ├─ Show success notification
    │  ├─ Reset customer form
    │  └─ Ready for next order
    │
    └─ NO:
       └─ Show error notification
          └─ Keep cart, highlight missing fields
```

**Code Reference**:
- `pages/OrderPage.vue` → `onSubmitOrder()` method
- `stores/orderStore.js` → `submitOrder()` action

---

## 5. Invoice Management Flow

### View Invoices Page

```
MainLayout → Invoices
    ↓
InvoicePage loads
    ├─ Read from orderStore.orders[]
    ├─ Read from restaurantStore.info
    ↓
Filter orders by status
    ├─ "Upcoming" tab:
    │  ├─ Show orders with status='Upcoming'
    │  ├─ Display with action buttons
    │  └─ Most recent first
    │
    └─ "Previous" tab:
       ├─ Show orders with status='Previous'
       ├─ Display read-only
       └─ Historical reference
```

---

### View Invoice Details

```
User clicks "View" button on order
    ├─ Set showInvoice = true
    ├─ Set selectedOrder = order data
    ├─ Open dialog modal
    ↓
Invoice dialog displays:
    ├─ Restaurant info:
    │  ├─ Name (from restaurantStore)
    │  ├─ Address
    │  ├─ Phone
    │  └─ Logo
    │
    ├─ Invoice details:
    │  ├─ Invoice #(order.id)
    │  ├─ Date/Time
    │
    ├─ Customer info:
    │  ├─ Name
    │  ├─ Phone
    │  └─ Table/Seat
    │
    ├─ Items table:
    │  ├─ Item name
    │  ├─ Quantity
    │  └─ Price (item.price × quantity)
    │
    └─ Summary:
       ├─ Subtotal
       ├─ Tax (if applicable)
       └─ Total amount

User closes dialog
    ├─ Click X button
    ├─ showInvoice = false
    └─ Return to order list
```

**Code Reference**: `pages/InvoicePage.vue` → Invoice dialog and computed properties

---

### Print Invoice

```
User clicks "Print" button
    ├─ Browser print dialog opens
    ├─ Preview shows invoice
    ├─ User selects printer
    │  ├─ Physical printer
    │  └─ Save as PDF
    ↓
Print settings
    ├─ Orientation: Portrait (A4)
    ├─ Margins: Standard (0.5 inch)
    ├─ Include: Header, logo, items, total
    ↓
User confirms print
    ├─ Document sent to printer
    ├─ PDF saved (if "Save as PDF")
    └─ Print dialog closes
    
CSS media query handles print styling
    ├─ Hide buttons during print
    ├─ Optimize colors/fonts
    └─ Fit content on page
```

**Code Reference**: `pages/InvoicePage.vue` → `printInvoice()` method

---

### Mark Order Complete

```
User clicks "Complete" button on Upcoming order
    ├─ Show confirmation (optional)
    ├─ Update status:
    │  ├─ Call orderStore.updateStatus(id, 'Previous')
    │  ├─ Find order by id
    │  ├─ Set order.status = 'Previous'
    │  ├─ Save to localStorage['orders']
    │
User refreshes view
    ├─ Updated tab shows:
    │  ├─ "Upcoming" tab: Order removed
    │  └─ "Previous" tab: Order appears
    │
Show success notification
    └─ "Order marked as complete"
```

**Code Reference**: `pages/InvoicePage.vue` → `markCompleted()` method

---

## 6. Data Persistence Flow

### LocalStorage Structure

```
localStorage = {
  'users': '[{"name":"John","email":"john@example.com",...}]',
  
  'currentUser': '{"name":"John","email":"john@example.com",...}' or 'null',
  
  'restaurantInfo': '{"name":"My Restaurant","address":"...","logo":"data:image/png;base64,..."}',
  
  'items': '[{"id":123456,"name":"Pizza","category":"Main",...}]',
  
  'orders': '[{"id":123456,"date":"2024-01-15T10:30:00Z",...}]'
}
```

### Save Operation

```
Any store action that modifies state
    ├─ Update state in Pinia store
    ├─ Trigger saveToLocalStorage() action
    │  ├─ Convert state to JSON
    │  ├─ Stringify arrays/objects
    │  ├─ Handle special cases:
    │  │  ├─ Image data (Base64 string)
    │  │  ├─ Date objects (ISO string)
    │  │  └─ null/undefined values
    │  │
    │  └─ localStorage.setItem(key, jsonString)
    │
    └─ Data immediately persisted
```

---

### Load Operation

```
App initialization
    ├─ Pinia stores created
    ├─ Store state() function calls:
    │  ├─ JSON.parse(localStorage.getItem('key'))
    │  ├─ If key exists: Load data into state
    │  └─ If key missing: Use default value []
    │
    └─ Application ready with recovered data
```

---

### Data Sync Between Tabs/Windows

```
User opens app in multiple browser tabs
    ↓
Each tab has independent state
    │
Tab 1: User adds new item
    ├─ itemStore updates
    ├─ Saves to localStorage
    │
Tab 2: Opens same page
    ├─ State already loaded from Tab 1's earlier session
    ├─ Does NOT automatically sync (no SharedWorker)
    │
Solution: User must refresh Tab 2
    ├─ Page reload
    ├─ Fresh state loaded from localStorage
    ├─ User sees latest data
```

**Note**: For real-time sync, would need backend WebSocket or SharedWorker

---

## State Management Architecture

### Store Update Pattern

```
Component → Action → Mutation → State → Component
  ↓                                        ↑
  └──────────────────────────────────────┘
         Reactive connection (Pinia)
```

### Example: Add Item Flow

```
ItemsPage.vue
    ↓
User submits form
    ↓
Call store.addItem(itemData)
    ↓
itemStore.js (Action)
    ├─ Generate: item.id = Date.now()
    ├─ Execute: state.items.push(item)
    ├─ Call: saveItems()
    ├─ Execute: localStorage.setItem(...)
    │
ItemsPage.vue (Reactive update)
    ├─ Component detects state change
    ├─ Computed property re-evaluates
    ├─ Template re-renders new item
    └─ Item appears on screen
```

---

## Form Validation Flow

### Vue Form Validation Pattern

```
Form input
    ↓
@input event
    ├─ Update v-model
    ├─ Computed recalculates
    └─ Validation rules run
    ↓
Validation result
    ├─ Valid: No error message
    ├─ Invalid: Show error below field
    │
User sees feedback immediately
    └─ Real-time validation
    
@submit event
    ├─ Check if :rules all pass
    ├─ ALL PASS:
    │  ├─ Execute handler
    │  ├─ Save data to store
    │  └─ Show success
    │
    └─ FAILS:
       └─ Prevent submission
          └─ Show validation errors
```

---

## Route Navigation Flow

### Protected Route Navigation

```
User clicks link or types URL
    ↓
router.beforeEach() guard executes
    ├─ Check: to.name != 'Login' && !userStore.currentUser
    │  ├─ YES: Unauthorized access attempt
    │  │  ├─ Redirect to '/' (login)
    │  │  └─ Prevent navigation
    │  │
    │  └─ NO: User logged in
    │     └─ Allow navigation
    │
    ├─ Check: to.name == 'Login' && userStore.currentUser
    │  ├─ YES: Already logged in, trying to access login
    │  │  ├─ Redirect to '/restaurant'
    │  │  └─ Skip login page
    │  │
    │  └─ NO: Normal flow
    │     └─ next() continues
    │
Requested page component
    └─ Renders with proper data
```

**Code Reference**: `router/index.js` → `beforeEach()` hook

---

## Error Handling Flow

### Form Validation Errors

```
User fills form with invalid data
    Eg. Email format invalid, password too short
    ↓
Validation rule fails
    ├─ Display error message below field
    ├─ Highlight input in red (CSS)
    └─ Disable submit button (if all errors)
    
User fixes input
    ├─ Error message clears
    ├─ Red highlight removed
    └─ Submit button enabled (if no other errors)
```

---

### Action Errors

```
Store action fails
    Eg. email already registered
    ↓
Catch error in action
    ├─ throw new Error('Email already registered')
    │
Component catches error
    ├─ catch block executes
    ├─ Show notification:
    │  ├─ type: 'negative'
    │  ├─ message: error.message
    │  └─ Auto-dismiss after 2 seconds
    │
Component state unchanged
    └─ User can retry
```

**Code Reference**: `stores/userStore.js` → `register()` action error handling

---

## Responsive Design Flow

### Mobile Responsiveness

```
Viewport width changes
    ├─ < 600px (mobile)
    ├─ 600-1023px (tablet)
    └─ ≥ 1024px (desktop)
    ↓
Quasar breakpoints trigger
    ├─ col-xs-*
    ├─ col-sm-*
    ├─ col-md-*
    └─ col-lg-*
    ↓
CSS applies responsive rules
    ├─ ItemsPage: 1 col → 2 cols → 3 cols
    ├─ Drawer: Full → Collapse
    ├─ Font: Smaller → Larger
    └─ Touch targets: Larger for mobile
    ↓
Layout reflows
    └─ Optimized for screen size
```

---

## Dark Mode Flow

### Toggle Dark Mode

```
User clicks dark mode toggle
    ├─ Sun icon (light mode)
    └─ Moon icon (dark mode)
    ↓
$q.dark.toggle()
    ├─ Sets internal Quasar flag
    ├─ Applies CSS dark theme
    ├─ Updates class="dark"
    ↓
Component styling applied
    ├─ Dark background colors
    ├─ Light text colors
    ├─ Updated shadows
    └─ Adjusted contrast
    ↓
Preference persists
    └─ Stored in Quasar settings
       └─ Auto-applies on reload
```

**Code Reference**: `layouts/MainLayout.vue` → Dark mode toggle button

---

## Complete User Journey Example

```
New User Arrives
  ↓
Sees Login Page
  ├─ No account? Click "Register"
  ↓
Register Modal Opens
  ├─ Enter: Name, Email, Phone, Password
  ├─ Confirm Password
  ├─ Click "Register"
  ↓
Account Created
  ├─ Data saved to localStorage['users']
  ├─ Success notification
  ├─ Modal closes
  ↓
Back to Login Form
  ├─ Enter registered email & password
  ├─ Click "Login"
  ↓
Login Succeeds
  ├─ currentUser saved
  ├─ Redirect to /restaurant (auth guard)
  ↓
Restaurant Setup Page
  ├─ Enter restaurant name, address, logo
  ├─ Save details
  ├─ Data in localStorage['restaurantInfo']
  ↓
Items Management
  ├─ Add menu items (pizza, burger, etc.)
  ├─ Data in localStorage['items']
  ↓
POS Order Interface
  ├─ Click items to add to cart
  ├─ Adjust quantities
  ├─ Enter customer name, phone
  ├─ Submit order
  ├─ Data in localStorage['orders']
  ├─ Cart clears, ready for next order
  ↓
Invoice/History
  ├─ View orders (Upcoming/Previous)
  ├─ Print invoice
  ├─ Mark complete
  ↓
User Logs Out
  ├─ Data persists in localStorage
  ├─ Session cleared
  └─ Redirect to login
```

---

This comprehensive flow documentation covers every major workflow in the Restaurant POS System. Each flow is traceable to specific code components and ensures nothing is left unexplained.

