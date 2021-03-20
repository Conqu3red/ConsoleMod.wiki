# Sandbox Commands
## Contents
- [Position Modifiers](#position-modifiers)
- [Scale Modifiers](#scale-modifiers)
- [Rotation Modifiers](#rotation-modifiers)
- [Color Modifiers](#color-modifiers)
- [Concrete Pillars](#concrete-pillars)

## Position Modifiers
These commands will execute for all possible selected sandbox objects.
- ### `set_pos`
  Usage:
    `set_pos <axis> <value>`
    `set_pos <x> <y> <z>`
- ### `add_pos`
  Usage:
    `add_pos <axis> <value>`
    `add_pos <x> <y> <z>`
- ### `shuffle_pos`
  Usage:
    `shuffle_pos <axis> <min> <max>`

## Scale Modifiers
These commands will execute for all possible selected sandbox objects.
*(a scale value of 1 is equivalent to 100%)*
- ### `set_scale`
  Usage:
    `set_scale <axis> <value>`
    `set_scale <x> <y> <z>`
- ### `add_scale`
  Usage:
    `add_scale <axis> <value>`
    `add_scale <x> <y> <z>`
- ### `shuffle_scale`
  Usage:
    `shuffle_scale <axis> <min> <max>`

## Rotation Modifiers
These commands will execute for all possible selected sandbox objects.
- ### `set_rot`
  Usage:
    `set_rot <axis> <value>`
    `set_rot <x> <y> <z>`
- ### `add_rot`
  Usage:
    `add_rot <axis> <value>`
    `add_rot <x> <y> <z>`
- ### `shuffle_rot`
  Usage:
    `shuffle_rot <axis> <min> <max>`

## Color Modifiers
These commands will execute for all possible selected sandbox objects. The color should be of the format `#rrggbb` (html hex format).
- ### `set_color`
  Usage:
    `set_color <color>`

## Concrete Pillars
A command to create a concrete pillar. A concrete pillar does not effect the physics simulation, you cannot place roads in its bounding area. By setting the z value to a large number you effectively can prevent roads from being placed in certain places.
- ### `create_concrete_pillar`
  Usage:
    `create_concrete_pillar`
    
    This will create a concrete pillar at your current mouse position.