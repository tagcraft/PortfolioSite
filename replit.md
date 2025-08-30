# Nitya Saluja - Portfolio

## Overview

This is a personal portfolio website for Nitya Saluja, a software developer. The project is a static website built with vanilla HTML, CSS, and JavaScript, designed to showcase professional skills, projects, and contact information. The portfolio features a modern, responsive design with smooth scrolling navigation, mobile-friendly interface, and interactive elements.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Static Website**: Built using vanilla HTML5, CSS3, and JavaScript without any frameworks
- **Single Page Application (SPA)**: Uses hash-based navigation with smooth scrolling between sections
- **Responsive Design**: Mobile-first approach with hamburger menu for smaller screens
- **Component Structure**: Organized into distinct sections (Home, About, Skills, Projects, Contact)

### CSS Architecture
- **Modern CSS Features**: Utilizes backdrop-filter, CSS Grid/Flexbox for layouts
- **Custom Properties**: Likely uses CSS variables for consistent theming
- **Animation System**: Scroll-based animations and transitions for interactive experience
- **Mobile Responsiveness**: Responsive navigation with collapsible hamburger menu

### JavaScript Architecture
- **Modular Functions**: Code organized into initialization functions for different features
- **Event-Driven**: Uses DOM event listeners for scroll effects, navigation, and form handling
- **Progressive Enhancement**: Core functionality works without JavaScript, enhanced with interactive features
- **Performance Optimized**: Vanilla JavaScript for fast loading and minimal dependencies

### Navigation System
- **Fixed Header**: Sticky navigation with scroll-based styling changes
- **Active Link Highlighting**: Dynamic navigation state based on scroll position
- **Smooth Scrolling**: Enhanced UX with smooth transitions between sections
- **Mobile Menu**: Collapsible hamburger menu for mobile devices

### Form Handling
- **Contact Form**: Interactive contact form with client-side validation
- **User Feedback**: Form submission handling with user notifications

## External Dependencies

### Content Delivery Networks (CDNs)
- **Google Fonts**: Inter font family for typography consistency
- **Font Awesome**: Icon library for social media and UI icons (version 6.4.0)

### Browser APIs
- **Intersection Observer**: Likely used for scroll animations and navigation highlighting
- **Scroll Events**: Window scroll event handling for navbar effects and section detection
- **Form API**: Native form handling for contact functionality

### Performance Considerations
- **Minimal Dependencies**: Only essential external resources loaded via CDN
- **Optimized Loading**: Google Fonts with display=swap for better performance
- **Static Hosting Ready**: No server-side dependencies, suitable for static hosting platforms