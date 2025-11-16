# Abhishek Verma - Portfolio Website

A modern, responsive portfolio website showcasing my experience as a Software Engineer specializing in Ruby on Rails applications.

## Features

- 🎨 Modern and clean design
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Smooth animations and transitions
- 🚀 Fast loading and optimized
- ♿ Accessible and SEO-friendly

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript
- Google Fonts (Inter)

## Deployment to GitHub Pages

### Option 1: Using GitHub Web Interface

1. **Create a new repository** on GitHub (e.g., `abhishek-verma.github.io` or any name you prefer)

2. **Upload files** to the repository:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `certificates/` folder (with your certificate PDFs)

3. **Enable GitHub Pages**:
   - Go to your repository settings
   - Scroll down to "Pages" section
   - Under "Source", select the branch (usually `main` or `master`)
   - Select the folder (usually `/root`)
   - Click "Save"

4. **Access your site**:
   - If repository name is `username.github.io`, your site will be at `https://username.github.io`
   - Otherwise, it will be at `https://username.github.io/repository-name`

### Option 2: Using Git Command Line

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Portfolio website"

# Add remote repository (replace with your GitHub repository URL)
git remote add origin https://github.com/your-username/your-repo-name.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then follow steps 3-4 from Option 1 to enable GitHub Pages.

## Customization

### Update Contact Information

Edit `index.html` and replace:
- `[EMAIL]` with your actual email address
- `[phone number]` with your phone number

### Add Certificates

1. Place your certificate PDF files in the `certificates/` folder with these exact names:
   - `reactjs-certificate.pdf`
   - `web-development-certificate.pdf`
   - `data-structures-certificate.pdf`

2. If your certificates have different names or formats, update the `href` attributes in the certificate links in `index.html`

3. Certificates will open in a new tab when clicked

### Change Colors

Edit `styles.css` and modify the CSS variables in the `:root` selector:

```css
:root {
    --primary-color: #2563eb;
    --primary-dark: #1e40af;
    /* ... other variables */
}
```

### Add More Sections

You can add new sections by following the existing pattern in `index.html` and adding corresponding styles in `styles.css`.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the MIT License.

## Contact

- LinkedIn: [https://www.linkedin.com/in/abhishek-verma-gju/](https://www.linkedin.com/in/abhishek-verma-gju/)
- GitHub: [https://github.com/nonuabi](https://github.com/nonuabi)
- Medium: [https://medium.com/@abhishekverma_34613](https://medium.com/@abhishekverma_34613)

