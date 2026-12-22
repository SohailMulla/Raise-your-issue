<div align="center">
  <img src="assets/Raise-your-issue-banner.png" alt="Raise Your Issue" width="100%" />
</div>

# Raise Your Issue

A campus complaint board. A student posts a problem with a photo, tags the faculty member responsible, and everyone can see it being discussed until it is fixed.

![Sign in to Raise Your Issue](assets/Raise-your-issue-shot.png)

## What it does

- **Post with evidence.** A complaint carries a title, description, category and an image, uploaded to Cloudinary.
- **Tag the right faculty.** The post names the department or person who can act on it, so it does not sit in a void.
- **Discuss in the open.** Other students comment on the post, which keeps the status visible instead of buried in a mailbox.
- **Accounts.** Sign up, log in, stay logged in with a JWT in an httpOnly cookie, edit your profile and avatar.

## Stack

`React 18` + `Vite` · `Tailwind CSS` · `React Router` · `TanStack Query` · `Node.js` + `Express` · `MongoDB` + `Mongoose` · `JWT` + `bcrypt` · `Cloudinary`

## Run it

The repo is a single Node app that serves the built React frontend.

```bash
npm install
npm install --prefix frontend
```

Create `.env` in the repo root:

```
MONGO_URI=your mongodb connection string
PORT=5000
JWT_SECRET=any long random string
NODE_ENV=development
CLOUDINARY_CLOUD_NAME=your cloud name
CLOUDINARY_API_KEY=your key
CLOUDINARY_API_SECRET=your secret
```

Then:

```bash
npm run dev      # backend on http://localhost:5000
```

For the frontend on its own, with hot reload:

```bash
cd frontend && npm run dev    # http://localhost:5173
```

Production build:

```bash
npm run build    # installs, builds the frontend
npm start
```

## Where things live

| Path | What |
| --- | --- |
| `backend/server.js` | Express app, routes, static frontend |
| `backend/controllers/` | Auth, posts, comments, users |
| `backend/models/` | Mongoose schemas |
| `backend/middleware/` | JWT check, Cloudinary upload |
| `frontend/src/pages/` | Screens, including login and signup |
| `frontend/src/components/` | Post cards, comment thread, layout |

## Note on the demo

The Render deployment is no longer up, so the code and the local run above are the demo.
