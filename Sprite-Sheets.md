# Sprite Sheets

Rather than store images as individual files, it is far more efficient to keep our sprites together in a single image. The single image can then be loaded into memory and sprites can be addressed by offset. For example, a single 128x128 pixel image may contain 256 sprites, where each sprite has a dimension of 8x8 pixels.

picosystem-demo stores its 128x128 sprite sheet within [assets/spritesheet.png](https://github.com/deckerego/picosystem-demo/blob/main/assets/spritesheet.png) and has mostly empty space inside:

![picosystem-demo Sprite Sheet](https://github.com/deckerego/picosystem-demo/blob/main/assets/spritesheet.png)

## 32blit Sprite Sheets

The 32blit SDK requires sprite sheets to be 128 pixels wide, with a height being some power of 2. It could be 128x64, 128x256 - whatever works.

TileMap sprites (which are covered in "How maps are created and finally rendered as TileMaps") must be 8x8 pixels, and sprites are defined by any rectangular size that is a multiple of 8 (e.g. 16x16, 16x24). The PNG alpha channel is used to determine transparency.

The spritesheet is defined by the [assets.yml](https://github.com/deckerego/picosystem-demo/blob/main/assets.yml) file:
```
assets.cpp:
  assets/spritesheet.png:
    name: asset_sprites
```

And then loaded into memory as a screen property:
```
screen.sprites = Surface::load(asset_sprites);
```

Where it can be retrieved by draw routines at a later time.

## Blit'ing sprites

Probably the most straightforward example of rendering sprites to a screen within picosystem-demo is the Cursor. The Cursor icon's location in the spritesheet is defined within the [Cursor struct](https://github.com/deckerego/picosystem-demo/blob/main/include/match3.hpp#L16) and given as a 32blit Rectangle. The cursor is drawn on screen using [render_cursor()](https://github.com/deckerego/picosystem-demo/blob/main/src/match3.cpp#L25) given the position stored within the Cursor struct and the rectangle defining the icon's location on the spritesheet.

A simpler representation of writing the cursor to the screen might be:
```
screen.sprite(blit::Rect(2, 2, 2, 2), Point(8, 0));
```

Where a sprite that is 16 pixels (calculated as 2 * 8 pixels) wide at 16 pixels high, starting at 16 pixels to the right and 16 pixels down in the spritesheet, is fetched. The resulting pixels fetched from the spritesheet is rendered at point (8, 0) on screen.


## How picosystem-demo Renders the Cursor

The code picosystem-demo uses to render the cursor icon is:
```
void render_cursor() {
  Point cursor_position = Point(8 + (cursor.location.first << 4), cursor.location.second << 4);
  screen.sprite(cursor.sprite, cursor_position);
}
```

This can be read as:
```
void render_cursor() {
  Point cursor_position = Point(8 + (cursor.location.x * 16), cursor.location.y * 16);
  Rect cursor_sprite = Rect(2, 2, 2, 2);
  screen.sprite(cursor_sprite, cursor_position);
}
```

Note that there are a few optimizations done in the actual code: 
1. picosystem-demo uses logical shift left/right operations to do fast multiplication or division by numbers that are powers of 2. Since 16 is 2^4, we shift our integer four bits to the left to quickly multiply by 16.
1. Instead of defining the sprite's location in the spritesheet within a function, we define it within the object that defines a cursor. This way if the location on the sprite sheet ever changes, we only need to change the code once (where Cursor is defined) rather than every function that might have to deal with blit'ing a sprite.