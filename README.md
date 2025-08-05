# Personal Profile Website

A modern, responsive personal portfolio website built with HTML, CSS, and JavaScript. This website showcases your professional information, skills, projects, and contact details in a beautiful and interactive design.

## Features

- ✨ **Modern Design**: Clean and professional layout with smooth animations
- 📱 **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- 🎨 **Interactive Elements**: Hover effects, smooth scrolling, and dynamic animations
- 📧 **Contact Form**: Functional contact form with validation
- 🚀 **Fast Loading**: Optimized for performance and speed
- 🎯 **SEO Friendly**: Proper HTML structure and meta tags

## Sections

1. **Hero Section**: Eye-catching introduction with your name and profession
2. **About Section**: Personal information and statistics
3. **Skills Section**: Technical skills organized by categories
4. **Projects Section**: Showcase of your work with descriptions
5. **Contact Section**: Contact information and contact form

## How to Customize

### 1. Personal Information

Edit the following in `index.html`:

```html
<!-- Replace "Your Name" with your actual name -->
<title>Your Name - Personal Profile</title>
<div class="nav-logo">
    <a href="#home">Your Name</a>
</div>

<!-- Update hero section -->
<h1 class="hero-title">Hi, I'm <span class="highlight">Your Name</span></h1>
<p class="hero-subtitle">Web Developer & Designer</p>
```

### 2. About Section

Update the about text and statistics:

```html
<div class="about-text">
    <p>Your personal description here...</p>
    <p>More details about your experience...</p>
</div>

<div class="about-stats">
    <div class="stat">
        <h3>3+</h3>
        <p>Years Experience</p>
    </div>
    <!-- Add more stats as needed -->
</div>
```

### 3. Skills Section

Modify the skills to match your expertise:

```html
<div class="skill-category">
    <h3>Frontend</h3>
    <div class="skill-items">
        <div class="skill-item">
            <i class="fab fa-html5"></i>
            <span>HTML5</span>
        </div>
        <!-- Add more skills -->
    </div>
</div>
```

### 4. Projects Section

Replace the sample projects with your actual work:

```html
<div class="project-card">
    <div class="project-image">
        <i class="fas fa-laptop-code"></i>
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span>React</span>
            <span>Node.js</span>
        </div>
        <div class="project-links">
            <a href="your-github-link" class="project-link">
                <i class="fab fa-github"></i> Code
            </a>
            <a href="your-live-link" class="project-link">
                <i class="fas fa-external-link-alt"></i> Live
            </a>
        </div>
    </div>
</div>
```

### 5. Contact Information

Update your contact details:

```html
<div class="contact-details">
    <div class="contact-item">
        <i class="fas fa-envelope"></i>
        <span>your.email@example.com</span>
    </div>
    <div class="contact-item">
        <i class="fas fa-phone"></i>
        <span>+1 (555) 123-4567</span>
    </div>
    <div class="contact-item">
        <i class="fas fa-map-marker-alt"></i>
        <span>Your City, Country</span>
    </div>
</div>

<div class="social-links">
    <a href="your-github" class="social-link">
        <i class="fab fa-github"></i>
    </a>
    <a href="your-linkedin" class="social-link">
        <i class="fab fa-linkedin"></i>
    </a>
    <!-- Add more social links -->
</div>
```

### 6. Profile Picture

Replace the placeholder icon with your actual photo:

```html
<div class="profile-image">
    <!-- Replace the icon with your image -->
    <img src="path/to/your/photo.jpg" alt="Your Name">
</div>
```

And update the CSS:

```css
.profile-image img {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    object-fit: cover;
}
```

## Color Scheme

The website uses a modern color palette. You can customize the colors in `styles.css`:

- Primary Blue: `#2563eb`
- Secondary Purple: `#667eea` to `#764ba2` (gradient)
- Accent Yellow: `#fbbf24`
- Text Colors: `#1f2937`, `#374151`, `#6b7280`

## Fonts

The website uses the Inter font family. You can change it by updating the Google Fonts link in the HTML head section.

## Icons

The website uses Font Awesome icons. You can find more icons at [Font Awesome](https://fontawesome.com/icons).

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Tips

1. **Optimize Images**: Use compressed images for better loading times
2. **Minimize HTTP Requests**: Combine CSS and JS files if needed
3. **Use CDN**: The website already uses CDN for Font Awesome and Google Fonts
4. **Lazy Loading**: Consider implementing lazy loading for images

## Deployment

### GitHub Pages

1. Push your code to a GitHub repository
2. Go to repository Settings > Pages
3. Select source branch (usually `main`)
4. Your site will be available at `https://username.github.io/repository-name`

### Netlify

1. Drag and drop your project folder to [Netlify](https://netlify.com)
2. Your site will be deployed instantly
3. You'll get a custom URL

### Vercel

1. Connect your GitHub repository to [Vercel](https://vercel.com)
2. Deploy automatically on every push
3. Get custom domain support

## Customization Checklist

- [ ] Replace "Your Name" with your actual name
- [ ] Update the hero subtitle with your profession
- [ ] Add your personal description in the about section
- [ ] Update statistics with your actual numbers
- [ ] Replace skills with your technical expertise
- [ ] Add your real projects with links
- [ ] Update contact information
- [ ] Add your social media links
- [ ] Replace placeholder image with your photo
- [ ] Test on different devices
- [ ] Deploy to your preferred platform

## File Structure

```
your-portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
├── README.md           # This file
└── assets/             # Optional: for images and other assets
    ├── images/
    └── icons/
```

## Support

If you need help customizing the website or have questions, feel free to:

1. Check the code comments for guidance
2. Modify the CSS variables for easy color changes
3. Use browser developer tools to experiment with styles

## License

This project is open source and available under the [MIT License](LICENSE).

---

**Happy coding! 🚀**

Make this website truly yours by adding your personality, experience, and achievements. Good luck with your portfolio! 