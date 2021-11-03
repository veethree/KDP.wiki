Editing / creating pixel art with KDP is reasonably straight forward. Hopefully the learning curve isn't quite as extreme as with vim.

# Navigation
By default, You move your cursor around with the arrow keys. Beyond that you have a few keystrokes you can use to move around with bigger steps
* `ww` Followed by an arrow key to "warp" your cursor to the edge of the image, corresponding to the arrow key.
* `wc` Followed by an arrow key to "warp" your cursor to the edge of the current color
* `wd` Followed by an arrow key is like `ww`, Except it fills in the pixels on the way. So it draws a line
* `dc` Followed by an arrow key is like `wc`, Except it fills in the pixels on the way.

# Basic drawing and editing
To draw, you press `d`. To erase you press `x`, You can hold these down and move the cursor around.
To fill you press `f`, This works like the bucket tool available in most editing software. To select the color under the cursor you press `t`.

# Select mode & copy/cut mode
To enter select mode you press `s`. This turns your cursor into a rectangle anchored to the pixel where you entered select mode. Use the arrow keys to select the area you wish to copy/cut.

Once the desired area is selected, You can press `g` to enter copy mode, Or `lshift g` to enter cut mode.
Then, While in copy / cut mode you can press `d` to paste.
In cut mode, The original area you selected will be replaced in with empty pixels.

# Color palettes
KDP doesn't have a proper color picker (at the moment). You can select a color via the inconvenient `color r g b` console function. But a superior way is using color palettes. Which you should be using in your pixelart anyway. You can get some pre made ones from [lospec](https://lospec.com/palette-list). Just make sure to download the **PNG Image (1x)** option. From there there's a few ways to import it into KDP. 

The simplest is to drag & drop the file onto the palette section of KDP. 

Another way is to place your palette into the `palettes` folder in KDP's save directory, Then either set it as the default, By going into `config.ini`, And changing the `default` field under the `[palette]` header to `"palettes/your_palette.png"`. Or you can load it with the `loadPalette your_palette.png` console command

The standard default palette is called [duel](https://lospec.com/palette-list/duel), It's from lospec.