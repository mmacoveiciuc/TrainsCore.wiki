Now that you have a GUI ready to go, you should register it with the `GUIManager`

If you are doing this from within the `TrainsCore` plugin, simply navigate to the `registerGUIManager` method in the `TrainsCore` main plugin class. If you are not you will need to depend on `TrainsCore` and make sure that the plugin was initialized **before** you start using its methods.

### Registering from within the plugin

Navigate to the `TrainsCore` main plugin file and in the `registerGUIManager` method, add your GUI. The first parameter is the `GUI` object you created. The second parameter is the GUI tag, this is the name of the GUI with no colors or other attributes which can be used to pull up or load the `GUI` at any time.

```Java
getGuiManager().addGUI(yourGUIObject, "tagForGUI");
```

### Registering externally
```Java
TrainsCore.getTrainsCore().getGUIManager().addGUI(yourGUIObject, "tagForGUI");
```

From here you're ready to start using your `GUI` in game by accessing the `GUIManager`, where the only parameter is the player that the GUI should be showed to.

### Accessing your GUI

```Java
TrainsCore.getGUIManager().getGUIByName("tagForGUI").showPlayer(player);
```