# SchoolCafe - School Cafeteria Management System

## Features Overview

### 👨‍👩‍👧 Parent Account
Parents can now manage their children's cafeteria accounts with the following features:

#### 1. **Browse Menu & Place Orders**
   - View all cafeteria menu items with prices
   - Select which child to order for
   - Add items to cart with quantity controls
   - Place orders for their children
   - Track order status

#### 2. **Wallet Management**
   - **Add Funds**: Parents can add money to their personal wallet by clicking "Add Funds" button in Account Settings
   - **Transfer to Children**: Transfer funds from parent wallet to any child's cafeteria account
   - View available wallet balance

#### 3. **Order Management**
   - View complete order history
   - Track order status (pending, approved, ready, completed)

#### 4. **Children Management**
   - View all children accounts
   - See each child's current cafeteria balance
   - Monitor spending across all children

#### 5. **Weekly Schedule**
   - View cafeteria menu for each day of the week

---

### 👧 Child Account
Children have their own dedicated interface to:

#### 1. **Browse Menu**
   - View today's available cafeteria items
   - See prices for each item
   - Add items to cart

#### 2. **Place Orders**
   - Add items to cart with quantity controls
   - View cart total
   - Place order if they have sufficient balance
   - Balance validation (can't order without enough funds)

#### 3. **Order History**
   - View all orders placed
   - See order status (pending, approved, ready, completed)

#### 4. **Account Information**
   - View current balance
   - See recent spending history
   - Track food purchases by date

---

### 👩‍💼 Admin Account
Cafeteria staff can manage operations:

#### 1. **Order Management**
   - View pending orders awaiting preparation
   - Update order status (Pending → Ready → Completed)
   - View quick stats on pending and ready orders

#### 2. **Menu Management**
   - View all menu items and prices
   - Edit, add, or delete items
   - Control item availability

#### 3. **Analytics Dashboard**
   - Track total revenue
   - Monitor completed orders
   - Identify popular items
   - View top selling items

---

## Key Functionality Details

### Parent Wallet System
- **Starting Balance**: R5,000.00
- **Add Funds**: Click "Add Funds" button and enter amount to add to wallet
- **Transfer Funds**: Use the "Transfer Funds to Children" form to send money to a child's account
- All transactions are validated and tracked

### Order System
- Orders are assigned unique IDs (ORD001, ORD002, etc.)
- Order status flow: Pending → Approved → Ready → Completed
- Admin can update order status
- Orders deduct from child's available balance
- Balance validation prevents orders exceeding available funds

### Menu System
- 10 sample menu items with emojis and prices
- Items range from R10.00 (Chips) to R55.00 (Fish Fillet)
- Menu items include:
  - Main Courses: Chicken & Rice, Spaghetti, Beef Burger, Fish Fillet
  - Salads: Vegetarian Salad
  - Drinks: Fruit Juice, Chocolate Milk
  - Desserts: Chocolate Cake, Apple Pie
  - Sides: Chips

### Account Switching
- Easily switch between Parent, Child, and Admin accounts from splash screen
- Each account has its own dashboard and functionality
- "Switch" button in header returns to account selection

---

## Data Sample

### Sample Children
1. **Emma Smith** - Grade 5, Balance: R850.50
2. **James Smith** - Grade 8, Balance: R1,250.75
3. **Sophie Smith** - Grade 3, Balance: R650.25

### Sample Orders
- Pre-populated with 3 sample orders showing different statuses
- New orders created when users place them in the app

---

## How to Use

### For Parents:
1. Click "Parent Account" at login
2. Browse menu or go to Account Settings
3. Click "Add Funds" to add money to wallet
4. Use "Transfer Funds" form to send money to children
5. Select a child and browse menu to place orders
6. View order history in "My Orders" section

### For Children:
1. Click "Child Account" at login
2. Browse menu in "Browse Menu" section
3. Add items to cart
4. Click "Cart" button and checkout
5. View your orders in "My Orders" section
6. Check balance and spending in "My Account"

### For Admin:
1. Click "Admin Account" at login
2. View pending orders in "Pending Orders" section
3. Update order status by clicking action buttons
4. View menu items in "Manage Menu"
5. Check analytics and revenue in "Analytics" section

---

## Technical Details
- Pure HTML5, CSS3, and JavaScript (no external frameworks)
- Font Awesome icons for UI elements
- Responsive design for mobile and desktop
- Client-side data storage (all data in memory)
- Real-time balance updates

---

**Last Updated**: January 13, 2026
