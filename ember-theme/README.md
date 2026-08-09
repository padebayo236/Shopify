# Ember - Minimal Fashion & Clothing Shopify Theme

![Ember Theme](https://via.placeholder.com/1200x600?text=Ember+Theme)

## Overview

**Ember** is a premium, modern Shopify theme designed specifically for fashion and clothing stores. Built on Shopify 2.0 architecture, it offers a minimal yet powerful design with extensive customization options.

## Features

### Core Features
- ✅ **Shopify OS 2.0 Ready** - Full support for Shopify's latest features
- ✅ **Modern & Minimal UI** - Clean design focused on your products
- ✅ **Drag & Drop Sections** - Easy customization without coding
- ✅ **Advanced Theme Customizer** - Extensive settings panel
- ✅ **Multiple Homepage Layouts** - Flexible design options

### E-commerce Features
- ✅ **Powerful Mega Menu** - Organize large catalogs easily
- ✅ **Ajax Cart & Wishlist** - Seamless shopping experience
- ✅ **Sticky Add to Cart** - Increase conversions
- ✅ **Variant Color Swatches** - Beautiful product options
- ✅ **Product Quick View** - Instant product previews
- ✅ **Product Zoom Gallery** - Detailed image viewing

### Marketing Features
- ✅ **Trending & Featured Products** - Highlight best sellers
- ✅ **Creative Banner Sections** - Eye-catching promotions
- ✅ **Newsletter Popup** - Grow your email list
- ✅ **Brand Logo Showcase** - Display partner brands
- ✅ **Customer Testimonials** - Build trust

### Technical Features
- ✅ **Mobile Optimized** - Fully responsive design
- ✅ **Fast Loading** - Optimized performance
- ✅ **SEO Friendly** - Built-in structured data
- ✅ **Cross Browser Compatible** - Works everywhere
- ✅ **Retina Ready** - Crisp on all displays
- ✅ **Multi-Language Support** - Global ready

## Installation

### Option 1: Upload to Shopify
1. Download the theme files
2. Zip the `ember-theme` folder
3. Go to Shopify Admin > Online Store > Themes
4. Click "Add theme" > "Upload zip file"
5. Select your zip file and upload

### Option 2: Shopify CLI (Recommended for Development)
```bash
# Install Shopify CLI
npm install -g @shopify/cli @shopify/theme

# Navigate to theme directory
cd ember-theme

# Connect to your store
shopify theme dev --store your-store.myshopify.com

# Push to your store
shopify theme push
```

## Configuration

### Theme Settings
Access the theme customizer at: **Online Store > Themes > Customize**

#### Available Settings:
- **Colors**: Primary, Secondary, Accent, Text, Background
- **Typography**: Heading and Body fonts (Google Fonts integration)
- **Header**: Logo, Sticky header toggle, Logo width
- **Cart**: Ajax cart, Sticky ATC toggles
- **Product Page**: Zoom, Variant swatches, Quick view
- **Footer**: Logo, Copyright text

### Adding Sections
1. In the theme editor, click "Add section"
2. Choose from available sections:
   - Hero Slideshow
   - Featured Products
   - Collection List
   - Testimonials
   - Brand Logos
   - Newsletter Signup
   - Blog Posts

## File Structure

```
ember-theme/
├── assets/
│   ├── base.css          # Main stylesheet
│   └── global.js         # JavaScript utilities
├── config/
│   ├── settings_schema.json  # Theme settings definition
│   └── settings_data.json    # Saved settings
├── layout/
│   └── theme.liquid      # Main layout template
├── sections/
│   ├── header.liquid     # Header section
│   ├── footer.liquid     # Footer section
│   ├── hero-slideshow.liquid
│   └── featured-products.liquid
├── snippets/
│   ├── product-card.liquid
│   ├── cart-drawer.liquid
│   ├── quick-view-modal.liquid
│   ├── newsletter-popup.liquid
│   ├── meta-tags.liquid
│   └── css-variables.liquid
├── templates/            # Template files
└── locales/
    └── en.default.json   # Translation strings
```

## Customization

### Changing Colors
Edit in Theme Customizer or modify CSS variables in `assets/base.css`:
```css
:root {
  --color-primary: #1a1a1a;
  --color-secondary: #f5f5f5;
  --color-accent: #c9a37a;
}
```

### Adding Custom Fonts
1. Go to Theme Settings > Typography
2. Select from Google Fonts picker
3. Or upload custom fonts in Assets

### Modifying Sections
Each section has its own schema for settings. Edit the `{% schema %}` block to add new settings.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Tips

1. Optimize images before uploading (use WebP format)
2. Limit the number of slides in hero slideshow
3. Use collection-based product sections instead of manual selection
4. Enable lazy loading for images

## Support

For support and questions:
- Documentation: https://example.com/docs
- Email: support@example.com
- Support Hours: 24/7

## Changelog

### Version 1.0.0
- Initial release
- All core features implemented
- Shopify 2.0 compatible

## License

This is a commercial theme. A valid license is required for use.

---

© 2024 Ember Theme. All rights reserved.
