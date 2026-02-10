# Portfolio Setup Guide

This guide will help you set up and run the React portfolio project on your local machine.

## Prerequisites

Before you begin, make sure you have the following installed:

1. **Node.js** (version 14 or higher)
   - Download from: https://nodejs.org/
   - This includes npm (Node Package Manager)

2. **A Code Editor** (recommended)
   - VS Code: https://code.visualstudio.com/
   - Or any text editor of your choice

3. **Git** (optional, for version control)
   - Download from: https://git-scm.com/

## Step-by-Step Setup

### 1. Extract/Open the Project

If you have the portfolio folder:
- Extract it to a location on your computer
- Remember the path (e.g., `C:\Users\YourName\Documents\portfolio`)

### 2. Open Terminal/Command Prompt

**Windows:**
- Press `Win + R`
- Type `cmd` and press Enter
- Or use PowerShell or Git Bash

**Mac/Linux:**
- Open Terminal from Applications

### 3. Navigate to the Project Directory

```bash
cd path/to/portfolio
```

For example:
```bash
cd C:\Users\Om\Documents\portfolio
```

Or on Mac/Linux:
```bash
cd ~/Documents/portfolio
```

### 4. Install Dependencies

Run this command to install all required packages:

```bash
npm install
```

This will:
- Download all dependencies listed in package.json
- Create a `node_modules` folder
- Take a few minutes depending on your internet speed

### 5. Start the Development Server

Once installation is complete, run:

```bash
npm start
```

This will:
- Start the React development server
- Automatically open your browser to http://localhost:3000
- Enable hot-reloading (changes update automatically)

### 6. View Your Portfolio

Your portfolio should now be running! You should see:
- Header with social media icons and navigation
- Landing section with your avatar and bio
- Projects section with 4 project cards
- Contact form

## Testing the Contact Form

The contact form includes validation:
- **Name**: Required field
- **Email**: Required and must be valid email format
- **Message**: Required, minimum 25 characters

The form submission is simulated and has a 50% success rate for demonstration purposes. When successful, you'll see a green success message. On failure, you'll see a red error message.

## Common Issues & Solutions

### Issue: "npm is not recognized"
**Solution:** Node.js is not installed or not in PATH
- Reinstall Node.js from https://nodejs.org/
- Make sure to check "Add to PATH" during installation
- Restart your terminal after installation

### Issue: "Port 3000 is already in use"
**Solution:** Another application is using port 3000
- Stop the other application
- Or specify a different port:
  ```bash
  PORT=3001 npm start
  ```

### Issue: Dependencies installation fails
**Solution:** Clear npm cache and retry
```bash
npm cache clean --force
npm install
```

### Issue: Page doesn't load or shows errors
**Solution:** 
- Check browser console (F12) for errors
- Make sure all files are in the correct locations
- Try deleting `node_modules` and running `npm install` again

## Project Structure Explained

```
portfolio/
├── public/              # Static files
│   └── index.html      # Main HTML file
│
├── src/                # Source code
│   ├── components/     # React components
│   │   ├── Header.js              # Navigation header
│   │   ├── LandingSection.js      # Hero section
│   │   ├── ProjectsSection.js     # Projects showcase
│   │   ├── ContactMeSection.js    # Contact form
│   │   ├── Card.js                # Project card component
│   │   ├── FullScreenSection.js   # Layout helper
│   │   ├── Alert.js               # Alert dialog
│   │   └── Footer.js              # Page footer
│   │
│   ├── context/        # React context
│   │   └── alertContext.js        # Alert state management
│   │
│   ├── hooks/          # Custom hooks
│   │   └── useSubmit.js           # Form submission hook
│   │
│   ├── images/         # Project images
│   │   ├── photo1.jpg
│   │   ├── photo2.jpg
│   │   ├── photo3.jpg
│   │   └── photo4.jpg
│   │
│   ├── App.js          # Main App component
│   ├── index.js        # Entry point
│   └── index.css       # Global styles
│
├── package.json        # Dependencies and scripts
├── README.md          # Project documentation
└── .gitignore         # Git ignore rules
```

## Available Scripts

In the project directory, you can run:

### `npm start`
Runs the app in development mode.
Open http://localhost:3000 to view it in the browser.
The page will reload if you make edits.

### `npm run build`
Builds the app for production to the `build` folder.
It correctly bundles React in production mode and optimizes the build for the best performance.

### `npm test`
Launches the test runner in interactive watch mode.

## Customization Guide

### Changing Personal Information

Edit `src/components/LandingSection.js`:
```javascript
const greeting = "Hello, I am Your Name!";
const bio1 = "Your Title";
const bio2 = "Your Specialization";
```

### Updating Social Links

Edit `src/components/Header.js`:
```javascript
const socials = [
  { icon: faEnvelope, url: "mailto:your-email@example.com" },
  { icon: faGithub, url: "https://github.com/yourusername" },
  // ... update other links
];
```

### Modifying Projects

Edit `src/components/ProjectsSection.js`:
```javascript
const projects = [
  {
    title: "Your Project Title",
    description: "Your project description",
    getImageSrc: () => require("../images/your-image.jpg"),
  },
  // ... add more projects
];
```

### Changing Colors

Colors are defined in each component using Chakra UI's color props:
- Header: `backgroundColor="#18181b"`
- Landing: `backgroundColor="#2A4365"`
- Projects: `backgroundColor="#14532d"`
- Contact: `backgroundColor="#512DA8"`

## Deployment

### Deploy to GitHub Pages

1. Install gh-pages:
```bash
npm install --save-dev gh-pages
```

2. Add to package.json:
```json
"homepage": "https://yourusername.github.io/portfolio",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```

3. Deploy:
```bash
npm run deploy
```

### Deploy to Vercel

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel
```

### Deploy to Netlify

1. Build the project:
```bash
npm run build
```

2. Drag and drop the `build` folder to Netlify

## Getting Help

If you encounter any issues:
1. Check the console for error messages (F12 in browser)
2. Review the course materials on Coursera
3. Search for the error message online
4. Ask in the course discussion forums

## Next Steps

1. ✅ Get the portfolio running locally
2. ✅ Test all features (navigation, form validation, etc.)
3. ✅ Customize with your own information
4. ✅ Replace project images with your actual projects
5. ✅ Deploy to a hosting service
6. ✅ Submit for peer review on Coursera

## Peer Review Checklist

Before submitting for peer review, verify:
- ✅ Header has external links to social media
- ✅ Header has internal links with smooth scrolling
- ✅ Landing section shows avatar, name, and bio
- ✅ Projects section displays 2x2 grid
- ✅ Each project card has image, title, description
- ✅ Contact form validates all fields
- ✅ Form shows error messages when invalid
- ✅ Form submission shows loading state
- ✅ Success/error alerts display correctly
- ✅ Header hides when scrolling down (bonus)

Good luck with your project! 🚀
