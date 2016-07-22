Booo cames with a very simple grid system based on [Don’t Overthink It (Flexbox) Grids](https://css-tricks.com/dont-overthink-flexbox-grids/).

## Simple

#### Stylus:
```stylus
use-flex-grid()
```
#### Output:

```css
.grid {
  display: flex;
  flex-direction: row;
  height: inherit;
}
@media screen and (max-width: 480px) {
  .grid {
    flex-direction: column;
  }
}
.grid .col {
  flex: 1;
}
```

#### Html