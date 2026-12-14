# CS50W Project 0: Search

A Google-style search site built with HTML and CSS, as Project 0 of [CS50's Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/).

## Overview

The site has three pages. Each one sends the user's query to Google's real search engine, so no backend is needed.

| Page | Description |
|------|-------------|
| `index.html` | Main search page with a search box, a **Google Search** button and an **I'm Feeling Lucky** button. |
| `image.html` | Image search page that sends the query to Google Images. |
| `advanced.html` | Advanced search form with extra filters (exact phrase, excluded words, file type, and more). |

## Features

- Search page that links to Google's search results
- Dedicated image search
- Advanced search with multiple filters
- Navigation links between all pages
- Responsive layout that adapts to phones, tablets and desktops (CSS media queries)
- Clean, simple styling in a single stylesheet (`styles.css`)

## Project Structure

```
cs50w-project0-search/
├── index.html
├── image.html
├── advanced.html
├── styles.css
└── README.md
```

## Technologies

- HTML5
- CSS3 (Flexbox, media queries)

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Natsudragnil777/cs50w-project0-search.git
   ```
2. Open the project folder.
3. Open `index.html` in any web browser.

No installation or dependencies are required.

## What I Learned

- Structuring a multi-page site with semantic HTML
- Building forms that submit queries via GET requests
- Styling and positioning elements with CSS
- Making a layout responsive with media queries

## Acknowledgements

This project is part of the CS50W course by Harvard University. See the [project specification](https://cs50.harvard.edu/web/2020/projects/0/search/) for details.