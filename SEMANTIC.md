# Semantic HTML Structure Guide

This document explains the clean, semantic HTML5 structure used throughout the portfolio website.

---

## 🎯 Semantic HTML Principles Applied

### ✅ Use Semantic Elements
- Replaced generic `<div>` with meaningful elements: `<header>`, `<nav>`, `<section>`, `<article>`, `<figure>`, etc.
- Each element has semantic meaning that conveys its purpose to browsers and assistive technologies.

### ✅ Proper Nesting & Hierarchy
- Correct parent-child relationships
- Headings follow logical sequence (h1 → h2, not h1 → h3)
- Form elements properly grouped with `<fieldset>` and `<legend>`

### ✅ Accessibility First (WCAG 2.1)
- ARIA attributes for complex widgets
- Proper `role` attributes
- `aria-label` for interactive elements
- `aria-live` for dynamic content updates
- Form labels explicitly linked to inputs

### ✅ Meta Information
- `<meta name="description">` for SEO
- `<meta name="author">` for attribution
- Proper character encoding (UTF-8)
- Viewport meta tag for responsive design

---

## 📋 Semantic HTML Elements Used

### 1. Document Structure

```html
<header role="banner">               <!-- Page header -->
<nav aria-label="...">              <!-- Navigation -->
<section id="..." aria-label="..."> <!-- Content sections -->
<article>                           <!-- Self-contained content -->
<footer role="contentinfo">         <!-- Page footer -->
```

### 2. Navigation (Header)

```html
<header role="banner">
  <nav aria-label="Main Navigation">
    <a href="#home" class="logo">NRK</a>
    
    <ul role="menubar">
      <li role="none">
        <a href="#home" role="menuitem">Home</a>
      </li>
    </ul>
    
    <!-- Burger menu button uses <button>, not <div> -->
    <button aria-label="Toggle navigation menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </nav>
</header>
```

**Why this is semantic:**
- `<header>` identifies the site header
- `<nav>` groups navigation elements
- `<button>` is an interactive control (not a div)
- `role="banner"` identifies the page header landmark
- `role="menubar"` indicates menu structure
- `aria-expanded` shows menu state (open/closed)

### 3. Hero Section

```html
<section id="home" aria-label="Hero section">
  <article class="hero-content glass-card">
    <h1>Hello, I'm Neerati Raj Kamal</h1>
    <p class="hero-subtitle">Aspiring Full Stack Java Developer</p>
    <a href="#projects" class="btn-primary">View My Work</a>
  </article>
</section>
```

**Why this is semantic:**
- `<section>` groups related content with a heading
- `<article>` contains self-contained content
- `<h1>` defines the main page heading (one per page)
- `aria-label` describes the section's purpose

### 4. About Section (Description List)

```html
<section id="about" aria-label="About Me">
  <article>
    <h2>About Me</h2>
    <p>Biography text...</p>
    
    <!-- Description List for key-value pairs -->
    <dl class="about-details">
      <dt>Email:</dt>
      <dd><a href="mailto:...">email@example.com</a></dd>
      
      <dt>Phone:</dt>
      <dd><a href="tel:+1234567890">123-456-7890</a></dd>
      
      <dt>Location:</dt>
      <dd>City, Country</dd>
    </dl>
  </article>
</section>
```

**Why this is semantic:**
- `<dl>` (Description List) is perfect for key-value data
- `<dt>` (Description Term) = label
- `<dd>` (Description Definition) = value
- Contact links use `href="mailto:"` and `href="tel:"` for direct action
- Much better than `<p>` tags for structured data

### 5. Skills Section (Unordered List)

```html
<section id="skills" aria-label="Technical Skills">
  <h2 class="section-title">Skills</h2>
  
  <ul class="skills-grid glass-card" role="list">
    <li class="skill" role="listitem">HTML5</li>
    <li class="skill" role="listitem">CSS3</li>
    <li class="skill" role="listitem">JavaScript</li>
    <li class="skill" role="listitem">Java</li>
    <li class="skill" role="listitem">Git & GitHub</li>
    <li class="skill" role="listitem">Responsive Design</li>
  </ul>
</section>
```

