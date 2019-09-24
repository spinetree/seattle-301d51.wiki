## Partials!

- include files in other files, things like headers, footers that are reused on many kinds of pages

- useful in reducing the parts of your page you need to look at to just what's unique to that page (vs. giant header full of meta for facebook og etc.)

use <% include ('pathTo/file) %/> to include

Important!
<%- vs. <% = unescaped include - useful if you're using a partial that you want to do some templating in.