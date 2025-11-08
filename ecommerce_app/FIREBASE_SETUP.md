# Firebase Setup Guide

## 1. Firestore Index (REQUIRED)

### For "My Orders" Query
Create a composite index in Firestore:

- **Collection ID**: `orders`
- **Field 1**: `userId` (Ascending)
- **Field 2**: `createdAt` (Descending)

**Steps:**
1. Go to Firebase Console → Firestore Database → Indexes
2. Click "Create Index"
3. Fill in the fields above
4. Click "Create"
5. Wait 2-5 minutes for the index to build

**Alternative:** Run the app, go to "My Orders" screen, and click the error link that appears in the console.

---

## 2. Firestore Security Rules (⚠️ REQUIRED - FIXES THE ERROR!)

**🚨 IMPORTANT:** You're seeing a "permission-denied" error because Firestore security rules are blocking your app. You MUST update these rules!

Go to Firebase Console → Firestore Database → Rules:

### Option A: Development/Testing Rules (Simple - Allows everything for authenticated users)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow read/write if user is authenticated
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

**⚠️ WARNING:** These rules allow any authenticated user to read/write everything. Only use for development/testing!

### Option B: Production Rules (Secure - Recommended for real apps)

Add these security rules to protect your data:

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
    
    // Users can read/write their own cart
    match /userCarts/{userId} {
      allow read, write: if isAuthenticated() && request.auth.uid == userId;
    }
    
    // Users can create orders
    // Users can read their own orders
    // Admins can read all orders and update order status
    match /orders/{orderId} {
      allow create: if isAuthenticated();
      allow read: if isAuthenticated() && 
                     (resource.data.userId == request.auth.uid || isAdmin());
      allow update: if isAdmin() && 
                       request.resource.data.diff(resource.data).affectedKeys().hasOnly(['status']);
      allow delete: if isAdmin();
    }
    
    // Products collection (from previous modules)
    match /products/{productId} {
      allow read: if true; // Everyone can read products
      allow write: if isAdmin(); // Only admins can write
    }
    
    // Users collection (from previous modules)
    match /users/{userId} {
      allow read: if isAuthenticated();
      allow write: if isAuthenticated() && request.auth.uid == userId;
    }
  }
}
```

---

## 3. Firestore Collections Structure

Your app expects these collections:

### `userCarts` Collection
- **Document ID**: User's UID (from Firebase Auth)
- **Fields**:
  - `cartItems` (array): Array of cart item objects
    - `id` (string): Product ID
    - `name` (string): Product name
    - `price` (number): Product price
    - `quantity` (number): Item quantity

### `orders` Collection
- **Document ID**: Auto-generated
- **Fields**:
  - `userId` (string): User's UID
  - `items` (array): Array of order item objects (same structure as cartItems)
  - `totalPrice` (number): Total order price
  - `itemCount` (number): Total number of items
  - `status` (string): Order status ('Pending', 'Processing', 'Shipped', 'Delivered', 'Cancelled')
  - `createdAt` (timestamp): Order creation time

### `products` Collection (from previous modules)
- **Document ID**: Auto-generated
- **Fields**: `name`, `description`, `price`, `imageUrl`, `createdAt`

### `users` Collection (from previous modules)
- **Document ID**: User's UID
- **Fields**: `email`, `role` ('user' or 'admin')

---

## 4. Testing Checklist

After setting up Firebase:

✅ **Cart Persistence:**
- Login → Add items to cart → Close app → Reopen app → Cart should still have items

✅ **Order Placement:**
- Add items to cart → Place order → Check Firestore `orders` collection → Order should appear

✅ **Order History:**
- Place an order → Go to "My Orders" → Should see the order (if index is created)

✅ **Admin Order Management:**
- Login as admin → Go to Admin Panel → Manage Orders → Should see all orders → Update status → Status should change

---

## ⚠️ QUICK FIX FOR PERMISSION ERROR

If you see `[cloud_firestore/permission-denied] Missing or insufficient permissions`:

1. **Go to Firebase Console**: https://console.firebase.google.com/
2. **Select your project**
3. **Click "Firestore Database"** in the left menu
4. **Click "Rules"** tab at the top
5. **Replace the existing rules** with Option A (Development Rules) above
6. **Click "Publish"** button
7. **Try placing an order again** - it should work now!

---

## Notes

- The Firestore Index is **REQUIRED** for the "My Orders" feature to work
- Security Rules are **REQUIRED** - without them, you'll get permission errors!
- Use Option A rules for development/testing
- Use Option B rules for production (more secure)
- Collections will be created automatically when the app runs and saves data

