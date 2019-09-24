## EJS 

Templating language for Node applications

Similar to liquid, really is JS's version of liquid. 

Allows easier generation of HTML with variables, partials, etc.

Template code typically goes inside <% these things %>

Like
`<% include FILENAME %>`

Each page template is a JS object. That means we can have our JS generate a page via template pass it arguments like `<%= argumentName %>` that go in the page.

and forEach loops!

`<ul>`
    `<% array.forEach(function(arrItem) { %>`
        `<li class=""><%= item.property %> - <%= property.value %></li>`
    `<% }); %> << this is kinda nasty tho`
`</ul>`

## Google Books

https://developers.google.com/books/docs/v1/using#WorkingVolumes

Get books! Giant book objects to traverse and love.

Needs OAuth, so that'll be fun.
And of course needs to be enabled in the dev console (done)
