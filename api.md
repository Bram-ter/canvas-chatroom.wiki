## Gebruikte API

Voor dit vak was een vereiste ook dat ik een api toe zou passen in mijn project. Hiervoor heb ik een simpele [random color](http://www.colourlovers.com/api/colors/random) api gebruikt. Hoewel ik zelf ook al een functie heb geschreven om een random kleur te genereren vond ik het gewoon leuk om te kijken of ik deze lelijke XML file uit kon lezen om de values te krijgen die ik nodig heb. 

```js
import fetch from 'node-fetch';
import { parseString } from 'xml2js';

const home = (req, res) => {
  const apiUrl = 'http://www.colourlovers.com/api/colors/random';

  try {
    fetch(apiUrl)
    .then(response => response.text())
    .then(xmlData => {
      parseString(xmlData, (err, result) => {
        if (err) {
          console.log('Error parsing XML:', err);
        } else {
          const colors = result.colors.color;
          const rgbValues = colors.map(color => {
            const red = color.rgb[0].red[0];
            const green = color.rgb[0].green[0];
            const blue = color.rgb[0].blue[0];
            return { red, green, blue };
          });
          console.log(rgbValues);
          res.render('pages/index', { rgbValues });
        }
      });
    })
  } catch (error) {
    console.log('An error occurred:', error);
  }
};

export default home; 
```

In de volgende code in mijn controller doe ik een fetch request naar de apiUrl, deze komt vervolgens terug als een lelijke XML met veel overbodige data. Om een XML om te zetten naar een JSON heb ik een node module gebruikt die hem voor mij omzet `xml2js`. Na het omzetten kreeg ik de volgende table terug:

```json
{
  "colors": {
    "color": [
      {
        "id": [
          "9772986"
        ],
        "title": [
          "watery"
        ],
        "userName": [
          "COLOURlover"
        ],
        "numViews": [
          "411"
        ],
        "numVotes": [
          "0"
        ],
        "numComments": [
          "3"
        ],
        "numHearts": [
          "0"
        ],
        "rank": [
          "0"
        ],
        "dateCreated": [
          "2017-03-01 12:45:03"
        ],
        "hex": [
          "6BA0D7"
        ],
        "rgb": [
          {
            "red": [
              "107"
            ],
            "green": [
              "160"
            ],
            "blue": [
              "215"
            ]
          }
        ],
        "hsv": [
          {
            "hue": [
              "211"
            ],
            "saturation": [
              "50"
            ],
            "value": [
              "84"
            ]
          }
        ],
        "description": [
          "<a href=\"http://www.colourlovers.com/color/69636F/Store_me_Storm\" target=\"_blank\"><img src=\"http://static.colourlovers.com/images/colors/2618/2618826i.jpg\" /></a><a href=\"http://www.colourlovers.com/color/A79DAF/Store_me_Storm\" target=\"_blank\"><img src=\"http://static.colourlovers.com/images/colors/2618/2618826i.jpg\" /></a><a href=\"http://www.colourlovers.com/color/69636F/Store_me_Storm\" target=\"_blank\"><img src=\"http://static.colourlovers.com/images/colors/2618/2618826i.jpg\" /></a><a href=\"http://www.colourlovers.com/color/A79DAF/Store_me_Storm\" target=\"_blank\"><img src=\"http://static.colourlovers.com/images/colors/2618/2618826i.jpg\" /></a><a href=\"http://www.colourlovers.com/color/69636F/Store_me_Storm\" target=\"_blank\"><img src=\"http://static.colourlovers.com/images/colors
<colors numResults="1" totalResults="10231988"> <color> <id>9772986</id> <title><![CDATA[watery]]></title> <userName><![CDATA[COLOURlover]]></userName> <numViews>411</numViews> <numVotes>0</numVotes> <numComments>3</numComments> <numHearts>0</numHearts> <rank>0</rank> <dateCreated>2017-03-01 12:45:03</dateCreated> <hex>6BA0D7</hex> <rgb> <red>107</red> <green>160</green> <blue>215</blue> </rgb> <hsv> <hue>211</hue> <saturation>50</saturation> <value>84</value> </hsv> <description><![CDATA[<a href="http://www.colourlovers.com/color/69636F/Store_me_Storm" target="_blank"><img src="http://static.colourlovers.com/images/colors/2618/2618826i.jpg" /></a><a href="http://www.colourlovers.com/color/A79DA9/Not_Flying_Elephant" target="_blank"><img src="http://static.colourlovers.com/images/colors/2620/2620182i.jpg" /></a> <div style="max-width: 400px ;margin-left: auto; margin-right: auto; text-align: center; color:#ebf2f5; border: 4px dotted #6b6b6b; font-size:112%; font-family:palatino linotype, palatino, serif; line-height:1.5; padding:12px; background-color: #1b1b1f; background-image: -moz-linear-gradient(top, #1b1b1f, #31314a); background-image: -webkit-gradient(linear,left top,left bottom,color-stop(0, #1b1b1f),color-stop(1, #31314a)); filter: progid:DXImageTransform.Microsoft.gradient(startColorStr=]]></description> <url><![CDATA[http://www.colourlovers.com/color/6BA0D7/watery]]></url> <imageUrl><![CDATA[http://www.colourlovers.com/img/6BA0D7/100/100/watery.png]]></imageUrl> <badgeUrl><![CDATA[http://www.colourlovers.com/images/badges/c/9772/9772986_watery.png]]></badgeUrl> <apiUrl>http://www.colourlovers.com/api/color/6BA0D7</apiUrl> </color> </colors>
```

Ik wilde hieruit de RGB waardes halen, daarom heb ik met een map functie de waardes eruit gehaald. Door dit te console loggen is het uiteindelijk dit geworden: `[ { red: '152', green: '57', blue: '57' } ]`. Dit wilde ik nu als canvas achtergrond gebruiken. Ik heb bij het renderen van mijn EJS template dit meegegeven als variable en hem als volgt gebruikt:

```HTML
<canvas style="background-color: rgb(<%= rgbValues[0].red %>, <%= rgbValues[0].green %>, <%= rgbValues[0].blue %>)"></canvas>
```

Hierdoor heb je nu elke keer als de pagina laad een random kleur als achtergrond.