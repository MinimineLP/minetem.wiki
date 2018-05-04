### JSON format
```json
{
  "guis": [
    {
     "id": 1,
     "texture": "customguis/1"
    }
  ]
}
```
The creating of an Inventory is nearly the same as the [creating of a block](https://github.com/MinimineLP/minetem/wiki/Adding-Blocks), but we just can use one texture, not 6. As parent it has a diamond_shovel. We suppose you to use our [Custom GUI template](https://github.com/MinimineLP/minetem/blob/master/guitemplate.png)
```
/setblock ~ ~ ~ minecraft:chest{Items:[{Slot:0b,id:"minecraft:diamond_shovel",Count:1b,tag:{Unbreakable:1b,Damage:1}}]} replace
```

Info: You can also define a parent, if for you 1562 blocks aren't enough for you. It works like the parent on items.