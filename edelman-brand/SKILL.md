---
name: edelman-brand
description: Apply Edelman LLC brand guidelines to visual content. Use when creating documents, presentations, web content, HTML, emails, social media graphics, reports, or any visual assets. Provides typography (Bebas Neue, Lato), color palette (#FFF200 yellow, #000000 black), and logo usage rules.
---

# Edelman Brand Guidelines

Expert guidance for applying Edelman LLC branding consistently across all visual content.

---

## Quick Reference

### Colors
| Color  | Hex       | RGB            | Usage                          |
|--------|-----------|----------------|--------------------------------|
| Yellow | `#FFF200` | 255, 242, 0    | Primary accent, logo, CTAs     |
| Black  | `#000000` | 0, 0, 0        | Backgrounds, body text         |
| Grey   | `#D8D8D6` | 216, 216, 214  | Borders, secondary elements    |
| White  | `#FFFFFF` | 255, 255, 255  | Backgrounds, text on dark      |

### Typography
| Element    | Font        | Weight   | Style    |
|------------|-------------|----------|----------|
| H1 Headers | Bebas Neue  | Bold     | ALL CAPS |
| H2 Headers | Bebas Neue  | Bold     | ALL CAPS |
| Body Text  | Lato        | Regular  | Normal   |
| Emphasis   | Lato        | Bold     | Normal   |
| Accent     | Lato        | Regular  | Italic   |

---

## Brand Overview

**Company:** Edelman LLC
**Industry:** HVAC/Home Services
**Brand Personality:** Bold, Professional, Trustworthy

### Visual Identity
- High-contrast yellow (#FFF200) on black creates instant recognition
- Arrow/pointing icon symbolizes direction and guidance
- Clean sans-serif typography maintains modern professional look

---

## Color Usage Guidelines

### Primary Combination
- **Yellow on Black**: Highest impact, use for headers, CTAs, key elements
- **Black on White**: Standard body text, documents
- **White on Black**: Reverse for dark sections

### Color Ratios
- Black: 60% (primary base)
- Yellow: 25% (accents, highlights)
- White: 10% (backgrounds, breathing room)
- Grey: 5% (borders, dividers)

### Do's
- Use yellow sparingly for maximum impact
- Maintain high contrast for accessibility
- Yellow works best on dark backgrounds

### Don'ts
- Avoid yellow text on white backgrounds (poor contrast)
- Don't use grey as primary color
- Never modify the yellow shade (#FFF200 is exact)

**See**: [COLORS.md](COLORS.md) for detailed color specifications

---

## Typography Guidelines

### Bebas Neue (Headers)
- Use for ALL headers (H1, H2)
- Always display in UPPERCASE
- Creates bold, impactful statements
- Great for short, punchy headlines

```html
<h1 style="font-family: 'Bebas Neue', sans-serif; text-transform: uppercase;">
  BOLD HEADLINE
</h1>
```

### Lato (Body)
- Use for paragraphs, captions, general content
- Clean, highly readable at all sizes
- Available weights: Regular, Bold, Italic

```html
<p style="font-family: 'Lato', sans-serif;">
  Body text content here.
</p>
```

### Font Loading (Web)
```html
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Lato:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
```

**See**: [TYPOGRAPHY.md](TYPOGRAPHY.md) for detailed font specifications

---

## Logo Usage

### Primary Logo
- Location: [assets/1 - Primary - Yellow with Black Outline.png](assets/1%20-%20Primary%20-%20Yellow%20with%20Black%20Outline.png)
- Yellow arrow icon + "EDELMAN" text on black rounded rectangle

### Clear Space
- Maintain minimum clear space equal to the height of the "E" in EDELMAN
- Never crowd the logo with other elements

### Minimum Size
- Print: 1 inch wide minimum
- Digital: 100px wide minimum

### Do's
- Use on dark backgrounds for maximum impact
- Maintain aspect ratio
- Use provided files only

### Don'ts
- Don't stretch or distort
- Don't change colors
- Don't add effects (shadows, glows, etc.)
- Don't place on busy backgrounds

---

## Application Examples

### Document Header
```html
<header style="background: #000000; padding: 20px;">
  <h1 style="font-family: 'Bebas Neue'; color: #FFF200; text-transform: uppercase; margin: 0;">
    DOCUMENT TITLE
  </h1>
</header>
```

### Email Template
```html
<table style="background: #FFFFFF; font-family: 'Lato', sans-serif;">
  <tr>
    <td style="background: #000000; padding: 15px;">
      <img src="logo.png" alt="Edelman" width="150">
    </td>
  </tr>
  <tr>
    <td style="padding: 20px; color: #000000;">
      <p>Body content here.</p>
    </td>
  </tr>
  <tr>
    <td style="background: #FFF200; padding: 15px; text-align: center;">
      <a href="#" style="font-family: 'Bebas Neue'; color: #000000; text-decoration: none; text-transform: uppercase;">
        CALL TO ACTION
      </a>
    </td>
  </tr>
</table>
```

### CSS Variables
```css
:root {
  /* Edelman Brand Colors */
  --edelman-yellow: #FFF200;
  --edelman-black: #000000;
  --edelman-grey: #D8D8D6;
  --edelman-white: #FFFFFF;

  /* Edelman Brand Fonts */
  --edelman-font-header: 'Bebas Neue', sans-serif;
  --edelman-font-body: 'Lato', sans-serif;
}
```

---

## Brand Assets

Reference files in the assets folder:
- **Style Guide**: [Brand Style Guide - Fonts & Typography.png](assets/Brand%20Style%20Guide%20-%20Fonts%20&%20Typography.png)
- **Logo**: [1 - Primary - Yellow with Black Outline.png](assets/1%20-%20Primary%20-%20Yellow%20with%20Black%20Outline.png)

---

## Checklist

Before finalizing any visual content, verify:

- [ ] **Yellow is #FFF200** - exact hex code
- [ ] **Headers use Bebas Neue** - uppercase style
- [ ] **Body uses Lato** - regular weight for readability
- [ ] **Sufficient contrast** - yellow on black, black on white
- [ ] **Logo has clear space** - not crowded
- [ ] **Consistent color ratios** - yellow as accent, not dominant

---

## Additional Resources

- [COLORS.md](COLORS.md) - Detailed color specifications
- [TYPOGRAPHY.md](TYPOGRAPHY.md) - Font specifications and examples
