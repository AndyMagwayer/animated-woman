# animated-woman

## Give the play control a useful accessible name

[main.js](main.js) constructs the `button` dynamically, appends it to the document and registers its click handler, but sets neither its text nor an accessible name. If retaining a purely visual play icon, add an explicit name such as Play animation. Inspect the accessibility tree to verify the generated button can be identified without the artwork.
