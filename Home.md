Welcome to the circlejs wiki!

# Examples:

**Radius based on media query**

```javascript
import Circle from '@tobidemski/circlejs';

let circle = new Circle('.example-circle', { radius: getRadius });

function getRadius(items) {
  if (window.matchMedia('(max-width: 1023px)').matches) {
    return 105;
  }

  return 230;
}
```


**Item position based on item count**

```javascript
import Circle from '@tobidemski/circlejs';

let circle = new Circle('.example-circle', { startAngle: getAngle });

function getAngle(items) {
  return items.length == 4 ? 'top-left' : 180;
}
```
