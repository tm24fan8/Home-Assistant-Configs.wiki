# Dashboard Tabs

![Room Tabs](https://i.imgur.com/9XlAd0E.png)

There are 5 tabs after the Home tab. One for each floor of the house, one for global scenes (or, things that do stuff in multiple parts of the house), and one for [climate](https://github.com/tm24fan8/Home-Assistant-Configs/wiki/Climate) control.

## Room Cards

![Room Cards](https://i.imgur.com/m66J8Rj.png)

In the room tabs, there is a card for each room on that floor.

On each room card, there is a large icon at the top of the card...this will turn on/off all lights in that room. Click once to turn the lights on, click again to turn them off. If you ***double tap*** the icon, it will reset the lights to their default state (adaptive lighting, in most cases). If you are in a room with multiple individual lights, I have included toggle buttons for each light. Feel free to use those when you don't want EVERY light in the room to be on (though in most rooms where this applies, you'll find that there are scenes already setup for this). When any lights in the room are on, you will see a dimmer that you can drag to manually set the brightness. If the room has RGB lighting, you can select color and color temperature (shades of white) as well

![Dimmer](https://i.imgur.com/OxwJXjp.png)
![Color Temp](https://i.imgur.com/BF7I3AA.png)
![RGB Color](https://i.imgur.com/Q6bV5c4.png)

If there are any fans, air conditioners, smartplug devices, sensors, or other smart accessories in a room, they will generally be on these cards as well.

There is a dropdown box for each room as well. These control the scenes, basically saved light settings for that room. Selecting ***"Adaptive"*** in the dropdown will do the same thing as the ***double tap*** mentioned above.

Most of the time you shouldn't need to use the **"Adaptive Lighting"** switch or other switches on the cards, because automation will handle them as needed. But I have left them there for easy access in case they are needed, as well as just being able to see what's going on.

## Alexa

You can also call for lights on or off with [Alexa](https://github.com/tm24fan8/Home-Assistant-Configs/wiki/Alexa#lighting).
