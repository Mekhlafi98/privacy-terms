# Privacy Policy & Terms of Service

A bilingual (Arabic/English) website for Privacy Policy and Terms of Service pages, designed to be hosted on GitHub Pages.

## Features

- 🌐 **Bilingual Support**: Available in both Arabic and English
- 📱 **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- 🎨 **Modern UI**: Clean, professional design with smooth animations
- ⚡ **Fast Loading**: Optimized for quick page loads
- 🔍 **SEO Friendly**: Proper meta tags and semantic HTML structure
- 🖨️ **Print Ready**: Optimized for printing

## Pages

- **Home Page** (`index.html`): Landing page with language selection
- **Privacy Policy** (`privacy-policy.html`): Comprehensive privacy policy in both languages
- **Terms of Service** (`terms-of-service.html`): Complete terms of service in both languages

## Languages

- **English**: Complete English translations
- **العربية**: ترجمات عربية كاملة مع دعم RTL

## Getting Started

### Local Development

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/privacy-terms.git
   cd privacy-terms
   ```

2. Open `index.html` in your web browser or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

3. Navigate to `http://localhost:8000` in your browser

### GitHub Pages Deployment

1. Fork this repository
2. Go to your repository settings
3. Scroll down to "Pages" section
4. Select "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Click "Save"
7. Your site will be available at `https://yourusername.github.io/privacy-terms`

## Customization

### Updating Content

1. **Privacy Policy**: Edit `privacy-policy.html` and update both English and Arabic sections
2. **Terms of Service**: Edit `terms-of-service.html` and update both language versions
3. **Contact Information**: Update email addresses, phone numbers, and addresses in both files

### Styling

- Edit `styles.css` to customize colors, fonts, and layout
- The design uses CSS custom properties for easy color scheme changes
- Responsive breakpoints are defined for mobile, tablet, and desktop

### Adding New Languages

1. Add new language buttons to the language selector
2. Create new content sections with the language ID
3. Update the JavaScript `setLanguage()` function
4. Add appropriate RTL/LTR direction support

## File Structure

```
privacy-terms/
├── index.html              # Main landing page
├── privacy-policy.html     # Privacy policy page
├── terms-of-service.html   # Terms of service page
├── styles.css             # Main stylesheet
├── README.md              # This file
└── .gitignore             # Git ignore file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Internet Explorer 11+

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Support

If you have any questions or need help customizing this template, please open an issue or contact us.

## Changelog

### Version 1.0.0
- Initial release
- Bilingual support (Arabic/English)
- Responsive design
- GitHub Pages ready
- Modern UI with animations
