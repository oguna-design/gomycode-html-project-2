# Tasty Bites Menu: GoMyCode HTML Project 2

A basic restaurant menu webpage for a fictional restaurant called **Tasty Bites**, built with plain HTML for the GoMyCode Full-Stack Software Engineering program.

The point of this project is structure, not styling. There's no CSS here on purpose. It's about using the right HTML elements (headings, lists, paragraphs, and links) to organise content so it makes sense to both people and browsers.

---

## The Brief

GoMyCode asked for a restaurant menu page that:

1. Has a **title** that reflects the restaurant's name
2. Has a **heading for each menu section**: Appetizers, Main Courses, Desserts
3. Lists **at least three items** per section, each with a name and a short description
4. Uses an **unordered list** (`<ul>`) for each section
5. Ends with a **placeholder link** to a contact page

The starter code gave one item per section. The task was to add two more to each and make them my own.

---

## How Each Requirement Was Met

| Requirement | How it's done |
|---|---|
| Page title with restaurant name | `<title>Tasty Bites Menu</title>` in the `<head>`, plus a matching `<h1>` on the page |
| Heading per section | Three `<h2>` headings: Appetizers, Main Courses, Desserts |
| 3+ items per section | Each section has exactly 3 items (9 in total) |
| Name + description per item | Item name in `<strong>`, description in a `<p>` |
| Unordered list per section | Each section's items sit inside their own `<ul>`, one `<li>` per dish |
| Contact link at the bottom | `<a href="contact.html">Contact us for reservations</a>` (placeholder, page not built) |

---

## The Menu

I kept the starter items and added two of my own per section, with a few Kenyan favourites mixed in.

### Appetizers
| Dish | Description |
|---|---|
| Caprese Salad | Fresh tomatoes and mozzarella |
| Samosa Trio | Crispy pastry parcels stuffed with spiced beef |
| Coconut Prawns | Butterflied prawns in a crunchy coconut crust |

### Main Courses
| Dish | Description |
|---|---|
| Grilled Salmon | Salmon fillet seasoned and grilled to perfection |
| Nyama Choma Platter | Flame-grilled goat and beef, served with kachumbari and ugali |
| Butter Chicken | Tender chicken in a creamy tomato sauce |

### Desserts
| Dish | Description |
|---|---|
| Chocolate Fondue | Assorted fruits and marshmallows |
| Mango Panna Cotta | Silky vanilla cream |
| Spiced Chai Cheesecake | Baked cheesecake infused with cinnamon |

---

## Page Structure

This is the outline of the HTML. It's the same pattern three times, once per section:

```
<html>
├── <head>
│   ├── <meta charset>          ← character encoding
│   ├── <meta viewport>         ← scales properly on phones
│   └── <title>                 ← "Tasty Bites Menu" (shows in the browser tab)
└── <body>
    ├── <h1>                    ← restaurant name
    ├── <h2> Appetizers
    │   └── <ul>
    │       └── <li> × 3        ← <strong> name + <p> description
    ├── <h2> Main Courses
    │   └── <ul>
    │       └── <li> × 3
    ├── <h2> Desserts
    │   └── <ul>
    │       └── <li> × 3
    └── <p><a href="contact.html">   ← placeholder contact link
```

---

## Project Files

```
gomycode-html-project-2/
├── restaurant-menu.html   ← the menu page
└── README.md
```

---

## How to View It

1. Clone the repo:
   ```bash
   git clone https://github.com/oguna-design/gomycode-html-project-2.git
   ```
2. Open `restaurant-menu.html` in any browser.

No installs, no build step, no CSS. Just open the file.

> Note: clicking "Contact us for reservations" goes to a page that doesn't exist yet. The brief asked for a placeholder link only.

---

## What I Practised

- **Document setup:** `<!doctype html>`, `lang="en"`, charset and viewport meta tags
- **Heading hierarchy:** one `<h1>` for the page, `<h2>` for each section, so the page has a clear outline
- **Unordered lists:** using `<ul>` and `<li>` for groups of items where order doesn't matter
- **Nesting:** putting a `<strong>` and a `<p>` inside each `<li>` to pair a name with its description
- **Links:** using `<a href>` with a relative path to point at another page in the same folder

---

## Built With

- HTML5
- VS Code
- Git & GitHub

---

**Author:** Enoch Oguna · [GitHub](https://github.com/oguna-design)
