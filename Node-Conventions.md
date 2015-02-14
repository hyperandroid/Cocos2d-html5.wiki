# Conventions

This page explains some engine conventions that will deeply affect core engine functionality.

## Positive rotation angle

When the positive y-axis points upwards (natural axis), positive rotations happen in a clockwise manner. This is not an error, just a convention. 
This convention can not be changed.

## Actions/Scheduler time unit

The default time scale will be measured in seconds. For example:

``` javascript
cc.scaleBy(1.5, 0, 1);
```

will change a Node's scale by incrementing its scaleY during 1.5 seconds.

The following code:

``` javascript
    cc.action.setTimeReferenceInSeconds();
    cc.action.setTimeReferenceInMillis();
```

will allow to change this convention, select time reference either in seconds or milliseconds.

This method calls must be issued before creating a Director object, otherwise odd results may occur.

## Renderer y-axis zero position

## Node anchors