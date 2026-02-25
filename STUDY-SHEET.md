# 📝 HTML & CSS STUDY SHEET

---

## PART 1: HTML BASICS

### What is HTML?
HTML = **HyperText Markup Language**
It defines the **structure** of a web page using **tags** (elements).

### Anatomy of an HTML Tag
```
Opening tag     Content      Closing tag
    ↓              ↓             ↓
   <p>      Hello World!       </p>
```
- Tags come in **pairs**: `<p>` opens, `</p>` closes
- Some tags are **self-closing** (no content inside): `<img>`, `<input>`, `<br>`, `<meta>`, `<link>`

### Attributes
Extra info added inside the opening tag:
```html
<a href="https://google.com" target="_blank">Click me</a>
    ↑                          ↑
  attribute="value"      attribute="value"
```
Common attributes:
| Attribute     | Used on        | What it does                          |
|---------------|----------------|---------------------------------------|
| `href`        | `<a>`          | URL the link goes to                  |
| `src`         | `<img>`        | Path/URL to the image file            |
| `alt`         | `<img>`        | Text shown if image fails to load     |
| `id`          | any element    | Unique identifier (one per page)      |
| `class`       | any element    | Group name for CSS styling            |
| `type`        | `<input>`      | Kind of input: text, email, password  |
| `placeholder` | `<input>`      | Gray hint text in empty fields        |
| `target`      | `<a>`          | `_blank` = open in new tab            |
| `for`         | `<label>`      | Links label to an input's `id`        |

---

## PART 2: HTML DOCUMENT STRUCTURE

Every HTML page follows this skeleton:

```html
<!DOCTYPE html>          ← Tells browser: "this is HTML5"
<html lang="en">         ← Root element (everything goes inside)
  <head>                 ← INVISIBLE stuff (metadata)
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>                 ← VISIBLE stuff (what users see)
    ...your content...
  </body>
</html>
```

### What goes in `<head>` (invisible):
| Tag                        | Purpose                              |
|----------------------------|--------------------------------------|
| `<meta charset="UTF-8">`   | Support all characters (ñ, ü, ♥)   |
| `<meta name="viewport" …>` | Makes page work on mobile           |
| `<title>`                  | Text on the browser tab              |
| `<link rel="stylesheet">`  | Connects an external CSS file        |

### What goes in `<body>` (visible):
All your headers, paragraphs, images, links, forms, etc.

---

## PART 3: SEMANTIC HTML ELEMENTS

**Semantic** = the tag's name describes its PURPOSE.
Using semantic tags is better than using `<div>` for everything.

| Semantic Tag   | Meaning                    | When to use                    |
|----------------|----------------------------|--------------------------------|
| `<header>`     | Top section / banner       | Page title, logo, nav bar      |
| `<nav>`        | Navigation                 | Group of links                 |
| `<main>`       | Primary content            | The main body of the page      |
| `<section>`    | A distinct section         | Each column, each topic area   |
| `<article>`    | Self-contained content     | Blog post, news article        |
| `<footer>`     | Bottom section             | Copyright, credits, links      |
| `<aside>`      | Side content               | Sidebar, related info          |

**Non-semantic** tags (no special meaning):
| Tag      | Use for                              |
|----------|--------------------------------------|
| `<div>`  | Generic block container (takes full width)  |
| `<span>` | Generic inline container (stays in the text flow) |

---

## PART 4: COMMON HTML ELEMENTS

### Headings
```html
<h1>Most important (use only ONE per page)</h1>
<h2>Sub-heading</h2>
<h3>Sub-sub-heading</h3>
<!-- goes up to <h6> -->
```

### Paragraphs & Text
```html
<p>A paragraph of text.</p>
<strong>Bold AND important</strong>    <!-- preferred over <b> -->
<em>Italic AND emphasized</em>         <!-- preferred over <i> -->
<br>                                   <!-- line break (self-closing) -->
```

### Links
```html
<a href="https://google.com">Go to Google</a>
<a href="page2.html">Another page</a>
<a href="#" target="_blank">Open in new tab</a>
```

### Images
```html
<img src="photo.jpg" alt="Description of photo" width="200">
```
- `src` = file path or URL
- `alt` = ALWAYS include (accessibility + fallback)
- Self-closing tag (no `</img>`)

### Lists
```html
<!-- Unordered (bullets) -->
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>

<!-- Ordered (numbers) -->
<ol>
  <li>First</li>
  <li>Second</li>
</ol>
```

