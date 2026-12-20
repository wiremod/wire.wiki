The digital screen is a component that allows you to write pixels on its display. This display can be interacted with using regular wire, or through hi-speed wire using wirelink.

| Wire Inputs | 
| ------------- | 
| PixelX  | 
| PixelY  | 
| PixelG |
| Clk |
| FillColor |
| ClearRow |
| ClearCol |

Additional functionality, alongside faster display interaction speed, can be utilized via hi-speed wire.
NOTE: The proper max display resolution is 1023x1023. Going above this will reach addresses that will overwrite the settings of the display. A higher display resolution can be reached, but it is imperative you protect the addresses of the display settings to avoid breaking the display.

| Function | Address |
| -------- | ------- |
| Pixel Data | 0 - 1048568 | 
| Color Mode | 1048569 |
| Clear Row | 1048570 | 
| Clear Column | 1048571 |
| Y Resolution | 1048572 |
| X Resolution | 1048573 |
| Clear Screen | 1048574 | 
| CLK | 1048575 |

The table below is for the color modes you write to address 1048569 and what each mode expects.

| Number Mode | Color Syntax |
| ----------- | ------------ |
| 0 | RGBXXX |
| 1 | R G B |
| 2 | R*65536 + G*256 + B |
| 3 | RRRGGGBBB |

It is recommended to use color mode 2, as you can directly convert a color code without needing any extra functions, as it is just a math formula. If you wish to use an E2 function to convert to a digital screen color code, there is `rgb2digi(vector rgb,number mode)` or `rgb2digi(number r,number g,number b,number mode)`, which will return a corresponding color mode.