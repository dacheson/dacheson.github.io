# dacheson.github.io

Source for my personal site: [dacheson.github.io](https://dacheson.github.io).

Plain HTML and one stylesheet. No build step, no dependencies, no framework,
no CDN, no webfonts. The only JavaScript on the page is the virtualized grid
demo, which is written from scratch for this site and runs five thousand rows
with about thirty row elements in the document.

```
index.html       intro, the live grid, selected work, toolkit
styles.css       the whole stylesheet, shared by every page
case-studies/    four longer write-ups linked from the work section
```

To work on it locally, open `index.html` in a browser. Everything is relative,
so it works from the filesystem with no server.
