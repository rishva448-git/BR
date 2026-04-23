# BulkReach — WhatsApp Bulk Sender
**by Techveons Creations**

## 🔧 One-time Setup (5 mins)

### 1. Create free JSONbin account
1. Go to [jsonbin.io](https://jsonbin.io) → Sign up free
2. Click **+ Create Bin** → paste `{}` → Create
3. Copy the **Bin ID** from the URL
4. Go to **API Keys** → copy your **Master Key**

### 2. Add keys to index.html
Find these lines in the `<script>` section:
```js
const JSONBIN_KEY = '$2b$10$REPLACE_WITH_YOUR_JSONBIN_API_KEY';
const JSONBIN_BIN = 'REPLACE_WITH_YOUR_BIN_ID';
```
Replace with your real values.

### 3. Deploy on Vercel
- Push all files to GitHub repo
- Go to vercel.com → New Project → Import repo → Deploy ✅

## 🔐 Admin Login
- Email: `rishva448@gmail.com`
- Password: `Rishva@2010`

## Features
- Cross-device login (any device, any browser)
- Admin gets notified on every new registration
- Per-user message templates
- Full session history
- Admin dashboard with all users & activity
