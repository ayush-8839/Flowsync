# FlowSync

FlowSync is a full-stack project and task management app for organizing team work. It includes a Next.js frontend, an Express API, MongoDB persistence, and Socket.IO events.

> **Portfolio repository:** maintained by [Ayush Sharma](https://github.com/ayush-8839). This is a continuation of the original [FlowSync project by Saumya Agrahari](https://github.com/saumya3005/flowsync); original attribution and the MIT license are retained.

## Features

- JWT-based account signup and login
- Project creation and management
- Tasks with status, priority, due date, labels, and assignees
- Task comments and notifications
- Team member directory and invitations
- Socket.IO events for project, task, and notification updates
- Meeting rooms with signaling events
- Profile, avatar, password, notification, and theme settings

Email and SMS delivery are not configured by default. Meeting signaling is present, but production WebRTC behavior still needs testing with real users and network conditions.

## Tech Stack

- **Frontend:** Next.js 16, React 19, Tailwind CSS 4
- **Backend:** Node.js, Express 5, Mongoose, Socket.IO
- **Database:** MongoDB
- **Authentication:** JWT and bcrypt

## Run Locally

### Requirements

- Node.js 22.x
- npm
- A MongoDB connection string (MongoDB Atlas works)

### Install

```powershell
git clone https://github.com/ayush-8839/Flowsync.git
Set-Location Flowsync
npm ci
Set-Location server
npm ci
Set-Location ..
Copy-Item server\.env.example server\.env
Copy-Item .env.example .env
```

Set `MONGO_URI` in `server/.env` to your own MongoDB connection string and replace `JWT_SECRET` with a unique random value. For Atlas, allow access from your development machine in **Network Access**. Never commit `.env` files or share database credentials.

### Start the API

In one terminal:

```powershell
Set-Location server
npm run dev
```

The API listens on `http://localhost:5001`; check `http://localhost:5001/api/health`.

### Start the frontend

In a second terminal from the repository root:

```powershell
npm run dev
```

Open `http://localhost:3000`.

## Deployment

The suggested free-tier setup is **Vercel (frontend) + Render (API) + MongoDB Atlas (database)**. Free-tier limits and availability can change.

### API on Render

1. Import this repository into Render as a Blueprint using the included `render.yaml`.
2. Provide `MONGO_URI` for your Atlas database.
3. Set `CLIENT_URL` to the exact Vercel frontend origin, such as `https://your-app.vercel.app`.
4. Render generates `JWT_SECRET` and supplies `PORT`.
5. After deploy, verify `https://<render-service>.onrender.com/api/health`.

The Blueprint uses `server` as its root directory, `npm ci` to install dependencies, and `npm start` to run the API.

### Frontend on Vercel

1. Import the same repository into Vercel with the repository root as the project root.
2. Set `NEXT_PUBLIC_API_URL` to `https://<render-service>.onrender.com/api`.
3. Set `NEXT_PUBLIC_SOCKET_URL` to `https://<render-service>.onrender.com`.
4. Deploy or redeploy after setting the environment variables.

If you use Vercel preview deployments, add each required preview origin to Render's `CLIENT_URL`, separated by commas. Render free services may sleep while idle, so the first request can take longer. For Atlas, prefer allowing the backend's outbound IPs rather than opening database access to every IP.

## Environment Variables

| Variable | Where | Purpose |
|---|---|---|
| `MONGO_URI` | API | MongoDB connection string |
| `JWT_SECRET` | API | Secret used to sign auth tokens |
| `CLIENT_URL` | API | Allowed frontend origin(s), comma-separated |
| `PORT` | API | HTTP port; Render provides this in production |
| `NODE_ENV` | API | `development` locally, `production` when deployed |
| `NEXT_PUBLIC_API_URL` | Frontend | API base URL, including `/api` |
| `NEXT_PUBLIC_SOCKET_URL` | Frontend | Socket.IO server origin |

Use the provided `.env.example` files as templates. Do not put real credentials in source control or in public issue reports.

## API Health

```http
GET /api/health
```

## Known Limitations

- Email/SMS providers and real email delivery need to be configured and implemented.
- The repository does not yet include an automated test suite.
- The meeting feature's signaling flow needs end-to-end testing before production use.

## License and Attribution

This project is distributed under the MIT License. See [LICENSE](./LICENSE). The original project is credited above; retain this attribution when redistributing or presenting the work.
