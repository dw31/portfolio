# Portfolio Hugo Theme

A modern, dark-themed portfolio website template built with Hugo. Features a sleek design with animated elements, testimonial carousel, timeline-based experience section, and project showcase.

## Features

- **Modern Dark Design**: Clean, professional aesthetic with purple/indigo accent colors
- **Fully Responsive**: Looks great on all devices from mobile to desktop
- **Animated Elements**: Smooth scroll animations, cursor glow effect, floating elements
- **Single Page Layout**: Hero, About/Experience, Testimonials, Projects, Stats sections
- **Testimonial Carousel**: Touch-enabled carousel with autoplay
- **Timeline Experience**: Visual timeline for work history
- **Project Cards**: Grid-based project showcase
- **Stats Counter**: Animated number counters
- **Easy Configuration**: All content managed through Hugo config and data files

## Quick Start

### Prerequisites

- Hugo Extended (v0.110.0 or later)
- Git

### Installation

1. Clone or download this theme into your Hugo site:

```bash
# Create a new Hugo site
hugo new site my-portfolio
cd my-portfolio

# Copy theme files
cp -r path/to/portfolio/* .
```

2. Customize the `hugo.toml` configuration file with your information.

3. Start the Hugo development server:

```bash
hugo server -D
```

4. Visit `http://localhost:1313` to see your site!

## Configuration

### Site Settings (`hugo.toml`)

```toml
[params]
  # Personal Information
  name = "Your Name"
  title = "Senior Software Engineer"
  subtitle = "Building the future, one line of code at a time"
  description = "Your professional description..."
  
  # Images
  profileImage = "images/profile.jpg"
  resumePDF = "files/resume.pdf"
  
  # Social Links
  [params.social]
    github = "https://github.com/yourusername"
    linkedin = "https://linkedin.com/in/yourusername"
    twitter = "https://twitter.com/yourusername"
    email = "mailto:your.email@example.com"
```

### Adding Experience

Edit `data/experience.yaml`:

```yaml
- date: "2022 - Present"
  company: "Company Name"
  role: "Your Role"
  description: |
    Description of your responsibilities and achievements.
  technologies:
    - Tech1
    - Tech2
```

### Adding Testimonials

Edit `data/testimonials.yaml`:

```yaml
- name: "Client Name"
  role: "Their Title, Company"
  text: |
    Their testimonial text...
```

### Adding Projects

Create markdown files in `content/projects/`:

```markdown
---
title: "Project Name"
date: 2024-01-15
draft: false
description: "Brief description"
tags: ["Tag1", "Tag2"]
github: "https://github.com/..."
demo: "https://demo.example.com"
---

Project content here...
```

## Directory Structure

```
portfolio/
├── archetypes/
│   └── projects.md
├── content/
│   └── projects/
├── data/
│   ├── experience.yaml
│   └── testimonials.yaml
├── layouts/
│   ├── _default/
│   │   ├── baseof.html
│   │   ├── list.html
│   │   └── single.html
│   ├── partials/
│   │   ├── header.html
│   │   ├── footer.html
│   │   ├── hero.html
│   │   ├── about.html
│   │   ├── testimonials.html
│   │   ├── blog.html
│   │   └── stats.html
│   └── index.html
├── static/
│   ├── css/
│   │   └── main.css
│   ├── js/
│   │   └── main.js
│   ├── images/
│   └── files/
├── hugo.toml
└── README.md
```

## Customization

### Colors

Edit the CSS variables in `static/css/main.css`:

```css
:root {
    --color-accent-primary: #6366f1;
    --color-accent-secondary: #8b5cf6;
    --color-bg-primary: #0a0a0f;
    /* ... more variables */
}
```

### Fonts

The theme uses:
- **Playfair Display** for headings
- **Source Sans 3** for body text
- **JetBrains Mono** for code/labels

Update the font imports in `layouts/_default/baseof.html` to change fonts.

## Deployment

Build your site for production:

```bash
hugo --minify
```

The generated files will be in the `public/` directory. Deploy to:
- **GitHub Pages**: Push the `public/` folder to a `gh-pages` branch
- **Netlify**: Connect your repo and set build command to `hugo --minify`
- **Vercel**: Similar to Netlify
- **Any static host**: Upload the `public/` folder

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Credits

- Font Awesome for icons
- Google Fonts for typography
- Inspired by Alexander Whipp's portfolio design

## License

MIT License - feel free to use for personal or commercial projects.

---

Made with ❤️ using Hugo
