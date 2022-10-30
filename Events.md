You can register to events which are fired in specific cases.


## refresh
Refresh events are called when something needs to reprinted with new data.

### refresh.started
Is called when refresh is started

### refresh.finished
Is called when refresh is finished

## item
Item events are called when something happens with items.

### item.added
Is called when a new item was added.
Parameters: object
1. object.item = Contains the new added item
2. object.length = Contains the new circle items length

### item.deleted
Is called when an existing item was removed.

## reset
Reset events are called when the settings are reseted. (see [reset method](Methods#reset))

### reset.started
Is called when an the reset started.

### reset.finished
Is called when an the reset finished.

## rotated
Rotation events are called when the circle rotated a specific degree.

### rotated.180
Is called when the circle rotated 180 degree.

### rotated.360
Is called when the circle rotated 360 degree.