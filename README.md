# animated-woman

## Edit the external script, not the duplicate text inside its tag

[index.html](index.html) specifies `src="main.js"` on a script tag that also contains a copy of script text. The browser uses the external source when `src` is present. For the checked-in wiring, edit [main.js](main.js), and check its request in DevTools if a change appears to do nothing.
