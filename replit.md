# Venice Restaurant - GTA San Andreas Themed Website

## Overview

Venice Restaurant is a static restaurant website built with vanilla HTML, CSS, and JavaScript. The project showcases a multi-page restaurant site with a GTA San Andreas-themed aesthetic featuring a sunset cityscape background. It includes five main pages: Home, Menu, About, Contact, and Booking. The site emphasizes visual appeal through scroll animations, custom GTA-style fonts (Pricedown, Bank Gothic), and a vibrant yellow/pink color scheme inspired by GTA San Andreas.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- Pure HTML5, CSS3, and vanilla JavaScript
- No frontend frameworks or build tools
- AOS (Animate On Scroll) library for scroll animations
- Feather Icons for UI elements

**Design Patterns:**
- Multi-page architecture with shared components (navigation, footer)
- CSS custom properties (CSS variables) for theming
- Mobile-first responsive design approach
- Component-based CSS architecture (separate files for global styles, components, and page-specific styles)

**Styling System:**
- Global styles (`globalStyles.css`) define color scheme and base typography
- Component styles (`components.css`) for reusable UI elements like navigation
- Page-specific stylesheets (`home.css`, `menu.css`, `about.css`)
- Reset stylesheet (`reset.css`) for cross-browser consistency
- Custom GTA San Andreas color palette:
  - Yellow/Orange (#ffa500) for primary text and accents
  - Pink (#ff6ead) for buttons and highlights
  - Dark overlay backgrounds with yellow/orange borders

**Custom Fonts:**
- **Pricedown**: Iconic GTA font used for main headings (h1 elements)
- **Bank Gothic**: Used for secondary headings, navigation, buttons, and UI elements
- Raleway: Body text and paragraphs
- All fonts loaded via CDN (@font-face declarations)

**Visual Effects:**
- Fixed background image with blur effect (`gta-sa-bg.webp`) - GTA San Andreas sunset cityscape
- Dark overlay for readability
- Scroll-triggered animations via AOS library
- Mobile-responsive hamburger navigation with overlay

**Menu Data System:**
- CSV parsing utility (`menu-data.js`) for dynamic menu content
- Client-side data processing and rendering
- Support for categorized menu items with allergen information
- Conditional rendering based on "Activo/Active" status

### Navigation Component

**Problem:** Provide consistent navigation across all pages with mobile responsiveness

**Solution:** Shared navigation markup with JavaScript-powered mobile menu
- Desktop: Horizontal navigation bar
- Mobile: Hamburger icon triggering slide-in menu with background overlay
- Event-driven menu open/close with body scroll lock

**Alternatives Considered:** Server-side includes or templating - rejected in favor of simplicity for static hosting

### Deployment Strategy

**Problem:** Host static site with form functionality

**Solution:** Netlify deployment
- Static file hosting
- Netlify Forms for contact/booking functionality
- Custom domain support
- Automated deployments from repository

**Pros:** Simple, free tier available, built-in form handling
**Cons:** Vendor lock-in for form features

## External Dependencies

### Third-Party Libraries

1. **AOS (Animate On Scroll)**
   - CDN: `https://unpkg.com/aos@next/dist/aos.css`
   - Purpose: Scroll-triggered animations
   - Configuration: 200px offset, 400ms duration, fade-up effects

2. **Feather Icons**
   - Implementation: Inline SVG icons
   - Usage: Navigation menu, close buttons, UI elements

3. **Google Fonts**
   - Fonts: Poppins (500, 600 weights), Raleway (400, 500, 600 weights)
   - Purpose: Typography system

### Development Server

- Python HTTP server (`server.py`)
- Port: 5000
- Features:
  - Proper MIME types for JavaScript files
  - Socket reuse enabled (ReuseAddrTCPServer) to prevent port conflicts
  - Binds to 0.0.0.0 for Replit compatibility
- Purpose: Local development and production serving

### Hosting Platform

**Netlify**
- Static site hosting
- Form submission handling (contact and booking pages)
- Custom domain: `shaif-s-cuisine.netlify.app`
- Deployment: Git-based continuous deployment

### Asset Sources

- Icons: Flat icons and Feather Icons
- Illustrations: Storyset (https://storyset.com/)
- UI Design: Figma
- Background: GTA San Andreas themed cityscape (sunset aerial shot)
- Fonts: Pricedown (GTA font) and Bank Gothic from web font sources

### No Backend Services

This is a purely static website with no backend API, database, or server-side processing. All functionality is client-side except for form submissions handled by Netlify's form service.