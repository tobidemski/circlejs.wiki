You can call specific methods on the circle object

## add()
Adds a new item to the circle.

## remove()
Removes the last item from circle.

## reset()
Resets the custom configuration to its initial configuration.

## rotate(deg)
Rotates the circle and sets the first item to the specified `deg`.

## setRadius(radius)
Sets the radius to the specified `radius`.

## resetRadius()
Resets the radius to the initial configuration value.

## refresh()
Reprints the current circle.

## startRotation()
Starts the rotation of the circle items.

## changeRotationDuration(seconds)
Change the rotation duration in seconds.

## stopRotation()
Stops the hole rotation and set the first item to the initial position.

## pauseRotation()
Pauses the current rotation and the current position

## on(event, handler)
Adds an handler to a specfic event (see [Events](events))

Example:

`circle.on('rotated.360', function () {
  console.log('rotated 360');
});`