### Forms
```html
<form>
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" placeholder="Enter name">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <label for="msg">Message:</label>
  <textarea id="msg" name="msg" rows="3"></textarea>

  <button type="submit">Submit</button>
</form>
```

**Input types cheat sheet:**
| `type=""`   | What it shows           |
|-------------|-------------------------|
| `text`      | Single-line text box    |
| `email`     | Text box (validates @)  |
| `password`  | Hidden-character box    |
| `number`    | Number-only box         |
| `checkbox`  | ☐ Check box             |
| `radio`     | ○ Radio button          |
| `submit`    | Submit button           |

---

## PART 5: CSS BASICS

### What is CSS?
CSS = **Cascading Style Sheets**
It controls the **look** (colors, sizes, layout) of HTML elements.

### 3 Ways to Add CSS

```
1. EXTERNAL (best — reusable across pages)
   <link rel="stylesheet" href="style.css">

2. INTERNAL (in <head>, only for that page)
   <style> p { color: red; } </style>

3. INLINE (on one element only — avoid if possible)
   <p style="color: red;">Text</p>
```

### CSS Rule Anatomy
```css
selector {
  property: value;
  property: value;
}
```
```
  h1     {   color:    blue;  }
   ↑          ↑         ↑
 "what       "what     "what
 to style"  to change" to change it to"
```

---

## PART 6: CSS SELECTORS

| Selector           | Targets                        | Example              |
|--------------------|--------------------------------|----------------------|
| `element`          | All of that element            | `p { }`              |
| `.class`           | Elements with that class       | `.box { }`           |
| `#id`              | The ONE element with that id   | `#header { }`        |
| `*`                | Everything                     | `* { margin: 0; }`   |
| `parent child`     | child INSIDE parent            | `.box p { }`         |
| `element:hover`    | When mouse hovers over it      | `a:hover { }`        |
| `el1, el2`         | Both el1 AND el2               | `h1, h2 { }`         |

### Class vs ID
- **Class** (`.name`): reusable, many elements can share it
- **ID** (`#name`): unique, only ONE element should have it
- Use **class** for styling, **id** for forms and JavaScript

---

## PART 7: THE BOX MODEL ⬜

**Every HTML element is a BOX.** The box has 4 layers:

```
┌─────────────────────────── MARGIN (outside space) ──┐
│  ┌───────────────────── BORDER (the outline) ─────┐ │
│  │  ┌─────────────── PADDING (inside cushion) ──┐ │ │
│  │  │                                           │ │ │
│  │  │              CONTENT                      │ │ │
│  │  │         (text, image, etc.)               │ │ │
│  │  │                                           │ │ │
│  │  └───────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

| Layer     | What it is                | CSS property     |
|-----------|---------------------------|------------------|
| Content   | The actual text/image     | `width`, `height`|
| Padding   | Space INSIDE the border   | `padding`        |
| Border    | The outline/edge          | `border`         |
| Margin    | Space OUTSIDE the border  | `margin`         |

### Important: `box-sizing`
```css
* { box-sizing: border-box; }
```
- **Without it**: width = content ONLY (padding + border added extra)
- **With it**: width = content + padding + border (much easier!)
- **Always use `border-box`!**

### Shorthand for margin/padding
```css
padding: 10px;                /* all 4 sides */
padding: 10px 20px;           /* top/bottom  left/right */
padding: 10px 20px 30px;      /* top  left/right  bottom */
padding: 10px 20px 30px 40px; /* top  right  bottom  left (clockwise) */
```

---

## PART 8: CSS LAYOUT — FLEXBOX 💪

Flexbox is how you put elements **side by side**.

### How it works:
1. Set `display: flex` on the **PARENT**
2. The **CHILDREN** automatically line up in a row

```css
.parent {
  display: flex;     /* children go side by side */
  gap: 10px;         /* space between children */
}

.child {
  flex: 1;           /* each child takes equal space */
}
```

### Visual example:
```
WITHOUT flex:          WITH flex:
┌──────────┐          ┌────┐ ┌────┐ ┌────┐
│  Child 1 │          │ C1 │ │ C2 │ │ C3 │
├──────────┤          └────┘ └────┘ └────┘
│  Child 2 │          (all in one row!)
├──────────┤
│  Child 3 │
└──────────┘
(stacked vertically)
```

### Controlling column widths:
```css
.left  { flex: 1; }   /* 1 part  → 50% each */
.right { flex: 1; }

