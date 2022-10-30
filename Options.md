You can provide options to set default values or the circle.

## classes (object)
If you want to use different classes for the component you can specify the following:
- item (default: circle__item)
- items: (default: circle__items)
- connection: (default: circle__connection)
- connections: (default: circle__connections)
- background: (default: circle__background)

⚠️ _If you change the default classes the core styling does not work anymore._

## radius
default: 200

You can set the initial radius for an circle item.  
This parameter accept an function, number or string (should be a number).  
If you provide a function the first parameter will be a list of the current items.  

## startAngle
default: `function (items) { return items.length == 4 ? 'top-left' : 'top'; }`

You can set the initial angle for the first circle item.  
This parameter accept a function, number or string.  
If you provide a function the first parameter will be a list of the current items.

Supported string values: top, top-left, top-right, right, left, bottom, bottom-left, bottom-right

## clockwise
default: true

If the rotation should be clockwise or counter clockwise

## center
default: null

Supported values: null, center, full-center  
If the circle html should be left aligned, centered or full centered

null: left aligned  
center: centered the circle itself with margin-left/right  
full-center: full width of the available window and calculates the position based on the available space

## enableRotation
default: false

If the rotation should be enabled

## rotationDuration
default: 3000 _(3 seconds)_

Rotation duration in milliseconds for a full circle of an item

## includeItemSizeInBackground
default: false

If the diameter background should include the items or not

## loglevel
default: error

To debug certain issues in the console