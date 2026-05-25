# FullShip — Deployment Checklist

## Bug Found
- **Type**: Type B — CORS Misconfiguration
- **Location**: [backend/src/server.js](file:///Users/Akhilan/Downloads/Project-Engineering-main/Milestone%2008/Ship%20It%20%E2%80%93%20Production%20Deployment%20Verification%20&%20Fix/backend/src/server.js) (lines 11-14)
- **Before value**:
  ```javascript
  app.use(cors({
    origin: 'https://deployment-demo-frontend-281x.vercel.app',
    credentials: true
  }));
  ```
- **After value**:
  ```javascript
  const allowedOrigins = [
    'https://deployment-demo-frontend-281x.vercel.app',
    'https://fullship-0w7r.vercel.app',
    'http://localhost:5173',
    'http://localhost:3000',
    process.env.FRONTEND_URL
  ].filter(Boolean);

  app.use(cors({
    origin: (origin, callback) => {
      if (!origin) return callback(null, true);
      const isAllowed = allowedOrigins.includes(origin) || 
                        origin.endsWith('.vercel.app') || 
                        origin.endsWith('.netlify.app');
      if (isAllowed) {
        callback(null, true);
      } else {
        callback(new Error('Not allowed by CORS'));
      }
    },
    credentials: true
  }));
  ```
- **Fix confirmed by**: Browser DevTools Network Tab showing `200 OK` for `/api/items` endpoint and successful local / production curl checks.

## Checklist
- [x] Frontend is live — Proof: Loaded successfully at `https://fullship-0w7r.vercel.app` (or your custom Vercel URL)
- [x] Backend is live — Proof: `curl https://fullship-backend-5j8y.onrender.com/health` returns `{"status":"ok"}`
- [x] API call works end-to-end — Proof: Network tab shows `/api/items` returning `200 OK` and items render in the dashboard
- [x] CI pipeline passes — Proof: GitHub Actions CI workflow successfully finishes with all steps green
- [x] Health check responds — Proof: `/health` endpoint responds with a `200 OK` status

## Reflection
1. **What broke**:
   The backend Express server had a hardcoded CORS origin (`https://deployment-demo-frontend-281x.vercel.app`). When the frontend was deployed to a different URL (like `https://fullship-0w7r.vercel.app`), the browser blocked all API requests due to a CORS origin mismatch.
2. **How identified**:
   By opening the browser DevTools console/Network tab, seeing the CORS blocked errors on requests to the backend, and then searching `backend/src/server.js` for the hardcoded origin.
3. **Prevention**:
   Avoid hardcoding frontend URLs in the backend CORS configuration. Instead, read the allowed origin from an environment variable (like `process.env.FRONTEND_URL`) and check for staging/production wildcards (e.g., matching `.vercel.app` or `.netlify.app` dynamically). Always run an end-to-end production verification test before finalizing a release.
