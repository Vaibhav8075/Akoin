# Institute of Digital Risk (IDR) Homepage Assignment

This project was created as part of an internship assignment to design a simple brand identity and build a responsive homepage for the **Institute of Digital Risk (IDR)**.

The assignment asked for:

- A cube-inspired logo in two variants
- A responsive single-page homepage
- Semantic HTML5 structure
- Vanilla HTML, CSS, and JavaScript only
- Smooth scrolling, sticky navigation, hover states, and accessible styling

## Project Overview

I designed and built a modern landing page for IDR focused on digital risk, cyber resilience, and AI governance. The site presents the organisation as an industry-led training and deployment institute and includes all of the required sections from the assignment brief:

- Hero section
- About IDR
- Service pillars / operating model
- Community / audience section
- Contact / register interest form

In addition to the required sections, I added a more premium visual presentation with motion, animated statistics, a 3D-inspired cube visual, and subtle interaction details to make the homepage feel more polished and engaging.

## What I Used

### Core Technologies

- **HTML5** for semantic page structure
- **CSS3** for layout, styling, responsiveness, and animation
- **Vanilla JavaScript** for interaction and dynamic effects

### Layout and Styling

- **CSS Grid** for section layouts such as About, Services, Community, and Contact
- **Flexbox** for navigation, buttons, stats, and pipeline alignment
- **Custom CSS variables** for maintaining a consistent color system
- **Responsive media queries** for mobile and tablet adaptation

### Typography

- **Google Fonts**
  - `Playfair Display` for headings and premium brand tone
  - `DM Sans` for clean and readable body text

### Branding and Visual Assets

- **Custom SVG logo design**
  - `idr-logo-icon.svg`
  - `idr-logo-full.svg`
- **Inline SVG icons** used throughout the interface
- Brand palette based on:
  - Orange
  - Black
  - White

### JavaScript Features

- Sticky navbar state on scroll
- Smooth scrolling navigation
- Mobile hamburger menu
- Typewriter text effect in the hero section
- Page loader animation
- Custom cursor and cursor ring
- Canvas-based floating particle background
- Scroll-triggered reveal animations using `IntersectionObserver`
- Animated number counters in the stats section
- Basic front-end form validation and submission feedback

## Assignment Requirements Covered

Based on the PDF brief, this submission includes the following required items:

- **Logo design**
  - Cube-inspired geometric mark
  - Icon-only and icon-with-text branding assets
  - Orange, white, and black color palette
  - Clean, minimal technology-focused aesthetic

- **Homepage design and build**
  - Hero headline, subheading, and call-to-action buttons
  - About section describing IDR and its academic + industry model
  - Three service pillars:
    - Academy
    - Innovation & Incubation
    - Advisory Services
  - Community / audience section
  - Contact form / register interest section

- **Technical requirements**
  - Semantic HTML elements such as `nav`, `main`, `section`, and `footer`
  - Responsive layout for desktop and mobile
  - Sticky navigation bar
  - Smooth anchor scrolling
  - Hover states for links and buttons
  - No CSS framework used

## Extra Features Added Beyond the Brief

- Immersive animated hero section
- Decorative 3D rotating cube visual
- Animated background particles using the HTML canvas API
- Scroll-based reveal animations
- Animated statistics band
- Enhanced footer and branded navigation treatment
- More refined motion and interaction design for a stronger presentation

## File Structure

- `index.html` - complete homepage structure, styling, and JavaScript in one file
- `idr-logo-icon.svg` - icon-only logo variant
- `idr-logo-full.svg` - logo with icon and full institute name

## Design Rationale

The logo uses a cube-inspired form to represent structure, resilience, and risk frameworks, which aligns with the assignment brief and the subject matter of digital risk. The orange, black, and white palette was chosen to create strong contrast and give the brand a modern, high-trust, technology-led identity. `Playfair Display` adds authority and distinction to the brand, while `DM Sans` keeps the interface clean and readable. Across the homepage, the visual style was kept minimal but dynamic so the site feels professional, contemporary, and suitable for an institute operating between academia and industry.

## How to Run

This is a static front-end project, so it can be opened directly in a browser.

1. Download or open the project folder.
2. Open `index.html` in any modern browser.

No build tools, package installation, or backend setup are required.

## Notes

- The contact form currently uses front-end-only interaction and does not submit to a backend service.
- All animations and interactions are implemented using vanilla JavaScript.
- The project was intentionally built without frameworks to match the assignment requirements.
