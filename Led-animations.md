# Led's Animations

One of the dimensions of the social robot Eva, are the LEDs animations. These can be edited from the web interface of the social robot in terms of colors, speed and orientation, but not in terms of the pattern (base animations).

In this guide we explain who to add a new LED pattern animation.

# Creating a new pattern

## Creating the new file
The first step in to create a new file, where will be the source code. All the files must be inside ```./led/``` file. For convention the name should be ```leds.<descriptive_name>.js```.

## Inside structure

Inside the file we need to put all the code to make things works. The general structure of the code should look like this:

```javascript
const matrix = require("@matrix-io/matrix-lite");
const { anterior, siguiente, frente, modColor } = require('./leds.utils');

const anim_example = (obj) => {
    let everloop = new Array(matrix.led.length).fill('#000000');
    return setInterval(() => {
        // Put your logic here
        matrix.led.set(everloop);
    }, obj.time);
}

anim_example['params'] = { color: 1, led: 2, num: 1, time: 1 };

module.exports = {
    anim_example
}
```

First we need to require the npm ```@matrix-io/matrix-lite``` package that allows us to easily program the Matrix-Voice device.
As an optional step we can require the ```leds.utils.js``` file. This one contains some utile methods for the animations logic

- ```anterior(led_pos)```: Get the position of the previous LED on the array (counter-clock wise).
- ```siguiente(led_pos)```: Get the position of the next LED on the array (clockwise).
- ```frente(led_pos)```: Get the position of the LED in front of the specified.
- ```hexToRgb(led_pos)```: Converts and HEX color value to RGB format.
- ```rgbToHex(led_pos)```: Converts and RGB color value to RGB format.
- ```modColor(value, mod, upper, lower)```: Mod a color given in ```value``` adding the amount of ```mod``` to every component of this, taking into account the optional values ```upper``` with default value ```{ r: 255, g: 255, b: 255 }``` and ```lower``` with default value ```{ r: 0, g: 0, b: 0 }```.
- ```gradient(lower, upper, steps, reverse)```: Return an array of colors between the 

Then we can start writing the function.

```javascript
const anim_example = (obj) => {
    let everloop = new Array(matrix.led.length).fill('#000000');
    return setInterval(() => {
        // Put your logic here
        matrix.led.set(everloop);
    }, obj.time);
}
```

The function need to receive a JavaScript object as a parameter with the keys color1, led1, num1, time. You can define as many keys (color, led and num) as you like but all of these should be numbered (example: color1, color2, ...) in order.

To allows user to simply edit the animations in terms of colors, speed and other parameters we need to add the following line to allows the correct generation of the dynamic form for these purpose on the system view. In this line we need to define the number of colors needed for the animation, numeric values associate with the LEDs, other  
```javascript
anim_example['params'] = { color: 1, led: 2, num: 1, time: 1 };
```

## Full Example
Finally, here is a full example of a LED animation pattern:

```javascript
const matrix = require("@matrix-io/matrix-lite");
const { anterior, siguiente, frente, modColor } = require('./leds.utils');

const anim_example = (obj) => {
    let ledguide = obj.led1;
    let dir = 1;
    return setInterval(() => {
        let everloop = new Array(matrix.led.length).fill('#000000');
        for (let i = -1; i < obj.num1 - 1; i++) {
            everloop[(i == -1 ? ledguide : siguiente(ledguide + i))] = obj.color1;
        }
        if (dir == 1) {
            if (everloop[obj.led2] != obj.color1){
                ledguide = siguiente(ledguide);
            } else {
                dir = -1;
            }
        } else if (dir == -1) {
            if (everloop[obj.led1] != obj.color1) {
                ledguide = anterior(ledguide);
            } else {
                dir = 1;
            }
        }
        matrix.led.set(everloop);
    }, obj.time);
}

anim_example['params'] = { color: 1, led: 2, num: 1, time: 1 };

module.exports = {
    anim_example
}
```