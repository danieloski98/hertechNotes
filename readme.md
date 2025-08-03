# Advanced CSS3 Teaching Guide for Intermediate Developers

## Table of Contents
1. [CSS Variables (Custom Properties)](#css-variables-custom-properties)
2. [CSS Flexibility and Browser Compatibility](#css-flexibility-and-browser-compatibility)
3. [CSS Transforms](#css-transforms)
4. [Advanced Icons Usage and Image Optimization](#advanced-icons-usage-and-image-optimization)
5. [AI in Advanced CSS](#ai-in-advanced-css)
6. [Practical Exercises](#practical-exercises)

---

## CSS Variables (Custom Properties)

### Overview
CSS Custom Properties (variables) allow you to store values that can be reused throughout your stylesheet, making maintenance easier and enabling dynamic theming.

### Basic Syntax
```css
:root {
  --primary-color: #3498db;
  --font-size-large: 1.5rem;
  --spacing-unit: 8px;
}

.element {
  color: var(--primary-color);
  font-size: var(--font-size-large);
  margin: calc(var(--spacing-unit) * 2);
}
```

### Advanced Techniques

#### 1. Scoped Variables
```css
.card {
  --card-padding: 16px;
  --card-radius: 8px;
  
  padding: var(--card-padding);
  border-radius: var(--card-radius);
}

.card--large {
  --card-padding: 24px;
  --card-radius: 12px;
}
```

#### 2. Fallback Values
```css
.element {
  color: var(--theme-color, #333); /* Falls back to #333 if --theme-color is undefined */
  font-size: var(--custom-size, var(--default-size, 16px)); /* Nested fallbacks */
}
```

#### 3. Dynamic Theming with JavaScript
```css
:root {
  --theme-primary: #3498db;
  --theme-secondary: #2ecc71;
}

[data-theme="dark"] {
  --theme-primary: #2980b9;
  --theme-secondary: #27ae60;
}
```

```javascript
// JavaScript to toggle themes
document.documentElement.setAttribute('data-theme', 'dark');
```

#### 4. Calculations and Complex Values
```css
:root {
  --base-size: 16px;
  --scale-ratio: 1.25;
  --content-width: 1200px;
}

.container {
  max-width: var(--content-width);
  font-size: calc(var(--base-size) * var(--scale-ratio));
  padding: calc(var(--base-size) / 2) calc(var(--base-size) * 1.5);
}
```

### Best Practices
- Use semantic naming conventions
- Group related variables in logical sections
- Document your custom properties
- Consider browser support for legacy projects

---

## CSS Flexibility and Browser Compatibility

### Modern Layout Systems

<!-- #### CSS Grid
```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
}

/* Advanced grid techniques */
.complex-grid {
  display: grid;
  grid-template-columns: [sidebar-start] 250px [sidebar-end main-start] 1fr [main-end];
  grid-template-rows: [header-start] auto [header-end content-start] 1fr [content-end];
}
``` -->

#### Flexbox Advanced Patterns
```css
.flex-container {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.flex-item {
  flex: 1 1 calc(33.333% - 1rem); /* Responsive flex items */
  min-width: 250px;
}

/* Centering techniques */
.perfect-center {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
}
```

### Browser Compatibility Strategies

#### Feature Queries
```css
.element {
  /* Fallback styles */
  display: block;
  width: 100%;
}

@supports (display: grid) {
  .element {
    display: grid;
    grid-template-columns: 1fr 1fr;
  }
}

@supports not (display: grid) {
  .element {
    display: flex;
    flex-wrap: wrap;
  }
}
```

#### Progressive Enhancement
```css
/* Base styles for all browsers */
.card {
  background: #fff;
  border: 1px solid #ddd;
  padding: 1rem;
}

/* Enhanced styles for modern browsers */
@supports (backdrop-filter: blur(10px)) {
  .card--glass {
    background: rgba(255, 255, 255, 0.8);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.2);
  }
}
```

#### Vendor Prefixes Management
```css
.element {
  -webkit-transform: translateX(100px);
  -moz-transform: translateX(100px);
  -ms-transform: translateX(100px);
  transform: translateX(100px);
  
  -webkit-transition: all 0.3s ease;
  -moz-transition: all 0.3s ease;
  transition: all 0.3s ease;
}
```

### Tools for Compatibility
- **Autoprefixer**: Automatically adds vendor prefixes
- **Can I Use**: Check browser support for CSS features
- **Modernizr**: Feature detection library
- **PostCSS**: CSS processing tool with plugins

---

## CSS Transforms

### 2D Transforms

#### Basic Transform Functions
```css
.transform-examples {
  /* Translation */
  transform: translate(50px, 100px);
  transform: translateX(50px);
  transform: translateY(100px);
  
  /* Rotation */
  transform: rotate(45deg);
  
  /* Scaling */
  transform: scale(1.5);
  transform: scaleX(0.8) scaleY(1.2);
  
  /* Skewing */
  transform: skew(10deg, 5deg);
  transform: skewX(10deg);
}
```

#### Combining Transforms
```css
.complex-transform {
  transform: translateX(100px) rotate(45deg) scale(1.2);
  transform-origin: center center; /* Change the pivot point */
}
```

### 3D Transforms

#### 3D Space Setup
```css
.container-3d {
  perspective: 1000px; /* Define the viewing distance */
  perspective-origin: center center;
}

.element-3d {
  transform-style: preserve-3d; /* Enable 3D positioning for children */
}
```

#### 3D Transform Functions
```css
.cube-face {
  /* 3D translations */
  transform: translateZ(100px);
  transform: translate3d(50px, 100px, 75px);
  
  /* 3D rotations */
  transform: rotateX(45deg);
  transform: rotateY(45deg);
  transform: rotateZ(45deg);
  transform: rotate3d(1, 1, 0, 45deg);
}
```

### Practical Transform Examples

#### Card Flip Effect
```css
.flip-card {
  width: 300px;
  height: 200px;
  perspective: 1000px;
}

.flip-card-inner {
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.flip-card:hover .flip-card-inner {
  transform: rotateY(180deg);
}

.flip-card-front,
.flip-card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
}

.flip-card-back {
  transform: rotateY(180deg);
}
```

#### Loading Spinner
```css
.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #3498db;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
```

### Performance Considerations
- Use `transform` instead of changing `position` properties
- Prefer `translate3d()` over `translate()` for hardware acceleration
- Use `will-change` property for frequently animated elements
- Avoid animating multiple properties simultaneously when possible

---

## Advanced Icons Usage and Image Optimization

### SVG Icons

#### Inline SVG Benefits
```html
<!-- Inline SVG allows CSS styling -->
<svg class="icon" viewBox="0 0 24 24">
  <path d="M12 2L2 7v10c0 5.55 3.84 10 9 10s9-4.45 9-10V7l-10-5z"/>
</svg>
```

```css
.icon {
  width: 24px;
  height: 24px;
  fill: currentColor; /* Inherits text color */
  transition: fill 0.3s ease;
}

.icon:hover {
  fill: #3498db;
}
```

#### SVG Icon Systems
```css
/* Icon sprite technique */
.icon {
  display: inline-block;
  width: 1em;
  height: 1em;
  stroke-width: 0;
  st