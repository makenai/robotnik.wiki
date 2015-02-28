A list of blocks we'd like to create for Robotnik, organized by component. 

See also:
* [Johnny-Five Docs](https://github.com/rwaldron/johnny-five/wiki) for list of supported components
* [Defining Blocks](https://developers.google.com/blockly/custom-blocks/defining-blocks) to learn how Blockly blocks are made

The convention I'll use is `$name` to represent a user input variable, `[ option | option | option ]` to represent a dropdown field, and `{ }` to represent a nested code block.

For example:

![annotated block](http://makenai.github.io/robotnik/assets/block-example-1.png)
`while [ red | green | blue ] button is pressed { } otherwise { }`

![annotated block](http://makenai.github.io/robotnik/assets/block-example-2.png)
`when $distance cm away { } otherwise { }`


## Timer

This could be built on [Temporal](https://github.com/rwaldron/temporal) to define timed tasks in a generic way.

* For $seconds seconds, do { } then { }.

## Continuous Servo

* motor [ id ] goes [ direction ] at $speed

## Servo

* motor [ id ] goes to position $degrees

## Button

* button [ id ] is pressed { } otherwise { }

## LED

* led [ id ] goes [ on | off ]


## [Piezo](https://github.com/rwaldron/johnny-five/wiki/Piezo)

This could be so much fun! I'm imaging robots playing little victory songs. The notes could be in a string friendly format with oldschool fun connotations like [RTTTL](http://en.wikipedia.org/wiki/Ring_Tone_Transfer_Language) 

Are we assuming only one proximity sensor? Or do we need [id]?

* piezo plays $notes

## Proximity Sensor
Are we assuming only one proximity sensor? Or do we need [id]?

* when $distance away {} otherwise {}

## Gyro
Are we assuming only one proximity sensor? Or do we need [id]?

* when [ < | = | > ] $degrees on the [ X | Y | Z ] axis {}