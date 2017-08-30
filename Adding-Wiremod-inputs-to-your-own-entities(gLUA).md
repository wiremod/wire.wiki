### Creating numerical/integer inputs and outputs

To create inputs/outputs with numerical values you can use this line of code in your ```ENT:Initialize()```;

```self.Inputs = WireLib.CreateInputs(self,{"any name","any name"})```

Of course, this can also be done with outputs, just replace ```self.Inputs``` with ```self.Outputs```, and ```WireLib.CreateInputs``` with ```WireLib.CreateOutputs```. Remember, if using this method, the value of all the inputs or outputs ***MUST*** be numerical, though it doesn't matter what you name the inputs. Also, you can have more than two, just follow the pattern.

### Creating special inputs and outputs

If you want to create a special input or output(string, entity, array, etc.), you would do this in your ```ENT:Initialize()```;

```self.Inputs = WireLib.CreateSpecialInputs(self,{"any name", "any name"}, {"type", "type"})```

This can also be done with outputs, just replace ```self.Inputs``` with ```self.Outputs```, and ```WireLib.CreateSpecialInputs``` with ```WireLib.CreateSpecialOutputs```. Again, it doesn't matter what you set the name to be, but it is important to set "type" correctly. These are all of the different variations:
Format: Object = Proper type
*Integer = NORMAL
*String = STRING
*Wirelink = WIRELINK
*Entity = ENTITY
*Vector = VECTOR
*Array = ARRAY

### Triggering outputs and receiving input triggers

To trigger any, use this code;
```WireLib.TriggerOutput(self, "any name", value)```

Replace "any name" with the name of the output you want to trigger, and value with the value that you want to be sent.
For numerical outputs the value would be a number, for strings it would be a string, for arrays it would be an array, and so on. 