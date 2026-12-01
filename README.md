# TICKOS: thesis-aligned source

## 1. Install
```bash
npm install firebase react-router-dom react-hot-toast
cp .env.example .env      # fill in Firebase + Gemini keys
```
Copy `src/` over your project's `src/` (keep your `main.jsx`, `index.css`, Tailwind config).
`App.jsx` already contains `TickosProvider` and `<Toaster/>`, so remove duplicates from `main.jsx`.
Your own `Navbar.jsx` was not uploaded: mine is a plain replacement. Merge styling as you like,
but keep the role names `student` / `owner` / `admin`.

## 2. Firebase setup
1. Create a project, enable **Authentication > Email/Password** and **Firestore**. No Storage module is used.
2. Paste `firestore.rules` into the console (or `firebase deploy --only firestore:rules`).
3. **Admin account:** register normally, then in Firestore open `users/{uid}` and change `role` to `admin`.
4. Log in as an owner and click **Add demo data** (Owner Dashboard) to create 3 sample kos. Remove `utils/seed.js` and that button later.

## 3. Firestore collections (class diagram mapping)
| Collection | Notes |
|---|---|
| `users/{uid}` | name, email, whatsapp, role, gender (students only), status |
| `kos/{id}` | facilities[] (Facility), `thumbnail` (base64 ~400px), imageCount, roomsAvailable, policy, gender |
| `kosImages/{id}` | KosImage: kosId, ownerId, `data` (base64 ~1024px WebP, <=150KB), order |
| `bookings/{id}` | status + `history[]` (History) |
| `chatSessions/{uid}` | messages[] (ChatMessage) + memory (ChatMemory) |

## 4. Booking lifecycle
`PENDING -> APPROVED -> ACTIVE -> COMPLETED`, `PENDING -> REJECTED`, `PENDING/APPROVED -> CANCELLED`.
Stock is -1 on create and +1 on REJECTED / CANCELLED / COMPLETED, done in Firestore transactions.
Payment is a single "Simulate Payment (Lunas)" button.

## 5. Gemini
`src/services/gemini.js` calls `gemini-2.5-flash` with RAG (gender-filtered kos from Firestore) and function calling
(`search_kos`, `compare_kos`, `book_room`). **The key in `.env` is visible in the browser bundle**: acceptable for a demo only.
For Sprint 5, move `askTickos` into a Cloud Function / small backend and call that endpoint from `Chat.jsx`.

## 6. Images without Firebase Storage
Photos are compressed in the browser (`utils/image.js`) and stored as base64 in Firestore.
Catalog cards read only the small `kos.thumbnail`; the detail page loads full photos from `kosImages` with a one-time read (`utils/useKosImages.js`).
Limit: 6 photos per kos. Demo data from `seed.js` still uses remote URLs in `kos.images` (kept as a fallback).

## 7. Known prototype limits
- Firestore rules let students update `kos.roomsAvailable` so client transactions work; use a Cloud Function in production.
- Chat cards/tables are not persisted (only text), so they disappear after reload.
- Rating is a stored number (no review system, per thesis scope).
"# TICKOS" 