.left  { flex: 2; }   /* 2 parts → 66% left, 33% right */
.right { flex: 1; }
```

---

## PART 9: COMMON CSS PROPERTIES

### Text & Font
| Property          | What it does               | Example                    |
|-------------------|----------------------------|----------------------------|
| `color`           | Text color                 | `color: #000;`             |
| `font-size`       | Text size                  | `font-size: 1.5rem;`       |
| `font-weight`     | Boldness                   | `font-weight: bold;`       |
| `font-style`      | Italic                     | `font-style: italic;`      |
| `font-family`     | Font type                  | `font-family: Arial;`      |
| `text-align`      | Horizontal alignment       | `text-align: center;`      |
| `text-transform`  | Change case                | `text-transform: uppercase;`|
| `text-decoration` | Underline etc.             | `text-decoration: none;`   |
| `line-height`     | Space between lines        | `line-height: 1.6;`        |

### Size & Spacing
| Property      | What it does                  | Example              |
|---------------|-------------------------------|----------------------|
| `width`       | Element width                 | `width: 100%;`       |
| `max-width`   | Maximum width (won't grow beyond) | `max-width: 800px;` |
| `min-height`  | Minimum height               | `min-height: 250px;` |
| `padding`     | Inside spacing               | `padding: 20px;`     |
| `margin`      | Outside spacing              | `margin: 0 auto;`    |

### Visual
| Property           | What it does         | Example                       |
|--------------------|----------------------|-------------------------------|
| `background-color` | Background fill      | `background-color: #f5f5f5;`  |
| `border`           | Outline              | `border: 4px solid #000;`     |
| `cursor`           | Mouse cursor style   | `cursor: pointer;`            |
| `list-style`       | Bullet style         | `list-style: none;`           |

### Layout
| Property      | What it does                       | Example           |
|---------------|------------------------------------|--------------------|
| `display`     | How element behaves                | `display: flex;`   |
| `flex`        | How flex child takes space         | `flex: 1;`         |
| `gap`         | Space between flex children        | `gap: 4px;`        |

---

## PART 10: CSS UNITS

| Unit   | Type      | Meaning                            | Example          |
|--------|-----------|------------------------------------|------------------|
| `px`   | Fixed     | Exact pixels                       | `font-size: 16px` |
| `rem`  | Relative  | × root font size (usually 16px)    | `2rem = 32px`    |
| `em`   | Relative  | × parent's font size               | `1.5em`          |
| `%`    | Relative  | % of parent element                | `width: 100%`    |
| `vw`   | Relative  | % of viewport (screen) width       | `100vw`          |
| `vh`   | Relative  | % of viewport (screen) height      | `100vh`          |

**Rule of thumb:** Use `rem` for fonts, `%` for widths, `px` for borders.

---

## PART 11: CENTERING CHEAT SHEET

| What to center      | How                                      |
|----------------------|------------------------------------------|
| Text inside a box   | `text-align: center;`                    |
| A block element     | `margin: 0 auto;` (needs a set width)   |
| Flex children       | `justify-content: center;` (horizontal)  |
|                      | `align-items: center;` (vertical)       |

---

## PART 12: THE EXAM LAYOUT PATTERN 🎯

This is the pattern you'll use for every exam:

```
STRUCTURE:                    HTML:                         CSS:
┌───────────────┐        <header>                    border, padding, text-align
│    HEADER     │          <h1>Title</h1>
├───────┬───────┤        <main class="content">      display: flex, gap
│ LEFT  │ RIGHT │          <section class="left-col">  flex: 1, border
│       │       │          <section class="right-col"> flex: 1, border
├───────┴───────┤
│    FOOTER     │        <footer>                    border, padding, text-align
└───────────────┘
```

### Steps to build it:
1. Write the HTML skeleton (`<!DOCTYPE>`, `<html>`, `<head>`, `<body>`)
2. Add the wrapper `<div class="wrapper">`
3. Add `<header>` → `<main>` → `<footer>` inside wrapper
4. Inside `<main>`, add two `<section>` elements (left + right)
5. Link to `style.css` — the layout appears automatically
6. Fill in your content inside each section

---

## QUICK RECALL TIPS

```
HTML = STRUCTURE (what things are)
CSS  = STYLE (what things look like)

<header> <main> <footer> = semantic layout tags
display: flex             = side-by-side columns
flex: 1                   = equal width
border: 4px solid #000    = thick black outline
padding                   = space INSIDE
margin                    = space OUTSIDE
box-sizing: border-box    = predictable sizing
margin: 0 auto            = center a block
```

**Good luck on your exam! 💪**
