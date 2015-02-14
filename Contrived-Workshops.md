This page holds a series of exercises / workshops that could conceivable be created with Robotnik. Having some practical examples lined up should provide some guidance and reveal shortcomings in the system and block designs as well as providing inspiration for creating more detailed user friendly workshops when we get to that point. Pseudocode should follow the same general syntax as explained on [[Block Wishlist]], but instead of listing all available dropdown options, just choose one that makes sense.

## LED blink
    when [button] is pressed {
      turn led on
    } otherwise {
      turn led off
    }

## Interactive (joystick control) robot

This is for a 2 wheeled sumo bot type robot, where the motors are mirrored.

    when [up] is pressed {
       motor [left] [goes forward]
       motor [right] [goes backward]
    } otherwise {
       motor [left] [stops]
       motor [right] [stops]
    }
    ... (continue for each direction)

Since here we are doing rather verbose things like controlling each motor individually, it might be an interesting opportunity to introduce the concept of a macro block or a function that could be created.

## Wall Sensing Robot

This is for a wheeled robot with a sharp sensor or similar proximity sensor. The idea is that it goes forward until it encounters an obstacle. The motion of the bot here is simplified. It could be something introduced or that you 'unlock' after creating macro blocks?

    when object is [less than] $distance cm away {
      turn right
    } otherwise {
      move forward
    }