# BudgetTechGuru

**BudgetTechGuru** is a static affiliate site for budget laptops and related deals.
The site uses plain HTML, CSS, and JavaScript, with product details loaded from
`Mysite/products-data.js` for the dynamic `Mysite/product.html?id=...` page.

## Live website

The GitHub Pages URL is:
<https://hero103.github.io/Ekka--budget/>

## Run locally

There is no package installation or build step. From the repository root, start
a local static server:

```bash
cd Mysite
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Product links such as
<http://localhost:8000/product.html?id=HP-Pavilion-15> work with the same server.

## Technologies

- HTML5
- CSS3
- JavaScript

## Project structure

- `Mysite/index.html` - home page
- `Mysite/new-laptops.html` - new laptop listings
- `Mysite/refurbished.html` - refurbished laptop listings
- `Mysite/clothing.html` - clothing deals
- `Mysite/categories.html` - category navigation
- `Mysite/product.html` - dynamic product detail template
- `Mysite/products-data.js` - product records and image paths
- `Mysite/images/` - shared and product images

GitHub Pages deployment is configured in `.github/workflows/static.yml` to publish
the contents of `Mysite/`; no `npm install` or build command is required.

## Notes

Some links in `Mysite/products-data.js` use placeholder Amazon URLs and should be
replaced with real affiliate URLs before production use.
