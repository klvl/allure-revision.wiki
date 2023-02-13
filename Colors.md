For colors, it is possible to pass a pre-defined value and set a custom color.

# Pre-defined colors

For a pre-defined color, pass a single value to color parameter value. For example:
```json
{
  "foregroundColor": "black"
}
```

See all available pre-defined colors below.

<div>
    <div>
        black:
    </div>
    <img title="Black" src="img/black.png" width="80" height="19">
    <br>
    <div>
        white:
    </div>
    <img title="White" src="img/white.png" width="80" height="19">
    <br>
    <div>
        grey:
    </div>
    <img title="Grey" src="img/grey.png" width="80" height="19">
    <br>
    <div>
        light_grey:
    </div>
    <img title="Light grey" src="img/light_grey.png" width="80" height="18">
    <br>
    <div>
        red:
    </div>
    <img title="Red" src="img/red.png" width="80" height="18">
    <br>
    <div>
        light_red:
    </div>
    <img title="Light red" src="img/light_red.png" width="80" height="18">
    <br>
    <div>
        orange:
    </div>
    <img title="Orange" src="img/orange.png" width="80" height="18">
    <br>
    <div>
        light_orange:
    </div>
    <img title="Light orange" src="img/light_orange.png" width="80" height="18">
    <br>
    <div>
        yellow:
    </div>
    <img title="Yellow" src="img/yellow.png" width="80" height="18">
    <br>
    <div>
        light_yellow:
    </div>
    <img title="Light yellow" src="img/light_yellow.png" width="80" height="18">
    <br>
    <div>
        green:
    </div>
    <img title="Green" src="img/green.png" width="80" height="18">
    <br>
    <div>
        light_green:
    </div>
    <img title="Light green" src="img/light_green.png" width="80" height="18">
    <br>
    <div>
        blue:
    </div>
    <img title="Blue" src="img/blue.png" width="80" height="18">
    <br>
    <div>
        light_blue:
    </div>
    <img title="Light blue" src="img/light_blue.png" width="80" height="18">
    <br>
    <div>
        purple:
    </div>
    <img title="Purple" src="img/purple.png" width="80" height="18">
    <br>
    <div>
        light_purple:
    </div>
    <img title="Light purple" src="img/light_purple.png" width="80" height="18">
</div>


# Custom colors

If it is required to pass the color which is not listed in [pre-defined colors](#pre-defined-colors), you can pass a 
custom color:
1. [Choose](https://kierandixon.com/google-sheets-colors/) a color
2. Memorize its RGB values
3. Pass it to color parameter value

For example for red color in conditional formatting:
```json
{
  "conditionalFormatting": [
    {
      "ifValue": "failed",
      "color": {
        "red": 255,
        "green": 0,
        "blue": 0
      }
    }
  ]
}
```

