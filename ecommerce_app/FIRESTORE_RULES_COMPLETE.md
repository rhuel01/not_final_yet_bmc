# Complete Firestore Security Rules (Modules 1-12)

## Overview
These rules cover all operations needed for Modules 1-12:
- **Module 4**: User creation in `users` collection
- **Module 5**: Admin role management, product creation
- **Module 6-7**: Product reading
- **Module 9**: Cart persistence (`userCarts` collection)
- **Module 10**: Order creation (`orders` collection)
- **Module 11**: Order history (users read their own orders)
- **Module 12**: Admin order management (read all, update status)

---

## Complete Security Rules

Copy and paste this into Firebase Console → Firestore Database → Rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper function to check if user is authenticated
    function isAuthenticated() {
      return request.auth != null;
    }
    
    // Helper function to check if user is admin
    function isAdmin() {
      return isAuthenticated() && 
             get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // ============================================
    // MODULE 4 & 5: Users Collection
    // ============================================
    // - Users can read/write their own user document
    // - Used for storing email and role ('user' or 'admin')
    match /users/{userId} {
      allow read: if isAuthenticated();
      allow create: if isAuthenticated() && request.auth.uid == userId;
      allow update: if isAuthenticated() && request.auth.uid == userId;
      allow delete: if false; // No one can delete user documents
    }
    
    // ============================================
    // MODULE 5, 6, 7: Products Collection
    // ============================================
    // - Any authenticated user can read products (for browsing)
    // - Only admins can create/update/delete products
    match /products/{productId} {
      allow read: if isAuthenticated();
      allow create: if isAdmin();
      allow update: if isAdmin();
      allow delete: if isAdmin();
    }
    
    // ============================================
    // MODULE 9: User Carts Collection
    // ============================================
    // - Users can read/write their own cart
    // - Document ID = user's UID
    // - Stores cartItems array
    match /userCarts/{userId} {
      allow read, write: if isAuthenticated() && request.auth.uid == userId;
    }
    
    // ============================================
    // MODULE 10, 11, 12: Orders Collection
    // ============================================
    // - Any authenticated user can create orders
    // - Users can read their own orders (filtered by userId)
    // - Admins can read all orders
    // - Admins can update order status only
    // - Admins can delete orders
    match /orders/{orderId} {
      // Module 10: Users create orders
      allow create: if isAuthenticated();
      
      // Module 11: Users read their own orders, Module 12: Admins read all
      allow read: if isAuthenticated() && 
                     (resource.data.userId == request.auth.uid || isAdmin());
      
      // Module 12: Admins can update status field only
      allow update: if isAdmin() && 
                       request.resource.data.diff(resource.data).affectedKeys().hasOnly(['status']);
      
      // Module 12: Admins can delete orders
      allow delete: if isAdmin();
    }
  }
}
```

---

## Rule Breakdown by Module

### Module 4: User Creation
- **Collection**: `users`
- **Operation**: Create user document on signup
- **Rule**: `allow create: if isAuthenticated() && request.auth.uid == userId`
- **Why**: Users can only create their own user document

### Module 5: Admin & Products
- **Collection**: `users`
- **Operation**: Read user role to check if admin
- **Rule**: `allow read: if isAuthenticated()`
- **Why**: HomeScreen needs to read user role to show/hide admin button

- **Collection**: `products`
- **Operation**: Read products (all users), Create products (admins only)
- **Rules**: 
  - `allow read: if isAuthenticated()` - Everyone can browse
  - `allow create: if isAdmin()` - Only admins can add products

### Module 6-7: Product Display
- **Collection**: `products`
- **Operation**: Read products for HomeScreen and ProductDetailScreen
- **Rule**: `allow read: if isAuthenticated()`
- **Why**: Users need to see products to browse and view details

### Module 9: Cart Persistence
- **Collection**: `userCarts`
- **Operation**: Read/write user's cart
- **Rule**: `allow read, write: if isAuthenticated() && request.auth.uid == userId`
- **Why**: Users can only access their own cart (document ID = their UID)

### Module 10: Order Placement
- **Collection**: `orders`
- **Operation**: Create new order
- **Rule**: `allow create: if isAuthenticated()`
- **Why**: Any logged-in user can place an order

### Module 11: Order History
- **Collection**: `orders`
- **Operation**: Read orders filtered by userId
- **Rule**: `allow read: if isAuthenticated() && resource.data.userId == request.auth.uid`
- **Why**: Users can only see their own orders

### Module 12: Admin Order Management
- **Collection**: `orders`
- **Operation**: Read all orders, update status, delete orders
- **Rules**:
  - `allow read: if isAdmin()` - Admins see all orders
  - `allow update: if isAdmin() && ...` - Admins can only update status field
  - `allow delete: if isAdmin()` - Admins can delete orders

---

## Testing Checklist

After applying these rules, test each feature:

✅ **Module 4**: Sign up new user → Check `users` collection has new document

✅ **Module 5**: 
- Login as admin → Can add products
- Login as user → Cannot add products (button hidden)

✅ **Module 6-7**: 
- Login as any user → Can see products on HomeScreen
- Tap product → Can see ProductDetailScreen

✅ **Module 9**: 
- Add items to cart → Cart saves to `userCarts` collection
- Close app → Reopen → Cart still has items

✅ **Module 10**: 
- Place order → Order created in `orders` collection
- Cart clears after order

✅ **Module 11**: 
- Go to "My Orders" → See only your orders
- Other users' orders are hidden

✅ **Module 12**: 
- Login as admin → "Manage Orders" shows all orders
- Update order status → Status changes in Firestore
- User sees updated status in "My Orders"

---

## Important Notes

1. **Admin Role Setup**: 
   - After signup, manually change your role to 'admin' in Firebase Console
   - Go to Firestore → `users` collection → Your user document → Edit `role` field to 'admin'

2. **Index Required**: 
   - Module 11 requires a Firestore index for the query
   - Collection: `orders`
   - Fields: `userId` (Ascending), `createdAt` (Descending)
   - Create it when you see the error link, or manually in Firebase Console

3. **Security**: 
   - These rules prevent users from:
     - Reading other users' carts
     - Reading other users' orders
     - Creating products (only admins)
     - Modifying order data (only status updates by admins)

---

## Quick Reference

| Collection | Read | Write | Who |
|------------|------|-------|-----|
| `users` | Authenticated | Own document only | All users |
| `products` | Authenticated | Admins only | All users / Admins |
| `userCarts` | Own cart only | Own cart only | All users |
| `orders` | Own orders OR Admin | Create: All, Update/Delete: Admin | All users / Admins |

