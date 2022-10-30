Welcome to the circlejs wiki!

# Examples

## Javascript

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

## Markup 

**Circle with only items**

```html
<div class="circle example-circle">
    <div class="circle__items">
        <div class="circle__item circle__item--center">
            Item 1 centered in item
        </div>
    </div>
</div>
```

**Circle with connections and background and text not centered**

```html
<div class="circle example-circle">
    <div class="circle__items">
        <div class="circle__item">
            Item 1 text centered in item
        </div>
    </div>
    <div class="circle__connections"></div>
    <div class="circle__background"></div>
</div>
```