```
{
  "name": "9mm",
  "caliber": "9mm",
  "stack_size": 60,
  "bullet": {
    "life": 0.6,
    "bullet_amount": 1,
    "damage": 10,
    "tracer_count_interval": 0,
    "extra_damage": {
      "armor_ignore": 0.0,
      "head_shot_multiplier": 1.33,
      "damage_adjust": [
        {
          "distance": 15,
          "damage": 8
        },
        {
          "distance": 30,
          "damage": 6
        },
        {
          "distance": "infinite",
          "damage": 4
        }
      ]
    }
  }
}
```

| Key Name | Info |
|------|------|
| `name` | Name of the ammo. It can be replaced with a translation key, and is used for player facing display. |
| `caliber` | Part of a enum. This feature allows any ammo tagged with the same caliber to fit into any gun tagged for that caliber. This is handled automatically on my end, and is based on whatever default TACZ ammo type you have specified in your gun config. Some gunpacks will not be as compatible and will require a bit of work on the content pack's end. |
| `stack_size` | Self explanatory. This single file doubles as both index and data from TACZ's design perspective. |
| `life`, `bullet_amount`, `tracer_count_interval` | Will override corresponding value in gun data depending on loaded ammo |
| `damage`, all key/value pairs within `extra_damage` | Can be positive or negative and will have that affect on the gun data, allowing for more nuanced balancing and for the main balancing to remain gun, not ammo, specific |

It is worth noting that I am currently using the `BulletData` serializer for the bullet object. This may change later as I determine that I need to make more changes.

For further information, please open an issue or reach out to me directly.

TODO: link out to an example ammo pack that gives an example of how to properly implement a new ammo type.


