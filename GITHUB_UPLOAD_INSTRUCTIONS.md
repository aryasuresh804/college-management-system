# Upload to GitHub

Create an empty repository named `collage-management-system` on GitHub (do not add a README or .gitignore during creation). Then extract this archive and run:

```bash
git init
git branch -M main
git add .
git commit -m "Initial commit: College Management System"
git remote add origin https://github.com/aryasuresh804/collage-management-system.git
git push -u origin main
```

Before running the app, copy `.env.example` to `.env` and generate your own `DJANGO_SECRET_KEY`. Review production settings before deploying.

The upload excludes scripts with hardcoded demo credentials. Review other files before making the repository public.