**Why this is semantic:**
- `<ul>` (Unordered List) is the correct element for skill collections
- `role="list"` and `role="listitem"` for screen readers
- More accessible than `<div>` elements

### 6. Projects Section (Figure & Figcaption)

```html
<section id="projects" aria-label="Portfolio Projects">
  <h2 class="section-title">Projects</h2>
  
  <div class="project-grid" role="list">
    <article class="project-card glass-card" role="listitem">
      <!-- Figure element for content with caption -->
      <figure class="project-figure">
        <img src="Images/Project.png" 
             alt="Personal To-Do List App - Interactive task management interface..." 
             class="project-image" />
        
        <!-- Figcaption = semantic caption for figure -->
        <figcaption class="project-content">
          <h3>Personal To-Do List App</h3>
          <p>Description text...</p>
        </figcaption>
      </figure>
    </article>
  </div>
</section>
```

**Why this is semantic:**
- `<figure>` wraps content that can be referenced separately (image + caption)
- `<figcaption>` describes the figure content
- Better than nested `<div>` elements
- Improves document structure and SEO

### 7. Contact Form (Semantic Form)

```html
<section id="contact" aria-label="Contact Form">
  <h2 class="section-title">Contact Me</h2>
  
  <form id="contactForm" class="glass-card contact-form" novalidate>
    <fieldset>
      <legend>Send me a message</legend>
      
      <!-- Form group for each input -->
      <div class="form-group">
        <label for="name">Name <span aria-label="required">*</span></label>
        <input 
          type="text" 
          id="name" 
          name="name"
          placeholder="Your Name" 
          aria-label="Your full name" 
          required />
      </div>
      
      <div class="form-group">
        <label for="email">Email <span aria-label="required">*</span></label>
        <input 
          type="email" 
          id="email" 
          name="email"
          placeholder="Your Email" 
          aria-label="Your email address" 
          required />
      </div>
      
      <div class="form-group">
        <label for="message">Message <span aria-label="required">*</span></label>
        <textarea 
          id="message" 
          name="message"
          placeholder="Your Message" 
          aria-label="Your message" 
          rows="5"
          required></textarea>
      </div>
      
      <button type="submit" class="btn-primary">Send Message</button>
    </fieldset>
    
    <!-- Alert region for form messages -->
    <div id="formMsg" role="alert" aria-live="polite"></div>
  </form>
</section>
```

**Why this is semantic:**
- `<fieldset>` groups related form controls
- `<legend>` labels the fieldset
- `<label>` explicitly linked to inputs via `for` attribute
- `type="email"` provides native validation and mobile keyboard
- `aria-label` on required indicator for screen readers
- `role="alert"` and `aria-live="polite"` for status messages
- `name` attributes on all inputs (required for forms)

### 8. Footer

```html
<footer role="contentinfo">
  <p><small>© 2025 Neerati Raj Kamal — All Rights Reserved</small></p>
</footer>
```

**Why this is semantic:**
- `<footer>` identifies page footer
- `role="contentinfo"` is a landmark role
- `<small>` for fine print/copyright

---

## 🎨 CSS Selectors for Semantic Elements

### Element Selectors
```css
/* Semantic element styling */
section { padding: 80px 10%; }
article { padding: 20px; }
header { position: fixed; }
footer { background: #0f0f17; }
nav { display: flex; }

/* Form elements */
fieldset { border: none; padding: 0; }
legend { font-weight: 600; }
label { font-weight: 500; }

/* List elements */
ul { list-style: none; }
li { display: list-item; }
dl { display: grid; gap: 8px; }
dt { font-weight: 600; }
dd { margin: 0; }

/* Figure elements */
figure { margin: 0; }
figcaption { padding: 20px; }
```

