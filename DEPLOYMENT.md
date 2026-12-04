# Free deployment checklist

## MongoDB Atlas
1. Create a free cluster.
2. Create a database user and allow your deployment IP access (for learning projects, `0.0.0.0/0` is convenient but broad; use tighter access where possible).
3. Copy the connection string and replace username/password.
4. Put it in Render as `MONGODB_URI`.

## Render (backend)
1. Push this repository to GitHub.
2. Create a new Web Service on Render, select the repository.
3. Root Directory: `server`
4. Build Command: `npm install`
5. Start Command: `npm start`
6. Add environment variables from `server/.env.example`.
7. Set `CLIENT_URL` to your Vercel frontend URL.
8. Deploy and test `/api/health`.

## Vercel (frontend)
1. Import the same GitHub repository.
2. Root Directory: `client`
3. Framework: Vite
4. Build Command: `npm run build`
5. Output Directory: `dist`
6. Add `VITE_API_URL=https://YOUR-RENDER-SERVICE.onrender.com/api`.
7. Deploy.

For React Router refresh support, create `client/vercel.json` (already included):
```json
{"rewrites":[{"source":"/(.*)","destination":"/"}]}
```
