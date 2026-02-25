# HTML & CSS Exam Layout — Quick Cheat Sheet

## The Pattern (Same Every Time)

```
┌──────────────────────────────────┐
│            HEADER                │  ← <header>
├────────────────┬─────────────────┤
│   LEFT COLUMN  │  RIGHT COLUMN   │  ← <main> with display: flex
├────────────────┴─────────────────┤
│            FOOTER                │  ← <footer>
└──────────────────────────────────┘
```

## How to Use (3 Steps)

1. **Copy** `index.html` → rename it (e.g., `myexam.html`)
2. **Replace** every `CHANGE ME` with your content
3. **Open** in browser — done!

## Quick Reference: What Element to Use

| Need this?           | Use this HTML                         | CSS class         |
|----------------------|---------------------------------------|--------------------|
| Page title/banner    | `<h1>Title</h1>` inside `<header>`   | `.site-header`     |
| List of links        | `<ul><li><a href="#">Link</a></li></ul>` | `.nav-links`   |
| Bulleted list        | `<ul><li>Item</li></ul>`             | `.content-list`    |
| Contact form         | `<form><input><button></form>`       | `.content-form`    |
| Paragraph            | `<p>Text here</p>`                   | `.col-paragraph`   |
| Heading in column    | `<h2>Title</h2>`                     | `.col-heading`     |
| Colored/pink text    | `<div><p>Text</p></div>`             | `.highlight-text`  |
| Image                | `<img src="photo.jpg" alt="desc">`   | (inline style)     |
| Footer               | `<h2>Footer</h2><p>Description</p>`  | `.site-footer`     |

## Key CSS Concepts

| Concept        | What it does                                    | Example                    |
|----------------|-------------------------------------------------|----------------------------|
| `display: flex`| Makes children sit **side by side**             | `.content { display: flex }`|
| `flex: 1`      | Each child takes **equal width**                | `.left-col { flex: 1 }`    |
| `border`       | Draws a line around an element                  | `border: 4px solid #000`   |
| `padding`      | Space **inside** the border                     | `padding: 20px`            |
| `margin`       | Space **outside** the border                    | `margin-bottom: 4px`       |
| `margin: 0 auto`| **Centers** a block element horizontally       | `.wrapper { margin: 0 auto }`|
| `box-sizing: border-box` | Width **includes** padding + border  | `* { box-sizing: border-box }`|

## File Structure

```
htmlpractice/
├── style.css               ← Shared styles (don't change layout here)
├── index.html              ← Blank template (copy this for each exam)
├── example-contact.html    ← Example: Contact Container (Image 1)
├── example-profile.html    ← Example: Profile/About Me (Image 2)
└── GUIDE.md                ← This file
```

## Pro Tips

- **Don't memorize** — understand the PATTERN (header → flex columns → footer)
- **Read the comments** in `style.css` and `index.html` — they explain WHY things work
- **Change `flex: 1`** to `flex: 2` on a column to make it wider than the other
- **Practice by doing**: copy, rename, fill in, repeat
