# Adobe Hackathon 2025 Projects Redirector

A simple, elegant redirector website showcasing Adobe Hackathon 2025 projects by Aditya Tayal. This website provides detailed descriptions and quick access to both Challenge 1a and Challenge 1b projects.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with gradient backgrounds and smooth animations
- **Project Showcase**: Detailed descriptions of both hackathon projects
- **Quick Access**: Direct links to both GitHub repositories
- **GitHub Pages Ready**: Optimized for easy deployment on GitHub Pages

## Projects Featured

### Challenge 1a: PDF Outline Extractor
- **Repository**: [Adobe-TKK-Challenge1a](https://github.com/TayalAditya/Adobe-TKK-Challenge1a)
- **Focus**: Advanced text processing and pattern recognition
- **Key Technologies**: Python, Docker, NLP, Unicode Normalization

### Challenge 1b: Persona-Driven Document Intelligence System
- **Repository**: [Adobe-TKK-Challenge1b](https://github.com/TayalAditya/Adobe-TKK-Challenge1b)
- **Focus**: Semantic search and intelligent content ranking
- **Key Technologies**: Python, Docker, SBERT, PDF Processing

## Deployment to GitHub Pages

### Method 1: Direct Upload
1. Create a new repository on GitHub (e.g., `adobe-hackathon-redirector`)
2. Upload the files (`index.html`, `styles.css`, `README.md`) to the repository
3. Go to repository Settings → Pages
4. Select "Deploy from a branch" and choose "main" branch
5. Your site will be available at `https://yourusername.github.io/adobe-hackathon-redirector`

### Method 2: Using Git Commands
```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Adobe Hackathon redirector website"

# Add remote repository (replace with your repository URL)
git remote add origin https://github.com/TayalAditya/adobe-hackathon-redirector.git

# Push to GitHub
git push -u origin main
```

Then enable GitHub Pages in your repository settings.

## File Structure

```
Redirector/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
└── README.md          # This file
```

## Customization

### Updating Project Links
To update the GitHub repository links, modify the `href` attributes in `index.html`:

```html
<a href="https://github.com/TayalAditya/Adobe-TKK-Challenge1a" target="_blank" class="btn btn-primary">
```

### Styling Changes
All styling is contained in `styles.css`. Key areas you can customize:
- **Colors**: Modify the gradient colors in the CSS variables
- **Fonts**: Change the font-family in the body selector
- **Layout**: Adjust padding, margins, and responsive breakpoints

### Adding More Projects
To add additional projects, duplicate the `.project-card` div structure in `index.html` and update the content accordingly.

## Browser Compatibility

This website is compatible with all modern browsers including:
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Performance

- **Lightweight**: No external dependencies or frameworks
- **Fast Loading**: Optimized CSS and minimal HTML
- **Mobile Optimized**: Responsive design with mobile-first approach

## License

This project is open source and available under the [MIT License](LICENSE).

## Contact

**Aditya Tayal**
- GitHub: [@TayalAditya](https://github.com/TayalAditya)
- Projects: [Adobe-TKK-Challenge1a](https://github.com/TayalAditya/Adobe-TKK-Challenge1a) | [Adobe-TKK-Challenge1b](https://github.com/TayalAditya/Adobe-TKK-Challenge1b)