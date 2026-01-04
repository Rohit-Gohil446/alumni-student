# Chat Application Test Plan

## Pre-Testing Checklist
- [ ] Firebase project is configured and accessible
- [ ] Firebase Realtime Database rules allow read/write access
- [ ] At least 2 test users created (one student, one alumni)
- [ ] Alumni user is verified (verified: true in Firestore)

## Test Scenarios

### 1. Authentication & Initial Load
- [ ] Login as student with college email
- [ ] Login as alumni (verified)
- [ ] Verify chat menu item appears in sidebar
- [ ] Verify alumni dropdown loads for students
- [ ] Verify alumni dropdown loads for alumni

### 2. Private Chat Mode
- [ ] Click on "Chat" menu item
- [ ] Verify "Private Chat" tab is active by default
- [ ] Verify "Select Alumni..." dropdown is visible
- [ ] Verify message input and send button are disabled initially
- [ ] Select an alumni from dropdown
- [ ] Verify chat messages area loads
- [ ] Verify input and send button are enabled
- [ ] Send a test message
- [ ] Verify message appears in chat
- [ ] Verify message timestamp is displayed
- [ ] Switch to another alumni
- [ ] Verify previous chat messages are preserved
- [ ] Send message to new recipient
- [ ] Verify messages are separated by recipient

### 3. Group Chat Mode
- [ ] Click on "Global Group" tab
- [ ] Verify "Private Chat Controls" are hidden
- [ ] Verify group chat loads automatically
- [ ] Verify input and send button are enabled
- [ ] Send a message in group chat
- [ ] Verify message appears with sender name (if not your own)
- [ ] Verify message appears without sender name (if your own)
- [ ] Switch back to private chat
- [ ] Verify group chat messages are preserved
- [ ] Switch back to group chat
- [ ] Verify group chat messages are still there

### 4. Message Loading
- [ ] Send multiple messages (5-10)
- [ ] Refresh the page
- [ ] Login again
- [ ] Open chat with same recipient
- [ ] Verify all previous messages load
- [ ] Verify messages are in chronological order
- [ ] Verify no duplicate messages appear

### 5. Enter Key Functionality
- [ ] Type a message in chat input
- [ ] Press Enter key
- [ ] Verify message is sent
- [ ] Type another message
- [ ] Press Shift+Enter
- [ ] Verify new line is created (if supported) or message is sent
- [ ] Verify Enter key works in both private and group chat

### 6. UI State Management
- [ ] Open chat view without selecting recipient
- [ ] Verify placeholder message appears
- [ ] Verify input is disabled
- [ ] Verify send button is disabled
- [ ] Select a recipient
- [ ] Verify input is enabled
- [ ] Verify send button is enabled
- [ ] Switch to group chat
- [ ] Verify input remains enabled
- [ ] Switch back to private without recipient
- [ ] Verify input is disabled again

### 7. Error Handling
- [ ] Disconnect internet connection
- [ ] Try to send a message
- [ ] Verify error message appears (if implemented)
- [ ] Reconnect internet
- [ ] Verify messages can be sent again
- [ ] Try to load chat with invalid recipient ID
- [ ] Verify graceful error handling

### 8. Multi-User Testing
- [ ] Open chat in two different browsers/tabs
- [ ] Login as different users (student and alumni)
- [ ] Student sends message to alumni
- [ ] Verify alumni receives message in real-time
- [ ] Alumni sends reply
- [ ] Verify student receives reply in real-time
- [ ] Test group chat with multiple users
- [ ] Verify all users see messages from all participants

### 9. Edge Cases
- [ ] Try to send empty message (should be prevented)
- [ ] Try to send very long message (1000+ characters)
- [ ] Switch between private and group chat rapidly
- [ ] Verify no duplicate listeners are created
- [ ] Verify messages don't appear in wrong chat
- [ ] Test with special characters in messages
- [ ] Test with emojis in messages

### 10. Performance
- [ ] Load chat with 50+ messages
- [ ] Verify scrolling works smoothly
- [ ] Verify new messages auto-scroll to bottom
- [ ] Verify page doesn't freeze with many messages
- [ ] Test rapid message sending (10 messages quickly)
- [ ] Verify all messages are sent and received

## Browser Compatibility
- [ ] Test in Chrome
- [ ] Test in Firefox
- [ ] Test in Edge
- [ ] Test in Safari (if available)
- [ ] Test on mobile browser

## Known Issues to Verify Fixed
- [x] Messages now load existing messages before listening for new ones
- [x] Alumni can now chat with other alumni
- [x] Enter key support added
- [x] Input disabled when no recipient selected
- [x] Chat initializes properly when switching views
- [x] No duplicate event listeners

## Test Results Template
```
Date: __________
Tester: __________
Browser: __________

Test # | Status | Notes
-------|--------|------
1      |        |
2      |        |
3      |        |
...
```

