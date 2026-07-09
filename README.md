# 🎨 Pastel Web Developer Portfolio

A beautiful, modern portfolio website with pastel colors and smooth animations. Perfect for showcasing your web development projects and skills!

## Features

✨ **Beautiful Pastel Color Scheme**
- Soft pink, blue, purple, and green pastel gradients
- Cohesive color palette throughout the site

📱 **Fully Responsive Design**
- Works perfectly on desktop, tablet, and mobile devices
- Mobile-first approach

⚡ **Smooth Interactions**
- Scroll animations and hover effects
- Smooth navigation between sections
- Interactive contact form
- Social media buttons with hover effects

🎯 **Complete Sections**
- Hero section with profile picture and call-to-action
- About section with experience statistics
- Projects showcase with 6 web development projects
- Skills section with web development technologies
- Contact section with form and social links
- Responsive navigation bar

## Color Palette

The portfolio uses a beautiful pastel color scheme:

- **Primary Pink**: `#FFB3D9`
- **Secondary Blue**: `#B3E5FC`
- **Tertiary Purple**: `#E0BBE4`
- **Accent Green**: `#C1FFD7`
- **Light Background**: `#FFF5F7`

## Files Included

- `index.html` - Main HTML file with the portfolio structure
- `styles.css` - Complete CSS styling with pastel colors and responsive design
- `script.js` - JavaScript for interactivity and animations
- `💗ᜊ(꒪ˊ꒳ˋ꒪)ᜊ.jpg` - Your profile picture
- `README.md` - This file

## How to Use

1. **Open the website**: Open `index.html` in your web browser
2. **Customize your information**:
   - Your name is already set to "Chesca"
   - Update the about text with your bio
   - Modify project descriptions and links with your actual web development projects
   - Update your email and social media links
   - Change location information
   - Update statistics (Projects Built, Technologies, Years Experience)

3. **Modify colors** (optional):
   - Edit the CSS variables at the top of `styles.css` to change colors
   - All color values start with `--` and are defined in the `:root` selector

## Customization Guide

### Update Your Statistics
In the About section, modify the stats to reflect your experience:
```html
<div class="stat-item">
    <h3>20+</h3>
    <p>Projects Built</p>
</div>
```

### Customize Projects
Each project card has a title, description, and link. Update them with your actual projects:
```html
<div class="project-card">
    <div class="project-image" style="background: linear-gradient(135deg, #FFB3D9, #FFD4E5);"></div>
    <h3>Your Project Title</h3>
    <p>Your project description</p>
    <a href="#" class="project-link">View Project →</a>
</div>
```

### Update Skills
Modify the skills section to match your expertise:
```html
<div class="skill-card">
    <div class="skill-icon">🎨</div>
    <h3>Skill Name</h3>
    <p>Skill description or technologies</p>
</div>
```

### Update Social Links
Edit the social media links in the contact section:
```html
<a href="your-linkedin-url" class="social-link">LinkedIn</a>
<a href="your-github-url" class="social-link">GitHub</a>
```

### Change Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-pastel: #FFB3D9;  /* Change this */
    --secondary-pastel: #B3E5FC;  /* And this */
    /* ... etc */
}
```

## Features Explained

### Hero Section
The welcoming section at the top featuring your profile picture, name, title, and a call-to-action button.

### About Section
Shows a brief bio and key statistics about your web development experience.

### Projects Section
Displays 6 featured web development projects in a responsive grid with hover effects.

### Skills Section
Lists your technical skills and technologies with emoji icons for visual appeal.

### Contact Section
Multiple ways for visitors to reach you including email, social links, and a contact form.

### Social Media Hover Effects
When you hover over social media buttons, the text color changes from white to dark for better visual feedback.

## Browser Compatibility

Works on all modern browsers:
- Chrome
- Firefox
- Safari
- Edge

## Tips

- The contact form has basic validation - you may want to integrate it with a backend service
- All gradients use pastel colors for a cohesive look
- Animations are smooth and performant
- The design is SEO-friendly with semantic HTML
- Your profile picture is displayed as a circular image in the hero section

## License

Feel free to use and modify this portfolio template as needed!

---

Made with ❤️ and pastel colors 🎨
