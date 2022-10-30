Welcome to the circlejs wiki!

Examples:

Radius based on media query:

`import Circle from '@tobidemski/circlejs';`

`let circle = new Circle('.example-circle', { startAngle: 'top', clockwise: false, center: null, radius: getRadius, enableRotation: false });`

`function getRadius(items) {`
  `if (window.matchMedia('(max-width: 1023px)').matches) {`
    `return 105;`
  `}`

  `return 230;`
`}`