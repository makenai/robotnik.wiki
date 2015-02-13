A list of blocks we'd like to create for Robotnik, organized by component. 

See also:
* [Johnny-Five Docs](https://github.com/rwaldron/johnny-five/wiki) for list of supported components
* [Defining Blocks](https://developers.google.com/blockly/custom-blocks/defining-blocks) to learn how Blockly blocks are made

The convention I'll use is `[ name ]` to represent a variable field, and `{ }` to represent a nested code block.

For example:

![annotated block](http://makenai.github.io/robotnik/assets/block-example.png)

Would be described as:

`while [ color ] button is pressed { } otherwise { }`

## Timer

This could be built on [Temporal](https://github.com/rwaldron/temporal) to define timed tasks in a generic way.

* For [ seconds ] seconds, do { } then { }.

## Servo

* motor [ id ] goes [ forward ]

## Continuous Servo

## Button

## LED

## Piezo

## Proximity Sensor

## Gyro