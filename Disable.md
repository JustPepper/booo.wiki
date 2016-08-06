One of the features of **Booo** is disable any class in any function.

Let's say for example we are using Booo Grid:

### Stylus

```stylus
@import 'booo'

use-flex-grid()
```

### Output

```css
.grid {
  display: flex;
  color: true;
}
@media (max-width: 30em) {
  .grid {
    flex-direction: column;
  }
}
.grid .col {
  flex: 1;
}
.grid_top {
  align-items: flex-start;
}
.grid_bottom {
  align-items: flex-end;
}
.grid_center {
  align-items: center;
}
```

But in our project we are not using this classes ( ``.grid_center``, ``.grid_bottom``, ``.grid_top``) for some reason. With Booo we can simply disable any class passing the name of the class in  ``_disable`` option as a string.

## Example
```stylus
@import 'booo'

use-flex-grid({ _disable: 'grid_center,grid_bottom,grid_top' })
```

Output:
```css
.grid {
  display: flex;
  color: true;
}
@media (max-width: 30em) {
  .grid {
    flex-direction: column;
  }
}
.grid .col {
  flex: 1;
}
```
