# Contributing to Neerati Raj Kamal Portfolio

Thank you for your interest in contributing to this portfolio project! This document provides guidelines and instructions for contributing.

---

## 🤝 Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on the code, not the person
- Help others learn and grow

---

## 📋 How to Contribute

### 1. Fork the Repository
```bash
# Click "Fork" on GitHub to create your own copy
# Clone your fork locally
git clone https://github.com/YOUR_USERNAME/portfolio.git
cd portfolio
```

### 2. Create a Feature Branch
```bash
# Create a new branch for your feature
git checkout -b feature/your-feature-name

# Or for bug fixes
git checkout -b fix/bug-description
```

### 3. Make Your Changes
- Follow the code style guidelines (see below)
- Keep commits small and focused
- Write clear commit messages

### 4. Test Your Changes
```bash
# Start local server
python -m http.server 8000

# Test in browser: http://localhost:8000
# Test responsive design (F12 → Ctrl+Shift+M)
# Test on different browsers
```

### 5. Commit Your Changes
```bash
git add .
git commit -m "Add feature: clear description of changes"
```

### 6. Push to Your Fork
```bash
git push origin feature/your-feature-name
```

### 7. Create a Pull Request
- Go to GitHub
- Click "New Pull Request"
- Select your branch
- Add description of changes
- Submit for review

---

## 📝 Code Style Guidelines

### HTML
```html
<!-- Use semantic elements -->
<header>
<nav>
<section id="projects">
<footer>

<!-- Include ARIA labels for accessibility -->
<input aria-label="Your Name" required>

<!-- Proper indentation (2 spaces) -->
<div class="container">
  <div class="child">
    Content
  </div>
</div>
```

### CSS
```css
/* Use CSS variables for colors */
color: var(--primary-color);

/* Follow mobile-first approach */
@media (min-width: 600px) {
  /* tablet and up */
}

/* BEM-inspired naming */
.project-card { }
.project-card__image { }
.project-card--active { }

/* Group related styles */
/* Comments for sections */
/* ===== SECTION NAME ===== */
```

### JavaScript
```javascript
// Use const/let (not var)
const button = document.querySelector('.burger');
let isMenuOpen = false;

// Clear, descriptive variable names
const projectCardsContainer = document.querySelector('.project-grid');

// Arrow functions for callbacks
element.addEventListener('click', () => {
  // handle click
});

// Comment complex logic
// Toggle menu visibility on burger click
```

---

## 🎨 Design Principles

### Maintain Consistency
- Use existing color scheme (#6a5acd primary, #0f0f17 dark background)
- Follow established spacing scale
- Use consistent typography (Poppins font family)

### Mobile-First Design
- Start with mobile styles
- Add media queries for larger screens
- Test at all breakpoints: 360px, 600px, 900px, 1920px

### Accessibility
- Maintain color contrast ratios (≥ 4.5:1)
- Include ARIA labels on interactive elements
- Ensure keyboard navigation works
- Use semantic HTML elements

### Performance
- Minimize CSS/JS file sizes
- Optimize images (compress, use appropriate formats)
- Avoid unnecessary animations
- Keep JavaScript minimal

---

## 📂 File Structure

```
profilo/
├── index.html              # Main file - modify carefully
├── README.md              # Documentation
├── .gitignore             # Git rules
├── CONTRIBUTING.md        # This file
├── css/
│   ├── variables.css      # Color/spacing tokens
│   ├── style.css          # Main styles
│   └── responsive.css     # Media queries
├── js/
│   ├── navigation.js      # Menu & scroll
│   ├── form.js            # Form validation
│   └── upload.js          # Optional feature
└── Images/
    └── Project.png        # Project screenshot
```

---

## 🐛 Reporting Bugs

### Before Reporting
- Check if bug already exists (search issues)
- Try clearing browser cache
- Test in different browser
- Test on different devices

### Report Template
```
**Title:** Brief description of bug

**Description:** Detailed explanation

**Steps to Reproduce:**
1. Open page at [URL]
2. Navigate to [section]
3. Click on [element]
4. Observe [unexpected behavior]

**Expected Behavior:** What should happen

**Actual Behavior:** What actually happens

**Device/Browser:** Windows 10, Chrome 120.0

**Screenshots:** [If applicable]
```

---

## ✨ Suggesting Features

### Feature Request Template
```
**Title:** Brief feature description

**Problem:** What problem does this solve?

**Solution:** How should it work?

**Alternatives:** Other approaches considered?

**Additional Context:** Screenshots, examples, etc.
```

---

## 📚 Testing Checklist

Before submitting a pull request, test:

- [ ] Feature works as intended
- [ ] No console errors (F12 → Console)
- [ ] Responsive design at all breakpoints
- [ ] Form validation works
- [ ] Links navigate correctly
- [ ] Animations are smooth (no jank)
- [ ] Accessibility features work (keyboard nav, ARIA labels)
- [ ] Cross-browser compatibility (Chrome, Firefox, Safari)
- [ ] Mobile view looks good
- [ ] No performance issues (fast load, smooth scroll)

---

## 🚀 Types of Contributions

### ✅ Welcome Contributions
- Bug fixes
- Documentation improvements
- Accessibility enhancements
- Performance optimizations
- New project cards/examples
- Enhanced styling
- Better mobile experience

### ❌ Please Avoid
- Changing existing project structure dramatically
- Adding backend/server code (frontend only)
- Adding large dependencies
- Breaking responsive design
- Removing accessibility features

---

## 📋 Pull Request Checklist

Before submitting your PR:

- [ ] Branch name is descriptive (`feature/`, `fix/`)
- [ ] Commits have clear messages
- [ ] Code follows style guidelines
- [ ] No console errors or warnings
- [ ] Tested on multiple devices/browsers
- [ ] Responsive design maintained
- [ ] Accessibility not compromised
- [ ] Documentation updated if needed
- [ ] `.gitignore` respected (no node_modules, etc.)

---

## 🔄 Review Process

1. **Automated Checks** — GitHub runs basic checks
2. **Code Review** — Maintainer reviews your code
3. **Feedback** — Questions or change requests
4. **Updates** — You make requested changes
5. **Approval** — Merged into main branch

### What Reviewers Look For
- Code quality and style
- Performance implications
- Accessibility compliance
- Responsive design integrity
- Documentation clarity

---

## 💡 Development Tips

### Local Testing
```bash
# Start server
python -m http.server 8000

# Test responsive (DevTools)
F12 → Ctrl+Shift+M

# Test different breakpoints
- 360px (small mobile)
- 600px (mobile)
- 900px (tablet)
- 1920px (desktop)
```

### Common Issues & Fixes

**Menu not working on mobile:**
- Check burger menu has correct ID (`burgerMenu`)
- Ensure `navigation.js` is loaded
- Check console for errors

**Responsive layout broken:**
- Review media queries in `responsive.css`
- Check CSS Grid/Flexbox properties
- Verify `box-sizing: border-box` on all elements

**Form not validating:**
- Ensure `form.js` is loaded
- Check input IDs match script selectors
- Verify HTML structure

---

## 📞 Contact & Questions

- **Email:** neeratirajkamal0505@gmail.com
- **GitHub Issues:** Ask in issue tracker
- **Discussions:** Use GitHub Discussions

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the same MIT License as the project.

---

## 🎉 Thank You!

Your contributions help make this portfolio better for everyone. Thank you for your time and effort!

---

**Last Updated:** December 2025  
**Version:** 1.0.0
