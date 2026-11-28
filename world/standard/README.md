# Standard world

Reusable starter objects with ASCII and original 32×32 SVG appearances. Each object has an editable YAML definition and a standalone SVG. The assets use simple shapes, no scripts or external references. Terrain fills the tile; object sprites have transparent backgrounds.

| ID | ASCII | Solid | Proposed layer |
| --- | --- | --- | --- |
| wall | `#` | true | terrain |
| floor | `.` | false | terrain |
| player | `@` | false | object |
| treasure_chest | `T` | true | object |
| door | `+` | true | object |
| key | `k` | false | object |
| trap | `^` | false | object |
| sign | `?` | true | object |
| water | `~` | true | terrain |
| creature | `&` | true | object |
| portal | `O` | false | object |

These are definitions and artwork only. The existing engine does not yet resolve includes, instantiate objects, render SVGs, or execute behavior. The player icon is a reusable appearance; the map spawn marker remains a separate proposed convention. Player collision and layer semantics are not finalized. No gameplay scripts are included. See [credits](CREDITS.md).
