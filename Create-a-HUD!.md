# Introduction
Here you will learn how to create a HUD, which will draw stuff on-screen.

## Creating a HUD
A HUD can be either created into a module, so that it can be turned on and off (like an ArmorHUD), or as an EventListener (which is usually for more, permanent stuff on-screen, like the [TabGUI](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/blob/master/minecraft/me/wavelength/baseclient/overlay/TabGui1.java)).

### Create a HUD as an EventListener
_Note: An example of this is the [HotbarOverlay](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/blob/master/minecraft/me/wavelength/baseclient/overlay/HotbarOverlay.java) class_

This is pretty easy, all you have to do is check the [EventManager](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/EventManager/) page, to see how to [create an EventListener](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/EventManager#create-an-event-listener) and how to [register it](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/EventManager#register-a-listener).

Once you created the EventListener class, and registered it _(read the note)_, you can then Override the `onRender2D()` method, like this

```Java
@Override
public void onRender2D(Render2DEvent event) {
}
```

Then to draw something on the screen, you can use the RenderUtils class, which contains methods to draw text, [ItemStacks](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/issues/28#issuecomment-583783674), rectangles and more.

### Create a HUD as a Module
This is exactly like creating a HUD as an EventListener, that means that you only have to create a Module (which is like creating an EventListener, but extending Module instead) and then follow the steps above.

_Note: A wiki page dedicated to the ModuleManager and how to create a module is coming soon_