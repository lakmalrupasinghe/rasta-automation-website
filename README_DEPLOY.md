# RASTA Automation Vercel Deploy Package

This package is ready for a simple static Vercel deployment.

Files:
- `index.html` — main website page
- `vercel.json` — optional Vercel static configuration

## Deploy with Vercel Dashboard
1. Create a GitHub repository such as `rasta-automation-website`.
2. Upload `index.html` and `vercel.json` to the repository root.
3. In Vercel, choose **Add New → Project**.
4. Import the GitHub repository.
5. For a plain HTML site, keep framework as **Other** or no framework.
6. Leave Build Command empty.
7. Leave Output Directory empty or `.` if Vercel asks.
8. Click **Deploy**.

## Deploy with Vercel CLI
```bash
npm i -g vercel
cd rasta-vercel-site
vercel --prod
```

## Connect Hostinger domain
In Vercel project settings, add:
- `rastaautomation.com.au`
- `www.rastaautomation.com.au`

Then add the DNS records shown by Vercel inside Hostinger DNS / Nameservers.
