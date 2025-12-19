# AI Solutions Portfolio Website

A modern, responsive portfolio website showcasing three key types of AI and data integration projects.

## Overview

This portfolio website highlights three main project categories:

1. **Production Database Integration** - Connecting clients with their production databases for real-time data access
2. **Self-Service BI Accelerator** - Empowering business users with quick and reliable insights
3. **Productivity Enhancement Agents** - AI agents improving worker productivity in internal functions

## Features

- 🎨 Modern, responsive design that works on all devices
- ⚡ Smooth animations and transitions
- 📱 Mobile-first approach with hamburger menu
- ♿ Accessibility features including keyboard navigation
- 🎯 Interactive project cards with detailed information
- 📊 Animated statistics counters
- 🎭 Smooth scrolling and parallax effects

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **Vanilla JavaScript** - No frameworks, pure performance
- **Responsive Design** - Mobile-first approach

## Structure

```
portfolio/
├── index.html       # Main HTML file
├── styles.css       # All styling and animations
├── script.js        # Interactive features
└── README.md        # This file
```

## Getting Started

### Running Locally

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd movieapp-dialog/portfolio
   ```

2. Open the website:
   - Simply open `index.html` in your web browser, or
   - Use a local server (recommended):
     ```bash
     # Using Python 3
     python3 -m http.server 8000
     
     # Using Node.js (with http-server)
     npx http-server -p 8000
     
     # Using PHP
     php -S localhost:8000
     ```

3. Visit `http://localhost:8000` in your browser

### Deployment

This is a static website and can be deployed to:
- GitHub Pages
- Netlify
- Vercel
- AWS S3
- Any static hosting service

## Key Sections

### Hero Section
Eye-catching landing area with call-to-action button

### Projects Section
Three interactive cards showcasing:
- Production Database Integration
- Self-Service BI Accelerator  
- Productivity Enhancement Agents

Each project card includes:
- Icon and title
- Description
- Feature tags
- Key statistics
- "Learn More" button for detailed information

### Details Section
Expandable detailed information for each project type including:
- Overview
- Key features
- Use cases/benefits/applications
- Technical architecture/capabilities

### Contact Section
Contact information with elegant card design

## Customization

### Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    --accent-color: #3b82f6;
    /* ... other colors */
}
```

### Content
Update the content in `index.html`:
- Project titles and descriptions
- Statistics and metrics
- Contact information
- Feature tags

### Animations
Modify animation timings in `styles.css`:
```css
@keyframes fadeInUp {
    /* Animation keyframes */
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- No external dependencies
- Optimized CSS and JavaScript
- Lazy loading support for images
- Smooth 60fps animations
- Debounced scroll handlers

## Accessibility

- Semantic HTML structure
- ARIA labels where appropriate
- Keyboard navigation support
- Focus management
- Responsive text sizing
- High contrast mode compatible

## Interactive Features

- Mobile hamburger menu
- Smooth scroll navigation
- Project detail expansion/collapse
- Animated statistics counters
- Ripple effect on buttons
- Parallax scrolling
- Intersection Observer animations
- Active navigation highlighting

## Future Enhancements

Potential additions:
- [ ] Contact form with backend integration
- [ ] Project case studies with images
- [ ] Client testimonials section
- [ ] Blog integration
- [ ] Dark mode toggle
- [ ] Multi-language support
- [ ] Search functionality
- [ ] Project filtering

## License

This project follows the same license as the parent repository.

## Credits

Created as part of the movieapp-dialog project to showcase AI and data integration capabilities.

---

**Note**: This is a standalone portfolio website that can be hosted independently or integrated into a larger application.
