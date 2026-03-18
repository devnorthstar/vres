# VRES Website - Donor & Volunteer Recruitment

A modern, responsive multi-page website for Vancouver Region Educational Services (VRES), designed to showcase donor opportunities and volunteer recruitment.

## Project Overview

This website serves as a comprehensive platform for:
- **Donor Recruitment**: Showcase organizational impact, donation tiers, and recognition programs
- **Volunteer Recruitment**: Display available roles, benefits, and application process
- **Community Engagement**: Information about programs, mission, values, and contact

## Website Structure

### Pages Included

1. **index.html** - Home Page
   - Hero section with call-to-action buttons
   - Impact statistics
   - About preview
   - Volunteer recruitment showcase
   - Donor impact section
   - Testimonials
   - Programs overview
   - Newsletter signup

2. **about.html** - About Us
   - Mission statement
   - Core values (6 cards)
   - Awards and recognition
   - Detailed program descriptions
   - Team information
   - Network/affiliates
   - Call-to-action

3. **volunteer.html** - Volunteer Opportunities
   - Introduction to volunteering
   - 8 detailed volunteer role cards
   - Benefits of volunteering
   - Volunteer testimonials
   - Requirements and time commitment
   - Application process steps
   - Contact information for questions

4. **donate.html** - Donation & Support
   - Donation introduction
   - 6 donation tier levels with impact descriptions
   - Why donate to VRES
   - Fund allocation breakdown
   - Ways to give
   - Donor benefits and recognition
   - Charity information
   - Contact for donation inquiries

5. **contact.html** - Contact & Support
   - Contact form
   - Office contact information
   - Department-specific contacts
   - Location map
   - FAQ section
   - Call-to-action buttons

### Supporting Files

- **styles.css** - Complete stylesheet with:
  - Modern color scheme (primary: indigo, secondary: pink, accent: amber)
  - Responsive grid layouts
  - Interactive hover effects and animations
  - Mobile-first design with breakpoints at 768px and 480px
  - Form styling
  - Footer and navigation styles

- **script.js** - Interactive features:
  - Mobile hamburger menu functionality
  - Form validation and submission handling
  - Scroll animations
  - Active navigation link highlighting
  - Counter animation for statistics
  - Accessibility enhancements
  - Performance optimizations

## Features

### Design Highlights
- ✨ Modern, colorful, engaging design
- 📱 Fully responsive (desktop, tablet, mobile)
- 🎨 Consistent color scheme and typography
- ⚡ Smooth animations and transitions
- ♿ Accessibility-friendly

### Functionality
- 📧 Contact form with validation
- 📰 Newsletter signup
- 📱 Mobile-responsive navigation
- 🔗 Smooth scroll functionality
- 📊 Animated statistics counters
- 🎯 Clear call-to-action buttons throughout

### Content Sections
- Hero sections with impactful messaging
- Impact statistics and testimonials
- Detailed program descriptions
- Volunteer opportunity cards
- Donation tier breakdown
- FAQ section
- Social media links
- Office contact information

## Color Palette

- **Primary**: #6366f1 (Indigo)
- **Primary Dark**: #4f46e5 
- **Secondary**: #ec4899 (Pink)
- **Accent**: #f59e0b (Amber)
- **Success**: #10b981 (Green)
- **Light Background**: #f9fafb
- **Dark Background**: #1f2937

## How to Use

1. **Open the website**: Simply open `index.html` in a web browser
2. **Navigate pages**: Use the navigation bar to move between pages
3. **Mobile menu**: On mobile devices, click the hamburger menu icon
4. **Navigate forms**: Fill out contact forms and newsletter signup
5. **Social links**: Click footer social icons to visit VRES social media

## Customization Guide

### To Update Contact Information
Edit the contact details in:
- Footer on every page
- `contact.html` contact section
- `volunteer.html` questions section
- `donate.html` donor inquiries section

### To Modify Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #ec4899;
    --accent-color: #f59e0b;
    /* ... more variables ... */
}
```

### To Add New Content
1. Duplicate and modify existing HTML page
2. Update navigation links in navbar
3. Update footer links
4. Maintain consistent styling by using existing CSS classes

## Responsive Breakpoints

- **Desktop**: 1200px+ (full width)
- **Tablet**: 769px - 1199px (adjusted layouts)
- **Mobile**: Up to 768px (stacked layouts, mobile menu)
- **Small Mobile**: Up to 480px (optimized for small screens)

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Files Summary

```
cc2/
├── index.html          (Home page)
├── about.html          (About Us page)
├── volunteer.html      (Volunteer Opportunities page)
├── donate.html         (Donation & Support page)
├── contact.html        (Contact & FAQ page)
├── styles.css          (Complete stylesheet)
├── script.js           (Interactive features)
└── README.md           (This file)
```

## Key Features by Page

### Home (index.html)
- Eye-catching hero section
- Compelling statistics
- Program highlights
- Dual CTAs (volunteer & donate)
- Testimonials

### About (about.html)
- Clear mission statement
- Core values display
- Recognition/awards
- Program details
- Affiliate network

### Volunteer (volunteer.html)
- 8 distinct volunteer roles
- Role-specific benefits
- Application process visualization
- Testimonials
- Flexible time options

### Donate (donate.html)
- 6 donation tiers with clear impact
- Fund allocation breakdown
- Multiple giving options
- Tax deduction information
- Donor benefits

### Contact (contact.html)
- Professional contact form
- Multiple contact methods
- Department routing
- Embedded map
- FAQ for quick answers

## Technical Notes

- Pure HTML/CSS/JavaScript (no frameworks)
- No external dependencies required
- Optimized for fast loading
- SEO-friendly markup
- Accessible form elements
- Mobile-first responsive design

## Future Enhancement Ideas

1. Add donation payment integration (Stripe, PayPal)
2. Implement volunteer application system with database
3. Add blog/news section
4. Event calendar integration
5. Analytics tracking
6. Email notification system
7. Multi-language support
8. Dark mode toggle

## Support

For questions or modifications to the website, contact:
- 📧 Email: info@vancouvereducation.org
- 📞 Phone: 778-919-8737
- 🕐 Hours: Monday-Friday, 9am - 5pm PT

---

**Created**: 2026
**Organization**: Vancouver Region Educational Services (VRES)
**Charity ID**: 798822565RR0001
