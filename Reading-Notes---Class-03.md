### Handlebars.js
* handlbars.js is a powerful templating engine
* to add handlebars.js to your project download handlebars.js from https://handlebarsjs.com/ and then add a <script> tag in your html like this:
         <script src="handlebars-v2.0.0.js"></script>
* once you have your library in place you can write templates
* the recommended way of adding templates to your page is by including them in <script> tags with a special type. The type attribute is important, otherwise the browser will attempt to parse them as JavaScript (which they are not).
* templates contain HTML and text, mixed with Handlebars expressions. Expressions are wrapped in double or triple curly braces {{}}
* any data that you print out in an {{ }} expression, will automatically get HTML escaped by handlebars
* to print raw html use triple curly braces {{{}}}
* context - the object where properties you include in curly braces are looked up.
* every template has context
* helpers like #each or #with modify which object's information is getting passed
  ex) 
* helpers are JavaScript functions that you can call from your templates
* Block helpers are just like the regular ones, but they have an opening and a closing tag
* - these helpers can modify the HTML and content they are wrapped around

### Flexbox
**properties for the parent (flex container)**
* `display` defines a flex container (inline or block) and enables a flex context for all its direct children
 `.container {
  display: flex; /* or inline-flex */
}`
* `flex-direction` establishes the main-axis, thus defining the direction flex items are placed in the flex container
`.container {
  flex-direction: row | row-reverse | column | column-reverse;
}`
* By default, flex items will all try to fit onto one line. You can change that and allow the items to wrap as needed with `flex-wrap`
* `justify-content`  defines the alignment along the main axis.
* `align-items` defines the default behavior for how flex items are laid out along the cross axis on the current line. Think of it as the justify-content version for the cross axis (perpendicular to the main-axis).
