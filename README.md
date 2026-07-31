# krampus-awakening-resources

Server resource pack for the Krampus' Awakening event (Banana Sandwich SMP).

The pack contents live at the repo root (`assets/`, `overlay_46/`, `pack.mcmeta`,
`pack.png`) so changes are reviewable, and `krampus-awakening.zip` is the built
pack with `pack.mcmeta` at the zip root — ready to serve as a server resource
pack or drop into a client's `resourcepacks` folder.

## Server setup

```
resource-pack=https://raw.githubusercontent.com/joshuadevelopsgames/krampus-awakening-resources/main/krampus-awakening.zip
resource-pack-sha1=244199860567076062a7af35c2669fd782c10bb3
resource-pack-prompt=Krampus' Awakening — required for the event!
require-resource-pack=true
```

The SHA-1 above is for the current `krampus-awakening.zip`. After changing the
pack, rebuild the zip and recompute it:

```bash
zip -r krampus-awakening.zip assets overlay_46 pack.mcmeta pack.png
shasum -a 1 krampus-awakening.zip
```

## Notes

- The golden apple is no longer reskinned or renamed — the gingerbread cookie
  is now its own item (`krampus:gingerbread_cookie`) with its own texture,
  shipped inside the Krampus mod jar.
- Remaining vanilla overrides: candy-cane golden axe/sword textures, netherite
  sword → "Candy Cane" and totem → "Snowman of Undying" renames, snowy leaf
  and cake models.
