<div align="center">

<!-- Animated Header using SVG -->
<img src="https://readme-typing-svg.demolab.com?font=Space+Mono&weight=700&size=52&pause=800&color=6C63FF&center=true&vCenter=true&width=600&height=100&lines=N+O+V+A+C+S+S;Next-Gen+CSS;Beyond+Bootstrap;Beyond+Tailwind" alt="NovaCSS"/>

<br/>

<!-- Badges Row -->
![Version](https://img.shields.io/badge/version-1.0.0-6C63FF?style=for-the-badge&logo=css3&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-43E6C8?style=for-the-badge)
![Size](https://img.shields.io/badge/size-~40KB-FF6584?style=for-the-badge)
![Dark Mode](https://img.shields.io/badge/Dark%20Mode-Native-7C74FF?style=for-the-badge&logo=halfmoon&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-zero-22C55E?style=for-the-badge)

<br/>

**Developed by [Demiyan Dissanayake](https://github.com/demiyan)**

*A next-generation CSS framework that blends utility-first speed with component-level power, adaptive dark mode, and zero external dependencies.*

---

</div>

## ✦ What is NovaCSS?

NovaCSS is a professional-grade, open-source CSS framework built from the ground up to surpass Bootstrap and Tailwind CSS. It combines a utility-first philosophy with a rich component library, adaptive dark mode via CSS Custom Properties, glassmorphism effects, and spring-eased animations — all in a single ~40KB file with zero dependencies.

---

## ⚡ Quick Start

**1. Link the stylesheet:**
```html
<link rel="stylesheet" href="nova.css">
```

**2. Use components immediately:**
```html
<!-- Button -->
<button class="nova-btn nova-btn-gradient">Get Started</button>

<!-- Card -->
<div class="nova-card">
  <div class="nova-card-body">
    <h3 class="nova-h3">Hello, NovaCSS!</h3>
    <p class="nova-lead">Build beautiful UIs fast.</p>
  </div>
</div>

<!-- Navbar -->
<nav class="nova-navbar">
  <a href="#" class="nova-navbar-brand">MyApp</a>
  <div class="nova-navbar-nav">
    <a href="#" class="nova-navbar-link nova-active">Home</a>
    <button class="nova-btn nova-btn-primary nova-btn-sm">Sign Up</button>
  </div>
</nav>
```

**3. Enable dark mode:**
```javascript
document.documentElement.dataset.theme = 'dark';   // enable
delete document.documentElement.dataset.theme;     // disable
```

**4. Customize with tokens:**
```css
:root {
  --nova-primary: #E91E63;   /* your brand color */
  --nova-accent:  #FFC107;   /* your accent */
  --nova-radius:  1rem;      /* rounder corners */
}
```

---

## 📊 Framework Comparison

| Feature | Bootstrap | Tailwind CSS | **NovaCSS ✦** |
|---|:---:|:---:|:---:|
| Dark Mode | Plugin | Variant classes | ✅ Native `data-theme` |
| Design Tokens | Sass variables | Config file | ✅ CSS Custom Properties |
| Glass Effects | ❌ | ❌ | ✅ Built-in |
| Grid System | 12-col only | Utility only | ✅ Both |
| Keyframe Animations | 2–3 | 4 | ✅ 8+ |
| Spring Easing | ❌ | ❌ | ✅ Built-in |
| Bundle Size (full) | ~150KB | ~30KB (purged) | ✅ ~40KB (full) |
| Zero Dependencies | ❌ | ❌ | ✅ Yes |
| Glassmorphism | ❌ | ❌ | ✅ Yes |
| Gradient Border | ❌ | ❌ | ✅ Yes |

---

## 🧩 Components

<div align="center">

| Component | Description |
|---|---|
| 🔲 **Buttons** | 10+ variants — primary, outline, ghost, glass, gradient, loading, pill |
| 🃏 **Cards** | Default, glass, gradient, glow, flat, raised variants with hover lift |
| 📝 **Forms** | Inputs, selects, textareas, checkboxes, radio, input groups |
| 🗂 **Navbar** | Sticky, frosted-glass navbar with active link states |
| 🔔 **Alerts** | Primary, success, warning, danger, info — with accent border |
| 🏷 **Badges** | Solid, outline, ghost, dot-notification variants |
| 💬 **Modal** | Animated with spring entrance, backdrop blur, multiple sizes |
| 🍞 **Toast** | Slide-in notifications — all 4 corners + top-center |
| 📋 **Tables** | Hover, striped, responsive scroll wrapper |
| 📑 **Tabs** | Underline tabs + pill tabs |
| ▼ **Accordion** | Smooth CSS animation, no JavaScript required |
| 👤 **Avatar** | Initials, image, stacked group |
| ▾ **Dropdown** | CSS-powered with scale animation |
| ⬜ **Skeleton** | Shimmer loader — text, circle, card variants |
| 💡 **Tooltip** | Pure CSS, `data-tip` attribute |
| ▓ **Progress** | Animated gradient bar with shimmer effect |

</div>

---

## 🎨 Design System

### Colors
```css
:root {
  --nova-primary:   #6C63FF;   /* Vibrant violet */
  --nova-secondary: #FF6584;   /* Accent pink */
  --nova-accent:    #43E6C8;   /* Teal glow */
  --nova-success:   #22C55E;
  --nova-warning:   #F59E0B;
  --nova-danger:    #EF4444;
  --nova-info:      #3B82F6;
}
```

### Typography Scale
```css
--nova-text-xs:   0.75rem    /* 12px */
--nova-text-sm:   0.875rem   /* 14px */
--nova-text-base: 1rem        /* 16px */
--nova-text-xl:   1.25rem    /* 20px */
--nova-text-4xl:  2.25rem    /* 36px */
--nova-text-6xl:  3.75rem    /* 60px */
```

### Spacing
```css
/* 8-point based scale */
--nova-space-1: 0.25rem   /* 4px  */
--nova-space-4: 1rem       /* 16px */
--nova-space-8: 2rem       /* 32px */
--nova-space-16: 4rem      /* 64px */
```

---

## ✨ Special Effects

```html
<!-- Glassmorphism -->
<div class="nova-glass nova-p-6">...</div>

<!-- Gradient Border -->
<div class="nova-border-gradient nova-p-4">...</div>

<!-- Gradient Background Mesh -->
<section class="nova-bg-mesh nova-py-20">...</section>

<!-- Gradient Text -->
<h1 class="nova-h1 nova-gradient-text">Beautiful Heading</h1>

<!-- Neon Glow Text -->
<span class="nova-neon">Glowing Text</span>

<!-- Frosted Glass Panel -->
<div class="nova-frosted nova-p-6">...</div>
```

---

## 🏗 Layout Examples

```html
<!-- Flexbox -->
<div class="nova-flex nova-items-center nova-justify-between nova-gap-4">
  <div>Left</div>
  <div>Right</div>
</div>

<!-- CSS Grid (auto-responsive) -->
<div class="nova-grid nova-grid-auto nova-gap-6">
  <div class="nova-card">Card 1</div>
  <div class="nova-card">Card 2</div>
  <div class="nova-card">Card 3</div>
</div>

<!-- 12-Column Grid -->
<div class="nova-grid nova-grid-12 nova-gap-4">
  <div class="nova-col-span-4">Sidebar</div>
  <div class="nova-col-span-8">Main Content</div>
</div>

<!-- Classic Row/Col -->
<div class="nova-row">
  <div class="nova-col-6">Half</div>
  <div class="nova-col-6">Half</div>
</div>
```

---

## 🌙 Dark Mode

NovaCSS uses a `data-theme` attribute for dark mode — no JavaScript library needed.

```html
<!-- HTML -->
<html data-theme="dark">

<!-- OR toggle with JS -->
<script>
  const toggle = () => {
    const isDark = document.documentElement.dataset.theme === 'dark';
    document.documentElement.dataset.theme = isDark ? '' : 'dark';
    localStorage.setItem('theme', isDark ? 'light' : 'dark');
  };

  // Restore on load
  const saved = localStorage.getItem('theme');
  if (saved) document.documentElement.dataset.theme = saved;
</script>

<!-- Or use the built-in toggle component -->
<div class="nova-theme-toggle" onclick="toggle()"></div>
```

---

## 🎬 Animations

```html
<!-- Built-in animation classes -->
<div class="nova-animate-fade-in">Fades in</div>
<div class="nova-animate-slide-up">Slides up with spring</div>
<div class="nova-animate-scale-in">Scales in</div>
<div class="nova-animate-float">Floats up and down</div>
<div class="nova-animate-spin">Spins (loading icon)</div>
<div class="nova-animate-bounce">Bounces</div>
<div class="nova-animate-pulse">Pulses (skeleton)</div>
<div class="nova-animate-ping">Ping (notification dot)</div>

<!-- Hover effects -->
<div class="nova-card nova-hover-lift">Lifts on hover</div>
<div class="nova-card nova-hover-grow">Grows on hover</div>
<div class="nova-card nova-hover-glow">Glows on hover</div>
```

---

## 📦 Complete Example Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My NovaCSS App</title>
  <link rel="stylesheet" href="nova.css">
</head>
<body>

  <!-- Navbar -->
  <nav class="nova-navbar">
    <a href="#" class="nova-navbar-brand">MyBrand</a>
    <div class="nova-navbar-nav">
      <a href="#" class="nova-navbar-link nova-active">Home</a>
      <a href="#" class="nova-navbar-link">About</a>
      <button class="nova-btn nova-btn-primary nova-btn-sm">Sign Up</button>
    </div>
  </nav>

  <!-- Hero -->
  <section class="nova-py-20 nova-bg-mesh nova-text-center">
    <div class="nova-container">
      <h1 class="nova-h1 nova-gradient-text nova-mb-4 nova-animate-slide-up">
        Build Faster. Look Better.
      </h1>
      <p class="nova-lead nova-mb-8 nova-animate-fade-in">
        The next-generation CSS framework.
      </p>
      <div class="nova-flex nova-justify-center nova-gap-4 nova-animate-scale-in">
        <button class="nova-btn nova-btn-gradient nova-btn-lg">Get Started</button>
        <button class="nova-btn nova-btn-outline nova-btn-lg">View Docs</button>
      </div>
    </div>
  </section>

  <!-- Cards Grid -->
  <section class="nova-py-16">
    <div class="nova-container">
      <div class="nova-grid nova-grid-3 nova-gap-6">
        <div class="nova-card nova-hover-lift">
          <div class="nova-card-body">
            <h3 class="nova-h5 nova-mb-2">⚡ Fast</h3>
            <p class="nova-text-muted">Zero dependencies, ~40KB bundle.</p>
          </div>
        </div>
        <div class="nova-card nova-card-glow nova-hover-lift">
          <div class="nova-card-body">
            <h3 class="nova-h5 nova-mb-2">🎨 Beautiful</h3>
            <p class="nova-text-muted">Built-in glass, neon, gradient effects.</p>
          </div>
        </div>
        <div class="nova-card nova-hover-lift">
          <div class="nova-card-body">
            <h3 class="nova-h5 nova-mb-2">◑ Dark Mode</h3>
            <p class="nova-text-muted">Native dark mode, zero config.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

</body>
</html>
```

---

## 📐 Responsive Breakpoints

| Name | Breakpoint | Use Case |
|---|---|---|
| xs (default) | < 640px | Mobile portrait |
| sm | ≥ 640px | Mobile landscape |
| md | ≥ 768px | Tablets |
| lg | ≥ 1024px | Laptops |
| xl | ≥ 1280px | Large desktops |
| 2xl | ≥ 1536px | Ultra-wide |

```html
<!-- Responsive visibility -->
<div class="nova-hide-sm">Only tablet+</div>
<div class="nova-show-sm">Only mobile</div>
```

---

## 📁 File Structure

```
nova.css
├── 1.  CSS Custom Properties (Design Tokens)
├── 2.  Reset & Base Styles
├── 3.  Typography
├── 4.  Layout — Container & Grid
├── 5.  Spacing Utilities
├── 6.  Display & Visibility
├── 7.  Buttons (10+ variants)
├── 8.  Cards (6 variants)
├── 9.  Forms & Inputs
├── 10. Navbar
├── 11. Alerts & Badges
├── 12. Modal
├── 13. Toast Notifications
├── 14. Table
├── 15. Progress & Skeleton
├── 16. Avatar
├── 17. Dropdown & Tooltip
├── 18. Tabs
├── 19. Accordion
├── 20. Utility Classes
├── 21. Animations & Keyframes
├── 22. Theme Toggle
├── 23. Special Effects (Glass, Neon, Frosted)
├── 24. Scroll & Interaction
└── 25. Print Styles
```

---

<div align="center">

## 🚀 Stats

![Components](https://img.shields.io/badge/Components-15-6C63FF?style=flat-square)
![Utilities](https://img.shields.io/badge/Utility%20Classes-300%2B-FF6584?style=flat-square)
![CSS Variables](https://img.shields.io/badge/CSS%20Variables-80%2B-43E6C8?style=flat-square)
![Animations](https://img.shields.io/badge/Animations-8%2B-F59E0B?style=flat-square)

---

## 📜 License

MIT License — free for personal and commercial use.

---

<img src="https://readme-typing-svg.demolab.com?font=Space+Mono&weight=700&size=18&pause=1000&color=6C63FF&center=true&vCenter=true&width=500&lines=Developed+by+Demiyan+Dissanayake;NovaCSS+v1.0.0;Beyond+Bootstrap.+Beyond+Tailwind." alt="Footer"/>

**⬡ NovaCSS** — *A framework built with passion to push CSS beyond the ordinary.*

</div>
