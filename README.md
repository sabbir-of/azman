# Azman Sabbir - Portfolio Website

A modern, professional portfolio website for an SQA Engineer / Automation QA Specialist.

Content is kept in sync with `assets/Resume/Azman-Sabbir-Resume.pdf` — when the resume changes, update the About, Resume, Portfolio, and References sections in `index.html` to match.

## Features

- Clean, modern light theme design
- Orange/purple accent colors (tech-focused)
- Fully responsive (mobile, tablet, desktop)
- Smooth animations using AOS library
- Interactive elements (navigation, sliders, accordions)
- SEO optimized
- Fast loading

## Sections

1. **Home** - Hero section with intro and tech stack
2. **About** - Professional summary and approach
3. **Resume** - Experience, education, and skills
4. **Portfolio** - Project showcase with filtering
5. **Services** - Service offerings
6. **Testimonials** - Client feedback carousel
7. **Blog** - Latest articles
8. **FAQ** - Common questions
9. **References** - Professional references
10. **Contact** - Contact form and details

## Project Structure

```
azman-portfolio/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styles
├── js/
│   └── script.js       # JavaScript functionality
├── assets/
│   ├── images/         # Portfolio images
│   ├── icons/          # SVG icons
│   └── Resume/         # Downloadable resume PDF
└── README.md           # This file
```

## Setup Instructions

### 1. Replace Placeholder Images

Replace the SVG placeholder images in `assets/images/` with your actual images:

- `profile.jpg` - Your profile photo (recommended: 400x400px)
- `about.jpg` - About section image (recommended: 500x400px)
- `project1.jpg` to `project4.jpg` - Project screenshots (recommended: 600x400px)
  (projects 5 and 6 currently reuse `project1.jpg` and `project2.jpg`)
- `blog1.jpg` to `blog4.jpg` - Blog featured images (recommended: 600x400px)
- `client1.jpg` to `client3.jpg` - Currently unused; testimonials render initials avatars instead

### Testimonials

Each testimonial card carries a real name and company but a `[Quote pending]` placeholder.
Replace the placeholder text in `index.html` with the words each person actually said, and
drop the `placeholder-quote` class from that `<p>`. Do not publish invented quotes against
a named person.

### 2. Add Your Resume

The downloadable resume lives at `assets/Resume/Azman-Sabbir-Resume.pdf`.
Replace that file to update the Download Resume buttons in the hero and resume sections.

### 3. Contact Form

The contact form is wired to [EmailJS](https://emailjs.com). The public key is initialised
inline in `index.html`; the service and template IDs are passed to `emailjs.send()` in
`js/script.js`. To point the form at a different account, update both places.

### 4. Customize Content

Edit `index.html` to update:
- Personal information
- Work experience
- Education details
- Project descriptions
- Testimonials
- Blog posts
- FAQ answers

### 5. Update Social Links

In `index.html`, update the social media links:
- LinkedIn URL
- GitHub URL (add your actual GitHub profile)
- Email address

## Deployment

### GitHub Pages

1. Create a new repository on GitHub
2. Push this project to the repository
3. Go to Settings > Pages
4. Select "Deploy from a branch"
5. Choose `main` branch and `/ (root)` folder
6. Your site will be live at `https://yourusername.github.io/repo-name`

### Netlify

1. Sign up at [netlify.com](https://netlify.com)
2. Drag and drop the project folder
3. Or connect your GitHub repository for auto-deploy

### Vercel

1. Sign up at [vercel.com](https://vercel.com)
2. Import your GitHub repository
3. Deploy with default settings

## Customization

### Colors

Edit CSS variables in `css/styles.css`:

```css
:root {
    --primary-color: #e87532;      /* Main accent color */
    --secondary-color: #7a00df;    /* Secondary accent */
    --bg-primary: #ffffff;         /* Page background */
    --bg-secondary: #f9f9f9;       /* Alternate section background */
    --text-primary: #0f2943;       /* Main text color */
}
```

### Fonts

The website uses:
- **Inter** - Main font for body text
- **Fira Code** - Monospace font for code elements

To change fonts, update the Google Fonts link in `index.html` and the CSS variables.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## Credits

- [Font Awesome](https://fontawesome.com) - Icons
- [AOS](https://michalsnik.github.io/aos/) - Scroll animations
- [Google Fonts](https://fonts.google.com) - Typography

## License

This project is open source and available for personal use.

---

Built with care for **Azman Sabbir** - SQA Engineer & Automation QA Specialist
