# Description

# Tool Gun Function

* Left Click

Creates a hanging lamp using the rope length defined in the Q menu option.

* Right Click

Creates a non-hanging lamp.

# Q Menu Options

* Model

Choose the model of the Lamp.

Can also be altered to other models with the console command `wire_lamp_model path/to/model.mdl`. This may cause issues using unsupported models.

* Rope Length

Defines how long the rope should be when creating a hanging lamp (0 units to 400 units)

* FOV

Defines, in degrees, how wide of an angle the lamp should project (10 degrees to 170 degrees)

* Distance

Defines in units the distance that the lamp's projection is visible to (64 units to 2048 units)

* Brightness

Determines how bright the lamp should be (0 to 8)

* Constraint

Determines how the lamp should be attached when creating a hanging lamp

Options:

1. None

No constraint, even when using the left click "hanging lamp" option

2. Rope

Rope constraint determined by the length chosen

3. Weld

Welds the lamp to the parent object (what is left click on). Can be the world, another prop, or another entity.

* Color

Choose the color to tint the lamp projection (RGB). A value of 255 in all R, G, and B will give an untinted image.

* Lamp Projection

Choose what the lamp will project.

# Inputs

* Red

Changes the Red saturation of the tint

* Green

Changes the Green saturation of the tint

* Blue

Changes the Blue saturation of the tint

* RGB (Vector3)

Changes the tint color entirely. Overrides the Red, Green and Blue inputs.

* FOV

Change the FOV of the lamp

* Distance

Change the distance that the projection is visible to.

* Brightness

Change the brightness of the projection.

* On

Change whether the lamp is on or off. A value of 0 will turn it off, any other value over 0 will turn it on (1, 10, 0.4, 0.01, etc)

* Texture (String)

Change the projection's texture.

# Outputs

