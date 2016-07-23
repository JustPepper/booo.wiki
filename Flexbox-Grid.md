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
```html
<div class="grid">
     <div class="col">1</div>
     <div class="col">2</div>
     <div class="col">3</div>
</div>
```

## Gutters

#### Stylus:

```stylus
use-flex-grid({ gutters: true })
```

#### Css:

```css
.grid-gutters {
  display: flex;
  justify-content: space-between;
}
@media screen and (max-width: 480px) {
  .grid-gutters {
    flex-direction: column;
  }
}
.grid-gutters .col {
  width: 32.333333333333336%;
}
@media screen and (max-width: 480px) {
  .grid-gutters .col {
    width: 100%;
  }
}
```

```html
<div class="grid-gutters">
     <div class="col">1</div>
     <div class="col">2</div>
     <div class="col">3</div>
</div>
```

### Settings on gutters

```stylus
use-flex-grid({ gutters: true, columns: 3, space: 1% })
```

## All settings avaible

```stylus
// Default values
use-flex-grid({ 
    simple: true, 
    gutters: false, 
    columns: 3, 
    space: 1%,
    small: 480px
})
```
