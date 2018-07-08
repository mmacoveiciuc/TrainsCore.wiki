Implementing your very own `GUI` could not be simpler with our GUI builder.

All elements of the inventory are considered to be of two types.
1. `Item`
2. `Button`

This is because either we're displaying information to the user, or we're doing a combination of both displaying information and performing an action on click in the inventory. This is why our builder has the concept of a `Button`.

To implement your very own `GUI` first start by creating a `GUI` object

```Java
// First parameter is the rows, and the second parameter is the name of the inventory
GUI myFancyGUI = new GUI(1, "My Fancy GUI");
```

Next we want to put some items in our GUI, how about we add a button and a regular item. You'll notice the `PermissionButton` takes three parameters. The first being the model for the button, how it should appear in the inventory. The second is the `IButtonAction` functional interface. This is a method which controls what the button does, the input argument to this method is the `InventoryClickEvent` event. Lastly since this is a `PermissionButton` it takes the `PlayerPermission` enum.

```Java
// First parameter is the rows, and the second parameter is the name of the inventory
GUI myFancyGUI = new GUI(1, "My Fancy GUI");
// Here we choose to use a PermissionButton, which is a button that requires a permission in order to be clicked.
PermissionButton button = new PermissionButton(new ItemStack(Material.EMERALD, 1),
    event -> {
        event.getWhoClicked().sendMessage("You clicked the button!");
    }, PlayerPermission.BUY_TRAIN
);
```

Now we'll add the two items to the inventory, the button, and the regular item.
```Java
// First parameter is the rows, and the second parameter is the name of the inventory
GUI myFancyGUI = new GUI(1, "My Fancy GUI");
// Here we choose to use a PermissionButton, which is a button that requires a permission in order to be clicked.
PermissionButton button = new PermissionButton(new ItemStack(Material.EMERALD, 1),
    event -> {
        event.getWhoClicked().sendMessage("You clicked the button!");
    }, PlayerPermission.BUY_TRAIN
);

//Setting the item in the GUI
myFancyGUI.setItemAtIndex(button, 0);
myFancyGUI.setItemAtIndex(new ItemStack(Material.DIAMOND, 1), 1);
```