# 🚀 Quick Setup Guide

## Prerequisites
- Node.js (v16 or higher) - [Download here](https://nodejs.org/)
- npm (comes with Node.js)

## Installation Steps

### 1. Navigate to Project Directory
```bash
cd user-dashboard
```

### 2. Install Dependencies
```bash
npm install
```

This will install:
- React 18.3.1
- Material-UI v5
- Vite
- All required dependencies

### 3. Start Development Server
```bash
npm run dev
```

### 4. Open in Browser
- The app will automatically open at: **http://localhost:5173**
- If not, manually navigate to this URL in your browser

## Available Scripts

### Development
```bash
npm run dev
```
Starts the development server with hot reload

### Production Build
```bash
npm run build
```
Creates an optimized production build in the `dist` folder

### Preview Production Build
```bash
npm run preview
```
Preview the production build locally

## Features to Test

1. **API Integration**
   - Wait for users to load (should see 10 user cards)
   - Check loading spinner appears initially

2. **Search Functionality**
   - Type a name in the search bar (e.g., "Leanne")
   - Results should filter in real-time
   - Click the X button to clear search

3. **Responsive Design**
   - Resize browser window
   - Check mobile view (< 600px)
   - Check tablet view (600px - 960px)
   - Check desktop view (> 960px)

4. **UI/UX Elements**
   - Hover over user cards (should lift up)
   - Hover over buttons (should have glow effect)
   - Check navbar with logo and icons
   - Scroll to see footer with social links

## Customization

### Update Your Information

**Footer (src/components/Footer.jsx)**
- Line 73: Change "Your Name" to your actual name
- Line 107-109: Update GitHub URL
- Line 121-123: Update LinkedIn URL
- Line 135-137: Update Email

### Change Theme Colors

**Theme (src/theme.js)**
- Modify the `palette` object to change colors
- Update gradient values for different effects

## Troubleshooting

### Port Already in Use
If port 5173 is busy, Vite will use the next available port (5174, 5175, etc.)

### Dependencies Not Installing
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### API Not Loading
- Check internet connection
- Verify API is accessible: https://jsonplaceholder.typicode.com/users
- Check browser console (F12) for errors

### Build Errors
```bash
# Clear Vite cache
rm -rf node_modules/.vite
npm run dev
```

## Project Structure Overview

```
src/
├── components/          # Reusable React components
│   ├── Navbar.jsx      # Top navigation
│   ├── SearchBar.jsx   # Search input
│   ├── UserCard.jsx    # User card display
│   ├── UserList.jsx    # Grid of user cards
│   └── Footer.jsx      # Footer with links
├── App.jsx             # Main app with API logic
├── main.jsx            # Entry point
├── theme.js            # MUI theme config
└── index.css           # Global styles
```

## Tech Stack

- **React 18.3.1** - UI library
- **Material-UI v5** - Component library
- **Vite 5.4.2** - Build tool
- **Emotion** - CSS-in-JS
- **JSONPlaceholder API** - Mock data

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- First load: ~1-2 seconds
- Search: Real-time (instant)
- Animations: 60 FPS
- Bundle size: Optimized with Vite

## Need Help?

Check the main README.md for detailed documentation.

---

**Happy Coding! 🎉**

