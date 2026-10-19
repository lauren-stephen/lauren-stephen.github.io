# lauren-stephen.github.io

Personal site. Plain HTML and CSS, no build step. Served by GitHub Pages from the default branch.

- `index.html`: the single page
- `cv.html`: CV stub
- `assets/style.css`: all styling, including light and dark mode

## Preview locally

```
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Add a writing entry

In `index.html`, find the `<ul class="entries">` list in the Writing section. Copy one `<li>` block and paste it at the top of the list:

```html
<li>
  <a href="https://example.com/your-article">Article title</a>
  <p>One-line description.</p>
</li>
```

Change the link, title, and description. Delete the placeholder entries once you have real ones.
