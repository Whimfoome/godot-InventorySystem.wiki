## New Method
Right-click in the FileSystem and select _New Script..._ From there, just select Item Template, name it however you want and click Create. From there, just edit the properties and you are ready to go.

## Old Method
Right-click in the FileSystem and select _New Script..._ In the _Inherits_ property, type `IItem`, and name your Item however you want.
In the script, create function `_init()` and change the properties, you want, from IItem class with `self.property`.Example:
```
func _init():
    self.i_name = "Apple"
    self.i_image = load("res://Inventory/Items/Image_Apple.png")
    self.i_description = "When you eat it, you will get a little health"
    self.i_consumable = true
    self.i_stackable = true
    self.i_maxstack = 4
```
To specify what to do, when you use Item, add a function `i_use(player)`, and after you are done, add `.i_use(player)` in the last line to call the parent's function. Example:
```
func i_use(player):
    player.health += 10
    .i_use(player)
```
And your new Item is done. The whole script should look something like this:
```
extends IItem


func _init():
    self.i_name = "Apple"
    self.i_image = load("res://Inventory/Items/Image_Apple.png")
    self.i_description = "When you eat it, you will get a little health"
    self.i_consumable = true
    self.i_stackable = true
    self.i_maxstack = 4


func i_use(player):
    player.health += 10
    .i_use(player)

```

## How to add it to the Inventory
At runtime, to add it to the Inventory, get the _Inventory Component_, and call the function `add_to_inventory(item, amount)`. There is an example in the project, called _AddItem_.