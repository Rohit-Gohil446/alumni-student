# Database Ambiguities Analysis

Based on the Firebase Firestore structure for project `first-fc9ce`, here are the identified ambiguities and potential issues:

## 🔴 Critical Ambiguities

### 1. **Name Field Contains Role Suffixes**
**Issue**: User names in the database may contain role suffixes like "(student)" or "(alumni)"
- **Location**: `users/{uid}/name`
- **Impact**: Causes repetition in chat dropdown and messages
- **Status**: ✅ Fixed in code (cleanUserName function added)
- **Recommendation**: Clean existing data in database or ensure names are stored without suffixes

### 2. **Missing Required Fields**
**Issue**: Some fields may be missing or null for existing users
- **Fields at risk**:
  - `verified` - May be missing for old users
  - `role` - Critical field, must exist
  - `email` - Should always exist
  - `createdAt` - May be missing for old users

### 3. **Inconsistent Data Types**
**Issue**: Date fields stored as Firestore Timestamp vs JavaScript Date
- **Field**: `createdAt`
- **Current**: Stored as `new Date()` which becomes Firestore Timestamp
- **Risk**: When reading, need to handle both Timestamp and Date objects

### 4. **Empty String vs Missing Fields**
**Issue**: Optional fields might be empty strings instead of missing
- **Alumni fields**: `gradYear`, `jobTitle`, `company`, `skills`, `interests`
- **Student fields**: `collegeId`
- **Impact**: Code checks for existence but not for empty strings

## 🟡 Medium Priority Issues

### 5. **Skills and Interests Arrays**
**Issue**: Stored as arrays but might be:
- Empty arrays `[]`
- Arrays with empty strings `["", "skill1"]`
- Missing field (undefined)
- **Current handling**: Uses `|| []` fallback, but doesn't filter empty strings from arrays

### 6. **Office Hours Fields**
**Issue**: Fields used but may not exist for all users
- `isLive` - Boolean, may be missing
- `defaultQuestion` - String, may be missing
- **Impact**: Code doesn't check for existence before using

### 7. **Profile Update Inconsistency**
**Issue**: Profile update only updates some fields, not all
- Updates: `name`, `jobTitle`, `company`, `skills`, `interests`
- Doesn't update: `email`, `role`, `verified`, `gradYear`, `collegeId`
- **Risk**: Partial updates might leave stale data

## 🟢 Low Priority / Data Quality Issues

### 8. **Email Validation**
**Issue**: Email format not validated in database
- Students must have college email, but this isn't enforced in database
- Alumni can have any email
- **Risk**: Invalid emails in database

### 9. **Role Enum Values**
**Issue**: Only three roles expected: 'student', 'alumni', 'admin'
- No validation that role is one of these values
- **Risk**: Typos or invalid roles in database

### 10. **Verified Status Logic**
**Issue**: 
- Students: `verified: true` (auto-verified)
- Alumni: `verified: false` (needs admin approval)
- Admin: Not specified in registration
- **Risk**: Admin users might not have verified field

## 📋 Recommended Database Cleanup Queries

### Query 1: Find users with role suffixes in names
```javascript
// In Firebase Console or Cloud Functions
db.collection('users').get().then(snapshot => {
  snapshot.forEach(doc => {
    const data = doc.data();
    if (data.name && (data.name.includes('(student)') || data.name.includes('(alumni)'))) {
      console.log(`User ${doc.id}: ${data.name}`);
      // Update: doc.ref.update({ name: data.name.replace(/\(student\)|\(alumni\)/gi, '').trim() });
    }
  });
});
```

### Query 2: Find users missing required fields
```javascript
db.collection('users').get().then(snapshot => {
  snapshot.forEach(doc => {
    const data = doc.data();
    const missing = [];
    if (!data.role) missing.push('role');
    if (!data.email) missing.push('email');
    if (!data.name) missing.push('name');
    if (data.verified === undefined) missing.push('verified');
    if (missing.length > 0) {
      console.log(`User ${doc.id} missing: ${missing.join(', ')}`);
    }
  });
});
```

### Query 3: Find students with invalid emails
```javascript
db.collection('users')
  .where('role', '==', 'student')
  .get()
  .then(snapshot => {
    snapshot.forEach(doc => {
      const email = doc.data().email;
      if (!email || !email.includes('@bvm')) {
        console.log(`Student ${doc.id} has invalid email: ${email}`);
      }
    });
  });
```

### Query 4: Find alumni without verified status
```javascript
db.collection('users')
  .where('role', '==', 'alumni')
  .get()
  .then(snapshot => {
    snapshot.forEach(doc => {
      const data = doc.data();
      if (data.verified === undefined || data.verified === null) {
        console.log(`Alumni ${doc.id} missing verified field`);
      }
    });
  });
```

## 🔧 Code Improvements Needed

### 1. Add Field Validation on Read
```javascript
// When reading user data, validate required fields
const userData = userDoc.data();
if (!userData.role || !userData.email || !userData.name) {
  // Handle missing fields
}
```

### 2. Handle Missing Optional Fields
```javascript
// For profile loading
const user = currentUser;
document.getElementById('profName').value = user.name || '';
document.getElementById('profJobTitle').value = user.jobTitle || '';
document.getElementById('profCompany').value = user.company || '';
document.getElementById('profSkills').value = (user.skills || []).filter(s => s).join(', ');
document.getElementById('profInterests').value = (user.interests || []).filter(i => i).join(', ');
```

### 3. Validate Office Hours Fields
```javascript
// Before using isLive
const isLive = (currentUser.isLive === true);
const question = currentUser.defaultQuestion || '';
```

### 4. Clean Skills/Interests Arrays
```javascript
// When saving profile
skills: document.getElementById('profSkills').value
  .split(',')
  .map(s => s.trim())
  .filter(Boolean) // Remove empty strings
```

## 📊 Database Schema Reference

### Users Collection Structure
```typescript
{
  // Required for all users
  email: string;
  role: 'student' | 'alumni' | 'admin';
  name: string; // Should NOT contain role suffixes
  verified: boolean; // true for students, false for alumni (initially)
  createdAt: Timestamp | Date;
  
  // Student-specific
  collegeId?: string;
  
  // Alumni-specific
  gradYear?: string | number;
  jobTitle?: string;
  company?: string;
  skills?: string[]; // Array of strings, no empty strings
  interests?: string[]; // Array of strings, no empty strings
  
  // Office Hours (optional)
  isLive?: boolean;
  defaultQuestion?: string;
}
```

### Posts Collection Structure
```typescript
{
  title: string;
  description: string;
  type: 'job' | 'internship';
  authorId: string; // Reference to users/{uid}
  approved: boolean;
  createdAt: Timestamp | Date;
}
```

## ✅ Action Items

1. **Immediate**: Run cleanup queries to identify data issues
2. **Short-term**: Add field validation in code
3. **Medium-term**: Migrate existing data to clean format
4. **Long-term**: Add database validation rules in Firestore

## 🔗 Firebase Console Links

- **Users Collection**: https://console.firebase.google.com/project/first-fc9ce/firestore/databases/-default-/data/~2Fusers
- **Posts Collection**: https://console.firebase.google.com/project/first-fc9ce/firestore/databases/-default-/data/~2Fposts

