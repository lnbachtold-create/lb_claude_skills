# Edelman Color Palette

Complete color specifications for Edelman LLC brand identity.

---

## Primary Colors

### Edelman Yellow
```
Hex:  #FFF200
RGB:  255, 242, 0
HSL:  57°, 100%, 50%
CMYK: 0, 5, 100, 0
```

**Usage:**
- Primary brand accent
- Logo color
- Call-to-action buttons
- Highlights and emphasis
- Section dividers and borders

**Best Practices:**
- Use on black backgrounds for maximum impact
- Limit to 25% of visual area
- Perfect for drawing attention to key elements

---

### Edelman Black
```
Hex:  #000000
RGB:  0, 0, 0
HSL:  0°, 0%, 0%
CMYK: 0, 0, 0, 100
```

**Usage:**
- Primary background color
- Body text color
- Logo background
- Headers and titles

**Best Practices:**
- Use as dominant color (60% of visual area)
- Creates strong contrast with yellow
- Professional, bold appearance

---

## Secondary Colors

### Edelman Grey
```
Hex:  #D8D8D6
RGB:  216, 216, 214
HSL:  60°, 2%, 84%
CMYK: 0, 0, 1, 15
```

**Usage:**
- Borders and dividers
- Secondary backgrounds
- Subtle separators
- Input field borders

**Best Practices:**
- Use sparingly (5% of visual area)
- Good for creating visual hierarchy without competing with yellow
- Softens harsh black/white contrast when needed

---

### Edelman White
```
Hex:  #FFFFFF
RGB:  255, 255, 255
HSL:  0°, 0%, 100%
CMYK: 0, 0, 0, 0
```

**Usage:**
- Clean backgrounds
- Text on dark backgrounds
- Breathing room in designs
- Document backgrounds

**Best Practices:**
- Use for body content areas
- Creates clean, professional look
- Essential for readability

---

## Color Combinations

### High Impact (Primary)
| Background | Foreground | Use Case |
|------------|------------|----------|
| #000000    | #FFF200    | Headlines, CTAs, key messages |
| #000000    | #FFFFFF    | Body text on dark sections |
| #FFFFFF    | #000000    | Standard documents, body content |

### Accent (Secondary)
| Background | Foreground | Use Case |
|------------|------------|----------|
| #FFF200    | #000000    | Buttons, banners, alerts |
| #D8D8D6    | #000000    | Subtle backgrounds, disabled states |

---

## Accessibility

### Contrast Ratios (WCAG 2.1)

| Combination | Ratio | Level |
|-------------|-------|-------|
| Black on White (#000 / #FFF) | 21:1 | AAA |
| White on Black (#FFF / #000) | 21:1 | AAA |
| Yellow on Black (#FFF200 / #000) | 19.6:1 | AAA |
| Black on Yellow (#000 / #FFF200) | 19.6:1 | AAA |
| Black on Grey (#000 / #D8D8D6) | 12.6:1 | AAA |

### Avoid These Combinations
| Combination | Ratio | Issue |
|-------------|-------|-------|
| Yellow on White (#FFF200 / #FFF) | 1.07:1 | Fails all levels |
| Grey on White (#D8D8D6 / #FFF) | 1.5:1 | Fails all levels |

---

## CSS Implementation

### CSS Variables
```css
:root {
  --edelman-yellow: #FFF200;
  --edelman-black: #000000;
  --edelman-grey: #D8D8D6;
  --edelman-white: #FFFFFF;
}
```

### Tailwind Config
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        edelman: {
          yellow: '#FFF200',
          black: '#000000',
          grey: '#D8D8D6',
          white: '#FFFFFF',
        }
      }
    }
  }
}
```

### SCSS Variables
```scss
$edelman-yellow: #FFF200;
$edelman-black: #000000;
$edelman-grey: #D8D8D6;
$edelman-white: #FFFFFF;
```

---

## Print Specifications

### Pantone Equivalents
| Color | Pantone |
|-------|---------|
| Yellow (#FFF200) | Pantone Yellow C |
| Black (#000000) | Pantone Black C |

### CMYK for Print
| Color | C | M | Y | K |
|-------|---|---|---|---|
| Yellow | 0 | 5 | 100 | 0 |
| Black | 0 | 0 | 0 | 100 |
| Grey | 0 | 0 | 1 | 15 |
| White | 0 | 0 | 0 | 0 |

---

## Do's and Don'ts

### Do
- Use yellow as accent, not dominant color
- Maintain high contrast for readability
- Use black as primary background for brand impact
- Test colors in both print and digital formats

### Don't
- Use yellow text on white backgrounds
- Modify the yellow shade (#FFF200 is exact)
- Use grey as a primary color
- Create low-contrast combinations
- Add gradients or effects to brand colors
