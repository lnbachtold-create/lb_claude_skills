# Edelman Typography

Complete typography specifications for Edelman LLC brand identity.

---

## Font Families

### Bebas Neue (Headers)

**Purpose:** Primary header font for bold, impactful headlines

**Characteristics:**
- Sans-serif display typeface
- Condensed proportions
- Strong vertical emphasis
- Best used in ALL CAPS

**Usage:**
- H1 main headers
- H2 subheaders
- Hero text
- Call-to-action text
- Banner headlines

**Weights Available:**
- Regular (400) - Primary use

**Loading:**
```html
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&display=swap" rel="stylesheet">
```

```css
font-family: 'Bebas Neue', sans-serif;
```

---

### Lato (Body)

**Purpose:** Primary body font for clean, readable content

**Characteristics:**
- Sans-serif humanist typeface
- Open, friendly feel
- Excellent readability at all sizes
- Versatile weight options

**Usage:**
- Body paragraphs
- Captions
- Navigation
- Form labels
- General text content

**Weights Available:**
| Weight | Name | Usage |
|--------|------|-------|
| 400 | Regular | Body text, paragraphs |
| 700 | Bold | Emphasis, subheadings |
| 400 Italic | Italic | Accents, quotes |

**Loading:**
```html
<link href="https://fonts.googleapis.com/css2?family=Lato:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
```

```css
font-family: 'Lato', sans-serif;
```

---

## Type Hierarchy

### Recommended Sizes

| Element | Font | Size (Desktop) | Size (Mobile) | Weight | Transform | Letter Spacing |
|---------|------|----------------|---------------|--------|-----------|----------------|
| H1 | Bebas Neue | 48-72px | 32-48px | 400 | uppercase | 0.02em |
| H2 | Bebas Neue | 36-48px | 24-32px | 400 | uppercase | 0.02em |
| H3 | Lato | 24-30px | 20-24px | 700 | none | 0.02em |
| H4 | Lato | 18-24px | 16-20px | 700 | none | 0.02em |
| Body | Lato | 16-18px | 14-16px | 400 | none | normal |
| Caption | Lato | 12-14px | 12px | 400 | none | normal |
| Button | Bebas Neue | 16-20px | 14-18px | 400 | uppercase | 0.05em |

### Line Heights
| Element | Line Height |
|---------|-------------|
| Headers (Bebas) | 1.1 - 1.2 |
| Body (Lato) | 1.5 - 1.6 |
| Captions | 1.4 |

---

## CSS Implementation

### CSS Variables
```css
:root {
  /* Font Families */
  --font-header: 'Bebas Neue', sans-serif;
  --font-body: 'Lato', sans-serif;

  /* Font Sizes */
  --text-xs: 0.75rem;    /* 12px */
  --text-sm: 0.875rem;   /* 14px */
  --text-base: 1rem;     /* 16px */
  --text-lg: 1.125rem;   /* 18px */
  --text-xl: 1.25rem;    /* 20px */
  --text-2xl: 1.5rem;    /* 24px */
  --text-3xl: 1.875rem;  /* 30px */
  --text-4xl: 2.25rem;   /* 36px */
  --text-5xl: 3rem;      /* 48px */
  --text-6xl: 4.5rem;    /* 72px */

  /* Line Heights */
  --leading-tight: 1.1;
  --leading-snug: 1.2;
  --leading-normal: 1.5;
  --leading-relaxed: 1.6;

  /* Letter Spacing */
  --tracking-headers: 0.02em;
}
```

### Base Styles
```css
/* Reset and base */
body {
  font-family: var(--font-body);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  color: var(--edelman-black);
}

/* Headers */
h1, h2 {
  font-family: var(--font-header);
  text-transform: uppercase;
  line-height: var(--leading-tight);
  color: var(--edelman-yellow);
  letter-spacing: var(--tracking-headers);
}

h1 {
  font-size: var(--text-5xl);
}

h2 {
  font-size: var(--text-4xl);
}

h3, h4 {
  font-family: var(--font-body);
  font-weight: 700;
  line-height: var(--leading-snug);
  letter-spacing: var(--tracking-headers);
}

h3 {
  font-size: var(--text-2xl);
}

h4 {
  font-size: var(--text-xl);
}

/* Body text */
p {
  margin-bottom: 1rem;
}

/* Emphasis */
strong, b {
  font-weight: 700;
}

em, i {
  font-style: italic;
}

/* Buttons */
.btn {
  font-family: var(--font-header);
  text-transform: uppercase;
  font-size: var(--text-lg);
  letter-spacing: 0.05em;
}
```

---

## HTML Examples

### Page Header
```html
<header style="background: #000000; padding: 40px 20px;">
  <h1 style="
    font-family: 'Bebas Neue', sans-serif;
    font-size: 48px;
    color: #FFF200;
    text-transform: uppercase;
    line-height: 1.1;
    letter-spacing: 0.02em;
    margin: 0;
  ">
    MAIN HEADLINE
  </h1>
  <h2 style="
    font-family: 'Bebas Neue', sans-serif;
    font-size: 24px;
    color: #FFFFFF;
    text-transform: uppercase;
    line-height: 1.2;
    letter-spacing: 0.02em;
    margin: 10px 0 0;
  ">
    SUPPORTING SUBHEADLINE
  </h2>
</header>
```

### Content Section
```html
<section style="padding: 40px 20px; font-family: 'Lato', sans-serif;">
  <h3 style="
    font-size: 24px;
    font-weight: 700;
    color: #000000;
    letter-spacing: 0.02em;
    margin-bottom: 16px;
  ">
    Section Title
  </h3>
  <p style="
    font-size: 16px;
    line-height: 1.6;
    color: #000000;
  ">
    Body text content goes here. Use <strong>bold</strong> for emphasis
    and <em>italic</em> for accents.
  </p>
</section>
```

### Call to Action Button
```html
<a href="#" style="
  display: inline-block;
  font-family: 'Bebas Neue', sans-serif;
  font-size: 18px;
  text-transform: uppercase;
  color: #000000;
  background: #FFF200;
  padding: 12px 32px;
  text-decoration: none;
  letter-spacing: 0.05em;
">
  TAKE ACTION
</a>
```

---

## Fallback Fonts

When Bebas Neue or Lato are unavailable, use these fallbacks:

### Bebas Neue Fallbacks
```css
font-family: 'Bebas Neue', 'Impact', 'Arial Black', sans-serif;
```

### Lato Fallbacks
```css
font-family: 'Lato', 'Helvetica Neue', 'Arial', sans-serif;
```

---

## Do's and Don'ts

### Do
- Use Bebas Neue ONLY for headers (H1, H2, buttons)
- Keep Bebas Neue text in UPPERCASE
- Use Lato for all body content
- Maintain consistent hierarchy
- Test readability at different sizes

### Don't
- Use Bebas Neue for body paragraphs
- Mix other fonts into the brand
- Use Bebas Neue in lowercase
- Make body text smaller than 14px
- Stretch or compress fonts
- Use thin/light weights for important text
