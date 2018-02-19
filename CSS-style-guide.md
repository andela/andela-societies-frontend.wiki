# Class name convention

All class names should be descriptive and should follow BEM standards (http://getbem.com/introduction/). 
BEM stands for Block Element Modifier.

- A block is the outermost container of an element, eg a news card, navigation menu, modal, etc.
- An element is a subsection of a component e.g for the sake of a news card the elements would be header, title and footer.
- A modifier is a flag on a block or element. It allows us to specify different states for an element or a modifier.

All class names should adhere to the following format.
- `Block` or `Block--Modifier` (for blocks)
- `Block__Element` or `Block__Element--Modifier` (for elements)

### Examples
Assuming you are creating a card component to display a summary of an article.

#### Incorrect
This is incorrect because it is not descriptive and could lead to a class name conflict. This could be a card that displays anything.
```
<div class=“card”>…</div>
```
#### Correct
```
<div class=“newsCard”>…</div>
```
Or simply
```
<div class=“news”>…</div>
```
```
<div class=“news news--read”>
  <header class=“news__header”>
    <div class=“news__title”>…</div>
  </header>
</div>
```
### Important note:
- If a name for either a block, element or modifier contains more than two words, use camellias
- When writing CSS (OR SASS/SCSS), AVOID nesting. This is unnecessary because, with BEM, our class names will be unique. There is no need to rely on nesting for scoping CSS rules.
