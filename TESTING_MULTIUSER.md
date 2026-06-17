# Multi-User Fix - Testing Instructions

## Step 1: Clear Old Data

To ensure the app works with the new multi-user system, you need to clear the old single-user data from localStorage:

1. Open the app at http://localhost:5175
2. Open Developer Tools (F12 or Ctrl+Shift+I)
3. Go to "Application" tab → "Local Storage" → select your app URL
4. Delete the following old keys:
   - `registeredUser` ❌ (OLD - no longer used)
   - Keep: `loggedInUser`, `allUsers`, `depositRequests`, `withdrawalRequests`, `supportReports`, `selectedPlan`

**Or run this in the browser console:**
```javascript
localStorage.removeItem('registeredUser');
location.reload();
```

## Step 2: Test Multi-User Registration

### Register User 1:
- Go to Register page
- Email: `john@test.com`
- Password: `password123`
- Name: `John Doe`
- Click Register → Should see Dashboard

### Register User 2:
- Logout (go to Dashboard, click Logout in sidebar)
- Go to Register page
- Email: `jane@test.com`
- Password: `password456`
- Name: `Jane Smith`
- Click Register → Should see Dashboard

## Step 3: Test Multi-User Login

### Login as User 1:
- Logout if needed
- Go to Login page
- Email: `john@test.com`
- Password: `password123`
- Should login successfully ✅

### Login as User 2:
- Go to Dashboard sidebar, click Logout
- Go to Login page
- Email: `jane@test.com`
- Password: `password456`
- Should login successfully ✅

### Login as User 1 Again:
- Logout
- Login with `john@test.com` / `password123`
- Should still have their data ✅

## Step 4: Test Balance Updates

### As Admin:
- Login as admin: `silvah@gmail.com` / `Silvah@2026`
- Click "Admin Panel" in sidebar
- Select "John Doe" from dropdown
- Add $100 balance
- Click "Update Balance"
- See balance updated in the table

### As User 1:
- Logout from Admin
- Login as John: `john@test.com` / `password123`
- Go to Dashboard
- Balance should show $100 ✅

### As Admin Again:
- Login as admin again
- Select "Jane Smith" from dropdown
- Add $200 balance
- Update

### As User 2:
- Logout from Admin
- Login as Jane: `jane@test.com` / `password456`
- Go to Dashboard
- Balance should show $200 ✅

## Step 5: Test Plan Selection

### User 1 Selects Plan:
- Login as John
- Go to Plans page
- Select "Gold" plan
- Check Dashboard - should show "Gold" plan ✅

### Admin Should See It:
- Login as Admin
- Select John from dropdown
- Should see his plan as "Gold" ✅

## Expected Results

✅ Multiple users can register
✅ Each user keeps their own data
✅ Login shows correct user data
✅ Balance updates persist
✅ Plan selections persist
✅ Admin can manage multiple users
✅ No data overwrites between users

## Troubleshooting

If data still isn't persisting:
1. Check browser console (F12) for errors
2. Verify localStorage has `allUsers` array with multiple users
3. Clear ALL localStorage and start fresh
4. Check that backend is running on http://localhost:5000

To fully reset:
```javascript
localStorage.clear();
location.reload();
```
