# Om Kedare - React Portfolio

This is my final project for the Advanced React course on Coursera. It's a personal portfolio website built with React and Chakra UI.

## Features

✅ **Header Component** - Fixed navigation with social media links and smooth scroll navigation
- External links to GitHub, LinkedIn, Email, Medium, and Stack Overflow
- Internal navigation links to Projects and Contact sections
- Show/hide animation based on scroll direction (bonus feature)

✅ **Landing Section** - Introduction with avatar and bio
- Avatar image from https://i.pravatar.cc/150?img=7
- Greeting message and professional title
- Dark themed background

✅ **Projects Section** - Featured projects in 2x2 grid layout
- React Space
- React Infinite Scroll
- Photo Gallery
- Event Planner
- Each card displays project image, title, description, and "See more" link

✅ **Contact Form** - Fully functional contact form with validation
- Name field (required)
- Email field (required, validated)
- Type of enquiry dropdown
- Message textarea (required, minimum 25 characters)
- Form validation using Formik and Yup
- Success/Error alert messages
- Loading state during submission
- Form reset on successful submission

## Technologies Used

- **React 18** - JavaScript library for building user interfaces
- **Chakra UI** - Component library for React
- **Formik** - Form library for React
- **Yup** - JavaScript schema validation
- **Font Awesome** - Icons for social media links

## Project Structure

```
portfolio/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Alert.js
│   │   ├── Card.js
│   │   ├── ContactMeSection.js
│   │   ├── Footer.js
│   │   ├── FullScreenSection.js
│   │   ├── Header.js
│   │   ├── LandingSection.js
│   │   └── ProjectsSection.js
│   ├── context/
│   │   └── alertContext.js
│   ├── hooks/
│   │   └── useSubmit.js
│   ├── images/
│   │   ├── photo1.jpg
│   │   ├── photo2.jpg
│   │   ├── photo3.jpg
│   │   └── photo4.jpg
│   ├── App.js
│   ├── index.js
│   └── index.css
└── package.json
```

## Installation & Setup

1. **Install Node.js** (version 14 or higher)
   Download from https://nodejs.org/

2. **Navigate to the project directory**
   ```bash
   cd portfolio
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Open your browser**
   The app will automatically open at http://localhost:3000

## Features Implementation Details

### Header Component
- Fixed position header that stays at the top
- Smooth scroll navigation to sections
- Show/hide animation based on scroll direction (translateY transformation)
- Social media icons with external links

### Landing Section
- Full-screen section with centered content
- Avatar component from Chakra UI
- Responsive typography

### Projects Section
- Grid layout (2 columns)
- Card component for each project
- Displays image, title, description, and call-to-action

### Contact Form
- Built with Formik for form state management
- Yup validation schema:
  - firstName: Required
  - email: Required and must be valid email
  - comment: Required, minimum 25 characters
- Custom hook (useSubmit) for handling form submission
- Alert context for displaying success/error messages
- Mock API call with 50% success rate (for demonstration)
- Form reset on successful submission

### Bonus Feature
- Header show/hide animation based on scroll direction
- Smooth transition using CSS transforms

## Course Requirements Met

✅ Header with external social media links
✅ Header with internal navigation links with smooth scrolling
✅ Landing section with avatar, name, and bio
✅ Projects section with 2x2 grid of cards
✅ Contact form with proper validation
✅ Form submission with loading state
✅ Success/Error alerts
✅ Header scroll animation (bonus)

## My Information

- **Name:** Om Kedare
- **Title:** 2nd year BTech CSE student specialised in React
- **GitHub:** https://github.com/theomkedare
- **LinkedIn:** https://www.linkedin.com/in/omkedare/
- **Email:** omkedare65@gmail.com
- **Medium:** https://medium.com/@OgList
- **Stack Overflow:** https://stackoverflow.com/users/32344772/om-kedare

## Build for Production

To create a production build:

```bash
npm run build
```

This creates an optimized build in the `build/` directory.

## License

This project is created for educational purposes as part of the Advanced React course on Coursera.

---

**Created by Om Kedare • © 2026**
