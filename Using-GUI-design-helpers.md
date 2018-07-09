The `GUI` class has a couple of methods to make designing inventories easier, here's a list of those design methods so far:
1. `fillAlongRow()`
2. `fillAlongColumn()`

### `fillAlongRow()`
Allows you to fill a rectangle shape of items in the inventory which is filled by rows.

For the sake of this example let's say we have a chest size inventory and we want to fill the first and the last row with similar items, this can easily be done by envisioning that you're dragging a rectangle out from the first slot in the row to the last and then assigning inventory indexes to both. You're taking the index of one initial vertex and you're stretching it to the index of the final vertex.

![Box](https://i.gyazo.com/79fbe07aaa5e28d737b557852fab8b6a.gif)

```Java
myGUI.fillAlongRow(new ItemStack(Material.DIAMOND, 1), 0, 8);
myGUI.fillAlongRow(new ItemStack(Material.DIAMOND, 1), 18, 26);
```

### `fillAlongColumn()`
Allows you to fill a rectangle shape of items in the inventory which is filled by columns.

For this example let's try to just fill the first 2 columns. Remember we're marking the two vertices of the rectangle.

![Box](https://i.gyazo.com/95140d6dd1128ec81737fb53dd344185.gif)

```Java
myGUI.fillAlongColumn(new ItemStack(Material.DIAMOND, 1), 0, 19);
```