# Firebase Requirements for Modules 13-20

## Overview
This document lists all Firebase setup requirements for Modules 13-20, including new collections, indexes, and security rules.

---

## 🔥 Firestore Security Rules (UPDATED)

You need to add rules for the new collections created in Modules 17-18:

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
    
    // MODULE 4 & 5: Users Collection
    match /users/{userId} {
      allow read: if isAuthenticated();
      allow create: if isAuthenticated() && request.auth.uid == userId;
      allow update: if isAuthenticated() && request.auth.uid == userId;
      allow delete: if false;
    }
    
    // MODULE 5, 6, 7: Products Collection
    match /products/{productId} {
      allow read: if isAuthenticated();
      allow create: if isAdmin();
      allow update: if isAdmin();
      allow delete: if isAdmin();
    }
    
    // MODULE 9: User Carts Collection
    match /userCarts/{userId} {
      allow read, write: if isAuthenticated() && request.auth.uid == userId;
    }
    
    // MODULE 10, 11, 12: Orders Collection
    match /orders/{orderId} {
      allow create: if isAuthenticated();
      allow read: if isAuthenticated() && 
                     (resource.data.userId == request.auth.uid || isAdmin());
      allow update: if isAdmin() && 
                       request.resource.data.diff(resource.data).affectedKeys().hasOnly(['status']);
      allow delete: if isAdmin();
    }
    
    // MODULE 17: Notifications Collection
    match /notifications/{notificationId} {
      allow create: if isAdmin(); // Only admins create notifications
      allow read: if isAuthenticated() && resource.data.userId == request.auth.uid;
      allow update: if isAuthenticated() && resource.data.userId == request.auth.uid;
      allow delete: if false; // No one can delete notifications
    }
    
    // MODULE 18: Chats Collection
    match /chats/{chatRoomId} {
      // Users can read/write their own chat room (chatRoomId = their userId)
      // Admins can read/write any chat room
      allow read, write: if isAuthenticated() && 
                            (request.auth.uid == chatRoomId || isAdmin());
    }
    
    // MODULE 18: Messages Subcollection (inside chats)
    match /chats/{chatRoomId}/messages/{messageId} {
      // Same rules as parent chat room
      allow read, write: if isAuthenticated() && 
                            (request.auth.uid == chatRoomId || isAdmin());
    }
  }
}
```

---

## 📊 Firestore Collections Structure

### Existing Collections (Modules 1-12)
- `users` - User accounts with role
- `products` - Product catalog
- `userCarts` - User shopping carts
- `orders` - Order history

### New Collections (Modules 17-18)

#### `notifications` Collection (Module 17)
- **Document ID**: Auto-generated
- **Fields**:
  - `userId` (string): User this notification is for
  - `title` (string): Notification title
  - `body` (string): Notification message
  - `orderId` (string, optional): Related order ID
  - `createdAt` (timestamp): When notification was created
  - `isRead` (boolean): Whether user has read it

#### `chats` Collection (Module 18)
- **Document ID**: User's UID (the chat room ID)
- **Fields**:
  - `userEmail` (string): User's email (for admin display)
  - `lastMessage` (string): Last message text
  - `lastMessageAt` (timestamp): When last message was sent
  - `unreadByUserCount` (number): Unread messages for the user
  - `unreadByAdminCount` (number): Unread messages for the admin

#### `chats/{userId}/messages` Subcollection (Module 18)
- **Document ID**: Auto-generated
- **Fields**:
  - `text` (string): Message content
  - `senderId` (string): Who sent the message
  - `senderEmail` (string): Sender's email
  - `createdAt` (timestamp): When message was sent

---

## 🔍 Firestore Indexes Required

### Index 1: Notifications Query (Module 17)
**Required for**: NotificationsScreen and NotificationIcon

- **Collection ID**: `notifications`
- **Field 1**: `userId` (Ascending)
- **Field 2**: `isRead` (Ascending)
- **Field 3**: `createdAt` (Descending)

**How to create:**
1. Run the app and go to "Notifications" screen
2. Click the error link in the console, OR
3. Manually: Firebase Console → Firestore → Indexes → Create Index
4. Fill in the fields above
5. Wait 2-5 minutes

### Index 2: Notifications Order Query (Module 17)
**Required for**: NotificationsScreen (ordering by date)

- **Collection ID**: `notifications`
- **Field 1**: `userId` (Ascending)
- **Field 2**: `createdAt` (Descending)

**How to create:**
1. Same as Index 1, but only 2 fields
2. This is a composite index

### Index 3: Chats Query (Module 18)
**Required for**: AdminChatListScreen

- **Collection ID**: `chats`
- **Field**: `lastMessageAt` (Descending)

**How to create:**
1. Go to Firebase Console → Firestore → Indexes
2. Click "Single-field" tab
3. Click "Add exemption"
4. Collection ID: `chats`
5. Field Path: `lastMessageAt`
6. Indexing: Check "Descending"
7. Click "Save"

### Index 4: Messages Subcollection (Module 18)
**Required for**: ChatScreen (ordering messages)

- **Collection ID**: `messages` (this is the subcollection)
- **Field**: `createdAt` (Ascending and Descending)

**How to create:**
1. Go to Firebase Console → Firestore → Indexes
2. Click "Single-field" tab
3. Click "Add exemption"
4. Collection ID: `messages`
5. Field Path: `createdAt`
6. Indexing: Check BOTH "Ascending" and "Descending"
7. Click "Save"

---

## ✅ Testing Checklist

After setting up Firebase:

### Module 13: Profile Screen
- [ ] Can view profile screen
- [ ] Can change password
- [ ] Can logout (should navigate correctly)

### Module 14: Quantity Selector
- [ ] Can increment/decrement quantity
- [ ] Can add multiple items to cart at once

### Module 15: VAT Calculation
- [ ] Cart shows subtotal, VAT (12%), and total
- [ ] Orders saved with breakdown in Firestore

### Module 16: Payment Screen
- [ ] Can select payment method
- [ ] Mock payment works (3 second delay)
- [ ] Order placed after payment

### Module 17: Notifications
- [ ] Notification icon shows badge when unread
- [ ] Admin creates notification when updating order
- [ ] User sees notification in list
- [ ] Notifications marked as read when viewed

### Module 18: Chat System
- [ ] User can send messages to admin
- [ ] Admin can see chat list
- [ ] Unread counts show on badges
- [ ] Messages appear in real-time

### Module 19: Branding
- [ ] App uses custom theme colors
- [ ] Logo appears in AppBar
- [ ] Buttons have rounded corners
- [ ] Product cards have rounded images

---

## 📝 Notes

1. **Indexes take 2-5 minutes** to build after creation
2. **Security rules** must be updated before testing new features
3. **Collections** are created automatically when data is saved
4. **Subcollections** (like messages) don't need separate rules if parent rules allow access

---

## 🚨 Common Issues

### "Query requires an index" error
- **Solution**: Create the required index (see above)
- **Quick fix**: Click the error link in console

### "Permission denied" error
- **Solution**: Update security rules (see above)
- **Check**: Make sure user is logged in

### Chat messages not appearing
- **Solution**: Create the `messages` subcollection index
- **Check**: Verify chat room document exists

### Notifications not showing
- **Solution**: Create the notifications indexes
- **Check**: Verify admin is creating notifications correctly

