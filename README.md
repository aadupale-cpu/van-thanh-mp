# 40 Vạn Thành · 360° Isometric Masterplan Studio

Interactive 360° draggable 3D isometric site planner and 9-stop narrated Presenter View for **40 Vạn Thành (KDL Vạn Hoa Đà Lạt)**, built with **Vite + React + Three.js + Tailwind CSS**.

## Local Development

```bash
npm install
npm run dev
```

## Production Build

```bash
npm run build
npm run preview
```

## Push to GitHub & Enable GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit: 40 Van Thanh 360 Isometric Masterplan Studio"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

In your GitHub repository, open **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**. The included `.github/workflows/deploy.yml` will build and publish `dist/` automatically on every push to `main`.
