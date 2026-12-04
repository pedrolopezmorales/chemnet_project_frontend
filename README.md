# ChemNet Frontend

Next.js frontend for the ChemNet Django API.

## Deploy to Vercel

Import this repository into Vercel and use the repository root as the project root. Vercel detects Next.js automatically. The build command is `npm run build`; the install command is `npm ci`.

Set this environment variable for Production, Preview, and Development as needed:

```text
NEXT_PUBLIC_API_BASE_URL=https://<pythonanywhere-domain>/api
```

For example, the current default API is `https://dabrahamsson.pythonanywhere.com/api`. Set the variable explicitly if your PythonAnywhere domain differs. The API domain must also allow the deployed Vercel origin in Django's `CORS_ALLOWED_ORIGINS` setting.

For local development, create `.env.local` with:

```text
NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8000/api
```

Run locally with `npm run dev`. Validate a production build with `npm run build`.
