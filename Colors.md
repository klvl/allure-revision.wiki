There are cells formatting features like `conditionalFormatting` and/or `headerFormatting`. These features require color usage. There are pre-defined color which can be used or there is a possiblity to pass a custom color. This page describes how to do it.

# Pre-defined colors

Pass a single value to color parameter value. For example, for header formatting feature:
```json
{
  "headerFormatting": {
    "foregroundColor": "green", 
    "foregroundColor": "black",
    "fontSize": "11",
  }
}
```


All pre-defined colors values are listed below.



<div>
    <div>
        black:
    </div>
    <img width="233" alt="black" src="https://user-images.githubusercontent.com/19433470/218495035-d6af49cc-3bdd-4868-bbb4-6aa0af3b1e4b.png">
    <br>
    <div>
        white:
    </div>
    <img width="233" alt="white" src="https://user-images.githubusercontent.com/19433470/218495250-629750f3-0da7-4e51-b7d4-60a4f71e5fcd.png">
    <br>
    <div>
        grey:
    </div>
    <img width="233" alt="grey" src="https://user-images.githubusercontent.com/19433470/218495317-08180e7d-7626-4026-8d49-9b04028f1640.png">
    <br>
    <div>
        light_grey:
    </div>
    <img width="233" alt="light_grey" src="https://user-images.githubusercontent.com/19433470/218495397-94ba5457-705f-49fc-8c35-072067e94181.png">
    <br>
    <div>
        red:
    </div>
    <img width="233" alt="red" src="https://user-images.githubusercontent.com/19433470/218495488-51aed850-9762-46f5-9f41-f167f24bcc87.png">
    <br>
    <div>
        light_red:
    </div>
    <img width="233" alt="light_red" src="https://user-images.githubusercontent.com/19433470/218495523-20955a90-145b-4622-bd43-4cfe3fdbe574.png">
    <br>
    <div>
        orange:
    </div>
   <img width="233" alt="orange" src="https://user-images.githubusercontent.com/19433470/218495579-a140c6e0-bc2b-423c-8121-c215a32a1f62.png">
    <br>
    <div>
        light_orange:
    </div>
    <img width="233" alt="light_orange" src="https://user-images.githubusercontent.com/19433470/218495637-aab3d8ec-efd4-408e-bf87-b9ea6806635a.png">
    <br>
    <div>
        yellow:
    </div>
    <img width="233" alt="yellow" src="https://user-images.githubusercontent.com/19433470/218495708-33d1bc05-fc69-46df-be5d-191579ada673.png">
    <br>
    <div>
        light_yellow:
    </div>
    <img width="233" alt="light_yellow" src="https://user-images.githubusercontent.com/19433470/218495764-e465eec3-9189-43e2-a316-5caa1b1cc9b5.png">
    <br>
    <div>
        green:
    </div>
    <img width="233" alt="green" src="https://user-images.githubusercontent.com/19433470/218495831-50f35ae2-eed3-4c6a-8a44-64b3d453e1a7.png">
    <br>
    <div>
        light_green:
    </div>
    <img width="233" alt="light_green" src="https://user-images.githubusercontent.com/19433470/218495917-a0505a5f-f14a-4577-af90-981f1e1bafb2.png">
    <br>
    <div>
        blue:
    </div>
    <img width="233" alt="blue" src="https://user-images.githubusercontent.com/19433470/218495960-80e0673e-503e-44cc-927e-510568137511.png">
    <br>
    <div>
        light_blue:
    </div>
    <img width="233" alt="light_blue" src="https://user-images.githubusercontent.com/19433470/218496018-7559dfe5-9ef0-41c5-aca9-0cb489d971ab.png">
    <br>
    <div>
        purple:
    </div>
    <img width="233" alt="purple" src="https://user-images.githubusercontent.com/19433470/218496063-fb51e781-0851-4cc8-9683-364978e4c286.png">
    <br>
    <div>
        light_purple:
    </div>
    <img width="233" alt="light_purple" src="https://user-images.githubusercontent.com/19433470/218496086-76422069-8041-4eb9-ac7b-0a3fd60682e9.png">
</div>


# Custom colors

If it is required to pass the color which is not listed in [pre-defined colors](#pre-defined-colors), you can pass a 
custom color:
1. [Choose](https://kierandixon.com/google-sheets-colors/) a color
2. Memorize its RGB values
3. Pass it to color parameter value

For example, for red color in conditional formatting:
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

