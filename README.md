# Diwas Portfolio

A clean, minimal portfolio website with visitor counter and Railway deployment ready.

## Features

- 🎨 Animated GIF background
- 📊 Visitor counter (fake total + live online users)
- 🔗 All social links and contact information
- 📱 Fully responsive design
- 🚀 Ready for Railway deployment

## Quick Start

### Local Development

```bash
npm install
npm start
```

Visit `http://localhost:3000`

### Deploy to Railway

1. Push to GitHub
2. Go to [railway.app](https://railway.app)
3. Click "New Project" → "Deploy from GitHub repo"
4. Select this repository
5. Railway will auto-deploy
6. Add custom domain in Settings → Domains

## File Structure

```
.
├── package.json          # Dependencies
├── server.js             # Express server
├── Dockerfile            # Docker config
├── .gitignore
├── README.md
└── public/
    └── index.html        # Main portfolio page
```

## Customization

Edit `public/index.html` to change:
- Profile information
- Links and URLs
- Colors and styling
- Visitor counter initial value

## License

MIT
