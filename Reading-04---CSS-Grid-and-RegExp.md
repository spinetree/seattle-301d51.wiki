CSS Grid:
------------------
Better than floats and tbh more intuitive than flexbox


display:grid on parent container

grid-column or grid-row: start/end on child container. Defines where the element starts/ends but isn't inclusive of the cells, so grid-column: 2 3 starts *after* the first column and ends *before* the 4th (you're telling it what lines to start/end on not how many grid units wide to be)

grid-area: start/end start/end = shorthand = (column / column / row / row)

grid-gap: padding between

grid-template: defines the grid column widths (fr = flexible unit that can be used)

grid-template-area: give them names and make this real easy (can just put all this in the layout.css file!)

Regular Expressions!
--------------------
- Ways of making patterns to match in strings etc. Essential for doing things like detecting email addresses, validating forms, making sure passwords match certain criteria

- Huge source of nerd cred if you get good at 'em

- generally the same across languages - PHP regexps are the same as JS etc. (some languages prolly mess this up but they're the closest to a universal language we've got)

- https://regexr.com/ and other similar tools really good for this, and tbh you often end up doing copypasta for these, but you're cool if you can make 'em work anyway. 