### Class Selectors (BEM Naming)
```css
/* Block */
.project-card { }

/* Element */
.project-card__image { }
.project-card__content { }

/* Modifier */
.project-card--active { }
.project-card--featured { }
```

---

## ♿ Accessibility Features

### ARIA Attributes

```html
<!-- Landmarks -->
<header role="banner">
<nav aria-label="Main Navigation">
<footer role="contentinfo">

<!-- Form accessibility -->
<label for="email">Email</label>
<input id="email" aria-label="Email address" />

<!-- Interactive elements -->
<button aria-label="Toggle menu" aria-expanded="false">
<div role="alert" aria-live="polite">Status message</div>

<!-- Menu structure -->
<ul role="menubar">
  <li role="none">
    <a role="menuitem">Link</a>
  </li>
</ul>

<!-- Lists and collections -->
<ul role="list">
  <li role="listitem">Item</li>
</ul>
```

### Keyboard Navigation

```html
<!-- Tab order is automatic for semantic elements -->
<a href="#home">Home</a>           <!-- Tabbable -->
<button>Click me</button>          <!-- Tabbable -->
<input type="text" />              <!-- Tabbable -->

<!-- Custom elements need explicit tabindex -->
<div tabindex="0" role="button">Custom button</div>
```

### Screen Reader Support

Semantic HTML automatically provides:
- Element landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`)
- Heading structure (`<h1>` → `<h2>` → `<h3>`)
- Form labels and descriptions
- List semantics
- Image alt text
- Link purposes

---

## 📊 Meta Tags for SEO & UX

```html
<head>
  <!-- Character encoding (required) -->
  <meta charset="UTF-8" />
  
  <!-- Viewport for responsive design (required) -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  
  <!-- Page description (shows in search results) -->
  <meta name="description" content="Professional portfolio..." />
  
  <!-- Author attribution -->
  <meta name="author" content="Neerati Raj Kamal" />
  
  <!-- Page title (visible in browser tab) -->
  <title>Neerati Raj Kamal - Portfolio</title>
</head>
```

---

## ✅ Semantic HTML Checklist

- [x] Used `<header>`, `<nav>`, `<section>`, `<article>`, `<footer>`
- [x] `<h1>` is the main page title (only one per page)
- [x] Headings follow logical order (h1 → h2 → h3)
- [x] Navigation uses `<nav>` and `<ul>`/<li>`
- [x] Forms use `<form>`, `<fieldset>`, `<legend>`, `<label>`
- [x] Form inputs have `name` and `id` attributes
- [x] Images have descriptive `alt` text
- [x] Contact info uses `<a href="mailto:">` and `<a href="tel:">`
- [x] Key-value data uses `<dl>`, `<dt>`, `<dd>`
- [x] Project showcase uses `<figure>` and `<figcaption>`
- [x] Skills list uses `<ul>` and `<li>`
- [x] Proper ARIA attributes for accessibility
- [x] Meta tags for SEO and responsiveness
- [x] Semantic button element, not div with onclick
- [x] No generic wrapper divs where semantic elements apply

---

## 🔄 Browser & Assistive Technology Support

All semantic elements used have excellent support:

| Element | Chrome | Firefox | Safari | Edge | Screen Readers |
|---------|--------|---------|--------|------|-----------------|
| `<header>` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `<nav>` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `<section>` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `<article>` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `<figure>` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `<figcaption>` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `<fieldset>` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `<legend>` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `<dl>`, `<dt>`, `<dd>` | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 📚 Resources

- [MDN: Semantic HTML](https://developer.mozilla.org/en-US/docs/Glossary/Semantic_HTML)
- [W3C: ARIA Overview](https://www.w3.org/WAI/standards-guidelines/aria/)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [HTML Standard](https://html.spec.whatwg.org/)

---

**Last Updated:** December 2025  
**Version:** 1.0.0
