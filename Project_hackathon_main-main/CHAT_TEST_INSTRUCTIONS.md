# Chat Application Testing Instructions

## Quick Start Testing

### Step 1: Open the Application
1. Open `index.html` in a web browser (or use a local server)
2. You should see the login/register screen

### Step 2: Create Test Users

#### Create a Student Account:
- Click "Register" tab
- Select "Student" role
- Use email: `teststudent@bvmengineering.ac.in` (or any valid college email)
- Enter password (min 6 characters)
- Enter a name and college ID
- Click "Register"
- Login with the same credentials

#### Create an Alumni Account:
- Click "Register" tab  
- Select "Alumni" role
- Use any email (e.g., `alumni1@example.com`)
- Enter password (min 6 characters)
- Fill in all alumni fields (grad year, job title, company, skills, interests)
- Click "Register"
- **Note**: Alumni accounts need admin approval. You'll need to:
  - Login as admin (or create admin account)
  - Go to Admin Dashboard
  - Verify the alumni account
  - Then logout and login as the alumni

### Step 3: Test Private Chat

1. **As Student:**
   - Login as student
   - Click "💬 Chat" in sidebar
   - Verify "Private Chat" tab is active
   - Verify dropdown shows "Select Alumni..."
   - Verify input field and send button are **disabled**
   - Select an alumni from dropdown
   - Verify input and send button are **enabled**
   - Type a message and click "Send" or press Enter
   - Verify message appears in chat

2. **As Alumni:**
   - Open another browser/incognito window
   - Login as the alumni you selected
   - Click "💬 Chat" in sidebar
   - Select the student from dropdown (if available) OR
   - Check if you can see messages sent by student
   - Send a reply
   - Verify real-time message delivery

### Step 4: Test Group Chat

1. **As Student:**
   - Click "Global Group" tab
   - Verify private chat controls are hidden
   - Verify group chat loads automatically
   - Send a message
   - Verify message appears with your name (if viewing as another user)

2. **As Alumni:**
   - Switch to "Global Group" tab
   - Verify you can see student's message
   - Send a reply
   - Verify both users see all messages

### Step 5: Test Message Persistence

1. Send 3-5 messages in a chat
2. Refresh the page
3. Login again
4. Open the same chat
5. Verify all previous messages are still there
6. Verify messages are in correct order

### Step 6: Test Enter Key

1. Type a message
2. Press **Enter** key
3. Verify message is sent
4. Verify input field is cleared

### Step 7: Test Mode Switching

1. Be in private chat with a recipient selected
2. Switch to "Global Group" tab
3. Verify group chat loads
4. Switch back to "Private Chat" tab
5. Verify private chat is restored
6. Verify no duplicate messages appear

## Common Issues to Check

### Issue: Messages not appearing
- **Check**: Browser console for errors (F12)
- **Check**: Firebase Realtime Database rules allow read/write
- **Check**: Network tab to see if requests are being made

### Issue: Can't select alumni
- **Check**: Alumni account is verified (verified: true in Firestore)
- **Check**: Alumni role is set correctly
- **Check**: Console for errors loading alumni list

### Issue: Input always disabled
- **Check**: A recipient is selected in private mode
- **Check**: You're in group chat mode (should be enabled)
- **Check**: Console for JavaScript errors

### Issue: Duplicate messages
- **Check**: Console for multiple listeners being attached
- **Check**: Old listeners are being removed when switching modes

## Firebase Database Rules

Make sure your Firebase Realtime Database rules allow chat:

```json
{
  "rules": {
    "messages": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

## Firestore Rules

Make sure your Firestore rules allow reading users:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Testing Checklist

- [ ] Student can see alumni in dropdown
- [ ] Alumni can see other alumni in dropdown
- [ ] Private chat works between student and alumni
- [ ] Private chat works between alumni and alumni
- [ ] Group chat works for all users
- [ ] Messages persist after page refresh
- [ ] Enter key sends messages
- [ ] Real-time updates work (messages appear instantly)
- [ ] No duplicate messages
- [ ] Input disabled when no recipient selected
- [ ] Input enabled when recipient selected
- [ ] Mode switching works correctly
- [ ] Messages load in correct order
- [ ] Timestamps display correctly
- [ ] Sender names show in group chat

## Browser Console Commands for Testing

Open browser console (F12) and try:

```javascript
// Check current chat state
console.log('Current User:', currentUser);
console.log('Current Role:', currentRole);
console.log('Current Chat With:', currentChatWith);
console.log('Current Chat Mode:', currentChatMode);

// Manually trigger chat load
loadChatAlumni();

// Check if elements exist
console.log('Chat Select:', document.getElementById('chatSelect'));
console.log('Chat Messages:', document.getElementById('chatMessages'));
console.log('Chat Input:', document.getElementById('chatInput'));
```

## Expected Behavior Summary

✅ **Working:**
- Private chat between any verified users
- Group chat for all authenticated users
- Real-time message delivery
- Message persistence
- Enter key to send
- Proper UI state management
- No duplicate messages
- Proper error handling

❌ **Not Working:**
- If you see issues, check browser console for errors
- Verify Firebase configuration is correct
- Verify database rules allow access
- Verify users are properly authenticated

