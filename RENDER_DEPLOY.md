# Deploying AV Share on Render

AV Share uses SQLite (`better-sqlite3`) and local image uploads. Because Render's default container filesystem is ephemeral, **you must attach a Render Persistent Disk** so your database and uploaded item images survive redeploys and restarts.

## Option A — Blueprint Deploy (Recommended)
1. Push the `av-share` project folder to a GitHub or GitLab repository.
2. Log in to [Render](https://dashboard.render.com/) and click **New → Blueprint**.
3. Connect your repository — Render will automatically detect `render.yaml`.
4. Set the required secret/prompted environment variables:
   - `BASE_URL`: your Render URL, e.g. `https://av-share.onrender.com`
   - `ADMIN_SEED_PASSWORD`: choose a strong password for the initial admin account
   - *(Optional)* `RAZORPAY_KEY_ID` & `RAZORPAY_KEY_SECRET`: enable live/test Razorpay payments (leave blank to stay in Sandbox simulation mode)
   - *(Optional)* `GOOGLE_SITE_VERIFICATION` & `BING_SITE_VERIFICATION`: webmaster verification codes
5. Click **Apply**. Render will:
   - Mount a 1 GB Persistent Disk at `/var/data`
   - Set `DB_PATH=/var/data/avshare.db` and `UPLOAD_DIR=/var/data/uploads`
   - Run `npm install` and start via `npm start`
   - Monitor health using `GET /api/health`

## Option B — Manual Web Service Setup
1. Create a new **Web Service** on Render connected to your repo.
2. Configure:
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Health Check Path:** `/api/health`
3. Add a **Disk** under the service settings:
   - **Mount Path:** `/var/data`
   - **Size:** 1 GB (upgrade as uploads grow)
4. Add environment variables from `.env.example`:
   - `NODE_ENV=production`
   - `PORT=10000`
   - `SESSION_SECRET=<generate strong 64-char random string>`
   - `DB_PATH=/var/data/avshare.db`
   - `UPLOAD_DIR=/var/data/uploads`
   - `BASE_URL=https://your-service.onrender.com`
   - `ADMIN_SEED_EMAIL=admin@gmail.com`
   - `ADMIN_SEED_PASSWORD=<strong-password>`
   - `SEED_DEMO_DATA=true` *(set to `false` if you want an empty catalog)*

## Post-Deployment Checklist
1. Visit `https://your-service.onrender.com/api/health` — verify `"status": "ok"`.
2. Log in at `/admin/login` and **immediately change the default admin password**.
3. Verify `/sitemap.xml` and `/robots.txt` load cleanly with your production `BASE_URL`.
4. Submit your sitemap in **Google Search Console** and **Bing Webmaster Tools**.
5. For high-scale media storage later, swap `multer.diskStorage` in `src/middleware/upload.js` to Cloudinary or AWS S3.
6. Note: Render's **Starter** plan is required for persistent disks (free tier does not support persistent disks).
